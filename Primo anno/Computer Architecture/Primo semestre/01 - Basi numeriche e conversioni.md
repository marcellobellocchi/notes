---
title: 01 - Basi numeriche e conversioni
tags:
  - architettura
  - semestre-1
  - sistemi-numerici
---
# Basi numeriche e conversioni

Un computer lavora solo con due valori, 0 e 1, perché è facile distinguere fisicamente due livelli di tensione (vicino a 0 V oppure vicino alla tensione di alimentazione). Per questo i numeri si scrivono in base 2. L'esadecimale (base 16) serve solo come forma compatta per scrivere il binario.

## Sistemi posizionali

In un sistema posizionale ogni cifra vale la cifra stessa moltiplicata per una potenza della base, che dipende dalla posizione. Le posizioni si contano da destra partendo da 0.

>[!info]+ Definizione
> Un numero di $n$ cifre $a_{n-1}\dots a_1a_0$ in base $B$ vale
> $$A=\sum_{i=0}^{n-1}a_i\,B^i$$
>
> La base si scrive in pedice: $1101_2$, $5374_{10}$, $4AF_{16}$. In esadecimale si usa anche il prefisso `0x`, quindi $4AF_{16}=$ `0x4AF`.

$$5374_{10}=5\cdot10^3+3\cdot10^2+7\cdot10^1+4\cdot10^0$$

$$1101_2=1\cdot2^3+1\cdot2^2+0\cdot2^1+1\cdot2^0=13_{10}$$

Con $N$ cifre in base $B$ si scrivono $B^N$ valori diversi, da $0$ a $B^N-1$. In binario, con $N$ bit, si va da $0$ a $2^N-1$: con 3 bit da $000_2=0$ a $111_2=7$.

## Da binario (o altra base) a decimale

Si applica la formula: ogni cifra per la sua potenza, poi si somma.

>[!example]+ Esempio
> $$10011_2=16+0+0+2+1=19_{10}$$
>
> $$4AF_{16}=4\cdot16^2+10\cdot16+15=1024+160+15=1199_{10}$$

Funziona allo stesso modo con qualsiasi base. Gli esercizi del prof usano anche basi strane:

>[!example]+ Esempio
> - $1110_4=64+16+4+0=84$
> - $401_5=4\cdot25+0+1=101$
> - $932_{12}=9\cdot144+3\cdot12+2=1334$
> - $347_8=3\cdot64+4\cdot8+7=231$

## Da decimale a binario

Ci sono due metodi.

**Metodo 1, potenze di 2.** Si prende la potenza di 2 più grande che ci sta, la si sottrae e si ripete sul resto. Ogni potenza usata è un 1, le altre sono 0.

$$53=32+16+4+1=2^5+2^4+2^2+2^0=110101_2$$

**Metodo 2, divisioni successive.** Si divide per 2 e ci si segna il resto, poi si divide il quoziente, fino ad arrivare a 0. I resti letti dal basso verso l'alto sono il numero (l'ultimo resto è il bit più significativo).

>[!example]+ Esempio
> $$
> \begin{array}{r|c}
> \text{divisione} & \text{resto}\\\hline
> 75/2=37 & 1\\
> 37/2=18 & 1\\
> 18/2=9 & 0\\
> 9/2=4 & 1\\
> 4/2=2 & 0\\
> 2/2=1 & 0\\
> 1/2=0 & 1
> \end{array}
> \qquad\Rightarrow\qquad 75_{10}=1001011_2
> $$
> Controllo: $64+8+2+1=75$.

Il secondo metodo funziona con qualsiasi base: per passare in base 5 si divide per 5, e così via.

>[!warning]+ Attenzione
> I resti si leggono dal basso verso l'alto: il primo è il bit meno significativo. Per non sbagliare si può controllare la parità: un numero dispari finisce sempre con 1.

## Esadecimale

| Hex | Dec | Bin | | Hex | Dec | Bin |
|---|---|---|---|---|---|---|
| 0 | 0 | 0000 | | 8 | 8 | 1000 |
| 1 | 1 | 0001 | | 9 | 9 | 1001 |
| 2 | 2 | 0010 | | A | 10 | 1010 |
| 3 | 3 | 0011 | | B | 11 | 1011 |
| 4 | 4 | 0100 | | C | 12 | 1100 |
| 5 | 5 | 0101 | | D | 13 | 1101 |
| 6 | 6 | 0110 | | E | 14 | 1110 |
| 7 | 7 | 0111 | | F | 15 | 1111 |

Siccome $16=2^4$, ogni cifra esadecimale corrisponde esattamente a 4 bit. Per convertire non serve passare dal decimale:
- da hex a binario si sostituisce ogni cifra con i suoi 4 bit: $4AF_{16}=0100\;1010\;1111_2$
- da binario a hex si raggruppano i bit a 4 a 4 partendo da destra (aggiungendo zeri a sinistra se serve): $1101011_2=0110\;1011_2=6B_{16}$

Lo stesso trucco vale per tutte le basi che sono potenze di 2:
- base 8 (ottale): 3 bit per cifra, $401_8=100\;000\;001_2$, $732_8=111\;011\;010_2$
- base 4: 2 bit per cifra, $3112_4=11\;01\;01\;10_2=11010110_2$

## Bit, byte e potenze di 2

- un **bit** è una cifra binaria
- un **nibble** sono 4 bit, cioè una cifra esadecimale
- un **byte** sono 8 bit, cioè due cifre esadecimali
- una **word** dipende dal processore: di solito 32 o 64 bit (4 o 8 byte)

Il bit più a sinistra è il più significativo (MSB, *most significant bit*), quello più a destra il meno significativo (LSB). Lo stesso vale per i byte: in `0xCEBF9AD7` il byte più significativo è `CE`, il meno significativo `D7`.

Le potenze di 2 fino a $2^{10}$ conviene saperle a memoria: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024. Per quelle grandi si usa
- $2^{10}\approx10^3$ (kilo), $2^{20}\approx10^6$ (mega), $2^{30}\approx10^9$ (giga)

e si stima spezzando l'esponente:

>[!example]+ Esempio
> - $2^{24}=2^4\cdot2^{20}\approx16$ milioni
> - una variabile da 32 bit può assumere $2^{32}=2^2\cdot2^{30}\approx4$ miliardi di valori
> - $2^{31}=2\cdot2^{30}\approx2$ miliardi

Nelle velocità di trasmissione i prefissi sono decimali e si parla di bit, non di byte. Un modem da 768 kbit/s in un minuto riceve $768\,000\cdot60/8=5\,760\,000$ byte. Prima si moltiplica per i secondi, poi si divide per 8.

## Quanti bit servono

Per scrivere un numero senza segno $A$ servono
$$n=\lceil\log_2(A+1)\rceil$$

bit. Per esempio per 75 servono $\lceil\log_2 76\rceil=7$ bit (infatti $2^6=64\le75<128=2^7$). Per i numeri con segno la formula cambia, vedi [[03 - Numeri con segno e shift]].

## BCD

Nel *binary coded decimal* ogni cifra decimale si scrive con 4 bit, separatamente dalle altre. Le combinazioni da 1010 a 1111 non si usano.

>[!example]+ Esempio
> - $289_{10}=0010\_1000\_1001_{BCD}$
> - $1001\_0101\_0001_{BCD}=951_{10}$
> - $0110\_1001_{BCD}=69_{10}=1000101_2$

Il BCD spreca bit (con 4 bit si scrivono 10 valori invece di 16), ma è comodo quando i numeri vanno mostrati in decimale (display, calcolatrici) e quando servono conti decimali esatti, per esempio con i soldi.

>[!todo]+ Esercizi
> Dal libro (capitolo 1), quelli del set di esercizi del prof:
> - 1.13, 1.14 (binario → decimale), 1.15, 1.16 (binario → hex)
> - 1.17, 1.18 (hex → decimale), 1.19, 1.20 (hex → binario)
> - 1.25, 1.26, 1.27, 1.28 (decimale → binario e hex)
> - 1.37, 1.38, 1.39, 1.40 (ottale)
> - 1.7, 1.8, 1.43, 1.44, 1.45, 1.46, 1.48
> - 1.64, 1.65 (BCD)
>
> In più, quelli del prof: convertire in base 10 $1110_4$, $401_5$, $932_{12}$, $347_8$, e in base 2 $3112_4$, $401_8$, $732_8$ (soluzioni negli esempi sopra).

---

[[Computer Architecture|↑ Indice]] · [[02 - Somma, sottrazione e overflow|Successivo: Somma e overflow →]]
