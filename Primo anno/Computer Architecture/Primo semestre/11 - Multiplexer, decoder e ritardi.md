---
title: 11 - Multiplexer, decoder e ritardi
tags:
  - architettura
  - semestre-1
  - logica-combinatoria
---
# Multiplexer, decoder e ritardi

I circuiti grandi non si progettano porta per porta, ma combinando blocchi già pronti. I due blocchi combinatori del programma sono il multiplexer e il decoder. Alla fine della nota c'è il timing: quanto tempo impiega un circuito combinatorio a rispondere.

## Multiplexer

>[!info]+ Definizione
> Un multiplexer (mux) $N:1$ sceglie uno tra $N$ ingressi di dati e lo collega all'uscita. Quale ingresso scegliere lo decide il segnale di selezione (o di controllo), che ha $\log_2N$ bit.

![[Computer Architecture - multiplexer e decoder.svg]]

*Mux 2:1, mux 4:1 e decoder 2:4.*

Il mux 2:1 ha ingressi $D_0$, $D_1$ e selezione $S$: se $S=0$ esce $D_0$, se $S=1$ esce $D_1$.
$$Y=\overline SD_0+SD_1$$

Si può costruire in tre modi:
- in SOP con porte AND/OR, come nella formula
- con buffer tristate (vedi [[10 - Mappe di Karnaugh]]): un tristate per ingresso, e se ne accende esattamente uno. Per il 2:1 il primo ha enable $\overline S$, il secondo $S$
- in modo gerarchico: un mux 4:1 si fa con tre mux 2:1. Due scelgono con $S_0$ tra $D_0/D_1$ e tra $D_2/D_3$, il terzo sceglie con $S_1$ tra i due risultati

| $S_1$ | $S_0$ | $Y$ |
|---|---|---|
| 0 | 0 | $D_0$ |
| 0 | 1 | $D_1$ |
| 1 | 0 | $D_2$ |
| 1 | 1 | $D_3$ |

### Analisi: dal mux all'equazione

Un mux 4:1 è una SOP in cui ogni ingresso è moltiplicato per la sua combinazione di selezione:
$$Y=\overline{S_1}\,\overline{S_0}D_0+\overline{S_1}S_0D_1+S_1\overline{S_0}D_2+S_1S_0D_3$$

>[!example]+ Esempio
> Un mux 4:1 con selezione $S_1=x_3$, $S_0=x_1$ e ingressi $D_0=0$, $D_1=1$, $D_2=\overline{x_2}+x_4$, $D_3=x_2$:
> $$y=\overline{x_3}x_1+(\overline{x_2}+x_4)x_3\overline{x_1}+x_2x_3x_1$$
>
> Il termine con $D_0=0$ sparisce.

## Logica con i multiplexer

Un mux $2^N:1$ può fare qualsiasi funzione di $N$ variabili: le variabili vanno sulla selezione, e sugli ingressi dei dati si mettono le costanti 0 e 1 della tabella di verità. Il mux funziona come una **tabella di ricerca** (*lookup table*).

>[!example]+ Esempio
> $Y=AB$ con un mux 4:1: selezione $AB$, ingressi $D_0=0$, $D_1=0$, $D_2=0$, $D_3=1$.

Si può risparmiare metà del mux: con un mux $2^{N-1}:1$ si mettono $N-1$ variabili sulla selezione, e sugli ingressi vanno 0, 1, la variabile che resta o il suo complemento.

>[!example]+ Esempio
> $Y=AB$ con un mux 2:1 e selezione $A$: se $A=0$ allora $Y=0$, se $A=1$ allora $Y=B$. Quindi $D_0=0$, $D_1=B$.

Il fondamento è il teorema di espansione di Shannon.

>[!tip]+ Teorema (espansione di Shannon)
> Per ogni funzione booleana $f$ di $n$ variabili
> $$f(x_1,x_2,\dots,x_n)=\overline{x_1}\cdot f(0,x_2,\dots,x_n)+x_1\cdot f(1,x_2,\dots,x_n)$$
>
> cioè $f$ è un mux 2:1 con selezione $x_1$ e come ingressi due funzioni di $n-1$ variabili.

Applicando Shannon più volte si costruisce qualsiasi funzione usando solo mux 2:1, che è un tipo di esercizio del prof.

>[!example]+ Esempio
> La funzione maggioranza $Y=AB+AC+BC$ (vale 1 se almeno due ingressi sono a 1) con soli mux 2:1.
> - Espansione su $A$: $f(0,B,C)=BC$ e $f(1,B,C)=B+C$.
> - $BC$ è un mux 2:1 con selezione $B$ e ingressi $0$, $C$.
> - $B+C$ è un mux 2:1 con selezione $B$ e ingressi $C$, $1$.
> - Un terzo mux 2:1 con selezione $A$ sceglie tra i due.
>
> In tutto tre mux 2:1. Con un mux 4:1 e selezione $AB$ basterebbero gli ingressi $0$, $C$, $C$, $1$.

## Decoder

>[!info]+ Definizione
> Un decoder $N:2^N$ ha $N$ ingressi e $2^N$ uscite. Per ogni combinazione degli ingressi si accende esattamente un'uscita, quella con lo stesso numero (uscite **one-hot**).

| $A_1$ | $A_0$ | $Y_3$ | $Y_2$ | $Y_1$ | $Y_0$ |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 |

Ogni uscita è un mintermine: $Y_0=\overline{A_1}\,\overline{A_0}$, $Y_1=\overline{A_1}A_0$, $Y_2=A_1\overline{A_0}$, $Y_3=A_1A_0$. Si costruisce con un AND per uscita.

**Logica con i decoder.** Siccome il decoder produce tutti i mintermini, basta fare l'OR di quelli in cui la funzione vale 1.

>[!example]+ Esempio
> XNOR con un decoder 2:4: $Y=\overline A\,\overline B+AB$, quindi si fa l'OR delle uscite $Y_0$ e $Y_3$.

I decoder servono anche per scegliere la riga di una memoria (vedi [[16 - Memorie e logica programmabile]]).

## Ritardi

Un circuito non risponde subito: tra il cambiamento di un ingresso e quello dell'uscita passa del tempo. Le cause sono le capacità e le resistenze dei fili e dei transistor, e alla fine il limite della velocità della luce.

>[!info]+ Definizione
> - **Ritardo di propagazione** $t_{pd}$: il tempo massimo tra il cambiamento di un ingresso e il momento in cui le uscite raggiungono il valore finale.
> - **Ritardo di contaminazione** $t_{cd}$: il tempo minimo tra il cambiamento di un ingresso e il momento in cui un'uscita inizia a cambiare.

$t_{pd}$ e $t_{cd}$ sono diversi perché i fronti di salita e di discesa hanno ritardi diversi, perché ingressi diversi passano per percorsi diversi, e perché i circuiti rallentano quando sono caldi.

>[!tip]+ Percorso critico e percorso corto
> - Il **percorso critico** è il percorso più lento dagli ingressi all'uscita. Il $t_{pd}$ del circuito è la somma dei $t_{pd}$ delle porte lungo questo percorso.
> - Il **percorso corto** è il più veloce. Il $t_{cd}$ del circuito è la somma dei $t_{cd}$ delle porte lungo questo percorso.

>[!example]+ Esempio
> $n_1=AB$, $n_2=n_1+C$, $Y=n_2D$. Ogni AND ha $t_{pd}=100$ ps e $t_{cd}=60$ ps, l'OR ha $t_{pd}=120$ ps e $t_{cd}=80$ ps.
> - Percorso critico: da $A$ (o $B$) attraverso AND, OR, AND. $t_{pd}=2\cdot100+120=320$ ps.
> - Percorso corto: da $D$ attraverso l'ultimo AND. $t_{cd}=60$ ps.

Lo stesso circuito si può realizzare in modi diversi, con ritardi diversi: meno livelli di porte vuol dire di solito un circuito più veloce.

### Glitch

Un **glitch** è un impulso spurio: l'uscita dovrebbe restare ferma, ma per un attimo cambia valore e poi torna indietro. Succede quando un ingresso cambia e due percorsi con ritardi diversi "si passano il testimone" in ritardo.

>[!example]+ Esempio
> $Y=\overline A\,\overline B+BC$ con $A=0$, $C=1$. Quando $B$ passa da 1 a 0, $BC$ si spegne e $\overline A\,\overline B$ si accende, ma il primo può spegnersi prima che il secondo si accenda: per un attimo $Y=0$.
> Nella K-map le due caselle sono adiacenti ma stanno in cerchi diversi. Si risolve aggiungendo il cerchio che le unisce (il termine di consenso $\overline AC$): $Y=\overline A\,\overline B+BC+\overline AC$.

Nei circuiti sincroni i glitch di solito non sono un problema, perché l'uscita viene letta solo quando si è stabilizzata (vedi [[15 - Timing sequenziale e parallelismo]]).

>[!todo]+ Esercizi
> Dal libro (capitolo 2):
> - 2.41, 2.42 (funzioni con multiplexer)
> - 2.43, 2.44 (ritardi di propagazione e di contaminazione)
> - 2.30 (glitch)
> - 2.45, 2.46
>
> Dal set *Ex 06* del prof: realizzare funzioni con mux 2:1, e analizzare circuiti con mux.

---

[[10 - Mappe di Karnaugh|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[12 - Latch e flip-flop|Successivo: Latch e flip-flop →]]
