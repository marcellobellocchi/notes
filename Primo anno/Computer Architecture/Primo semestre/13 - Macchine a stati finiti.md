---
title: 13 - Macchine a stati finiti
tags:
  - architettura
  - semestre-1
  - logica-sequenziale
  - fsm
---
# Macchine a stati finiti

Con i flip-flop di [[12 - Latch e flip-flop]] si costruiscono i circuiti sequenziali. Il problema è farlo in modo che funzionino sempre, qualunque siano i ritardi delle porte. La soluzione è la logica sincrona, e lo schema più importante sono le macchine a stati finiti (FSM).

## Circuiti problematici

**Oscillatore ad anello.** Tre NOT in anello, senza ingressi. Se $X=0$ allora $Y=1$, $Z=0$ e $X$ torna 1, e così via: il circuito oscilla all'infinito (è **astabile**). Con circuiti combinatori non succede, perché una volta fissati gli ingressi le uscite si stabilizzano.

Con $N$ invertitori (N dispari) e ritardo $t_{pd}$ ciascuno, ogni nodo cambia valore ogni $N\cdot t_{pd}$, quindi il periodo è $2N\cdot t_{pd}$.

>[!example]+ Esempio
> Tre invertitori con $t_{pd}=1$ ns: periodo $2\cdot3\cdot1=6$ ns, frequenza $1/6\text{ ns}\approx167$ MHz.

**Race condition.** Un latch costruito con porte AND/OR/NOT può funzionare o no a seconda di quale porta è più veloce. Se l'invertitore è più lento delle altre porte, quando il clock scende l'uscita può aggiornarsi prima che il clock invertito arrivi, e memorizzare il valore sbagliato.

Quindi quando ci sono cicli il risultato può dipendere dai ritardi delle porte. I ritardi cambiano con la temperatura, quindi un circuito potrebbe funzionare a certe temperature e non ad altre.

## Logica sincrona

>[!info]+ Definizione
> Un circuito sequenziale sincrono spezza tutti i cicli inserendo dei registri. Il circuito diventa logica combinatoria più registri; lo stato è nei registri e cambia solo sui fronti del clock.
> Se il clock è abbastanza lento da lasciar stabilizzare gli ingressi dei registri prima del fronte successivo, tutte le race condition spariscono.

>[!tip]+ Regole di composizione dei circuiti sincroni
> - ogni elemento è un registro oppure un circuito combinatorio
> - almeno un elemento è un registro
> - tutti i registri ricevono lo stesso clock
> - ogni ciclo contiene almeno un registro

I due tipi principali di circuiti sincroni sono le macchine a stati finiti e le pipeline (vedi [[15 - Timing sequenziale e parallelismo]]).

## Struttura di una FSM

Una FSM ha:
- un **registro di stato**, che contiene lo stato attuale $S$ e carica lo stato successivo $S'$ sul fronte del clock
- la **logica dello stato successivo**, combinatoria, che calcola $S'$ dallo stato attuale e dagli ingressi
- la **logica d'uscita**, combinatoria, che calcola le uscite

Con $k$ bit di stato si hanno al massimo $2^k$ stati.

![[Computer Architecture - Moore e Mealy.svg]]

*Le due strutture: nella Mealy gli ingressi entrano anche nella logica d'uscita.*

>[!info]+ Moore e Mealy
> - In una macchina di **Moore** le uscite dipendono solo dallo stato attuale.
> - In una macchina di **Mealy** le uscite dipendono dallo stato attuale e dagli ingressi.
>
> In tutte e due lo stato successivo dipende da stato attuale e ingressi.

Nel diagramma degli stati:
- Moore: ogni stato è un cerchio con dentro nome e uscite; le frecce sono etichettate con gli ingressi
- Mealy: le frecce sono etichettate con "ingresso / uscita"

## Esempio: il semaforo

Un incrocio tra due strade, A e B. Ci sono due sensori, $T_A$ e $T_B$ (1 se c'è traffico sulla strada), e due semafori, $L_A$ e $L_B$. Il clock ha periodo 5 secondi. Il semaforo A resta verde finché c'è traffico su A; poi diventa giallo per un ciclo, poi rosso, e tocca a B con la stessa regola. All'accensione c'è un reset che porta in S0.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> S0 : reset
    S0 : S0 (LA verde, LB rosso)
    S1 : S1 (LA giallo, LB rosso)
    S2 : S2 (LA rosso, LB verde)
    S3 : S3 (LA rosso, LB giallo)
    S0 --> S0 : TA
    S0 --> S1 : not TA
    S1 --> S2
    S2 --> S2 : TB
    S2 --> S3 : not TB
    S3 --> S0
```

È una macchina di Moore: le uscite sono scritte negli stati.

**Tabella di transizione.**

| Stato | $T_A$ | $T_B$ | Stato successivo |
|---|---|---|---|
| S0 | 0 | X | S1 |
| S0 | 1 | X | S0 |
| S1 | X | X | S2 |
| S2 | X | 0 | S3 |
| S2 | X | 1 | S2 |
| S3 | X | X | S0 |

**Codifica.** Stati: S0 = 00, S1 = 01, S2 = 10, S3 = 11 (bit $S_1S_0$). Colori: verde = 00, giallo = 01, rosso = 10.

| $S_1$ | $S_0$ | $T_A$ | $T_B$ | $S'_1$ | $S'_0$ |
|---|---|---|---|---|---|
| 0 | 0 | 0 | X | 0 | 1 |
| 0 | 0 | 1 | X | 0 | 0 |
| 0 | 1 | X | X | 1 | 0 |
| 1 | 0 | X | 0 | 1 | 1 |
| 1 | 0 | X | 1 | 1 | 0 |
| 1 | 1 | X | X | 0 | 0 |

$$S'_1=S_1\oplus S_0\qquad\qquad S'_0=\overline{S_1}\,\overline{S_0}\,\overline{T_A}+S_1\overline{S_0}\,\overline{T_B}$$

**Tabella delle uscite.**

| $S_1$ | $S_0$ | $L_{A1}$ | $L_{A0}$ | $L_{B1}$ | $L_{B0}$ |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | 1 |

$$L_{A1}=S_1\qquad L_{A0}=\overline{S_1}S_0\qquad L_{B1}=\overline{S_1}\qquad L_{B0}=S_1S_0$$

Lo schema finale ha un registro da 2 bit con reset, la logica dello stato successivo (uno XOR e la SOP di $S'_0$) e la logica d'uscita.

## Procedura di progetto

>[!tip]+ Come si progetta una FSM
> 1. Si individuano ingressi e uscite.
> 2. Si disegna il diagramma degli stati.
> 3. Si scrive la tabella di transizione.
> 4. Si sceglie la codifica degli stati.
> 5. Per Moore: si riscrive la tabella di transizione con la codifica e si scrive la tabella delle uscite. Per Mealy: si scrive una sola tabella con stato successivo e uscite.
> 6. Si ricavano le equazioni (con le K-map) per lo stato successivo e per le uscite.
> 7. Si disegna lo schema.

## Esempio: controllo di un motore

>[!example]+ Esempio
> Un motore ha due pulsanti: $A=1$ lo accende, $S=1$ lo spegne. Se sono premuti insieme vince $S$. L'uscita $O$ vale 1 se il motore è acceso. Si vuole una macchina di Moore.
>
> Bastano due stati: S0 (spento, $O=0$) e S1 (acceso, $O=1$).
>
> ```mermaid
> stateDiagram-v2
>     direction LR
>     [*] --> S0
>     S0 : S0 / O=0
>     S1 : S1 / O=1
>     S0 --> S1 : AS = 10
>     S0 --> S0 : AS = 00, 01, 11
>     S1 --> S0 : AS = X1
>     S1 --> S1 : AS = X0
> ```
>
> | Stato | A | S | Stato succ. | O |
> |---|---|---|---|---|
> | S0 | 0 | 0 | S0 | 0 |
> | S0 | 0 | 1 | S0 | 0 |
> | S0 | 1 | 0 | S1 | 0 |
> | S0 | 1 | 1 | S0 | 0 |
> | S1 | 0 | 0 | S1 | 1 |
> | S1 | 0 | 1 | S0 | 1 |
> | S1 | 1 | 0 | S1 | 1 |
> | S1 | 1 | 1 | S0 | 1 |
>
> Con la codifica S0 = 0, S1 = 1 e lo stato chiamato $Q$ (per non confonderlo con l'ingresso $S$):
> $$Q'=\overline S(A+Q)\qquad\qquad O=Q$$

>[!todo]+ Esercizi
> Dal libro (capitolo 3):
> - 3.16, 3.17 (oscillatore ad anello)
> - 3.18 (quali circuiti sono sincroni)
> - 3.20, 3.22, 3.24: sono nel set *Ex 09* del prof, con le soluzioni. Il 3.24 chiede di estendere il semaforo con 5 secondi di rosso per tutte e due le strade
> - 3.19, 3.21, 3.23
>
> Poi l'esercizio del motore senza guardare la soluzione.

---

[[12 - Latch e flip-flop|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[14 - Progettare una FSM|Successivo: Progettare una FSM →]]
