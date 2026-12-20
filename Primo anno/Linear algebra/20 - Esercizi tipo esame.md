---
title: 20 - Esercizi tipo esame
tags:
  - algebra-lineare
  - esercizi
---
# Esercizi tipo esame

Esercizi sullo stile dello scritto di gennaio (risposta multipla con tre opzioni), con numeri diversi. Alcuni sono di calcolo, altri di teoria. Le soluzioni sono chiuse: conviene provare prima da soli e poi aprirle.

Qualche consiglio per la risposta multipla:
- prima si scartano le opzioni assurde (operazioni che non sono elementari, autovalori uguali alla somma degli elementi, ecc.)
- nei calcoli spesso basta una colonna o un solo valore per distinguere le opzioni
- si controlla sempre il risultato: gli autovalori con traccia e determinante, una matrice associata ricostruendo un'immagine, un'inversa moltiplicando una riga per una colonna
- nelle domande di teoria bisogna stare attenti alle frasi con "sempre" o "mai" e alle "dimostrazioni" che ripetono la tesi

## Sistemi e metodo di Gauss

**Esercizio 1.** Quale sequenza è una riduzione a scala valida di $M=\begin{pmatrix}2&1\\6&5\end{pmatrix}$?
- a. $\rho_2:=\rho_2-3\rho_1\to\begin{pmatrix}2&1\\0&2\end{pmatrix}$, poi $\rho_2:=\frac12\rho_2\to\begin{pmatrix}2&1\\0&1\end{pmatrix}$
- b. $\rho_2:=\rho_1\cdot\rho_2\to\begin{pmatrix}2&1\\12&5\end{pmatrix}$, poi $\rho_2:=\rho_2-6\rho_1\to\begin{pmatrix}2&1\\0&-1\end{pmatrix}$
- c. $\rho_1:=\rho_1-\rho_1\to\begin{pmatrix}0&0\\6&5\end{pmatrix}$, poi $\rho_1\leftrightarrow\rho_2$

>[!success]- Soluzione
> La a: $5-3\cdot1=2$, e moltiplicare per $\frac12$ va bene perché non è zero.
> La b moltiplica due righe tra loro, che non è un'operazione elementare. La c somma a una riga un multiplo di sé stessa, che equivale a moltiplicarla per 0.

**Esercizio 2.** Quale sequenza fa correttamente il pivoting parziale su $\begin{pmatrix}2&1\\4&3\end{pmatrix}$?
- a. $\begin{pmatrix}2&1\\4&3\end{pmatrix}\to\begin{pmatrix}2&1\\0&1\end{pmatrix}$
- b. $\begin{pmatrix}2&1\\4&3\end{pmatrix}\to\begin{pmatrix}4&3\\2&1\end{pmatrix}\to\begin{pmatrix}4&3\\0&-\frac12\end{pmatrix}$
- c. $\begin{pmatrix}2&1\\4&3\end{pmatrix}\to\begin{pmatrix}1&\frac12\\4&3\end{pmatrix}\to\begin{pmatrix}1&\frac12\\0&1\end{pmatrix}$

>[!success]- Soluzione
> La b. Nella prima colonna $|4|>|2|$, quindi si scambiano le righe e poi si fa $\rho_2-\frac12\rho_1$, che dà $1-\frac32=-\frac12$.
> La a e la c fanno conti giusti ma senza pivoting: usano il 2 come pivot anche se sotto c'è un 4 (la c in più divide la prima riga per 2).

**Esercizio 3.** Risolvere
$$\begin{cases}x+y-z=0\\2x-y+z=3\\x+2y+z=8\end{cases}$$

>[!success]- Soluzione
> $$
> \xrightarrow[-\rho_1+\rho_3]{-2\rho_1+\rho_2}
> \begin{cases}x+y-z=0\\-3y+3z=3\\y+2z=8\end{cases}
> \xrightarrow{\frac13\rho_2+\rho_3}
> \begin{cases}x+y-z=0\\-3y+3z=3\\3z=9\end{cases}
> $$
> Quindi $z=3$, poi $-3y=3-9$ cioè $y=2$, e $x=-2+3=1$. La soluzione è $(1,2,3)$.

**Esercizio 4.** Quale affermazione è vera?
- a. Il pivoting parziale garantisce soluzioni esatte in virgola mobile.
- b. Gli errori di arrotondamento si accumulano e possono essere amplificati se la matrice è mal condizionata.
- c. Gli errori di arrotondamento compaiono solo nell'ultimo passo dell'eliminazione.

>[!success]- Soluzione
> La b. Il pivoting riduce gli errori ma non li elimina, e gli arrotondamenti avvengono a ogni operazione. Vedi l'ultima parte di [[01 - Sistemi lineari e metodo di Gauss]].

## Spazi vettoriali e indipendenza

**Esercizio 5.** I vettori $(1,2,-1)$, $(0,1,1)$ e $(2,5,-1)$ sono linearmente indipendenti?

>[!success]- Soluzione
> No, perché $2\cdot(1,2,-1)+(0,1,1)=(2,5,-1)$. Con Gauss si troverebbe una variabile libera, oppure si vede che il determinante della matrice con i tre vettori in colonna è 0.

**Esercizio 6.** Quale di questi insiemi è un sottospazio?
- a. $\{p\in\mathcal P_2\mid p(0)=1\}$
- b. $\{A\in\mathcal M_{2\times2}\mid\operatorname{tr}A=0\}$
- c. $\{(x,y)\in\mathbb R^2\mid x\ge0\}$

>[!success]- Soluzione
> La b. La traccia è lineare, $\operatorname{tr}(rA+sB)=r\operatorname{tr}A+s\operatorname{tr}B$, quindi una combinazione di matrici a traccia nulla ha traccia nulla, e la matrice nulla ha traccia 0. Ha dimensione 3, con base $\begin{pmatrix}1&0\\0&-1\end{pmatrix},\begin{pmatrix}0&1\\0&0\end{pmatrix},\begin{pmatrix}0&0\\1&0\end{pmatrix}$.
> La a non contiene il polinomio nullo, la c non è chiusa per il prodotto con numeri negativi.

**Esercizio 7.** Dimostrare che l'insieme $S$ delle soluzioni di un sistema omogeneo $A\vec x=\vec 0$ è un sottospazio di $\mathbb R^n$.

>[!success]- Soluzione
> $A\vec0=\vec0$, quindi $\vec0\in S$. Se $\vec x,\vec y\in S$ e $\alpha,\beta\in\mathbb R$,
> $$A(\alpha\vec x+\beta\vec y)=\alpha A\vec x+\beta A\vec y=\alpha\vec0+\beta\vec0=\vec0$$
>
> quindi anche $\alpha\vec x+\beta\vec y$ sta in $S$, e per il criterio dei sottospazi $S$ è un sottospazio.
> Il punto importante è far vedere che la combinazione sta in $S$, non solo in $\mathbb R^n$.

## Applicazioni lineari e matrici associate

**Esercizio 8.** $\mathcal E$ è la base canonica di $\mathbb R^2$, $B=\left\langle\begin{pmatrix}1&0\\0&1\end{pmatrix},\begin{pmatrix}0&1\\1&0\end{pmatrix}\right\rangle$ e $M_{\mathcal E,B}(f)=\begin{pmatrix}1&-1\\2&0\end{pmatrix}$. Chi è $f$?
- a. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&-1\\-1&1\end{pmatrix}+b\begin{pmatrix}2&0\\0&2\end{pmatrix}$
- b. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&2\\2&1\end{pmatrix}+b\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$
- c. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&-1\\2&0\end{pmatrix}+b\begin{pmatrix}0&0\\1&1\end{pmatrix}$

>[!success]- Soluzione
> La b. La prima colonna dà $f(\vec e_1)=1\cdot\begin{pmatrix}1&0\\0&1\end{pmatrix}+2\cdot\begin{pmatrix}0&1\\1&0\end{pmatrix}=\begin{pmatrix}1&2\\2&1\end{pmatrix}$, la seconda $f(\vec e_2)=-1\cdot\begin{pmatrix}1&0\\0&1\end{pmatrix}=\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$.
> La a legge la matrice per righe invece che per colonne.

**Esercizio 9.** Calcolare $M_{\mathcal E,D}(f)$ con $f\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}x+y\\2x\end{pmatrix}$ e $D=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}0\\2\end{pmatrix}\right\rangle$.

>[!success]- Soluzione
> $f(\vec e_1)=(1,2)=a(1,1)+b(0,2)$: $a=1$ e $1+2b=2$, quindi $b=\frac12$.
> $f(\vec e_2)=(1,0)$: $a=1$ e $1+2b=0$, quindi $b=-\frac12$.
> $$M_{\mathcal E,D}(f)=\begin{pmatrix}1&1\\\frac12&-\frac12\end{pmatrix}$$

**Esercizio 10.** $h:\mathbb R^3\to\mathbb R^3$ è data da $h(\vec x)=H\vec x$ con $H=\begin{pmatrix}1&2&1\\0&1&1\\1&3&2\end{pmatrix}$. Trovare una base del nucleo e una dell'immagine, e controllare il teorema del rango.

>[!success]- Soluzione
> $-\rho_1+\rho_3$ dà $(0,1,1)$, poi $-\rho_2+\rho_3$ dà una riga di zeri, quindi il rango è 2.
> Nucleo: $y+z=0$ e $x+2y+z=0$, quindi $y=-z$ e $x=z$. Una base è $\{(1,-1,1)\}$ e la nullità è 1.
> Immagine: i pivot sono nelle colonne 1 e 2, quindi una base è $\{(1,0,1),(2,1,3)\}$.
> $2+1=3$, che è la dimensione di $\mathbb R^3$.

**Esercizio 11.** $T:V\to W$ è lineare e $\dim V=\dim W$. Quale affermazione è vera?
- a. Ogni $T$ suriettiva ha nucleo non banale.
- b. Ogni $T$ iniettiva è un isomorfismo.
- c. Ogni $T$ è suriettiva.

>[!success]- Soluzione
> La b: iniettiva vuol dire nullità 0, quindi rango uguale a $\dim V=\dim W$, quindi suriettiva. Vedi [[09 - Applicazioni lineari, nucleo e immagine]].

## Cambi di base

**Esercizio 12.** Calcolare $M_{C,D}(\operatorname{id})$ con $C=\left\langle\begin{pmatrix}1\\2\end{pmatrix},\begin{pmatrix}3\\1\end{pmatrix}\right\rangle$ e $D=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}1\\-1\end{pmatrix}\right\rangle$.

>[!success]- Soluzione
> $[D]^{-1}=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}$, quindi
> $$M_{C,D}(\operatorname{id})=[D]^{-1}[C]=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}\begin{pmatrix}1&3\\2&1\end{pmatrix}=\begin{pmatrix}\frac32&2\\-\frac12&1\end{pmatrix}$$
>
> Controllo: $\frac32(1,1)-\frac12(1,-1)=(1,2)$ e $2(1,1)+(1,-1)=(3,1)$.

## Determinanti e inverse

**Esercizio 13.** Quanto vale $\det\begin{pmatrix}1&2&3\\2&4&1\\3&6&5\end{pmatrix}$?
- a. 0
- b. dipende dal fattore di proporzionalità
- c. il prodotto delle norme delle colonne

>[!success]- Soluzione
> 0. La seconda colonna è il doppio della prima, e visto che $\det A=\det A^T$ colonne proporzionali danno determinante nullo, come le righe.

**Esercizio 14.** Per quali $k$ la matrice $\begin{pmatrix}1&k\\k&4\end{pmatrix}$ è invertibile? Calcolare l'inversa per $k=1$.

>[!success]- Soluzione
> Il determinante è $4-k^2$, quindi è invertibile per $k\neq\pm2$.
> Per $k=1$ l'inversa è $\frac13\begin{pmatrix}4&-1\\-1&1\end{pmatrix}$.

## Similitudine, autovalori, diagonalizzazione

**Esercizio 15.** Trovare gli autovalori di $A=\begin{pmatrix}2&3\\1&4\end{pmatrix}$.
- a. Sono gli elementi sulla diagonale, 2 e 4.
- b. Soddisfano $\det(A-\lambda I)=(2-\lambda)(4-\lambda)-3=0$.
- c. $\lambda=2+3+1+4=10$.

>[!success]- Soluzione
> La b. Viene $\lambda^2-6\lambda+5=0$, cioè $\lambda=1$ e $\lambda=5$. Controllo: la somma è 6 come la traccia, il prodotto è 5 come il determinante.

**Esercizio 16.** Diagonalizzare $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$ e calcolare $A^n$.

>[!success]- Soluzione
> $p(\lambda)=\lambda^2-7\lambda+10=(\lambda-2)(\lambda-5)$.
> Per $\lambda=5$: $A-5I=\begin{pmatrix}-1&1\\2&-2\end{pmatrix}$, autovettore $(1,1)$.
> Per $\lambda=2$: $A-2I=\begin{pmatrix}2&1\\2&1\end{pmatrix}$, autovettore $(1,-2)$.
>
> $P=\begin{pmatrix}1&1\\1&-2\end{pmatrix}$, $D=\begin{pmatrix}5&0\\0&2\end{pmatrix}$, $P^{-1}=\frac13\begin{pmatrix}2&1\\1&-1\end{pmatrix}$, quindi
> $$A^n=PD^nP^{-1}=\frac13\begin{pmatrix}2\cdot5^n+2^n&5^n-2^n\\2\cdot5^n-2\cdot2^n&5^n+2\cdot2^n\end{pmatrix}$$
>
> Con $n=1$ viene $\frac13\begin{pmatrix}12&3\\6&9\end{pmatrix}=A$.

**Esercizio 17.** $A=\begin{pmatrix}3&0&0\\0&3&1\\0&0&3\end{pmatrix}$ è diagonalizzabile?

>[!success]- Soluzione
> No. È triangolare, quindi ha solo l'autovalore 3, con molteplicità algebrica 3. $A-3I=\begin{pmatrix}0&0&0\\0&0&1\\0&0&0\end{pmatrix}$ ha rango 1, quindi la molteplicità geometrica è $3-1=2$, minore di 3.

**Esercizio 18.** Se $A$ è simile a $B$, cosa si può dire di $A^k$ e $B^k$ (con $k\ge1$ intero)?
- a. Sono simili.
- b. Non sono necessariamente simili.
- c. $A^k=B^k$.

>[!success]- Soluzione
> La a: se $B=PAP^{-1}$ allora $B^k=PA^kP^{-1}$. Vedi [[16 - Similitudine e diagonalizzazione]].

**Esercizio 19.** $\begin{pmatrix}1&2\\0&3\end{pmatrix}$ e $\begin{pmatrix}2&0\\0&2\end{pmatrix}$ sono simili?

>[!success]- Soluzione
> No. I determinanti sono 3 e 4, e basta questo (anche se le tracce sono uguali, tutte e due 4). In più $2I$ è simile solo a sé stessa.

## Applicazioni

**Esercizio 20.** Nel sistema $\vec x(n+1)=A\vec x(n)$ con $A=\begin{pmatrix}0.5&0\\0&2\end{pmatrix}$ e $\vec x(0)=(4,1)$, quanto vale $\vec x(n)$ e cosa succede per $n$ grande?

>[!success]- Soluzione
> $\vec x(n)=A^n\vec x(0)=(4\cdot0.5^n,\ 2^n)$. La prima componente va a 0 perché $|0.5|<1$, la seconda cresce in modo esponenziale perché $|2|>1$.

**Esercizio 21.** Quale affermazione sulla matrice di adiacenza $A$ di un grafo non orientato è corretta?
- a. I suoi autovalori sono sempre distinti.
- b. I suoi autovalori sono tutti reali.
- c. I suoi autovalori sono tutti non negativi.

>[!success]- Soluzione
> La b, perché $A$ è reale e simmetrica. Il triangolo (tre vertici tutti collegati) ha autovalori $2,-1,-1$, che smentisce sia la a sia la c.

---

[[19 - Formulario|← Formulario]] · [[Linear algebra|↑ Indice]]
