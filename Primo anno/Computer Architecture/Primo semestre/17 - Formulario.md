---
title: 17 - Formulario
tags:
  - architettura
  - semestre-1
  - formulario
---
# Formulario

Tutte le formule e le regole del primo semestre in una pagina, per il ripasso finale. Le spiegazioni sono nelle note indicate.

## Potenze di 2

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $2^k$ | 1 | 2 | 4 | 8 | 16 | 32 | 64 | 128 | 256 | 512 | 1024 |

| $2^{-1}$ | $2^{-2}$ | $2^{-3}$ | $2^{-4}$ | $2^{-5}$ | $2^{-6}$ |
|---|---|---|---|---|---|
| 0,5 | 0,25 | 0,125 | 0,0625 | 0,03125 | 0,015625 |

$16^2=256$, $16^3=4096$.

## Numeri interi

[[01 - Basi numeriche e conversioni]], [[02 - Somma, sottrazione e overflow]], [[03 - Numeri con segno e shift]]

| | |
|---|---|
| valore in base $B$ | $\sum a_iB^i$ |
| decimale → base $B$ | divisioni per $B$, resti letti dal basso |
| hex ↔ binario | 4 bit per cifra (ottale: 3) |
| potenze | $2^{10}\approx10^3$, $2^{20}\approx10^6$, $2^{30}\approx10^9$ |
| bit per un unsigned $A$ | $\lceil\log_2(A+1)\rceil$ |
| bit in compl. a due | $\lceil\log_2(A+1)\rceil+1$ se $A\ge0$, $\lceil\log_2\lvert A\rvert\rceil+1$ se $A<0$ |

| Rappresentazione | Intervallo su $N$ bit |
|---|---|
| unsigned | $[0,\;2^N-1]$ |
| modulo e segno | $[-(2^{N-1}-1),\;2^{N-1}-1]$ |
| complemento a due | $[-2^{N-1},\;2^{N-1}-1]$ |

- complemento a due: MSB pesa $-2^{N-1}$; cambio di segno = inverti i bit e somma 1
- overflow unsigned: riporto in uscita
- overflow in complemento a due: addendi con lo stesso segno e risultato di segno opposto
- estensione: zeri per gli unsigned, copia del bit di segno per il complemento a due
- $A\ll N=A\cdot2^N$; $A\ggg N=A/2^N$ arrotondato verso $-\infty$
- prodotto di numeri da $n$ e $m$ bit: al massimo $n+m$ bit

## Virgola fissa e mobile

[[04 - Numeri in virgola fissa]], [[05 - Virgola mobile IEEE 754]], [[06 - Operazioni in virgola mobile e arrotondamento]]

- virgola fissa con $f$ bit frazionari: risoluzione $2^{-f}$; parte frazionaria → moltiplica per 2, bit letti dall'alto
- complemento a due in virgola fissa: inverti tutti i bit, +1 sul bit meno significativo
- prodotto: cifre dopo la virgola $x+y$

$$\text{IEEE 754:}\qquad(-1)^S\cdot1{,}F\cdot2^{E-\text{bias}}\qquad\text{bias}=2^{e-1}-1$$

| | Totale | Esp. | Fraz. | Bias |
|---|---|---|---|---|
| half | 16 | 5 | 10 | 15 |
| single | 32 | 8 | 23 | 127 |
| double | 64 | 11 | 52 | 1023 |

| Esponente | Frazione | Significato |
|---|---|---|
| tutto 0 | 0 | $\pm0$ |
| tutto 0 | $\neq0$ | denormale: $(-1)^S\cdot0{,}F\cdot2^{1-\text{bias}}$ |
| tutto 1 | 0 | $\pm\infty$ |
| tutto 1 | $\neq0$ | NaN |

- single: normali da $2^{-126}$ a $(2-2^{-23})\cdot2^{127}$, denormale più piccolo $2^{-149}$
- somma: allinea il numero con l'esponente più piccolo (shift a destra), somma, normalizza, arrotonda
- prodotto: $E_1+E_2-\text{bias}$, mantisse moltiplicate, segno $S_1\oplus S_2$
- divisione: $E_1-E_2+\text{bias}$, mantisse divise
- arrotondamento al più vicino: bit buttati $0\dots$ giù, $1\dots1\dots$ su, $10\dots0$ pareggio verso l'ultimo bit a 0
- G = primo bit buttato, R = secondo, S = OR di tutti gli altri

## Formati per AI

[[07 - Formati numerici per AI]]

- normale più piccolo $2^{1-\text{bias}}$, più grande $(2-2^{-m})\cdot2^{\text{bias}}$, $\varepsilon=2^{-m}$, cifre decimali $\approx0{,}3(m+1)$
- esponente = intervallo, frazione = precisione
- FP16 (5,10), BF16 (8,7), TF32 (8,10), E4M3 (4,3; max 448), E5M2 (5,2; max 57344), FP4 E2M1 (2,1; max 6)
- block scaling: valore = scala × valore FP4; MXFP4 blocchi da 32 con scala E8M0, NVFP4 blocchi da 16 con scala E4M3

## Algebra booleana

[[08 - Porte logiche e forme canoniche]], [[09 - Algebra booleana]]

| | | Duale |
|---|---|---|
| T1 identità | $B\cdot1=B$ | $B+0=B$ |
| T2 elemento nullo | $B\cdot0=0$ | $B+1=1$ |
| T3 idempotenza | $BB=B$ | $B+B=B$ |
| T4 involuzione | $\overline{\overline B}=B$ | |
| T5 complementi | $B\overline B=0$ | $B+\overline B=1$ |
| T8 distributiva | $B(C+D)=BC+BD$ | $B+CD=(B+C)(B+D)$ |
| T9 copertura | $B(B+C)=B$ | $B+BC=B$ |
| T10 combinazione | $BC+B\overline C=B$ | $(B+C)(B+\overline C)=B$ |
| T11 consenso | $BC+\overline BD+CD=BC+\overline BD$ | $(B+C)(\overline B+D)(C+D)=(B+C)(\overline B+D)$ |
| T12 De Morgan | $\overline{B_0B_1\cdots}=\overline{B_0}+\overline{B_1}+\dots$ | $\overline{B_0+B_1+\dots}=\overline{B_0}\,\overline{B_1}\cdots$ |

- $B+\overline BC=B+C$; $A\oplus B=\overline AB+A\overline B$
- SOP canonica: OR dei mintermini a 1 ($\Sigma$); POS canonica: AND dei maxtermini a 0 ($\Pi$)
- mintermine: variabile normale se vale 1; maxtermine: variabile normale se vale 0
- precedenza: NOT, AND, OR
- NAND e NOR sono universali, ma non associativi

## K-map, mux, decoder, ritardi

[[10 - Mappe di Karnaugh]], [[11 - Multiplexer, decoder e ritardi]]

- righe e colonne in codice Gray: 00, 01, 11, 10; la mappa si chiude sui bordi
- cerchi da $2^k$ caselle, il più grandi possibile; don't care solo se aiutano
- POS: si cerchiano gli 0
- mux 2:1: $Y=\overline SD_0+SD_1$; mux $N:1$ ha $\log_2N$ bit di selezione
- Shannon: $f=\overline x\cdot f|_{x=0}+x\cdot f|_{x=1}$
- decoder $N:2^N$: un'uscita per mintermine, one-hot
- $t_{pd}$ = somma dei $t_{pd}$ sul percorso critico; $t_{cd}$ = somma dei $t_{cd}$ sul percorso corto

## Logica sequenziale

[[12 - Latch e flip-flop]], [[13 - Macchine a stati finiti]], [[14 - Progettare una FSM]]

- latch SR: $S$ set, $R$ reset, $S=R=0$ memoria, $S=R=1$ vietato
- latch D: trasparente con $CLK=1$; flip-flop D: copia $D$ sul fronte di salita
- reset sincrono: al fronte; asincrono: subito
- FSM = registro di stato + logica dello stato successivo + logica d'uscita
- Moore: uscite dallo stato; Mealy: uscite da stato e ingressi
- con $s$ stati servono $\lceil\log_2s\rceil$ flip-flop (binaria) o $s$ flip-flop (one-hot)
- stati irraggiungibili → don't care
- Mealy → Moore: si sdoppia ogni stato in cui entrano frecce con uscite diverse
- oscillatore ad anello con $N$ invertitori: periodo $2N\,t_{pd}$

## Timing e parallelismo

[[15 - Timing sequenziale e parallelismo]]

$$T_c\ge t_{pcq}+t_{pd}+t_{setup}+t_{skew}\qquad\qquad t_{ccq}+t_{cd}>t_{hold}+t_{skew}$$

- $f_c=1/T_c$; $f\,[\text{GHz}]=1000/T_c\,[\text{ps}]$
- setup violato: clock più lento o percorso critico più corto; hold violato: buffer sul percorso corto
- throughput senza parallelismo $1/L$; spaziale con $N$ copie $N/L$; pipeline $1/L_{\text{stadio più lento}}$
- latenza di una pipeline: numero di stadi × $T_c$

## Memorie

[[16 - Memorie e logica programmabile]]

- $N$ bit di indirizzo, parole da $M$ bit: profondità $2^N$, larghezza $M$, dimensione $2^N\times M$
- DRAM: condensatore, refresh, lettura distruttiva; SRAM: invertitori in anello, niente refresh
- RAM volatile, ROM non volatile
- memoria $2^N\times M$ = qualsiasi funzione da $N$ ingressi e $M$ uscite
- PLA $M\times N\times P$: ingressi, implicanti, uscite; una ROM $2^M\times N$ è una PLA $M\times2^M\times N$

---

[[16 - Memorie e logica programmabile|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[18 - Esercizi tipo esame|Successivo: Esercizi tipo esame →]]
