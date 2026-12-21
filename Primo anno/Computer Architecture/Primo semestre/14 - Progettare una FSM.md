---
title: 14 - Progettare una FSM
tags:
  - architettura
  - semestre-1
  - logica-sequenziale
  - fsm
---
# Progettare una FSM

Questa nota continua [[13 - Macchine a stati finiti]] con le cose che servono negli esercizi: reset e stati irraggiungibili, confronto Moore/Mealy sullo stesso problema, codifica one-hot, riconoscitori di sequenze, conversioni tra Moore e Mealy e analisi di uno schema già fatto. L'esercizio di progettazione di una FSM è quasi sempre presente all'esame.

## Reset e stati irraggiungibili

All'accensione un flip-flop contiene un valore casuale, quindi la FSM potrebbe partire da uno qualsiasi dei $2^N$ stati possibili ($N$ = numero di bit di stato). Per questo le FSM hanno sempre un segnale di **reset** che le porta in uno stato noto (di solito $00\dots0$).

>[!info]+ Definizione
> Uno stato è **irraggiungibile** se non ci si arriva con nessuna sequenza di ingressi partendo dallo stato di reset.

Con la codifica binaria, se il numero di stati non è una potenza di 2 alcune combinazioni non corrispondono a nessuno stato. Per esempio con tre stati S0 = 00, S1 = 01, S2 = 10, la combinazione 11 non si raggiunge mai. Nelle tabelle quelle righe si riempiono di **don't care**, e nelle K-map aiutano a semplificare.

## Moore e Mealy sullo stesso problema

>[!example]+ La lumaca
> Una lumaca striscia su un nastro di 0 e 1 e a ogni ciclo di clock passa al bit successivo. Sorride ($Y=1$) quando gli ultimi due bit su cui è passata sono 01.

### Versione Moore

Servono tre stati, perché l'uscita deve stare nello stato:
- S0: è arrivato un 1 e prima c'era un 1 (o la FSM è appena partita), niente sorriso
- S1: è arrivato uno 0, niente sorriso
- S2: è arrivato un 1 e prima c'era uno 0, sorriso

```mermaid
stateDiagram-v2
    direction LR
    [*] --> S0 : reset
    S0 : S0 / Y=0
    S1 : S1 / Y=0
    S2 : S2 / Y=1
    S0 --> S1 : 0
    S0 --> S0 : 1
    S1 --> S1 : 0
    S1 --> S2 : 1
    S2 --> S1 : 0
    S2 --> S0 : 1
```

Codifica S0 = 00, S1 = 01, S2 = 10. La riga 11 è irraggiungibile e diventa don't care.

| $S_1$ | $S_0$ | $A$ | $S'_1$ | $S'_0$ |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | X | X | X |

$$S'_1=S_0A\qquad S'_0=\overline A\qquad Y=S_1$$

Senza i don't care della riga 11 le equazioni sarebbero più lunghe.

### Versione Mealy

Ne bastano due, perché l'uscita può dipendere anche dall'ingresso:
- S0: l'ultimo bit era 1
- S1: l'ultimo bit era 0

```mermaid
stateDiagram-v2
    direction LR
    [*] --> S0 : reset
    S0 --> S1 : 0/0
    S0 --> S0 : 1/0
    S1 --> S1 : 0/0
    S1 --> S0 : 1/1
```

Con S0 = 0 e S1 = 1:

| $S_0$ | $A$ | $S'_0$ | $Y$ |
|---|---|---|---|
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

$$S'_0=\overline A\qquad Y=S_0A$$

### Differenze

La Mealy sorride nello stesso ciclo in cui legge l'1; la Moore sorride un ciclo dopo, quando è già nello stato S2.

| Moore | Mealy |
|---|---|
| di solito più stati | di solito meno stati |
| l'uscita cambia solo sul fronte del clock, quindi è più sicura | reagisce subito agli ingressi, senza aspettare il clock |
| | se un ingresso ha un glitch, il glitch arriva all'uscita |

Una **Mealy registrata** (o sincrona) mette dei registri sulle uscite: le uscite arrivano un ciclo dopo, come in una Moore, ma senza glitch e senza race condition tra FSM che comunicano.

## Codifica degli stati

- **binaria**: gli stati si numerano in binario, servono $\lceil\log_2(\text{stati})\rceil$ flip-flop
- **one-hot**: un bit per stato, e solo uno è a 1. Con 4 stati: 0001, 0010, 0100, 1000. Servono più flip-flop, ma spesso la logica dello stato successivo e delle uscite è più semplice

>[!example]+ Semaforo in one-hot
> S0 = 0001, S1 = 0010, S2 = 0100, S3 = 1000. Lo stato successivo è a 1 se ci si arriva da uno degli stati precedenti con la condizione giusta. Usando il fatto che le combinazioni con più di un 1 sono irraggiungibili (don't care), ogni bit dipende solo dagli stati da cui si arriva:
> $$S'_3=S_2\overline{T_B}\qquad S'_2=S_1+S_2T_B\qquad S'_1=S_0\overline{T_A}\qquad S'_0=S_0T_A+S_3$$
>
> Le uscite: $L_{A1}=S_2+S_3$, $L_{A0}=S_1$, $L_{B1}=S_0+S_1$, $L_{B0}=S_3$.

## Riconoscitori di sequenze

È il tipo di FSM che esce più spesso negli esercizi. L'idea è che lo stato ricordi gli ultimi bit visti, quanti ne servono per riconoscere la sequenza.

>[!example]+ Esempio: 101 e 110, con sovrapposizioni
> Un ingresso $x$ e due uscite: $y_1=1$ se gli ultimi tre bit sono 101, $y_0=1$ se sono 110. Le sequenze possono sovrapporsi. Si possono ignorare le prime due uscite e supporre che all'accensione gli ultimi due bit fossero 00.
>
> Con una Mealy lo stato sono gli ultimi due bit (S00, S01, S10, S11), e l'uscita dipende dallo stato e dal nuovo bit:
>
> ```mermaid
> stateDiagram-v2
>     direction LR
>     S00 --> S00 : 0/00
>     S00 --> S01 : 1/00
>     S01 --> S10 : 0/00
>     S01 --> S11 : 1/00
>     S10 --> S00 : 0/00
>     S10 --> S01 : 1/10
>     S11 --> S10 : 0/01
>     S11 --> S11 : 1/00
> ```
>
> | Stato | $x$ | Stato succ. | $y_1$ | $y_0$ |
> |---|---|---|---|---|
> | S00 | 0 | S00 | 0 | 0 |
> | S00 | 1 | S01 | 0 | 0 |
> | S01 | 0 | S10 | 0 | 0 |
> | S01 | 1 | S11 | 0 | 0 |
> | S10 | 0 | S00 | 0 | 0 |
> | S10 | 1 | S01 | 1 | 0 |
> | S11 | 0 | S10 | 0 | 1 |
> | S11 | 1 | S11 | 0 | 0 |
>
> Con la codifica naturale (S00 = 00, ecc.) lo stato successivo è $S'_1=S_0$, $S'_0=x$: è uno shift register. Le uscite sono $y_1=S_1\overline{S_0}x$ e $y_0=S_1S_0\overline x$.

>[!example]+ Esempio: le stesse sequenze, senza sovrapposizioni
> Dopo aver riconosciuto una sequenza si riparte da zero. Lo stato non sono più semplicemente gli ultimi due bit, ma "quanta parte della sequenza è già arrivata":
> - R: niente di utile (le due sequenze iniziano con 1, quindi uno 0 iniziale non serve)
> - S01: è arrivato "1"
> - S10: è arrivato "10"
> - S11: è arrivato "11"
>
> | Stato | $x$ | Stato succ. | $y_1$ | $y_0$ |
> |---|---|---|---|---|
> | R | 0 | R | 0 | 0 |
> | R | 1 | S01 | 0 | 0 |
> | S01 | 0 | S10 | 0 | 0 |
> | S01 | 1 | S11 | 0 | 0 |
> | S10 | 0 | R | 0 | 0 |
> | S10 | 1 | R | 1 | 0 |
> | S11 | 0 | R | 0 | 1 |
> | S11 | 1 | S11 | 0 | 0 |
>
> Rispetto a prima cambiano le frecce dopo un riconoscimento: si torna in R.

>[!tip]+ Come scegliere gli stati di un riconoscitore
> - con sovrapposizioni: lo stato sono gli ultimi $n-1$ bit (Mealy) o gli ultimi $n$ bit (Moore, più gli stati iniziali se servono)
> - senza sovrapposizioni: lo stato è il prefisso della sequenza visto finora; dopo un riconoscimento si torna allo stato iniziale
> - in ogni caso si controlla ogni stato con tutti e due i valori dell'ingresso
> - se il testo dice di non ignorare le prime uscite, servono stati iniziali in più (per esempio "è arrivato un bit solo"), che poi diventano irraggiungibili

>[!example]+ Esempio: distributore di bibite (Mealy)
> Una bibita costa 50 centesimi. La macchina accetta monete da 10, 20 e 50, una alla volta, segnalate dagli ingressi $I_{10}$, $I_{20}$, $I_{50}$. L'uscita $O=1$ quando il totale arriva ad almeno 50: si dà la bibita, si tolgono 50 centesimi e il resto rimane per il cliente successivo.
>
> Gli stati sono i soldi inseriti: R (0), S10, S20, S30, S40.
>
> | Stato | Moneta | Stato succ. | O |
> |---|---|---|---|
> | R | 10 | S10 | 0 |
> | R | 20 | S20 | 0 |
> | R | 50 | R | 1 |
> | S10 | 10 | S20 | 0 |
> | S10 | 20 | S30 | 0 |
> | S10 | 50 | S10 | 1 |
> | S20 | 10 | S30 | 0 |
> | S20 | 20 | S40 | 0 |
> | S20 | 50 | S20 | 1 |
> | S30 | 10 | S40 | 0 |
> | S30 | 20 | R | 1 |
> | S30 | 50 | S30 | 1 |
> | S40 | 10 | R | 1 |
> | S40 | 20 | S10 | 1 |
> | S40 | 50 | S40 | 1 |
>
> Per esempio da S40 con 20 centesimi si arriva a 60: si dà la bibita e restano 10, quindi si va in S10.

### Ingressi su più bit

L'ingresso può essere un carattere codificato su più bit, per esempio A = 00, B = 01, C = 1- (cioè sia 10 che 11). Il diagramma si fa con i caratteri; i bit servono solo nella tabella, dove C occupa due righe.

Gli stati si possono chiamare con il pezzo di sequenza già visto: R, A, AB, ABB. Da uno stato $p$ con un carattere $c$ si va nel suffisso più lungo di $pc$ che è ancora l'inizio di una sequenza cercata (se non c'è, in R). Per esempio cercando ABBA, da ABB con A si riconosce la sequenza e si va in A, perché la A finale può essere l'inizio di un altro ABBA.

## FSM con una ROM

Logica dello stato successivo e logica d'uscita sono combinatorie, quindi si possono mettere in una ROM ([[16 - Memorie e logica programmabile]]) senza ricavare le equazioni. L'indirizzo è stato più ingressi, il dato è stato successivo più uscite. Lo stato successivo va nel registro e le uscite del registro tornano sull'indirizzo.

![[Computer Architecture - FSM con una ROM.svg]]

*La FSM dell'esercizio 1 della nota 18 realizzata con una ROM.*

Il contenuto della ROM è la tabella di transizione codificata. Con $k$ bit di stato, $i$ d'ingresso e $o$ uscite servono $2^{k+i}$ parole da $k+o$ bit. Nel disegno: decoder sull'indirizzo e un punto per ogni 1.

## Da Moore a Mealy e viceversa

**Moore → Mealy.** L'uscita di ogni stato si scrive su tutte le frecce che **escono** da quello stato. Il comportamento resta identico; dopo, spesso si possono fondere stati che sono diventati equivalenti.

**Mealy → Moore.** Si guardano le frecce che **entrano** in ogni stato:
- se hanno tutte la stessa uscita, lo stato resta uno solo e prende quell'uscita
- se hanno uscite diverse, lo stato si sdoppia: una copia per ogni valore d'uscita (per esempio $S_{i,0}$ con uscita 0 e $S_{i,1}$ con uscita 1), e ogni freccia entrante va nella copia con la sua uscita
- le frecce che escono dallo stato originale vanno copiate su tutte le copie, e lo stesso vale per i cappi

>[!example]+ Esempio
> La lumaca di Mealy: in S1 entrano solo frecce con uscita 0, quindi resta S1 con $Y=0$. In S0 entrano $1/0$ (da S0) e $1/1$ (da S1), quindi S0 si sdoppia in $S_{0,0}$ ($Y=0$) e $S_{0,1}$ ($Y=1$). Si ottengono tre stati, che sono proprio la lumaca di Moore (S0, S1, S2).

## Dallo schema alla FSM

A volte l'esercizio dà il circuito e chiede cosa fa. È il progetto fatto al contrario.

>[!tip]+ Analisi di una FSM
> 1. Si individuano ingressi, uscite e bit di stato (i flip-flop).
> 2. Si scrivono le equazioni dello stato successivo e delle uscite leggendo lo schema.
> 3. Si scrivono le tabelle dello stato successivo e delle uscite.
> 4. Si tolgono gli stati irraggiungibili.
> 5. Si dà un nome a ogni combinazione di bit valida.
> 6. Si riscrivono le tabelle con i nomi.
> 7. Si disegna il diagramma degli stati.
> 8. Si descrive a parole cosa fa la FSM.

Se le uscite dipendono solo dai flip-flop è una Moore; se un ingresso arriva direttamente alla logica d'uscita è una Mealy.

Si ricavano le equazioni leggendo il circuito porta per porta, dal flip-flop verso gli ingressi: per ogni flip-flop si scrive cosa entra nel suo $D$. L'esempio del libro (sezione 3.4.5) è una serratura a tastiera: analizzando il circuito si scopre che apre la porta solo dopo aver ricevuto l'ingresso $A_{1:0}=3$ seguito da $A_{1:0}=1$.

Se si chiede la sequenza più corta per arrivare a un certo stato, si parte dal reset e si guardano gli stati raggiungibili con un ingresso, poi con due, e così via. Spesso fa prima ragionare all'indietro sulle equazioni: per avere $S_0=1$ cosa doveva valere al ciclo prima?

>[!todo]+ Esercizi
> Dal libro (capitolo 3):
> - 3.25 (la figlia della lumaca), 3.26 (distributore), 3.27, 3.28 (contatore in codice Gray)
> - 3.29, 3.30 (riconoscitori)
> - 3.31, 3.32 (analizzare una FSM dallo schema)
>
> Dal set *Ex 10* del prof: il motore, i riconoscitori di 101 e 110 con e senza sovrapposizioni e il distributore. Vanno rifatti da soli, partendo solo dal testo.
> Dalle slide 10: l'esercizio con uscite $z_1$ (gli ultimi 3 bit sono un numero negativo dispari in complemento a due) e $z_0$ (sono un multiplo di 3), nelle versioni (a), (b) e (c). È risolto anche nella [[18 - Esercizi tipo esame]].

---

[[13 - Macchine a stati finiti|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[15 - Timing sequenziale e parallelismo|Successivo: Timing e parallelismo →]]
