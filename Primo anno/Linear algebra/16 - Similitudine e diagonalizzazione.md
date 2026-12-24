---
title: 16 - Similitudine e diagonalizzazione
tags:
  - algebra-lineare
  - similitudine
  - diagonalizzazione
---
# Similitudine e diagonalizzazione

Una trasformazione $t:V\to V$ si rappresenta con una matrice usando la stessa base in partenza e in arrivo. Cambiando base la matrice cambia come $P^{-1}TP$ (vedi [[12 - Cambiamento di base]]). La domanda di questo capitolo è: esiste una base in cui la matrice diventa il più semplice possibile, cioè diagonale?

## Matrici simili

>[!info]+ Definizione
> Due matrici $T$ e $\hat T$ sono simili se esiste una matrice non singolare $P$ tale che
> $$\hat T=PTP^{-1}$$

Matrici simili sono quadrate, hanno la stessa dimensione e rappresentano la stessa trasformazione rispetto a basi diverse.

Il libro scrive $PTP^{-1}$, mentre in molti esercizi si trova $P^{-1}AP$ o $A=PDP^{-1}$. Cambia solo quale matrice si chiama $P$ e quale $P^{-1}$. Quello che conta è: se le colonne di $P$ sono i vettori della nuova base, la matrice nella nuova base è $P^{-1}TP$.

La similitudine è una relazione di equivalenza. Due casi particolari: l'unica matrice simile alla matrice nulla è la matrice nulla ($PZP^{-1}=Z$), e l'unica matrice simile all'identità è l'identità ($PIP^{-1}=I$). Lo stesso vale per qualsiasi multiplo $kI$.

Matrici simili sono anche equivalenti, quindi hanno lo stesso rango. Il contrario non vale: $I$ e $2I$ hanno lo stesso rango ma non sono simili.

### Cosa hanno in comune due matrici simili

Due matrici simili hanno gli stessi:
- determinante: $\det(PTP^{-1})=\det P\cdot\det T\cdot\frac{1}{\det P}=\det T$
- rango
- traccia (la somma degli elementi sulla diagonale)
- polinomio caratteristico: $|PTP^{-1}-xI|=|P(T-xI)P^{-1}|=|T-xI|$
- autovalori, con le stesse molteplicità

Non hanno invece gli stessi autovettori: se $T\vec v=\lambda\vec v$, allora l'autovettore corrispondente di $\hat T$ è $P\vec v$.

Questo serve soprattutto per dimostrare che due matrici **non** sono simili: basta trovare una di queste quantità che è diversa. Per esempio $\begin{pmatrix}1&0\\0&2\end{pmatrix}$ e $\begin{pmatrix}1&0\\0&3\end{pmatrix}$ hanno determinante 2 e 3, quindi non sono simili. Il contrario però non funziona: $I$ e $\begin{pmatrix}1&1\\0&1\end{pmatrix}$ hanno stesso determinante, traccia e polinomio caratteristico, ma non sono simili perché l'identità è simile solo a sé stessa.

### Potenze di matrici simili

>[!tip]+ Proposizione
> Se $\hat T=PTP^{-1}$, allora per ogni intero $k\ge1$
> $$\hat T^k=PT^kP^{-1}$$
>
> cioè le potenze di matrici simili sono simili (con la stessa $P$). Lo stesso vale per i polinomi, $f(\hat T)=Pf(T)P^{-1}$, e per l'inversa se $T$ è invertibile.

>[!abstract]- Dimostrazione
> Nel prodotto i $P^{-1}P$ in mezzo si semplificano:
> $$\hat T^k=(PTP^{-1})(PTP^{-1})\cdots(PTP^{-1})=PT(P^{-1}P)T(P^{-1}P)\cdots TP^{-1}=PT^kP^{-1}$$

Domanda dell'esame di gennaio: se $A$ è simile a $B$, cosa si può dire di $A^k$ e $B^k$? Sono simili. Non sono uguali, e non è vero che "non sono necessariamente simili".

## Diagonalizzabilità

Le matrici diagonali sono le più comode: autovalori e determinante si leggono subito, e per le potenze basta elevare la diagonale.

>[!info]+ Definizione
> Una trasformazione $t:V\to V$ è diagonalizzabile se esiste una base (la stessa in partenza e in arrivo) rispetto alla quale la sua matrice è diagonale.
> Una matrice $T$ è diagonalizzabile se è simile a una matrice diagonale, cioè se esiste $P$ non singolare con $PTP^{-1}$ diagonale.

>[!tip]+ Lemma
> $t$ è diagonalizzabile se e solo se esistono una base $\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ e dei numeri $\lambda_1,\dots,\lambda_n$ tali che
> $$t(\vec\beta_i)=\lambda_i\vec\beta_i\quad\text{per ogni }i$$
>
> e in quel caso la matrice rispetto a questa base è $\operatorname{diag}(\lambda_1,\dots,\lambda_n)$.

>[!abstract]- Dimostrazione
> La colonna $i$ della matrice rispetto alla base è $\operatorname{Rep}_B(t(\vec\beta_i))$, e questa colonna è $(0,\dots,\lambda_i,\dots,0)$ esattamente quando $t(\vec\beta_i)=\lambda_i\vec\beta_i$.

In altre parole una matrice è diagonalizzabile se e solo se c'è una base fatta di autovettori. I $\lambda_i$ sono gli autovalori, e come trovarli si vede in [[17 - Autovalori e autovettori]].

Scritto con le matrici: se $\vec v_1,\dots,\vec v_n$ sono autovettori indipendenti di $A$ con autovalori $\lambda_1,\dots,\lambda_n$, e $P$ è la matrice che li ha come colonne, allora
$$P^{-1}AP=D=\begin{pmatrix}\lambda_1&&\\&\ddots&\\&&\lambda_n\end{pmatrix}\qquad\text{cioè}\qquad A=PDP^{-1}$$

con gli autovalori in $D$ nello stesso ordine degli autovettori in $P$.

>[!example]+ Esempio
> $T=\begin{pmatrix}3&2\\0&1\end{pmatrix}$.
> $T\begin{pmatrix}1\\0\end{pmatrix}=\begin{pmatrix}3\\0\end{pmatrix}$, quindi $(1,0)$ è un autovettore con autovalore 3.
> $T\begin{pmatrix}1\\-1\end{pmatrix}=\begin{pmatrix}1\\-1\end{pmatrix}$, quindi $(1,-1)$ è un autovettore con autovalore 1.
>
> Con $P=\begin{pmatrix}1&1\\0&-1\end{pmatrix}$ (che è l'inversa di sé stessa, $P^2=I$) si ottiene
> $$P^{-1}TP=\begin{pmatrix}3&0\\0&1\end{pmatrix}$$

Non tutte le matrici sono diagonalizzabili. Per esempio $N=\begin{pmatrix}0&0\\1&0\end{pmatrix}$: se fosse simile a una diagonale $D$, siccome $N^2$ è la matrice nulla anche $D^2$ lo sarebbe, quindi $D$ sarebbe nulla. Ma l'unica matrice simile alla nulla è la nulla, e $N$ non lo è. Anche $\begin{pmatrix}2&1\\0&2\end{pmatrix}$ non è diagonalizzabile, come si vede nella nota sugli autovalori.

## Potenze di una matrice

Il motivo per cui ci interessa diagonalizzare è questo:

>[!tip]+ Potenze
> Se $A=PDP^{-1}$ con $D=\operatorname{diag}(\lambda_1,\dots,\lambda_n)$, allora
> $$A^n=P\,D^n\,P^{-1}=P\begin{pmatrix}\lambda_1^n&&\\&\ddots&\\&&\lambda_n^n\end{pmatrix}P^{-1}$$

>[!example]+ Esempio
> Con la $T$ di prima, $P=P^{-1}=\begin{pmatrix}1&1\\0&-1\end{pmatrix}$ e $D=\operatorname{diag}(3,1)$:
> $$T^n=\begin{pmatrix}1&1\\0&-1\end{pmatrix}\begin{pmatrix}3^n&0\\0&1\end{pmatrix}\begin{pmatrix}1&1\\0&-1\end{pmatrix}=\begin{pmatrix}3^n&3^n-1\\0&1\end{pmatrix}$$
>
> Con $n=1$ torna proprio $T$.

È quello che serve per i sistemi dinamici $\vec x(n+1)=A\vec x(n)$, vedi [[18 - Applicazioni - sistemi dinamici, grafi e cenni su Jordan]].

>[!todo]+ Esercizi
> Gli esercizi 47 e 62–69 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Five.II.1: 1.7, 1.9, 1.10, 1.11, 1.13, 1.14, 1.20, 1.21
> - Five.II.2: 2.6, 2.7, 2.8, 2.11, 2.14

---

[[15 - Numeri complessi e polinomi|← Precedente]] · [[Linear algebra|↑ Indice]] · [[17 - Autovalori e autovettori|Successivo: Autovalori e autovettori →]]
