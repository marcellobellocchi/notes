---
title: 05 - Basi e dimensione
tags:
  - algebra-lineare
  - spazi-vettoriali
---
# Basi e dimensione

Una base è un insieme di vettori che genera tutto lo spazio senza vettori di troppo. Una volta scelta una base, ogni vettore si può descrivere con una lista di numeri (le sue coordinate), ed è questo che permette di fare i conti anche con polinomi e matrici.

## Basi

>[!info]+ Definizione
> Una base di uno spazio vettoriale è una sequenza di vettori che è linearmente indipendente e genera lo spazio. Si scrive con le parentesi angolate: $B=\langle\vec\beta_1,\dots,\vec\beta_n\rangle$.

Si parla di sequenza e non di insieme perché l'ordine conta: $\langle\vec e_1,\vec e_2\rangle$ e $\langle\vec e_2,\vec e_1\rangle$ sono due basi diverse di $\mathbb R^2$, perché danno coordinate diverse allo stesso vettore.

La base naturale (o canonica) di $\mathbb R^n$ è
$$
\mathcal E_n=\left\langle
\begin{pmatrix}1\\0\\\vdots\\0\end{pmatrix},
\begin{pmatrix}0\\1\\\vdots\\0\end{pmatrix},\dots,
\begin{pmatrix}0\\0\\\vdots\\1\end{pmatrix}
\right\rangle
$$
e i suoi vettori si chiamano $\vec e_1,\dots,\vec e_n$.

Altre basi "standard":
- in $\mathcal P_n$: $\langle 1, x, x^2,\dots,x^n\rangle$, quindi $n+1$ vettori
- in $\mathcal M_{2\times2}$: le quattro matrici con un solo 1 e il resto 0, $\begin{pmatrix}1&0\\0&0\end{pmatrix},\begin{pmatrix}0&1\\0&0\end{pmatrix},\begin{pmatrix}0&0\\1&0\end{pmatrix},\begin{pmatrix}0&0\\0&1\end{pmatrix}$
- lo spazio banale ha come base la sequenza vuota

>[!tip]+ Teorema
> Un sottoinsieme di uno spazio vettoriale è una base se e solo se ogni vettore dello spazio si può scrivere come combinazione lineare dei suoi elementi in uno e un solo modo.

Il fatto che si possa scrivere in almeno un modo è il "genera", il fatto che il modo sia uno solo è l'indipendenza.

## Coordinate

>[!info]+ Definizione
> Se $B=\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ è una base e $\vec v=c_1\vec\beta_1+\dots+c_n\vec\beta_n$, la rappresentazione di $\vec v$ rispetto a $B$ è la colonna dei coefficienti
> $$\operatorname{Rep}_B(\vec v)=\begin{pmatrix}c_1\\c_2\\\vdots\\c_n\end{pmatrix}_B$$
>
> e i $c_i$ si chiamano coordinate di $\vec v$ rispetto a $B$.

Per il teorema di sopra le coordinate sono uniche.

>[!example]+ Esempio
> $B=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}1\\-1\end{pmatrix}\right\rangle$ e $\vec v=\begin{pmatrix}3\\1\end{pmatrix}$. Da $c_1+c_2=3$ e $c_1-c_2=1$ viene $c_1=2$ e $c_2=1$, quindi
> $$\operatorname{Rep}_B(\vec v)=\begin{pmatrix}2\\1\end{pmatrix}_B$$
>
> Rispetto alla base canonica invece le coordinate sono $(3,1)$: in $\mathbb R^n$ con la base canonica le coordinate di un vettore sono le sue componenti.

>[!example]+ Esempio con i polinomi
> $B=\langle 1,\ 1+x,\ 1+x+x^2\rangle$ e $p(x)=3+2x+x^2$.
> $$c_1+c_2(1+x)+c_3(1+x+x^2)=(c_1+c_2+c_3)+(c_2+c_3)x+c_3x^2$$
>
> Confrontando con $p$: $c_3=1$, $c_2+c_3=2$ quindi $c_2=1$, e $c_1+c_2+c_3=3$ quindi $c_1=1$. Allora $\operatorname{Rep}_B(p)=(1,1,1)$.

Una domanda uscita all'esame: se $\vec w\neq\vec 0$, cosa si può dire dei suoi coefficienti rispetto a una base? Che almeno uno è diverso da zero (se fossero tutti zero, $\vec w$ sarebbe il vettore nullo). Non è vero che sono tutti uguali, né che il numero di coefficienti non nulli è lo stesso per tutti i vettori.

>[!tip]+ Lemma
> Se $B$ è una base con $n$ elementi, allora
> $$a_1\vec v_1+\dots+a_k\vec v_k=\vec 0\iff a_1\operatorname{Rep}_B(\vec v_1)+\dots+a_k\operatorname{Rep}_B(\vec v_k)=\vec 0$$

In pratica: per capire se dei polinomi o delle matrici sono indipendenti si può lavorare sulle loro coordinate, che sono normali colonne di $\mathbb R^n$.

## Dimensione

Uno spazio è di dimensione finita se ha una base con un numero finito di vettori. Lo spazio di tutti i polinomi, per esempio, non lo è: un insieme finito di polinomi ha un grado massimo e non può generare quelli di grado più alto. Da qui in poi gli spazi sono tutti di dimensione finita.

>[!tip]+ Lemma dello scambio
> Sia $B=\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ una base e $\vec v=c_1\vec\beta_1+\dots+c_n\vec\beta_n$ con $c_i\neq0$. Se al posto di $\vec\beta_i$ si mette $\vec v$, si ottiene ancora una base.

>[!tip]+ Teorema
> In uno spazio di dimensione finita tutte le basi hanno lo stesso numero di elementi.

>[!info]+ Definizione
> La dimensione di uno spazio vettoriale è il numero di vettori di una qualsiasi sua base.

Quindi $\dim\mathbb R^n=n$, $\dim\mathcal P_n=n+1$, $\dim\mathcal M_{m\times n}=mn$ e lo spazio banale ha dimensione 0.

>[!tip]+ Corollari
> In uno spazio di dimensione $n$:
> - nessun insieme indipendente ha più di $n$ elementi
> - ogni insieme indipendente si può allargare fino a diventare una base
> - ogni insieme che genera lo spazio si può ridurre fino a diventare una base
> - un insieme di esattamente $n$ vettori è indipendente se e solo se genera lo spazio
> - se $W$ è un sottospazio, $\dim W\le n$, e $\dim W=n$ solo se $W$ è tutto lo spazio

Il quarto punto è comodo: con il numero giusto di vettori basta controllare una sola delle due condizioni. Per esempio $\langle(1,2),(3,4)\rangle$ è una base di $\mathbb R^2$ perché sono due vettori non paralleli in uno spazio di dimensione 2, senza bisogno di verificare che generino.

>[!example]+ Dimensione di un sottospazio
> $W=\{(x,y,z,w)\in\mathbb R^4\mid x+y=0,\ z-w=0\}$. Risolvendo, $x=-y$ e $z=w$ con $y$ e $w$ libere:
> $$W=\left\{y\begin{pmatrix}-1\\1\\0\\0\end{pmatrix}+w\begin{pmatrix}0\\0\\1\\1\end{pmatrix}\right\}$$
>
> I due vettori sono indipendenti, quindi formano una base e $\dim W=2$.

In generale, la dimensione dello spazio delle soluzioni di un sistema omogeneo è il numero di variabili libere.

>[!todo]+ Esercizi
> Gli esercizi 20–22 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Two.III.1: 1.20, 1.21, 1.22, 1.26, 1.27, 1.30, 1.31, 1.34, 1.36, 1.37
> - Two.III.2: 2.15, 2.17, 2.20, 2.21, 2.25, 2.28, 2.37

---

[[04 - Indipendenza lineare|← Precedente]] · [[Linear algebra|↑ Indice]] · [[06 - Rango, spazio riga e spazio colonna|Successivo: Rango →]]
