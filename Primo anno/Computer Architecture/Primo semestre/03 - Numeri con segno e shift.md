---
title: 03 - Numeri con segno e shift
tags:
  - architettura
  - semestre-1
  - sistemi-numerici
---
# Numeri con segno e shift

Per scrivere numeri negativi in binario ci sono due rappresentazioni: modulo e segno, e complemento a due. Nei computer si usa quasi sempre il complemento a due, perché le somme funzionano senza casi speciali.

## Modulo e segno

>[!info]+ Definizione
> Su $N$ bit, il bit più significativo è il **segno** (0 positivo, 1 negativo) e gli altri $N-1$ bit sono il **modulo**, cioè il valore assoluto in binario.
> L'intervallo rappresentabile è
> $$\left[-(2^{N-1}-1),\;2^{N-1}-1\right]$$

Su 4 bit: $+6=0110$, $-6=1110$.

Ha due problemi:
- lo zero ha due rappresentazioni, $0000=+0$ e $1000=-0$
- la somma binaria normale non funziona: $-4+2$ diventa $1100+0010=1110=-6$, che è sbagliato

## Complemento a due

>[!info]+ Definizione
> In complemento a due su $N$ bit il bit più significativo pesa $-2^{N-1}$ invece di $+2^{N-1}$. Gli altri bit pesano come al solito:
> $$A=-a_{N-1}2^{N-1}+\sum_{i=0}^{N-2}a_i2^i$$
>
> L'intervallo rappresentabile è
> $$\left[-2^{N-1},\;2^{N-1}-1\right]$$

![[Computer Architecture - ruota del complemento a due.svg]]

*I 16 numeri a 4 bit in complemento a due. L'overflow è il passaggio tra 7 e −8.*

Su 4 bit si va da $-8$ ($1000$) a $+7$ ($0111$). Il bit più significativo indica ancora il segno (1 negativo, 0 positivo), ma gli altri bit non sono il modulo.

>[!example]+ Esempio
> $1011_2$ in complemento a due su 4 bit: $-8+0+2+1=-5$.
> $10010_2$ su 5 bit: $-16+2=-14$.

### Cambiare segno

Per passare da $x$ a $-x$ (si dice "fare il complemento a due"):
1. si invertono tutti i bit
2. si somma 1

>[!example]+ Esempio
> - $3=0011\to1100+1=1101=-3$
> - $6=0110\to1001+1=1010=-6$
> - quanto vale $1001$? Si cambia segno: $0110+1=0111=7$, quindi $1001=-7$

C'è una scorciatoia: partendo da destra si copiano i bit fino al primo 1 compreso, poi si invertono tutti gli altri. Per esempio $0110\to1010$.

>[!warning]+ Il numero "strano"
> Il numero più negativo, $-2^{N-1}$, non ha un opposto rappresentabile. Su 4 bit: $1000\to0111+1=1000$. Facendo il complemento a due di $-8$ si ottiene di nuovo $-8$, perché $+8$ non ci sta in 4 bit.

### Somma e overflow

La somma si fa esattamente come per gli unsigned, e il riporto in uscita dalla colonna più a sinistra si butta via.

>[!example]+ Esempio
> $$
> \begin{array}{r}
> 0110\\
> +\;1010\\\hline
> {\scriptstyle(1)}0000
> \end{array}
> \qquad
> \begin{array}{r}
> 1110\\
> +\;0011\\\hline
> {\scriptstyle(1)}0001
> \end{array}
> $$
> $6+(-6)=0$ e $-2+3=1$. In tutti e due i casi c'è un riporto in uscita (l'1 tra parentesi), che si butta via: il risultato su 4 bit è giusto.

>[!tip]+ Regola dell'overflow in complemento a due
> Il riporto in uscita non dice niente. C'è overflow solo quando si sommano due numeri **con lo stesso segno** e il risultato ha il segno opposto.
> Sommando due numeri di segno diverso non c'è mai overflow.

>[!example]+ Esempio
> $3+7$ su 4 bit: $0011+0111=1010=-6$. Due positivi danno un negativo: overflow (10 non sta in $[-8,7]$).

### Sottrazione

Con il complemento a due la sottrazione diventa una somma: $A-B=A+(-B)$.

>[!example]+ Esempio
> $13-10$ su 5 bit: $13=01101$, $10=01010$, $-10=10101+1=10110$.
> $$01101+10110={\scriptstyle(1)}00011=3$$

Prima di fare il conto bisogna scegliere un numero di bit che basti per gli operandi e per il risultato.

## Estendere il numero di bit

Per passare da $N$ a $M>N$ bit:
- **zero-extension** per gli unsigned: si aggiungono zeri a sinistra. $0011\to00000011$
- **sign-extension** per il complemento a due: si copia il bit di segno a sinistra. $1011=-5\to11111011=-5$, $0011=3\to00000011=3$

Usare la zero-extension su un numero negativo cambia il valore: $1011=-5$ diventerebbe $00001011=11$.

## Confronto tra le rappresentazioni

| Rappresentazione | Intervallo su $N$ bit | Su 4 bit |
|---|---|---|
| Unsigned | $[0,\;2^N-1]$ | $[0,15]$ |
| Modulo e segno | $[-(2^{N-1}-1),\;2^{N-1}-1]$ | $[-7,7]$ |
| Complemento a due | $[-2^{N-1},\;2^{N-1}-1]$ | $[-8,7]$ |

La stessa sequenza di bit vale cose diverse a seconda di come la si legge. $10010_2$ vale:
- 18 come unsigned
- $-2$ in modulo e segno
- $-14$ in complemento a due

Le domande chiuse dell'esame giocano spesso su questo. Allo stesso modo `0xF2` vale 242 come unsigned e $-14$ in complemento a due su 8 bit.

## Quanti bit servono

| | Bit necessari per scrivere $A$ |
|---|---|
| unsigned | $\lceil\log_2(A+1)\rceil$ |
| complemento a due, $A\ge0$ | $\lceil\log_2(A+1)\rceil+1$ |
| complemento a due, $A<0$ | $\lceil\log_2\lvert A\rvert\rceil+1$ |

Il $+1$ è il bit di segno. Per esempio $-8$ richiede $\log_2 8+1=4$ bit, mentre $8$ ne richiede $\lceil\log_2 9\rceil+1=5$.

## Shift

>[!info]+ Definizione
> - **shift logico a sinistra** `A << N`: si spostano i bit a sinistra di $N$ posizioni e si riempie con zeri a destra. $00101\ll3=01000$
> - **shift logico a destra** `A >> N`: si spostano i bit a destra e si riempie con zeri a sinistra. $10101\gg3=00010$
> - **shift aritmetico a destra** `A >>> N`: come il logico, ma a sinistra si copia il bit di segno. $10101\ggg3=11110$

Gli shift sono il modo veloce di moltiplicare e dividere per potenze di 2:
- $A\ll N=A\cdot2^N$, sia per unsigned sia per complemento a due (se non va in overflow). $11101\ll2=10100$, cioè $-3\cdot4=-12$
- $A\ggg N=A/2^N$ in complemento a due. $10000\ggg2=11100$, cioè $-16/4=-4$
- per gli unsigned si usa lo shift logico $\gg$

>[!warning]+ Divisione con resto
> Lo shift aritmetico arrotonda verso $-\infty$, non verso zero. Per esempio $-13=11110011$ su 8 bit, e $11110011\ggg2=11111100=-4$, mentre $-13/4=-3{,}25$. Per i positivi invece tronca: $108\ggg2=27$, $105\ggg2=26$.

>[!todo]+ Esercizi
> Dal libro (capitolo 1):
> - 1.9, 1.10, 1.11, 1.12 (numeri più grandi e più piccoli rappresentabili)
> - 1.21, 1.22 (complemento a due → decimale), 1.23, 1.24 (modulo e segno → decimale)
> - 1.29, 1.30 (decimale → complemento a due su 8 bit), 1.31, 1.32 (→ modulo e segno)
> - 1.33, 1.34, 1.35, 1.36 (estensione del segno)
> - 1.41, 1.42, 1.54, 1.55, 1.56, 1.57, 1.60, 1.61
>
> Dal set *Ex 01* del prof: scrivere in complemento a due su 8 bit 108, −13, 105, −128, −99, dividerli per 4 con lo shift a destra e riconvertirli; poi 25, −33, −32 moltiplicati per 4 con lo shift a sinistra.
> Dal set *Ex 03*: esercizio 0.3 ($A=-24$, $B=37$, calcolare $A+B$ e $A-B$ con il numero minimo di bit). Soluzione nella [[18 - Esercizi tipo esame]].

---

[[02 - Somma, sottrazione e overflow|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[04 - Numeri in virgola fissa|Successivo: Virgola fissa →]]
