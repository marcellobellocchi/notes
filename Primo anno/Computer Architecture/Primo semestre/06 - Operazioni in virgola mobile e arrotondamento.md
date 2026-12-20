---
title: 06 - Operazioni in virgola mobile e arrotondamento
tags:
  - architettura
  - semestre-1
  - sistemi-numerici
  - ieee-754
---
# Operazioni in virgola mobile e arrotondamento

Le operazioni sui numeri IEEE 754 (vedi [[05 - Virgola mobile IEEE 754]]) si fanno lavorando separatamente su esponenti e mantisse. Nella somma il punto delicato è allineare gli esponenti; nel prodotto basta sommarli.

## Somma

Se gli esponenti sono uguali si sommano le mantisse. Se sono diversi, prima si porta il numero con l'esponente più piccolo allo stesso esponente dell'altro, spostando la sua mantissa a destra. Per esempio, se $E_1=E_2+1$:
$$1{,}F_1\cdot2^{E_1}+1{,}F_2\cdot2^{E_2}=2^{E_1}\cdot\left(1{,}F_1+\frac{1{,}F_2}{2}\right)=2^{E_1}\cdot(1{,}F_1+0{,}1F_2)$$

Dividere per 2 è uno shift a destra di una posizione.

>[!tip]+ Somma in virgola mobile
> 1. Si estraggono esponente e frazione dei due numeri.
> 2. Si rimette l'1 implicito davanti alla frazione per avere la mantissa.
> 3. Si confrontano gli esponenti.
> 4. Si sposta a destra la mantissa del numero con l'esponente più piccolo, di tante posizioni quanta è la differenza.
> 5. Si sommano le mantisse.
> 6. Si normalizza il risultato, aggiustando l'esponente se serve.
> 7. Si arrotonda.
> 8. Si rimettono insieme segno, esponente e frazione.

>[!example]+ Esempio
> $1{,}5+3{,}25$, cioè `0x3FC00000 + 0x40500000`.
> 1. $N_1$: $S=0$, $E=127$, $F=0{,}1$. $N_2$: $S=0$, $E=128$, $F=0{,}101$.
> 2. Mantisse: $1{,}1$ e $1{,}101$.
> 3. $127-128=-1$: $N_1$ ha l'esponente più piccolo di 1.
> 4. $1{,}1\gg1=0{,}11$, ora $N_1=0{,}11\cdot2^1$.
> 5. $0{,}11+1{,}101=10{,}011$, sempre $\cdot2^1$.
> 6. $10{,}011\cdot2^1=1{,}0011\cdot2^2$.
> 7. Ci sta nei 23 bit, niente da arrotondare.
> 8. $S=0$, $E=2+127=129=10000001$, $F=0011\,0\dots$
>
> Risultato `0x40980000` $=4{,}75$.

Si sposta sempre il numero con l'esponente più piccolo, perché così i bit che escono a destra sono quelli meno significativi. Spostando l'altro a sinistra si perderebbero i bit più significativi. È la domanda dell'esercizio 5.37 del libro.

>[!warning]+ Non è overflow
> Se sommando le mantisse si ottiene qualcosa come $10{,}1101$, non è un overflow: si normalizza ($1{,}01101\cdot2^1$) e, se i bit della frazione non bastano, si arrotonda. L'overflow c'è solo se l'esponente supera il massimo (in quel caso il risultato diventa $\pm\infty$).

## Sottrazione

Uguale alla somma, con la differenza delle mantisse al passo 5. Dopo una sottrazione può servire spostare la virgola a destra per normalizzare, e quindi diminuire l'esponente.

>[!example]+ Esempio
> $3{,}25-1{,}5$: $1{,}101\cdot2^1-1{,}1\cdot2^0$. Si allinea: $1{,}1\cdot2^0=0{,}11\cdot2^1$.
> $$1{,}101-0{,}110=0{,}111\quad\Rightarrow\quad0{,}111\cdot2^1=1{,}11\cdot2^0=1{,}75$$

### Numeri di segno diverso

Con segni diversi si sottrae il modulo più piccolo dal più grande, e il risultato ha il segno del numero più grande in modulo. In alternativa si mettono le mantisse allineate in complemento a due e si sommano.

>[!example]+ Esempio
> In half precision, $-11{,}25+12$. $-11{,}25=-1{,}01101\cdot2^3$ e $12=1{,}1\cdot2^3$: gli esponenti sono già uguali.
> $$1{,}10000-1{,}01101=0{,}00011$$
>
> Vince il segno di 12: $0{,}00011\cdot2^3=1{,}1\cdot2^{-1}=0{,}75$.

## Moltiplicazione

$$1{,}F_1\cdot2^{E_1-127}\cdot1{,}F_2\cdot2^{E_2-127}=1{,}F_1\cdot1{,}F_2\cdot2^{(E_1+E_2-127)-127}$$

>[!tip]+ Moltiplicazione in virgola mobile
> 1. Si sommano gli esponenti memorizzati e si sottrae il bias (una volta sola).
> 2. Si moltiplicano le mantisse (come in [[04 - Numeri in virgola fissa]]: le cifre dopo la virgola si sommano).
> 3. Si normalizza, aggiustando l'esponente.
> 4. Il segno è lo XOR dei due segni: positivo se sono uguali, negativo se diversi.
> 5. Si rimettono insieme i campi.

>[!example]+ Esempio
> In half precision (bias 15): $N_1=0\,10001\,1110000000$ e $N_2=1\,10001\,1000000000$.
> - $N_1$: positivo, $E=17$, mantissa $1{,}111$. $N_2$: negativo, $E=17$, mantissa $1{,}1$.
> - Esponente: $17+17-15=19=10011$.
> - Mantisse: $1{,}111\cdot1{,}1=10{,}1101$ (vedi l'esempio nella nota 04).
> - Normalizzazione: $10{,}1101=1{,}01101\cdot2^1$, quindi l'esponente diventa $19+1=20=10100$.
> - Segno: positivo per negativo, quindi 1.
>
> $$1\,10100\,0110100000$$
>
> Controllo: $N_1=1{,}875\cdot4=7{,}5$, $N_2=-1{,}5\cdot4=-6$, il prodotto è $-45=-1{,}01101\cdot2^5$, ed $5+15=20$.

## Divisione

$$\frac{1{,}F_1\cdot2^{E_1-127}}{1{,}F_2\cdot2^{E_2-127}}=\frac{1{,}F_1}{1{,}F_2}\cdot2^{(E_1-E_2+127)-127}$$

1. Si sottraggono gli esponenti (e si riaggiunge il bias).
2. Si dividono le mantisse.
3. Si normalizza.

## Arrotondamento

Quando il risultato ha più bit di quelli disponibili, va arrotondato. IEEE 754 ha quattro modi:
- **verso il basso** (*floor*, verso $-\infty$)
- **verso l'alto** (*ceiling*, verso $+\infty$)
- **verso zero** (troncamento)
- **al più vicino** (il default). In caso di pareggio si sceglie il numero che ha 0 nell'ultimo bit

>[!example]+ Esempio
> $1{,}100101$ ($=1{,}578125$) con 3 bit di frazione:
> - verso il basso: $1{,}100$
> - verso l'alto: $1{,}101$
> - verso zero: $1{,}100$
> - al più vicino: $1{,}101$ ($1{,}625$ è più vicino a $1{,}578125$ di quanto lo sia $1{,}5$)

### Al più vicino, in pratica

Si divide il risultato esatto in bit che si tengono | bit che si buttano, e si guardano quelli buttati:
- iniziano con 0: meno di metà, si arrotonda per difetto (si buttano e basta)
- iniziano con 1 e dopo c'è almeno un altro 1: più di metà, si arrotonda per eccesso (+1 sull'ultimo bit tenuto)
- sono esattamente $100\dots0$: pareggio, si sceglie il risultato con l'ultimo bit a 0

>[!example]+ Esempio
> Con 3 bit di frazione:
> - $1{,}010|011\to1{,}010$ (meno di metà)
> - $1{,}100|101\to1{,}101$ (più di metà)
> - $1{,}010|100\to1{,}010$ (pareggio, l'ultimo bit è già 0)
> - $1{,}011|100\to1{,}100$ (pareggio, si arrotonda in su per avere lo 0)

I pareggi vanno verso lo 0 perché così metà dei pareggi va in su e metà in giù, e in media gli errori si compensano.

### Guard, round e sticky

L'hardware non può tenere tutti i bit buttati. Ne tiene solo tre in più:
- **G** (*guard*): il primo bit buttato
- **R** (*round*): il secondo bit buttato
- **S** (*sticky*): l'OR di tutti i bit successivi (vale 1 se almeno uno di loro è 1)

>[!example]+ Esempio
> $1{,}001\cdot2^3+1{,}101\cdot2^0$ con 3 bit di frazione. Si allinea $1{,}101\cdot2^0$ spostandolo di 3: $0{,}001|101\cdot2^3$.
> $$1{,}001+0{,}001|101=1{,}010|101$$
>
> $G=1$, $R=0$, $S=1$: più di metà, si arrotonda in su a $1{,}011\cdot2^3=11$. Il risultato esatto è $10{,}625$.
> Senza $S$ i bit buttati sembrerebbero $10$, cioè un pareggio, e si arrotonderebbe in giù a 10: sbagliato.

Due dettagli:
- arrotondare per eccesso può dare $10{,}000$, e allora bisogna normalizzare di nuovo
- serve anche R, non solo G e S, perché dopo una sottrazione la normalizzazione può spostare la virgola di una posizione a sinistra, e allora R diventa la nuova G

## Errori tipici della virgola mobile

**Assorbimento.** Se un numero è molto più piccolo dell'altro, nell'allineamento tutti i suoi bit escono a destra e la somma non cambia niente. In single precision $2^{24}+1=2^{24}$: la mantissa ha 24 bit significativi, e l'1 cadrebbe nel 25-esimo.

**Non associatività.** Per lo stesso motivo $a+(b+c)$ può essere diverso da $(a+b)+c$:
$$(2^{24}+1)+1=2^{24}\qquad\text{ma}\qquad2^{24}+(1+1)=2^{24}+2$$

L'esercizio 5.39(c) del libro chiede proprio di spiegare un risultato "controintuitivo" di questo tipo.

**Cancellazione.** Sottraendo due numeri quasi uguali le cifre più significative si annullano e restano solo quelle meno significative, che sono le più sporcate dagli arrotondamenti precedenti. L'errore relativo del risultato può diventare enorme.

Per questo $0{,}1+0{,}2$ in virgola mobile non dà esattamente $0{,}3$: nessuno dei tre numeri è rappresentabile esattamente.

>[!todo]+ Esercizi
> Dal libro (capitolo 5):
> - 5.37 (perché si sposta il numero con l'esponente più piccolo)
> - 5.38 (somme in IEEE 754; soluzioni: `0xC0123456`, `0xD1E072C3`, `0x5F19659A`)
> - 5.39 (somme con esponenti molto diversi e cancellazione)
> - 5.40
>
> Per esercitarsi: rifare a mano $1{,}5+3{,}25$ e il prodotto in half precision di questa nota senza guardare, poi verificare con le soluzioni.

---

[[05 - Virgola mobile IEEE 754|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[07 - Formati numerici per AI|Successivo: Formati per l'AI →]]
