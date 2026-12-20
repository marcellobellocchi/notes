---
title: 05 - Virgola mobile IEEE 754
tags:
  - architettura
  - semestre-1
  - sistemi-numerici
  - ieee-754
---
# Virgola mobile IEEE 754

La virgola mobile è la notazione scientifica in base 2. In decimale si scrive $2730=2{,}73\cdot10^3$; in generale un numero è
$$\pm M\cdot B^E$$

con $M$ mantissa, $B$ base ed $E$ esponente. Nei computer $B=2$, e il formato standard è l'IEEE 754. Le slide lo costruiscono in tre passi, e conviene seguirli per capire da dove vengono le regole.

## Il formato in tre passi

**Passo 1.** Si scrive il numero in binario e poi in notazione scientifica binaria, spostando la virgola subito dopo l'1 più significativo:
$$228_{10}=11100100_2=1{,}11001_2\cdot2^7$$

Il numero da 32 bit ha 1 bit di segno, 8 bit di esponente e 23 bit di mantissa.

>[!warning]+ Attenzione
> L'ordine è: prima si converte in binario, poi si normalizza. Non si può fare la notazione scientifica in decimale e poi convertire i pezzi.

**Passo 2.** Dopo la normalizzazione la prima cifra è sempre 1, quindi non serve memorizzarla (**1 implicito**). Nei 23 bit si mette solo la parte dopo la virgola, che si chiama **frazione**: per 228 è $11001000\dots0$.

**Passo 3.** L'esponente può essere negativo. Invece di usare il complemento a due, gli si somma un **bias** di 127 e si memorizza il risultato come numero senza segno (**esponente polarizzato**):
$$E_{\text{memorizzato}}=e+127$$

Per 228 l'esponente $7$ diventa $134=10000110_2$.

Il risultato finale per 228 è
$$0\;\;10000110\;\;11001000000000000000000=\texttt{0x43640000}$$

>[!info]+ Definizione (IEEE 754 single precision)
> Un numero da 32 bit è diviso in segno $S$ (1 bit), esponente $E$ (8 bit) e frazione $F$ (23 bit). Se $E$ non è né tutto zeri né tutto uni, il valore è
> $$(-1)^S\cdot1{,}F\cdot2^{E-127}$$

![[Computer Architecture - campi IEEE 754.svg]]

*I tre campi del formato a 32 bit, con i bit di $-58{,}25$.*

Gli esponenti memorizzati vanno da 1 a 254 (0 e 255 sono riservati ai casi speciali), quindi gli esponenti veri vanno da $-126$ a $+127$.

### Perché il bias

Con il bias, confrontare due esponenti è un confronto tra numeri senza segno. Per esempio, con 3 bit di esponente e bias 4, $2^2$ e $2^{-3}$ diventano $110$ e $001$, e si vede subito che $110>001$. In complemento a due sarebbero $010$ e $101$, e il confronto diretto dei bit darebbe il risultato sbagliato.

## Da decimale a IEEE 754

1. Si converte il modulo in binario (parte intera e frazionaria, come in [[04 - Numeri in virgola fissa]]).
2. Si normalizza: $1{,}\text{qualcosa}\cdot2^e$.
3. Segno: 0 se positivo, 1 se negativo.
4. Esponente: $e+127$ su 8 bit.
5. Frazione: i bit dopo la virgola, completati con zeri fino a 23.
6. Se serve, si raggruppa a 4 bit per scrivere in esadecimale.

>[!example]+ Esempio
> $-58{,}25$:
> 1. $58=111010_2$, $0{,}25=0{,}01_2$, quindi $58{,}25=111010{,}01_2$
> 2. $111010{,}01=1{,}1101001\cdot2^5$
> 3. $S=1$
> 4. $E=127+5=132=10000100_2$
> 5. $F=1101001\,0000000000000000$
>
> $$1\,10000100\,11010010000000000000000=1100\,0010\,0110\,1001\,0000\dots=\texttt{0xC2690000}$$

>[!example]+ Esempio
> $-0{,}25=-0{,}01_2=-1{,}0\cdot2^{-2}$. $S=1$, $E=127-2=125=01111101_2$, $F=0$.
> $$1\,01111101\,000\dots0=\texttt{0xBE800000}$$

## Da IEEE 754 a decimale

Si fa il contrario: si separano i campi, si rimette l'1 implicito e si applica la formula.

>[!example]+ Esempio
> `0xC1460000` $=1100\,0001\,0100\,0110\,0000\dots$
> - $S=1$
> - $E=10000010_2=130$, quindi l'esponente vero è $130-127=3$
> - $F=1000110\dots$, quindi la mantissa è $1{,}100011_2$
>
> $$-1{,}100011_2\cdot2^3=-1100{,}011_2=-12{,}375$$

Un trucco che usano le slide: spostare la virgola fino in fondo e compensare con l'esponente.
$$-1{,}1101001\cdot2^5=-11101001_2\cdot2^{-2}=-233\cdot0{,}25=-58{,}25$$

## Casi speciali

| Numero | Segno | Esponente | Frazione |
|---|---|---|---|
| 0 | qualsiasi | 00000000 | tutta 0 |
| $+\infty$ | 0 | 11111111 | tutta 0 |
| $-\infty$ | 1 | 11111111 | tutta 0 |
| NaN | qualsiasi | 11111111 | diversa da 0 |
| denormale | qualsiasi | 00000000 | diversa da 0 |

- **Zero.** Con l'1 implicito non si potrebbe scrivere 0, quindi c'è una codifica apposta. Esistono $+0$ e $-0$.
- **Infinito.** È il risultato, per esempio, di $1/0$ o di un overflow.
- **NaN** (*Not a Number*). È il risultato di operazioni senza senso, come $\sqrt{-1}$ o $0/0$.

### Denormali

Con l'1 implicito il numero positivo più piccolo è $1{,}0\cdot2^{-126}=2^{-126}$. Per scendere ancora si usano i **denormali** (o subnormali): quando l'esponente è tutto zeri e la frazione no, il valore è
$$(-1)^S\cdot0{,}F\cdot2^{-126}$$

Attenzione: $0{,}F$ e non $1{,}F$, e l'esponente è $-126$, non $0-127$.

Il più piccolo denormale è $0{,}00\dots01\cdot2^{-126}=2^{-23}\cdot2^{-126}=2^{-149}$. Sotto questo valore c'è l'**underflow**: il numero viene arrotondato a 0.

## Precisione singola, doppia e mezza

| | Bit | Esponente | Frazione | Bias | Normale più piccolo | Più grande | Denormale più piccolo |
|---|---|---|---|---|---|---|---|
| Half (FP16) | 16 | 5 | 10 | 15 | $2^{-14}$ | $(2-2^{-10})\cdot2^{15}$ | $2^{-24}$ |
| Single (float) | 32 | 8 | 23 | 127 | $2^{-126}$ | $(2-2^{-23})\cdot2^{127}$ | $2^{-149}$ |
| Double | 64 | 11 | 52 | 1023 | $2^{-1022}$ | $(2-2^{-52})\cdot2^{1023}$ | $2^{-1074}$ |

Le regole sono le stesse per tutti: cambiano il numero di bit e il bias. In generale, con $e$ bit di esponente il bias è $2^{e-1}-1$.

Il numero più grande si ottiene con l'esponente più grande non riservato ($11111110=254$, cioè $2^{127}$) e la frazione tutta a 1:
$$1{,}11\dots1\cdot2^{127}=(2-2^{-23})\cdot2^{127}$$

>[!example]+ Esempio
> In half precision (bias 15): $2{,}5=10{,}1_2=1{,}01\cdot2^1$, $E=16=10000$, $F=0100000000$.
> $$0\,10000\,0100000000$$

>[!todo]+ Esercizi
> Dal libro (capitolo 5):
> - 5.33, 5.34 (da decimale a IEEE 754 in esadecimale)
> - 5.41, 5.42
>
> Soluzioni di 5.33 dalle slide: −13,5625 → `0xC1590000`; 42,3125 → `0x42294000`; −17,15625 → `0xC1894000`.
> Per esercitarsi in fretta, si può convertire avanti e indietro un numero qualsiasi e controllarlo con un convertitore online.

---

[[04 - Numeri in virgola fissa|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[06 - Operazioni in virgola mobile e arrotondamento|Successivo: Operazioni in virgola mobile →]]
