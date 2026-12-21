---
title: 04 - Numeri in virgola fissa
tags:
  - architettura
  - semestre-1
  - sistemi-numerici
---
# Numeri in virgola fissa

Per i numeri con la parte frazionaria ci sono due famiglie di rappresentazioni:
- **virgola fissa** (*fixed point*): la posizione della virgola è decisa una volta per tutte. Copre un intervallo piccolo, ma i circuiti sono semplici, veloci e consumano poco
- **virgola mobile** (*floating point*): la virgola si sposta, come nella notazione scientifica. Copre un intervallo enorme, ma costa di più in prestazioni ed energia. È nella [[05 - Virgola mobile IEEE 754|nota successiva]]

## La rappresentazione

>[!info]+ Definizione
> Un numero in virgola fissa ha $m$ bit di parte intera e $f$ bit di parte frazionaria. I bit dopo la virgola pesano $2^{-1}=0{,}5$, $2^{-2}=0{,}25$, $2^{-3}=0{,}125$, $2^{-4}=0{,}0625$ e così via.
> La virgola non viene memorizzata: chi legge il numero deve sapere già quanti bit sono interi e quanti frazionari.

>[!example]+ Esempio
> Con 4 bit interi e 4 frazionari, $01101100$ si legge $0110{,}1100$:
> $$2^2+2^1+2^{-1}+2^{-2}=6+0{,}75=6{,}75$$

Un numero in virgola fissa è semplicemente un intero diviso per $2^f$: $01101100_2=108$ e $108/16=6{,}75$. Questo è il motivo per cui i circuiti sono gli stessi degli interi.

Con $m$ bit interi e $f$ frazionari, unsigned:
- il passo tra due numeri vicini (la risoluzione) è $2^{-f}$
- l'intervallo è $[0,\;2^m-2^{-f}]$

## Da decimale a virgola fissa

1. Si separa la parte intera da quella frazionaria.
2. La parte intera si converte come al solito (vedi [[01 - Basi numeriche e conversioni]]).
3. La parte frazionaria $p$ si moltiplica per 2. Se il risultato è $\ge1$ il bit successivo è 1 e si toglie 1; altrimenti il bit è 0.
4. Si ripete il passo 3 finché $p$ diventa 0 o finché sono finiti i bit.

>[!example]+ Esempio
> $7{,}5625$ con 4 bit interi e 4 frazionari. Parte intera: $7=0111$. Parte frazionaria:
> $$
> \begin{array}{rcl|c}
> 0{,}5625\cdot2 &=& 1{,}125 & 1\\
> 0{,}125\cdot2 &=& 0{,}25 & 0\\
> 0{,}25\cdot2 &=& 0{,}5 & 0\\
> 0{,}5\cdot2 &=& 1{,}0 & 1
> \end{array}
> $$
> I bit si leggono dall'alto verso il basso (al contrario dei resti degli interi): $0{,}1001$. Quindi $7{,}5625=0111{,}1001$.

Non tutti i numeri decimali hanno una rappresentazione finita in binario. $0{,}1$ diventa $0{,}000110011001100\dots$ periodico, perché moltiplicando per 2 si ritorna sempre a $0{,}2\to0{,}4\to0{,}8\to0{,}6\to0{,}2$. Con un numero finito di bit va arrotondato. È lo stesso motivo per cui $1/3$ in decimale è $0{,}333\dots$

## Numeri con segno

Si usano le stesse due rappresentazioni degli interi.

**Modulo e segno**: si scrive il modulo e si mette a 1 il bit più significativo.

**Complemento a due**: si scrive il numero positivo, si invertono **tutti** i bit e si somma 1 all'ultimo bit, cioè a quello meno significativo della parte frazionaria.

>[!example]+ Esempio
> $-7{,}5$ con 4 bit interi e 4 frazionari. $+7{,}5=0111{,}1000$.
> - modulo e segno: $1111{,}1000$
> - complemento a due: si invertono i bit, $1000{,}0111$, e si somma 1 all'ultima cifra: $1000{,}1000$
>
> Controllo: $1000{,}1000=-8+0{,}5=-7{,}5$.

Il complemento a due si applica al numero intero, non solo alla parte intera, e il +1 va sommato all'ultimo bit frazionario, non alle unità. Un errore facile è invertire solo i bit prima della virgola.

Per leggere un numero in complemento a due il bit più significativo pesa $-2^{m-1}$, gli altri come sempre:
$$1010{,}1100=-8+2+0{,}5+0{,}25=-5{,}25$$

Oppure si cambia segno e si legge il positivo: $0101{,}0011+0{,}0001=0101{,}0100=5{,}25$.

In complemento a due l'intervallo è $[-2^{m-1},\;2^{m-1}-2^{-f}]$.

>[!example]+ Esempio
> $-9{,}375$ su 16 bit, 8 interi e 8 frazionari, in esadecimale.
> $9=00001001$, $0{,}375=0{,}25+0{,}125=0{,}01100000$, quindi $+9{,}375=0000\,1001{,}0110\,0000$.
> - modulo e segno: $1000\,1001{,}0110\,0000=$ `0x8960`
> - complemento a due: si invertono i bit, $1111\,0110{,}1001\,1111$, e si somma 1: $1111\,0110{,}1010\,0000=$ `0xF6A0`
>
> Controllo veloce: $-9{,}375\cdot2^8=-2400$, e $65536-2400=63136=$ `0xF6A0`.

## Operazioni

**Somma e sottrazione** si fanno come per gli interi, dopo aver allineato le virgole. Per la sottrazione si somma l'opposto in complemento a due, estendendo il segno se gli operandi hanno lunghezze diverse.

>[!example]+ Esempio
> $4{,}25-1{,}5$. $4{,}25=0100{,}01$ e $1{,}5=01{,}1$, quindi $-1{,}5=10{,}0+0{,}1=10{,}1$, che esteso diventa $1110{,}10$.
> $$0100{,}01+1110{,}10={\scriptstyle(1)}0010{,}11=2{,}75$$

**Moltiplicazione**: si moltiplicano i numeri come se fossero interi. Se il primo ha $x$ cifre dopo la virgola e il secondo $y$, il risultato ne ha $x+y$.

>[!example]+ Esempio
> $1{,}111\cdot1{,}1$: $1111\cdot11=101101$. Le cifre dopo la virgola sono $3+1=4$, quindi $10{,}1101$.
> Controllo: $1{,}875\cdot1{,}5=2{,}8125$.

>[!todo]+ Esercizi
> Dal libro (capitolo 5), quelli del set di esercizi del prof:
> - 5.28 (intervallo dei numeri in virgola fissa)
> - 5.29, 5.30 (modulo e segno, 8+8 bit, in esadecimale)
> - 5.31, 5.32 (complemento a due, 8+8 bit, in esadecimale)
> - 5.35, 5.36 (da complemento a due a decimale)
>
> Soluzioni di 5.29 e 5.31 dalle slide: −13,5625 → `0x8D90` e `0xF270`; 42,3125 → `0x2A50`; −17,15625 → `0x9128` e `0xEED8`.

---

[[03 - Numeri con segno e shift|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[05 - Virgola mobile IEEE 754|Successivo: Virgola mobile →]]
