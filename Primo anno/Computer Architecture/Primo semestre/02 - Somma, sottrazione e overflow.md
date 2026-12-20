---
title: 02 - Somma, sottrazione e overflow
tags:
  - architettura
  - semestre-1
  - sistemi-numerici
---
# Somma, sottrazione e overflow

Le operazioni in binario si fanno in colonna come in decimale: cambia solo il punto in cui scatta il riporto. In questa nota i numeri sono senza segno (*unsigned*). I numeri con segno sono nella [[03 - Numeri con segno e shift|nota successiva]].

## Somma

In binario $1+1=10_2$: si scrive 0 e si riporta 1. Con il riporto in entrata si può arrivare a $1+1+1=11_2$: si scrive 1 e si riporta 1.

>[!example]+ Esempio
> $$
> \begin{array}{r}
> {\scriptstyle 11\phantom{00}}\\
> 1011\\
> +\;0011\\\hline
> 1110
> \end{array}
> \qquad
> \begin{array}{r}
> {\scriptstyle 111\phantom{0}}\\
> 1011\\
> +\;0110\\\hline
> 10001
> \end{array}
> $$
> A sinistra $11+3=14$. A destra $11+6=17$, che con 4 bit non ci sta: è un overflow.

In esadecimale il riporto scatta quando la somma di una colonna arriva a 16. Conviene fare il conto in decimale e poi convertire: $B+B=11+11=22=16+6$, quindi si scrive 6 e si riporta 1.

>[!example]+ Esempio
> $$
> \begin{array}{r}
> 4780\\
> +\;0A3B\\\hline
> 51BB
> \end{array}
> $$
> Colonna per colonna da destra: $0+B=B$; $8+3=B$; $7+A=17=16+1$, si scrive 1 e si riporta 1; $4+0+1=5$.

## Overflow

I circuiti lavorano con un numero fisso di bit. Se il risultato non ci sta, si ha un **overflow**: il bit in più viene perso e il risultato è sbagliato.

>[!info]+ Definizione
> Per numeri senza segno su $N$ bit c'è overflow quando il risultato supera $2^N-1$, cioè quando c'è un riporto in uscita dalla colonna più significativa.

>[!example]+ Esempio
> - $1001_2+0100_2=1101_2$ ($9+4=13$): nessun overflow su 4 bit
> - $1101_2+1011_2=11000_2$ ($13+11=24$): overflow su 4 bit, il risultato troncato sarebbe $1000_2=8$
> - in esadecimale su 8 bit: $7F_{16}+7F_{16}=FE_{16}$ non va in overflow, $C2_{16}+A4_{16}=166_{16}$ sì

L'esempio classico è il razzo Ariane 5 (1996): un valore andò in overflow su 16 bit, il computer di bordo si bloccò e il razzo esplose 40 secondi dopo il lancio.

## Sottrazione

Si fa in colonna con il prestito: se la cifra sopra è più piccola, si prende 1 dalla colonna a sinistra, che vale 2 in binario (16 in esadecimale).

>[!example]+ Esempio
> $$
> \begin{array}{r}
> 1101\\
> -\;1010\\\hline
> 0011
> \end{array}
> \qquad
> \begin{array}{r}
> 51BB\\
> -\;0A3B\\\hline
> 4780
> \end{array}
> $$
> A sinistra $13-10=3$. A destra: $B-B=0$; $B-3=8$; $1-A$ non si può, si prende in prestito dal 5 e si fa $17-10=7$; $4-0=4$.

Nei circuiti però la sottrazione non si fa così: si trasforma in una somma con il complemento a due, $A-B=A+(-B)$. È spiegato in [[03 - Numeri con segno e shift]].

## Moltiplicazione

Come in decimale: si moltiplica il primo numero per ogni cifra del secondo, si sposta ogni prodotto parziale di una posizione a sinistra e si sommano. In binario i prodotti parziali sono facili: o il numero stesso (cifra 1) o zero (cifra 0).

>[!example]+ Esempio
> $5\cdot7$:
> $$
> \begin{array}{r}
> 0101\\
> \times\;0111\\\hline
> 0101\\
> 0101\phantom{0}\\
> 0101\phantom{00}\\
> +\;0000\phantom{000}\\\hline
> 0100011
> \end{array}
> $$
> $100011_2=35$.

Il prodotto di due numeri da $n$ e $m$ bit sta sempre in $n+m$ bit. Per esempio $14\cdot11$: $14=1110_2$ e $11=1011_2$ hanno 4 bit, quindi il prodotto sta in 8 bit, senza bisogno di calcolarlo ($154=10011010_2$, infatti 8 bit).

>[!todo]+ Esercizi
> Dal libro (capitolo 1):
> - 1.52, 1.53 (somme binarie con overflow su 4 bit)
> - 1.58, 1.59 (somme esadecimali con overflow su 8 bit)
>
> Dal set *Ex 03* del prof: esercizi 0.1 e 0.2 (moltiplicare 14 per 11 in base 2; sommare e sottrarre $1110010_2$ e $1010001_2$ e dire se il risultato sta nello stesso numero di bit).

---

[[01 - Basi numeriche e conversioni|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[03 - Numeri con segno e shift|Successivo: Numeri con segno →]]
