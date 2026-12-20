---
title: 07 - Formati numerici per AI
tags:
  - architettura
  - semestre-1
  - sistemi-numerici
---
# Formati numerici per AI

Questa parte non è nel libro: viene solo dalle slide (lezione 03). Riprende le idee della [[05 - Virgola mobile IEEE 754|virgola mobile]] e le applica ai formati piccoli usati per addestrare ed eseguire le reti neurali.

## Perché meno bit

Usare meno bit per numero vuol dire:
- **meno memoria**: un modello da 7 miliardi di numeri occupa 28 GB in FP32, 14 GB in FP16, 7 GB in FP8, 3,5 GB in FP4
- **meno dati da spostare**: leggere dalla DRAM costa molto più che calcolare (circa 640 pJ per leggere 32 bit, contro 0,03 pJ per una somma intera a 8 bit)
- **circuiti più piccoli**: meno energia e più operazioni al secondo

Il prezzo è che con $n$ bit si scrivono solo $2^n$ numeri (16 con 4 bit). Quindi gli errori di arrotondamento sono più grandi, l'intervallo è più piccolo, o tutte e due le cose. Le reti neurali tollerano bene piccoli errori, ed è per questo che l'hardware per l'AI usa formati sempre più piccoli.

## Intervallo e precisione

>[!info]+ Definizione
> - L'**intervallo** (*range*) dice quanto possono essere grandi (e piccoli) i numeri. Lo decidono i bit di **esponente**.
> - La **precisione** dice quanti bit significativi si tengono, cioè quanto sono grandi i salti tra numeri vicini rispetto ai numeri stessi. La decidono i bit di **frazione**.

Con $e$ bit di esponente, $m$ bit di frazione e bias $2^{e-1}-1$, nel formato tipo IEEE:
- normale più piccolo: $2^{1-\text{bias}}$
- più grande: $(2-2^{-m})\cdot2^{\text{bias}}$
- bit significativi: $p=m+1$ (contando l'1 implicito)
- $\varepsilon=2^{-m}$, la distanza tra 1 e il numero rappresentabile successivo

L'errore assoluto cresce con il numero, ma l'errore relativo resta al massimo $\varepsilon/2$ (arrotondando al più vicino, nella zona dei normali). I salti tra numeri vicini raddoppiano a ogni potenza di 2.

$p$ bit significativi corrispondono a circa $0{,}3\cdot p$ cifre decimali, perché $2^{10}\approx10^3$.

>[!example]+ Esempio
> Un float giocattolo da 4 bit (1 segno, 2 esponente, 1 frazione, senza infinito e NaN) ha come numeri positivi $0;\;0{,}5;\;1;\;1{,}5;\;2;\;3;\;4;\;6$. Tra 1 e 2 il salto è 0,5, tra 4 e 6 è 2.

## Formati a 16 bit: FP16 e BF16

| Formato | Esponente | Frazione | Normale più piccolo | Più grande | $\varepsilon$ | Cifre |
|---|---|---|---|---|---|---|
| FP32 | 8 | 23 | $2^{-126}\approx1{,}2\cdot10^{-38}$ | $\approx3{,}4\cdot10^{38}$ | $2^{-23}$ | 7 |
| FP16 | 5 | 10 | $2^{-14}\approx6{,}1\cdot10^{-5}$ | 65504 | $2^{-10}\approx0{,}001$ | 3 |
| BF16 | 8 | 7 | $2^{-126}$ | $\approx3{,}4\cdot10^{38}$ | $2^{-7}\approx0{,}008$ | 2 |

Stessi 16 bit, scelte diverse: BF16 sposta 3 bit dalla frazione all'esponente. Guadagna l'intervallo di FP32 e perde precisione (salti 8 volte più grandi).

**BF16** (*brain float*, Google Brain) è FP32 senza gli ultimi 16 bit di frazione. Per convertire si tengono i 16 bit più alti e si arrotonda (con G, R, S, vedi [[06 - Operazioni in virgola mobile e arrotondamento]]).

>[!example]+ Esempio
> $1/3$ in FP32 è `0 01111101 0101010|1010101010101011`.
> I bit tolti iniziano con $G=1$, $R=0$, e dopo ci sono altri 1 ($S=1$): più di metà, si arrotonda in su.
> In BF16: `0 01111101 0101011` $=0{,}333984375$.

È il formato standard per l'addestramento perché i gradienti possono essere piccolissimi: in FP16 andrebbero in underflow a 0, in BF16 no.

**TF32** (*TensorFloat-32*, NVIDIA A100) ha 8 bit di esponente e 10 di frazione, quindi 19 bit: l'intervallo di FP32 con la precisione di FP16. Non è un formato di memorizzazione: i numeri restano FP32 in memoria, e solo i *tensor core* (le unità che fanno $D=A\times B+C$ tra matrici) arrotondano gli operandi a TF32 prima di moltiplicarli. I prodotti vengono poi sommati in FP32 per evitare l'assorbimento. Un moltiplicatore da 11 bit è molto più piccolo di uno da 24.

## FP8

| | E4M3 | E5M2 |
|---|---|---|
| Esponente / frazione | 4 / 3 | 5 / 2 |
| Bias | 7 | 15 |
| Più grande | 448 | 57344 |
| Normale più piccolo | $2^{-6}$ | $2^{-14}$ |
| $\varepsilon$ | $2^{-3}$ | $2^{-2}$ |
| Infinito | no | sì, come IEEE |
| NaN | solo `S 1111 111` | come IEEE |

- E4M3 ha più precisione: si usa per pesi e attivazioni, che stanno in una fascia stretta di valori
- E5M2 ha più intervallo: si usa per i gradienti, che sono piccoli e sparsi su molte potenze di 2
- E4M3 non ha infinito e ha un solo NaN, quindi il suo numero più grande è 448 e non 240

**HiFloat8** (Huawei) ha precisione variabile (*tapered*): un prefisso dice quanti bit di esponente seguono, e il resto è frazione. I numeri vicini a 1 hanno 3 bit di frazione, quelli molto grandi o molto piccoli ne hanno meno ma guadagnano intervallo. Così un solo formato va bene per pesi, attivazioni e gradienti.

## FP4 e scalatura a blocchi

FP4 (E2M1, bias 1) ha solo 16 combinazioni: $\pm\{0;\;0{,}5;\;1;\;1{,}5;\;2;\;3;\;4;\;6\}$. Non ha né infinito né NaN. Da solo è inutile (i pesi tipici sono intorno a 0,01), ma funziona con la **scalatura a blocchi**: i numeri si dividono in blocchi, e ogni blocco ha una scala in comune.
$$\text{valore}=\text{scala}\cdot\text{valore FP4}$$

>[!example]+ Esempio
> Blocco di 4 numeri con massimo $|x|=0{,}045$. Si sceglie la scala $2^{-7}=0{,}0078125$, così $0{,}045/\text{scala}=5{,}76\le6$ (6 è il massimo di FP4).
>
> | $x$ | $x/\text{scala}$ | FP4 | scala × FP4 |
> |---|---|---|---|
> | 0,012 | 1,54 | 1,5 | 0,0117 |
> | −0,030 | −3,84 | −4 | −0,0313 |
> | 0,045 | 5,76 | 6 | 0,0469 |
> | 0,006 | 0,77 | 1 | 0,0078 |

| | MXFP4 | NVFP4 |
|---|---|---|
| Definito da | standard OCP (2023) | NVIDIA (Blackwell) |
| Dimensione blocco | 32 | 16 |
| Scala | 8 bit, solo potenze di 2 (E8M0) | FP8 E4M3, più una scala FP32 per tensore |
| Bit per numero | $4+8/32=4{,}25$ | $4+8/16=4{,}5$ |

Blocchi più piccoli seguono meglio i dati ma richiedono più scale. Nei prodotti scalari le scale si raccolgono fuori dalla somma (si sommano gli esponenti una volta sola), quindi l'hardware lavora quasi solo con interi piccoli.

## Interi: INT8 e INT4

Un numero reale si memorizza come intero (in complemento a due) per una scala: con pesi in $[-0{,}5;\,0{,}5]$ la scala è $0{,}5/127\approx0{,}0039$, e $0{,}3$ diventa $\text{round}(0{,}3/0{,}0039)=76$. I numeri sono equidistanti, quindi la precisione è la stessa ovunque ma l'intervallo è piccolo. L'hardware è economicissimo.

FP4 di solito batte INT4 perché nei blocchi ci sono tanti numeri piccoli e pochi grandi: FP4 ha salti piccoli vicino allo 0 e sbaglia meno sui valori piccoli, a parità di costo.

>[!todo]+ Esercizi
> Nel libro non ci sono esercizi su questa parte. Per verificare di aver capito:
> - calcolare intervallo, $\varepsilon$ e cifre decimali di FP16 e di FP8 E5M2 con le formule di questa nota
> - scrivere tutti i numeri positivi di FP4 partendo dalle combinazioni di bit
> - convertire un numero FP32 a BF16 arrotondando con G, R, S

---

[[06 - Operazioni in virgola mobile e arrotondamento|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[08 - Porte logiche e forme canoniche|Successivo: Porte logiche →]]
