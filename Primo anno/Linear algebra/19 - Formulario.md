---
title: 19 - Formulario
tags:
  - algebra-lineare
  - formulario
---
# Formulario

Le formule e i fatti principali in una pagina, da ripassare prima dello scritto. Per le spiegazioni bisogna tornare alle note singole.

## Sistemi lineari

- Operazioni elementari: $\rho_i\leftrightarrow\rho_j$, $k\rho_i$ con $k\neq0$, $k\rho_i+\rho_j$ con $i\neq j$.
- Soluzioni = una soluzione particolare + le soluzioni dell'omogeneo. I parametri liberi sono $n-\operatorname{rk}A$.
- Le soluzioni sono 0, 1 o infinite. Il sistema è impossibile se $\operatorname{rk}A<\operatorname{rk}(A|\vec b)$.
- Pivoting parziale: come pivot l'elemento più grande in valore assoluto della colonna, poi si scambiano le righe.

## Vettori

$$|\vec v|=\sqrt{v_1^2+\dots+v_n^2}\qquad\vec u\cdot\vec v=\sum u_iv_i\qquad\cos\theta=\frac{\vec u\cdot\vec v}{|\vec u||\vec v|}$$

$$|\vec u+\vec v|\le|\vec u|+|\vec v|\qquad|\vec u\cdot\vec v|\le|\vec u||\vec v|\qquad\vec u\perp\vec v\iff\vec u\cdot\vec v=0$$

## Spazi vettoriali

- Sottospazio: contiene $\vec 0$ ed è chiuso per combinazioni lineari.
- Indipendenti: $c_1\vec v_1+\dots+c_n\vec v_n=\vec0$ solo con tutti i $c_i=0$.
- Base = indipendente + genera. La dimensione è il numero di vettori di una base.
- $\dim\mathbb R^n=n$, $\dim\mathcal P_n=n+1$, $\dim\mathcal M_{m\times n}=mn$.
- In dimensione $n$, $n$ vettori indipendenti generano, e viceversa.
- Grassmann: $\dim(U+W)=\dim U+\dim W-\dim(U\cap W)$. Per due sottospazi la somma è diretta se e solo se $U\cap W=\{\vec0\}$.

## Rango

- $\operatorname{rk}A$ = numero di pivot = dimensione dello spazio riga = dimensione dello spazio colonna.
- Base dello spazio colonna: le colonne della matrice di partenza dove ci sono i pivot.

## Applicazioni lineari

- Lineare: $h(c_1\vec v_1+c_2\vec v_2)=c_1h(\vec v_1)+c_2h(\vec v_2)$, quindi $h(\vec0)=\vec0$.
- Il nucleo sta nel dominio, l'immagine nel codominio, e sono tutti e due sottospazi.
- $\dim\operatorname{Im}h+\dim\ker h=\dim V$.
- Iniettiva se e solo se $\ker h=\{\vec0\}$. Se $\dim V=\dim W$: iniettiva, suriettiva e isomorfismo sono la stessa cosa.
- $V\cong W$ se e solo se $\dim V=\dim W$.

## Matrici associate e cambi di base

$$M_{B,D}(h)=\Big(\operatorname{Rep}_D(h(\vec\beta_1))\ \Big|\ \cdots\ \Big|\ \operatorname{Rep}_D(h(\vec\beta_n))\Big)\qquad\operatorname{Rep}_D(h(\vec v))=M_{B,D}(h)\operatorname{Rep}_B(\vec v)$$

$$M_{B,D}(\operatorname{id})=[D]^{-1}[B]\qquad\hat H=M_{D,\hat D}(\operatorname{id})\;H\;M_{\hat B,B}(\operatorname{id})\qquad\hat T=P^{-1}TP$$

- La colonna $j$ sono le coordinate in $D$ dell'immagine del $j$-esimo vettore di $B$. Righe = dimensione del codominio, colonne = dimensione del dominio.
- Suriettiva se il rango è uguale al numero di righe, iniettiva se è uguale al numero di colonne.

## Matrici

- L'elemento $(i,j)$ di $AB$ è la riga $i$ di $A$ per la colonna $j$ di $B$. In generale $AB\neq BA$.
- $(AB)^{-1}=B^{-1}A^{-1}$ e $(AB)^T=B^TA^T$.
- $\begin{pmatrix}a&b\\c&d\end{pmatrix}^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$, e in generale $(A|I)\to(I|A^{-1})$.

## Proiezioni

$$\operatorname{proj}_{[\vec s]}(\vec v)=\frac{\vec v\cdot\vec s}{\vec s\cdot\vec s}\vec s\qquad\vec\kappa_i=\vec\beta_i-\sum_{j<i}\operatorname{proj}_{[\vec\kappa_j]}(\vec\beta_i)\qquad\operatorname{proj}_M(\vec v)=A(A^TA)^{-1}A^T\vec v$$

## Determinanti

- $2\times2$: $ad-bc$. $3\times3$: Sarrus. Matrice triangolare: prodotto della diagonale.
- Scambio di righe: cambia segno. Riga per $k$: determinante per $k$. $k\rho_i+\rho_j$: non cambia.
- Righe o colonne uguali, proporzionali o nulle: determinante 0.
- $\det(AB)=\det A\det B$, $\det A^T=\det A$, $\det A^{-1}=1/\det A$, $\det(kA)=k^n\det A$.
- Laplace: $|T|=\sum_jt_{i,j}(-1)^{i+j}|\text{minore}_{i,j}|$. Inversa: $T^{-1}=\frac{1}{|T|}\operatorname{adj}T$. Cramer: $x_i=|B_i|/|A|$.

## Similitudine e autovalori

- Simili: $\hat T=PTP^{-1}$. Hanno uguali determinante, traccia, rango, polinomio caratteristico e autovalori. $\hat T^k=PT^kP^{-1}$.
- $A\vec v=\lambda\vec v$ con $\vec v\neq\vec0$. Gli autovalori sono le radici di $\det(A-\lambda I)=0$, l'autospazio è $\ker(A-\lambda I)$.
- Per le $2\times2$: $\lambda^2-\operatorname{tr}A\,\lambda+\det A=0$. In generale $\sum\lambda_i=\operatorname{tr}A$ e $\prod\lambda_i=\det A$.
- $1\le$ molteplicità geometrica $\le$ molteplicità algebrica.
- Diagonalizzabile se e solo se c'è una base di autovettori, cioè se le due molteplicità coincidono per ogni autovalore. Con $n$ autovalori distinti è sempre diagonalizzabile.
- $A=PDP^{-1}$ (autovettori nelle colonne di $P$), quindi $A^n=PD^nP^{-1}$.
- Le matrici reali simmetriche hanno autovalori reali.

## Sistemi dinamici

- $\vec x(n+1)=A\vec x(n)$ dà $\vec x(n)=A^n\vec x(0)=\sum c_i\lambda_i^n\vec v_i$.
- Con Jordan: $A=PJP^{-1}$, $A^n=PJ^nP^{-1}$, e i blocchi portano fattori polinomiali in $n$.

---

[[18 - Applicazioni - sistemi dinamici, grafi e cenni su Jordan|← Precedente]] · [[Linear algebra|↑ Indice]] · [[20 - Esercizi tipo esame|Successivo: Esercizi tipo esame →]]
