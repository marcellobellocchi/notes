---
title: 14 - Determinanti
tags:
  - algebra-lineare
  - determinanti
---
# Determinanti

Per le matrici $2\times2$ si sa già che $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ è non singolare se e solo se $ad-bc\neq0$. Il determinante generalizza $ad-bc$ a tutte le matrici quadrate: un solo numero che dice se la matrice è singolare o no.

## Definizione

Il libro non parte da una formula, ma dalle proprietà che il determinante deve avere.

>[!info]+ Definizione
> Un determinante $n\times n$ è una funzione $\det:\mathcal M_{n\times n}\to\mathbb R$ tale che, indicando con $\vec\rho_i$ le righe:
> 1. sommare a una riga un multiplo di un'altra non cambia il valore: $\det(\dots,k\vec\rho_i+\vec\rho_j,\dots)=\det(\dots,\vec\rho_j,\dots)$ per $i\neq j$
> 2. scambiare due righe cambia il segno
> 3. moltiplicare una riga per $k$ moltiplica il determinante per $k$
> 4. $\det(I)=1$
>
> Si scrive anche $|T|$ al posto di $\det(T)$.

>[!tip]+ Teorema
> Per ogni $n$ esiste una e una sola funzione con queste proprietà.

Dalle quattro proprietà seguono subito alcune cose:
- se una matrice ha due righe uguali, il determinante è 0
- se ha una riga di zeri, il determinante è 0
- se ha due righe proporzionali, il determinante è 0 (con la proprietà 1 una delle due diventa nulla)
- una matrice è non singolare se e solo se il suo determinante è diverso da 0
- il determinante di una matrice a scala (triangolare) è il prodotto degli elementi sulla diagonale

All'esame è uscita la domanda "se due righe di una matrice sono proporzionali, quanto vale il determinante?". È sempre 0, qualunque sia il fattore di proporzionalità.

## Come si calcola

### Con Gauss

Per matrici grandi è il metodo più veloce. Si riduce a scala ricordandosi che gli scambi cambiano il segno e che dividere una riga per $k$ divide il determinante per $k$, mentre le combinazioni $k\rho_i+\rho_j$ non cambiano niente. Alla fine si moltiplicano gli elementi sulla diagonale.

>[!example]+ Esempio
> $$
> \begin{vmatrix}1&2&3\\4&5&6\\7&8&10\end{vmatrix}
> =\begin{vmatrix}1&2&3\\0&-3&-6\\0&-6&-11\end{vmatrix}
> =\begin{vmatrix}1&2&3\\0&-3&-6\\0&0&1\end{vmatrix}
> =1\cdot(-3)\cdot1=-3
> $$
> (prima $-4\rho_1+\rho_2$ e $-7\rho_1+\rho_3$, poi $-2\rho_2+\rho_3$)

### Formule per matrici piccole

Per le $2\times2$:
$$\begin{vmatrix}a&b\\c&d\end{vmatrix}=ad-bc$$

Per le $3\times3$ c'è la regola di Sarrus:
$$
\begin{vmatrix}a&b&c\\d&e&f\\g&h&i\end{vmatrix}=aei+bfg+cdh-ceg-afh-bdi
$$
cioè le tre diagonali che scendono verso destra con il più e le tre che scendono verso sinistra con il meno. Funziona solo per le $3\times3$.

Con la matrice di prima: $50+84+96-105-48-80=-3$.

### Espansione per permutazioni

>[!info]+ Definizione
> Una permutazione di $\{1,\dots,n\}$ è una funzione biunivoca $\phi:\{1,\dots,n\}\to\{1,\dots,n\}$. Due numeri sono in inversione se compaiono in ordine decrescente. Il segno $\operatorname{sgn}(\phi)$ è $+1$ se le inversioni sono in numero pari e $-1$ se sono dispari.

>[!tip]+ Espansione per permutazioni
> $$|T|=\sum_{\phi}\operatorname{sgn}(\phi)\;t_{1,\phi(1)}\,t_{2,\phi(2)}\cdots t_{n,\phi(n)}$$
>
> dove la somma è su tutte le permutazioni.

Ogni termine prende un elemento da ogni riga e da ogni colonna. I termini sono $n!$, quindi è utile per la teoria ma lentissimo per i conti: il Topic *Speed of Calculating Determinants* fa notare che per $n=20$ servirebbero circa $2.4\cdot10^{18}$ operazioni, mentre Gauss ne richiede circa $n^3=8000$.

Il determinante è lineare in ogni riga presa da sola:
$$\det(\dots,\vec v+\vec w,\dots)=\det(\dots,\vec v,\dots)+\det(\dots,\vec w,\dots)$$

ma non è lineare come funzione di tutta la matrice: in generale $\det(A+B)\neq\det A+\det B$.

>[!tip]+ Teorema
> Il determinante di una matrice è uguale a quello della sua trasposta: $\det(T^T)=\det(T)$.

Quindi tutto quello che vale per le righe vale anche per le colonne: due colonne uguali o proporzionali danno determinante 0, scambiare due colonne cambia il segno, e così via.

## Significato geometrico

Il parallelepipedo generato da $\vec v_1,\dots,\vec v_n$ è l'insieme dei vettori $t_1\vec v_1+\dots+t_n\vec v_n$ con tutti i $t_i$ tra 0 e 1. Il suo volume è il valore assoluto del determinante della matrice che ha i $\vec v_i$ come colonne. In $\mathbb R^2$ è l'area del parallelogramma. Il segno del determinante dice se la trasformazione "ribalta" lo spazio.

![[Linear algebra - determinante come area.svg]]

*$T=\begin{pmatrix}2&1\\1&2\end{pmatrix}$ manda il quadrato unitario nel parallelogramma generato dalle sue colonne. L'area passa da 1 a $\lvert\det T\rvert=4-1=3$.*

>[!tip]+ Teorema
> Una trasformazione $t:\mathbb R^n\to\mathbb R^n$ con matrice $T$ moltiplica tutti i volumi per $|\det T|$. In termini di matrici:
> $$\det(TS)=\det(T)\cdot\det(S)$$

Da qui:
- $\det(T^{-1})=\frac{1}{\det T}$
- $\det(T^k)=(\det T)^k$
- $\det(kT)=k^n\det T$ se $T$ è $n\times n$, perché ogni riga viene moltiplicata per $k$
- matrici simili hanno lo stesso determinante, $\det(P^{-1}TP)=\det T$ (vedi [[16 - Similitudine e diagonalizzazione]])

## Sviluppo di Laplace

>[!info]+ Definizione
> Il minore $(i,j)$ di una matrice $T$ di dimensione $n\times n$ è la matrice $(n-1)\times(n-1)$ che si ottiene cancellando la riga $i$ e la colonna $j$. Il cofattore $(i,j)$ è
> $$T_{i,j}=(-1)^{i+j}\cdot\det(\text{minore }(i,j))$$

I segni $(-1)^{i+j}$ vanno a scacchiera:
$$\begin{pmatrix}+&-&+\\-&+&-\\+&-&+\end{pmatrix}$$

>[!tip]+ Teorema (sviluppo di Laplace)
> Il determinante si può calcolare sviluppando lungo una qualsiasi riga $i$ o una qualsiasi colonna $j$:
> $$|T|=t_{i,1}T_{i,1}+t_{i,2}T_{i,2}+\dots+t_{i,n}T_{i,n}=t_{1,j}T_{1,j}+\dots+t_{n,j}T_{n,j}$$

Conviene scegliere la riga o la colonna con più zeri.

>[!example]+ Esempio
> Sviluppando lungo la prima riga:
> $$
> \begin{vmatrix}1&0&2\\3&1&0\\0&2&1\end{vmatrix}
> =1\cdot\begin{vmatrix}1&0\\2&1\end{vmatrix}-0+2\cdot\begin{vmatrix}3&1\\0&2\end{vmatrix}
> =1+12=13
> $$

## Matrice aggiunta e inversa

>[!info]+ Definizione
> La matrice aggiunta (classica) $\operatorname{adj}(T)$ è la trasposta della matrice dei cofattori: nella posizione $(i,j)$ c'è il cofattore $T_{j,i}$.

>[!tip]+ Teorema
> $T\cdot\operatorname{adj}(T)=\operatorname{adj}(T)\cdot T=|T|\cdot I$. Quindi, se $|T|\neq0$,
> $$T^{-1}=\frac{1}{|T|}\operatorname{adj}(T)$$

Per le $2\times2$ ritorna la formula $\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$ di [[11 - Operazioni tra matrici e inverse]].

## Regola di Cramer

È un Topic del capitolo 4.

>[!tip]+ Regola di Cramer
> Se $A$ è $n\times n$ con $\det A\neq0$, l'unica soluzione di $A\vec x=\vec b$ è data da
> $$x_i=\frac{\det(B_i)}{\det(A)}$$
>
> dove $B_i$ è la matrice $A$ con la colonna $i$ sostituita da $\vec b$.

>[!example]+ Esempio
> $2x+y=3$ e $x+3y=4$. $\det A=6-1=5$, quindi
> $$x=\frac{1}{5}\begin{vmatrix}3&1\\4&3\end{vmatrix}=\frac{9-4}{5}=1,\qquad y=\frac15\begin{vmatrix}2&3\\1&4\end{vmatrix}=\frac{8-3}{5}=1$$

## Riassunto

- scambio di due righe o colonne: il determinante cambia segno
- una riga moltiplicata per $k$: il determinante viene moltiplicato per $k$
- $k\rho_i+\rho_j$: il determinante non cambia
- righe (o colonne) uguali, proporzionali o nulle: il determinante è 0
- matrice triangolare: prodotto della diagonale
- $\det T^T=\det T$, $\det(kT)=k^n\det T$, $\det(TS)=\det T\det S$, $\det T^{-1}=1/\det T$
- matrici simili hanno lo stesso determinante

>[!todo]+ Esercizi
> Gli esercizi 51–60 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Four.I.1: 1.1, 1.3, 1.4, 1.6, 1.7, 1.9, 1.15
> - Four.I.2: 2.8, 2.9, 2.12, 2.13, 2.15, 2.18
> - Four.I.3: 3.17, 3.18, 3.21, 3.22, 3.23, 3.29, 3.35
> - Four.I.4: 4.12, 4.13, 4.18, 4.19
> - Four.II.1: 1.9, 1.10, 1.11, 1.12, 1.13, 1.21, 1.22, 1.24, 1.31
> - Four.III.1: 1.11, 1.12, 1.14, 1.16, 1.17, 1.19, 1.20, 1.21, 1.22, 1.24
> - gli esercizi alla fine del Topic *Cramer's Rule*

---

[[13 - Proiezioni e Gram-Schmidt|← Precedente]] · [[Linear algebra|↑ Indice]] · [[15 - Numeri complessi e polinomi|Successivo: Numeri complessi →]]
