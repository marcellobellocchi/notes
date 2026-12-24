---
title: 11 - Operazioni tra matrici e inverse
tags:
  - algebra-lineare
  - matrici
---
# Operazioni tra matrici e inverse

Visto che le matrici rappresentano applicazioni lineari, le operazioni tra matrici sono definite in modo da corrispondere alle operazioni tra applicazioni: la somma di matrici è la somma di applicazioni, e il prodotto è la composizione.

## Somma e prodotto per scalare

Si fanno elemento per elemento, come per i vettori. Se $h$ e $g$ sono rappresentate (rispetto alle stesse basi) da $H$ e $G$, allora $h+g$ è rappresentata da $H+G$ e $r\cdot h$ da $rH$.

La matrice nulla, con tutti gli elementi uguali a zero, rappresenta l'applicazione nulla. Il libro la indica con $Z$.

## Prodotto di matrici

>[!info]+ Definizione
> Il prodotto di una matrice $G$ di dimensione $m\times r$ per una matrice $H$ di dimensione $r\times n$ è la matrice $P=GH$ di dimensione $m\times n$ con
> $$p_{i,j}=g_{i,1}h_{1,j}+g_{i,2}h_{2,j}+\dots+g_{i,r}h_{r,j}$$
>
> cioè l'elemento in posizione $(i,j)$ è il prodotto scalare tra la riga $i$ di $G$ e la colonna $j$ di $H$.

Il prodotto si può fare solo se le colonne della prima sono tante quante le righe della seconda: $(m\times r)\cdot(r\times n)=m\times n$.

>[!tip]+ Teorema
> La composizione di due applicazioni lineari è rappresentata dal prodotto delle matrici:
> $$\operatorname{Rep}_{B,D}(g\circ h)=\operatorname{Rep}_{C,D}(g)\cdot\operatorname{Rep}_{B,C}(h)$$

L'ordine è quello della composizione: $h$ si applica per prima e sta a destra.

>[!example]+ Esempio
> $$
> \begin{pmatrix}1&2\\3&4\end{pmatrix}\begin{pmatrix}0&1\\1&0\end{pmatrix}=\begin{pmatrix}2&1\\4&3\end{pmatrix},
> \qquad
> \begin{pmatrix}0&1\\1&0\end{pmatrix}\begin{pmatrix}1&2\\3&4\end{pmatrix}=\begin{pmatrix}3&4\\1&2\end{pmatrix}
> $$
> Moltiplicare a destra per $\begin{pmatrix}0&1\\1&0\end{pmatrix}$ scambia le colonne, a sinistra scambia le righe.

Il prodotto è associativo, $(FG)H=F(GH)$, e distributivo, $F(G+H)=FG+FH$ e $(G+H)F=GF+HF$. Inoltre $IA=AI=A$ e $(AB)^T=B^TA^T$.

>[!warning]+ Cose che non valgono
> - In generale $AB\neq BA$, come si vede nell'esempio sopra. Può anche succedere che $AB$ esista e $BA$ no.
> - $AB=0$ non vuol dire che $A$ o $B$ siano nulle: $\begin{pmatrix}0&1\\0&0\end{pmatrix}^2$ è la matrice nulla.
> - $AB=AC$ non vuol dire $B=C$, a meno che $A$ non sia invertibile.
> - $(A+B)^2=A^2+AB+BA+B^2$, che in generale non è $A^2+2AB+B^2$.

Un fatto utile: la colonna $j$ di $GH$ è $G$ per la colonna $j$ di $H$, e la riga $i$ di $GH$ è la riga $i$ di $G$ per $H$.

## Matrici particolari

- La diagonale principale va dall'angolo in alto a sinistra a quello in basso a destra.
- La matrice identità $I_n$ ha 1 sulla diagonale e 0 altrove, e rappresenta l'identità rispetto a una stessa base.
- Una matrice diagonale ha zeri fuori dalla diagonale. Le sue potenze sono facili: basta elevare gli elementi della diagonale, $\operatorname{diag}(\lambda_1,\dots,\lambda_n)^k=\operatorname{diag}(\lambda_1^k,\dots,\lambda_n^k)$.
- Una matrice triangolare superiore (inferiore) ha zeri sotto (sopra) la diagonale.
- Una matrice di permutazione ha un solo 1 in ogni riga e in ogni colonna; moltiplicata a sinistra permuta le righe.
- Una matrice è simmetrica se $A^T=A$.

### Matrici elementari

>[!info]+ Definizione
> Le matrici elementari si ottengono facendo una sola operazione di riga sulla matrice identità:
> - $M_i(k)$ moltiplica la riga $i$ per $k\neq0$
> - $P_{i,j}$ scambia le righe $i$ e $j$
> - $C_{i,j}(k)$ somma $k$ volte la riga $i$ alla riga $j$

>[!tip]+ Lemma
> Fare un'operazione di riga su $H$ è lo stesso che moltiplicare $H$ a sinistra per la matrice elementare corrispondente. Quindi per ogni matrice $H$ esistono delle matrici elementari $R_1,\dots,R_r$ tali che $R_r\cdots R_1H$ è in forma a scala ridotta.

Per esempio $C_{1,2}(-3)=\begin{pmatrix}1&0\\-3&1\end{pmatrix}$, e
$$\begin{pmatrix}1&0\\-3&1\end{pmatrix}\begin{pmatrix}1&2\\3&4\end{pmatrix}=\begin{pmatrix}1&2\\0&-2\end{pmatrix}$$

che è proprio il passaggio $-3\rho_1+\rho_2$.

## Matrice inversa

>[!info]+ Definizione
> $G$ è un'inversa sinistra di $H$ se $GH=I$, un'inversa destra se $HG=I$. Una matrice che ha un'inversa da entrambi i lati si dice invertibile, e l'inversa si scrive $H^{-1}$:
> $$HH^{-1}=H^{-1}H=I$$

Se una matrice ha sia un'inversa sinistra sia un'inversa destra, le due sono uguali, quindi l'inversa (se c'è) è unica.

>[!tip]+ Teorema
> Una matrice è invertibile se e solo se è non singolare.

Corrisponde al fatto che l'applicazione rappresentata è un isomorfismo, e $H^{-1}$ rappresenta l'applicazione inversa.

Proprietà da ricordare:
- $(GH)^{-1}=H^{-1}G^{-1}$, con l'ordine invertito
- $(H^{-1})^{-1}=H$, $(H^T)^{-1}=(H^{-1})^T$ e $(kH)^{-1}=\frac1kH^{-1}$
- se $H$ è invertibile, l'unica soluzione di $H\vec x=\vec d$ è $\vec x=H^{-1}\vec d$

>[!tip]+ Inversa di una matrice 2x2
> $$\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$$
>
> e l'inversa esiste se e solo se $ad-bc\neq0$.

Cioè si scambiano gli elementi sulla diagonale, si cambia segno agli altri due e si divide per il determinante. Per esempio
$$\begin{pmatrix}1&2\\3&4\end{pmatrix}^{-1}=\frac{1}{4-6}\begin{pmatrix}4&-2\\-3&1\end{pmatrix}=\begin{pmatrix}-2&1\\\frac32&-\frac12\end{pmatrix}$$

### Calcolare l'inversa con Gauss-Jordan

>[!tip]+ Lemma
> Una matrice è invertibile se e solo se è un prodotto di matrici elementari. L'inversa si trova facendo sulla matrice identità le stesse operazioni di riga, nello stesso ordine, che riducono $H$ a $I$.

In pratica si affianca l'identità e si riduce: $(H\,|\,I)\longrightarrow(I\,|\,H^{-1})$. Se a sinistra compare una riga di zeri, $H$ non è invertibile.

>[!example]+ Esempio 3x3
> $$
> \left(\begin{array}{ccc|ccc}1&0&1&1&0&0\\0&2&1&0&1&0\\1&1&1&0&0&1\end{array}\right)
> \xrightarrow{-\rho_1+\rho_3}
> \left(\begin{array}{ccc|ccc}1&0&1&1&0&0\\0&2&1&0&1&0\\0&1&0&-1&0&1\end{array}\right)
> \xrightarrow{\rho_2\leftrightarrow\rho_3}
> \left(\begin{array}{ccc|ccc}1&0&1&1&0&0\\0&1&0&-1&0&1\\0&2&1&0&1&0\end{array}\right)
> $$
> $$
> \xrightarrow{-2\rho_2+\rho_3}
> \left(\begin{array}{ccc|ccc}1&0&1&1&0&0\\0&1&0&-1&0&1\\0&0&1&2&1&-2\end{array}\right)
> \xrightarrow{-\rho_3+\rho_1}
> \left(\begin{array}{ccc|ccc}1&0&0&-1&-1&2\\0&1&0&-1&0&1\\0&0&1&2&1&-2\end{array}\right)
> $$
> Quindi
> $$\begin{pmatrix}1&0&1\\0&2&1\\1&1&1\end{pmatrix}^{-1}=\begin{pmatrix}-1&-1&2\\-1&0&1\\2&1&-2\end{pmatrix}$$
>
> Conviene sempre controllare almeno un elemento: riga 1 per colonna 1 fa $-1+0+2=1$.

C'è anche un altro modo, con la matrice aggiunta: $H^{-1}=\frac{1}{\det H}\operatorname{adj}(H)$, che si trova in [[14 - Determinanti]].

>[!todo]+ Esercizi
> Gli esercizi 40, 41, 51 e 52 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Three.IV.1: 1.8, 1.11, 1.13, 1.14, 1.17, 1.18
> - Three.IV.2: 2.14, 2.15, 2.17, 2.18, 2.19, 2.21, 2.26, 2.28, 2.34
> - Three.IV.3: 3.24, 3.25, 3.28, 3.31, 3.34, 3.38, 3.41, 3.44
> - Three.IV.4: 4.13, 4.14, 4.15, 4.16, 4.18, 4.26, 4.28, 4.29, 4.34

---

[[10 - Matrici associate alle applicazioni lineari|← Precedente]] · [[Linear algebra|↑ Indice]] · [[12 - Cambiamento di base|Successivo: Cambiamento di base →]]
