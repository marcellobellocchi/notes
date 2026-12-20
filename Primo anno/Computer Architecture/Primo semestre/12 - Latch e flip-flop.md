---
title: 12 - Latch e flip-flop
tags:
  - architettura
  - semestre-1
  - logica-sequenziale
---
# Latch e flip-flop

Nei circuiti sequenziali l'uscita dipende anche da quello che è successo prima: il circuito ha memoria. La memoria si ottiene riportando l'uscita all'ingresso (retroazione).

>[!info]+ Definizione
> - Lo **stato** di un circuito è tutta l'informazione che serve per spiegare il suo comportamento futuro.
> - **Latch** e **flip-flop** sono elementi di stato che memorizzano un bit.
> - Un circuito sequenziale **sincrono** è logica combinatoria seguita da un banco di flip-flop (vedi [[13 - Macchine a stati finiti]]).

## Circuito bistabile

Due NOT in anello: l'uscita del primo entra nel secondo e viceversa. Ci sono due casi coerenti:
- $Q=0$: allora $\overline Q=1$, che rientra e conferma $Q=0$
- $Q=1$: allora $\overline Q=0$, che conferma $Q=1$

Quindi il circuito memorizza un bit. In generale, con $N$ stati stabili si memorizzano $\log_2N$ bit. Il problema è che non ha ingressi, quindi non c'è modo di scegliere cosa memorizzare.

## Latch SR

Due NOR in anello. Gli ingressi sono $S$ (*set*) e $R$ (*reset*), le uscite $Q$ e $\overline Q$. Per capire come funziona basta ricordare che un NOR dà 0 se almeno un ingresso è 1.

| S | R | Q | $\overline Q$ | |
|---|---|---|---|---|
| 0 | 0 | $Q_{prev}$ | $\overline{Q_{prev}}$ | memoria |
| 0 | 1 | 0 | 1 | reset |
| 1 | 0 | 1 | 0 | set |
| 1 | 1 | 0 | 0 | non valido |

- $S=1$, $R=0$: si **imposta** l'uscita a 1
- $S=0$, $R=1$: si **azzera** l'uscita
- $S=R=0$: l'uscita resta quella di prima. È qui che c'è la memoria
- $S=R=1$: tutte e due le uscite vanno a 0, e quindi $Q=\overline Q$, che non ha senso. Inoltre, se poi $S$ e $R$ tornano a 0 insieme, lo stato finale è imprevedibile. Va evitato

## Latch D

Il latch SR mescola due cose: *cosa* memorizzare e *quando*. Il latch D le separa:
- $D$ (dato) dice cosa memorizzare
- $CLK$ (clock) dice quando

>[!info]+ Definizione
> - Quando $CLK=1$ il latch è **trasparente**: $Q$ segue $D$.
> - Quando $CLK=0$ il latch è **opaco**: $Q$ tiene il valore che aveva.

Internamente è un latch SR con $S=CLK\cdot D$ e $R=CLK\cdot\overline D$. Quando $CLK=0$ si ha $S=R=0$ (memoria); quando $CLK=1$ uno tra $S$ e $R$ è 1 a seconda di $D$. Così il caso $S=R=1$ non può mai capitare.

| CLK | D | $\overline D$ | S | R | Q |
|---|---|---|---|---|---|
| 0 | X | $\overline X$ | 0 | 0 | $Q_{prev}$ |
| 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 | 0 | 1 |

L'ultimo istante in cui il latch "guarda" $D$ è quello in cui $CLK$ scende da 1 a 0. Finché $CLK$ resta a 0, $Q$ resta al valore di quel momento.

Si può anche costruire con un mux 2:1 con l'uscita riportata in ingresso: selezione $CLK$, $D_1=D$ e $D_0=Q$. Quando $CLK=0$ il mux ricopia $Q$ su sé stesso. È un esercizio delle slide.

## Flip-flop D

>[!info]+ Definizione
> Un flip-flop D copia $D$ su $Q$ solo sul **fronte di salita** del clock, cioè quando $CLK$ passa da 0 a 1. In tutto il resto del tempo $Q$ tiene il valore. Si dice che è *edge-triggered* (attivato dal fronte).

Internamente sono due latch D in serie (*master-slave*), $L_1$ e $L_2$, con clock opposti:
- quando $CLK=0$, $L_1$ è trasparente e $L_2$ è opaco: $D$ arriva fino al nodo intermedio $N_1$, ma non all'uscita
- quando $CLK=1$, $L_1$ è opaco e $L_2$ è trasparente: $N_1$ passa all'uscita, ma $N_1$ ormai è bloccato

Quindi l'uscita prende il valore che aveva $D$ nell'istante in cui il clock è salito.

![[Computer Architecture - latch e flip-flop.svg]]

*Stesso clock e stesso $D$. Il latch segue $D$ per tutto il tempo in cui il clock è alto, il flip-flop si aggiorna solo sui fronti di salita.*

>[!warning]+ Latch o flip-flop
> Negli esercizi in cui si disegna l'uscita a partire dalle forme d'onda, la domanda chiave è sempre questa:
> - latch: in ogni intervallo con $CLK=1$, $Q$ copia $D$ istante per istante
> - flip-flop: si guarda $D$ solo nei fronti di salita, e tra un fronte e l'altro $Q$ è costante

## Varianti del flip-flop

**Registro.** $N$ flip-flop con lo stesso clock, che memorizzano una parola di $N$ bit. Si disegna come un solo flip-flop con ingresso $D_{3:0}$ e uscita $Q_{3:0}$.

**Flip-flop con enable.** Ha un ingresso in più, $EN$:
- $EN=1$: sul fronte del clock $D$ passa su $Q$
- $EN=0$: il flip-flop tiene il valore anche sui fronti

Si costruisce mettendo un mux 2:1 davanti a $D$: se $EN=0$ il mux rimanda dentro $Q$. Un'alternativa è il *clock gating*, cioè mandare al flip-flop $CLK\cdot EN$. Ma se $EN$ passa da 0 a 1 mentre $CLK=1$, nasce un fronte di salita fuori tempo, quindi va usato con attenzione.

**Flip-flop con reset.** Con $Reset=1$, $Q$ viene forzato a 0; con $Reset=0$ è un flip-flop normale.
- **sincrono**: azzera solo sul fronte del clock. Si fa senza cambiare il flip-flop, con un AND davanti a $D$: $D'=D\cdot\overline{Reset}$
- **asincrono**: azzera subito, appena $Reset=1$, senza aspettare il clock. Richiede di modificare il circuito interno

**Flip-flop con set.** Uguale, ma con $Set=1$ forza $Q$ a 1.

>[!todo]+ Esercizi
> Dal libro (capitolo 3):
> - 3.1, 3.2 (forme d'onda del latch SR), 3.3, 3.4 (latch D), 3.5, 3.6 (flip-flop D): sono nel set *Ex 08* del prof, con le soluzioni
> - 3.7, 3.8 (combinatorio o sequenziale?)
> - 3.9, 3.10 (flip-flop T e JK)
> - 3.12, 3.13, 3.14, 3.15 (latch e flip-flop con reset e set, con porte logiche)
>
> Dalle slide: disegnare un latch D con un mux 2:1, e un latch SR con mux 2:1.

---

[[11 - Multiplexer, decoder e ritardi|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[13 - Macchine a stati finiti|Successivo: Macchine a stati finiti →]]
