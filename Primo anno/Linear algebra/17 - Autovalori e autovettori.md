---
title: 17 - Autovalori e autovettori
tags:
  - algebra-lineare
  - autovalori
  - diagonalizzazione
---
# Autovalori e autovettori

Nella nota sulla [[16 - Similitudine e diagonalizzazione|diagonalizzazione]] si è visto che una matrice è diagonalizzabile quando c'è una base di vettori che la trasformazione si limita ad allungare o accorciare. Questi vettori sono gli autovettori, e i fattori di allungamento sono gli autovalori.

## Definizioni

>[!info]+ Definizione
> Una trasformazione $t:V\to V$ ha un autovalore $\lambda$ se esiste un vettore $\vec\zeta\neq\vec 0$ (un autovettore) tale che
> $$t(\vec\zeta)=\lambda\vec\zeta$$
>
> Allo stesso modo, una matrice quadrata $T$ ha autovalore $\lambda$ con autovettore $\vec\zeta\neq\vec0$ se $T\vec\zeta=\lambda\vec\zeta$.

Geometricamente, un autovettore è una direzione che la trasformazione non ruota: la allunga, la accorcia o la ribalta di un fattore $\lambda$.

![[Linear algebra - autovettori.svg]]

*Con $A=\begin{pmatrix}2&1\\1&2\end{pmatrix}$, $(1,1)$ viene allungato di 3 e $(-1,1)$ resta uguale: sono autovettori con $\lambda=3$ e $\lambda=1$. $(1,0)$ invece finisce in $(2,1)$, che ha un'altra direzione.*

Due dettagli importanti. Il vettore nullo non è mai un autovettore, altrimenti qualsiasi numero sarebbe un autovalore. Lo 0 invece può essere un autovalore, e succede esattamente quando c'è un $\vec\zeta\neq\vec 0$ con $T\vec\zeta=\vec0$, cioè quando $T$ è singolare.

Gli autovalori di una trasformazione sono gli stessi per tutte le matrici che la rappresentano, quindi matrici simili hanno gli stessi autovalori (ma non gli stessi autovettori).

## Polinomio caratteristico

$$
T\vec\zeta=\lambda\vec\zeta\iff(T-\lambda I)\vec\zeta=\vec0
$$
Questo sistema omogeneo ha una soluzione non nulla se e solo se $T-\lambda I$ è singolare, cioè se $\det(T-\lambda I)=0$.

>[!info]+ Definizione
> Il polinomio caratteristico di una matrice quadrata $T$ è $p(x)=|T-xI|$, e l'equazione caratteristica è $|T-xI|=0$. Il polinomio caratteristico di una trasformazione è quello di una qualsiasi sua matrice (non dipende dalla base, perché matrici simili hanno lo stesso polinomio caratteristico).

Quindi gli autovalori sono esattamente le radici del polinomio caratteristico. Per una matrice $n\times n$ il polinomio ha grado $n$, quindi ci sono al massimo $n$ autovalori distinti. Sui complessi ce n'è sempre almeno uno (per il [[15 - Numeri complessi e polinomi|teorema fondamentale dell'algebra]]), sui reali no: le rotazioni per esempio non ne hanno.

Alcune scorciatoie:
- per una matrice $2\times2$ il polinomio caratteristico è $\lambda^2-\operatorname{tr}(A)\,\lambda+\det(A)$
- la somma degli autovalori è la traccia e il prodotto è il determinante (contando le molteplicità, anche se sono complessi)
- se la matrice è triangolare (o diagonale) gli autovalori sono gli elementi sulla diagonale
- se $\lambda$ è autovalore di $A$ con autovettore $\vec v$, allora $\lambda^k$ è autovalore di $A^k$, $\frac1\lambda$ di $A^{-1}$ e $\lambda+c$ di $A+cI$, sempre con lo stesso autovettore
- $A$ e $A^T$ hanno lo stesso polinomio caratteristico

>[!warning]+ Errori da non fare
> Nell'esame di gennaio c'erano due domande sugli autovalori, e le risposte sbagliate erano tutte di questo tipo:
> - "gli autovalori sono gli elementi sulla diagonale perché la matrice è quasi triangolare": vale solo se la matrice è proprio triangolare
> - "visto che $a_{11}=0$ gli autovalori sono gli elementi fuori dalla diagonale": non ha senso
> - "gli autovalori sono la somma di tutti gli elementi", oppure una norma: falso
>
> In generale l'unico modo giusto è risolvere $\det(A-\lambda I)=0$.

>[!example]+ Esempio (dall'esame di gennaio)
> $A=\begin{pmatrix}0&4\\-1&6\end{pmatrix}$:
> $$\det(A-\lambda I)=\begin{vmatrix}-\lambda&4\\-1&6-\lambda\end{vmatrix}=(-\lambda)(6-\lambda)+4=\lambda^2-6\lambda+4$$
>
> quindi $\lambda=\frac{6\pm\sqrt{36-16}}{2}=3\pm\sqrt5$. Controllo: la somma è $6$, come la traccia, e il prodotto è $9-5=4$, come il determinante.

>[!example]+ Esempio con autovalori complessi (dall'esame di gennaio)
> $A=\begin{pmatrix}1&5\\-2&3\end{pmatrix}$:
> $$\det(A-\lambda I)=(1-\lambda)(3-\lambda)+10=\lambda^2-4\lambda+13$$
>
> Il discriminante è $16-52=-36$, quindi $\lambda=2\pm3i$ e non ci sono autovalori reali.
> Per l'autovettore di $2+3i$ si usa la seconda riga di $A-\lambda I$: $-2x+(1-3i)y=0$, quindi $\vec v=(1-3i,\ 2)$. Per $2-3i$ basta prendere il coniugato.

## Autospazi

>[!info]+ Definizione
> L'autospazio dell'autovalore $\lambda$ è
> $$V_\lambda=\{\vec\zeta\mid t(\vec\zeta)=\lambda\vec\zeta\}$$
>
> cioè, per una matrice, il nucleo di $T-\lambda I$.

>[!tip]+ Lemma
> Un autospazio è un sottospazio, e non è banale.

Contiene tutti gli autovettori di $\lambda$ più il vettore nullo. Una combinazione di autovettori dello stesso autovalore, se non è nulla, è ancora un autovettore di quell'autovalore.

## Il procedimento

1. Si calcola $p(\lambda)=\det(A-\lambda I)$.
2. Si trovano le radici, con la loro molteplicità.
3. Per ogni autovalore si risolve $(A-\lambda I)\vec x=\vec0$ con Gauss e si trova una base dell'autospazio. Se Gauss dà solo la soluzione nulla c'è un errore nei conti, perché $A-\lambda I$ deve essere singolare.
4. Se in tutto ci sono $n$ autovettori indipendenti, si mettono come colonne di $P$ e gli autovalori, nello stesso ordine, sulla diagonale di $D$. Allora $A=PDP^{-1}$.

>[!example]+ Esempio 3x3
> $A=\begin{pmatrix}2&1&1\\1&2&1\\1&1&2\end{pmatrix}$.
>
> Il polinomio caratteristico viene $-(\lambda-1)^2(\lambda-4)$, quindi gli autovalori sono 1 (doppio) e 4. Si può anche notare che $A-I$ ha tutti 1, quindi rango 1, quindi l'autospazio di 1 ha dimensione 2; e siccome la traccia è 6, il terzo autovalore è $6-1-1=4$.
>
> Per $\lambda=1$: $A-I$ si riduce a $x+y+z=0$, quindi
> $$V_1=\left[\left\{\begin{pmatrix}-1\\1\\0\end{pmatrix},\begin{pmatrix}-1\\0\\1\end{pmatrix}\right\}\right]$$
>
> Per $\lambda=4$: $A-4I=\begin{pmatrix}-2&1&1\\1&-2&1\\1&1&-2\end{pmatrix}$, e risolvendo si trova $V_4=[\{(1,1,1)\}]$ (infatti $A(1,1,1)=(4,4,4)$).
>
> Quindi
> $$P=\begin{pmatrix}1&-1&-1\\1&1&0\\1&0&1\end{pmatrix},\qquad D=\begin{pmatrix}4&0&0\\0&1&0\\0&0&1\end{pmatrix},\qquad A=PDP^{-1}$$
>
> e torna con la traccia ($4+1+1=6$) e con il determinante ($4\cdot1\cdot1=4$).

## Molteplicità algebrica e geometrica

>[!info]+ Definizione
> Se il polinomio caratteristico si scompone come $(x-\lambda_1)^{m_1}\cdots(x-\lambda_k)^{m_k}$, la molteplicità algebrica di $\lambda_i$ è $m_i$, cioè quante volte è radice. La molteplicità geometrica è la dimensione dell'autospazio $V_{\lambda_i}$, cioè quanti autovettori indipendenti ha.

Vale sempre
$$1\le\text{molteplicità geometrica}\le\text{molteplicità algebrica}$$

e la molteplicità geometrica si calcola come $n-\operatorname{rk}(A-\lambda I)$.

>[!example]+ Esempio di matrice non diagonalizzabile
> $A=\begin{pmatrix}2&1\\0&2\end{pmatrix}$ è triangolare, quindi ha l'autovalore 2 con molteplicità algebrica 2. Però $A-2I=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ ha rango 1, quindi l'autospazio è generato solo da $(1,0)$ e la molteplicità geometrica è 1. C'è un solo autovettore indipendente in $\mathbb R^2$, quindi la matrice non è diagonalizzabile.

## Quando una matrice è diagonalizzabile

>[!tip]+ Teorema
> Autovettori di autovalori diversi sono linearmente indipendenti. Più precisamente, prendendo un autovettore per ogni autovalore distinto si ottiene un insieme indipendente.

>[!tip]+ Corollario
> Una matrice $n\times n$ con $n$ autovalori distinti è diagonalizzabile.

Attenzione che è solo una condizione sufficiente: l'identità ha un solo autovalore ed è già diagonale.

In generale una matrice $n\times n$ è diagonalizzabile (sui complessi) se e solo se per ogni autovalore la molteplicità geometrica è uguale a quella algebrica, cioè se le dimensioni degli autospazi sommate fanno $n$. Per diagonalizzarla sui reali servono in più tutti gli autovalori reali.

>[!note]+ Matrici simmetriche
> Se $A$ è reale e simmetrica ($A^T=A$), tutti i suoi autovalori sono reali, gli autovettori di autovalori diversi sono perpendicolari tra loro, e la matrice è sempre diagonalizzabile, anche con una base ortonormale. Si chiama teorema spettrale.
>
> Nel libro questo non è nel capitolo 5.II, ma serve per la domanda d'esame sulle matrici di adiacenza dei grafi, vedi [[18 - Applicazioni - sistemi dinamici, grafi e cenni su Jordan]]. Anche la matrice $3\times3$ di sopra è simmetrica, e infatti $(1,1,1)$ è perpendicolare agli altri due autovettori.

## Riassunto

- $A$ è singolare se e solo se 0 è un autovalore
- il determinante è il prodotto degli autovalori, la traccia è la somma
- diagonalizzabile vuol dire che per ogni autovalore molteplicità geometrica e algebrica coincidono
- $n$ autovalori distinti bastano per essere diagonalizzabile
- in una matrice triangolare gli autovalori sono sulla diagonale
- una matrice reale simmetrica ha autovalori reali ed è diagonalizzabile
- gli autovalori di $A^k$ sono i $\lambda^k$

>[!todo]+ Esercizi
> Gli esercizi 61, 62, 65 e 70–75 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Five.II.3: 3.24, 3.27, 3.29, 3.31, 3.33, 3.34, 3.37, 3.38, 3.40, 3.41, 3.42

---

[[16 - Similitudine e diagonalizzazione|← Precedente]] · [[Linear algebra|↑ Indice]] · [[18 - Applicazioni - sistemi dinamici, grafi e cenni su Jordan|Successivo: Applicazioni →]]
