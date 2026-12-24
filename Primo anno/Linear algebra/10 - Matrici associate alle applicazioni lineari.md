---
title: 10 - Matrici associate alle applicazioni lineari
tags:
  - algebra-lineare
  - applicazioni-lineari
  - matrici
---
# Matrici associate alle applicazioni lineari

Visto che un'applicazione lineare è determinata da cosa fa sui vettori di una base, basta scriversi quelle immagini (in coordinate) per conoscerla tutta. Messe in colonna formano una matrice, e da qui in poi applicazioni lineari e matrici diventano quasi la stessa cosa.

Sulla notazione: il libro scrive $\operatorname{Rep}_{B,D}(h)$, mentre all'esame si trova $M_{B,D}(f)$. Sono la stessa cosa. La prima base ($B$) è quella del dominio, la seconda ($D$) quella del codominio.

## Definizione

>[!info]+ Definizione
> Siano $V$ e $W$ spazi di dimensione $n$ e $m$, con basi $B=\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ e $D$, e sia $h:V\to W$ lineare. La matrice di $h$ rispetto a $B$ e $D$ è la matrice $m\times n$ che ha come colonna $j$ le coordinate in base $D$ dell'immagine del $j$-esimo vettore di $B$:
> $$
> \operatorname{Rep}_{B,D}(h)=
> \left(\begin{array}{c|c|c}
> \operatorname{Rep}_D\big(h(\vec\beta_1)\big) & \cdots & \operatorname{Rep}_D\big(h(\vec\beta_n)\big)
> \end{array}\right)
> $$

Le righe sono tante quanto la dimensione del codominio, le colonne tante quanto la dimensione del dominio. Un'applicazione da $\mathbb R^3$ a $\mathbb R^2$ ha una matrice $2\times3$.

>[!info]+ Prodotto matrice per vettore
> Il prodotto di una matrice $m\times n$ per un vettore con $n$ componenti è
> $$
> \begin{pmatrix}a_{1,1}&\cdots&a_{1,n}\\\vdots&&\vdots\\a_{m,1}&\cdots&a_{m,n}\end{pmatrix}
> \begin{pmatrix}c_1\\\vdots\\c_n\end{pmatrix}
> =\begin{pmatrix}a_{1,1}c_1+\dots+a_{1,n}c_n\\\vdots\\a_{m,1}c_1+\dots+a_{m,n}c_n\end{pmatrix}
> $$
> cioè $c_1$ per la prima colonna più $c_2$ per la seconda, e così via.

>[!tip]+ Teorema
> Se $H=\operatorname{Rep}_{B,D}(h)$, per ogni $\vec v\in V$
> $$\operatorname{Rep}_D\big(h(\vec v)\big)=H\cdot\operatorname{Rep}_B(\vec v)$$

Le coordinate dell'immagine si ottengono moltiplicando la matrice per le coordinate del vettore.

## Come si calcola

Per ogni vettore $\vec\beta_j$ della base del dominio:
1. si calcola $h(\vec\beta_j)$
2. lo si scrive come combinazione dei vettori della base $D$ del codominio
3. i coefficienti trovati sono la colonna $j$

Se $D$ è la base canonica il secondo passaggio non serve, perché le coordinate sono le componenti stesse.

>[!example]+ Esempio con le basi canoniche
> $h(x,y)=(x+2y,\ 3x-y)$. Si ha $h(\vec e_1)=(1,3)$ e $h(\vec e_2)=(2,-1)$, quindi
> $$M_{\mathcal E,\mathcal E}(h)=\begin{pmatrix}1&2\\3&-1\end{pmatrix}$$
>
> Con le basi canoniche si fa prima: le righe della matrice sono i coefficienti delle formule.

>[!example]+ Esempio con il codominio in un'altra base
> $f(x,y)=(-x,\ 3y)$, con la base canonica nel dominio e $D=\left\langle\begin{pmatrix}0\\4\end{pmatrix},\begin{pmatrix}1\\4\end{pmatrix}\right\rangle$ nel codominio. Calcolare $M_{\mathcal E,D}(f)$.
>
> $f(\vec e_1)=(-1,0)$, da scrivere come $a(0,4)+b(1,4)$: dalla prima componente $b=-1$, dalla seconda $4a+4b=0$, quindi $a=1$. La prima colonna è $(1,-1)$.
>
> $f(\vec e_2)=(0,3)$: $b=0$ e $4a=3$, quindi $a=\frac34$. La seconda colonna è $(\frac34,0)$.
> $$M_{\mathcal E,D}(f)=\begin{pmatrix}1&\frac34\\-1&0\end{pmatrix}$$
>
> Per controllare: $1\cdot(0,4)-1\cdot(1,4)=(-1,0)$, che è proprio $f(\vec e_1)$.

>[!example]+ Esempio con il dominio in un'altra base
> $h(x,y)=(x+y,\ x-y)$, con $B=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}1\\-1\end{pmatrix}\right\rangle$ nel dominio e la base canonica nel codominio.
> $h(1,1)=(2,0)$ e $h(1,-1)=(0,2)$, quindi
> $$M_{B,\mathcal E}(h)=\begin{pmatrix}2&0\\0&2\end{pmatrix}$$
>
> Per esempio $\vec v=(3,1)$ ha coordinate $(2,1)$ rispetto a $B$ (calcolate in [[05 - Basi e dimensione]]), e la matrice per $(2,1)$ dà $(4,2)$, che è proprio $h(3,1)$.
>
> Rispetto alle basi canoniche la stessa $h$ avrebbe matrice $\begin{pmatrix}1&1\\1&-1\end{pmatrix}$: cambiando base cambia la matrice, anche se l'applicazione è la stessa.

>[!example]+ Esempio con i polinomi
> La derivata $\mathcal P_2\to\mathcal P_1$, con le basi $\langle1,x,x^2\rangle$ e $\langle1,x\rangle$. Le derivate dei vettori di base sono $0$, $1$ e $2x$, quindi
> $$\begin{pmatrix}0&1&0\\0&0&2\end{pmatrix}$$

## Dalla matrice all'applicazione

Negli esercizi d'esame spesso si fa il contrario: è data la matrice e bisogna capire chi è $f$. Il ragionamento è lo stesso letto al contrario: la colonna $j$ contiene le coordinate di $f(\vec\beta_j)$ rispetto a $D$, quindi
$$f(\vec\beta_j)=m_{1,j}\vec\delta_1+m_{2,j}\vec\delta_2+\dots+m_{m,j}\vec\delta_m$$

e poi per linearità $f(c_1\vec\beta_1+\dots+c_n\vec\beta_n)=c_1f(\vec\beta_1)+\dots+c_nf(\vec\beta_n)$.

>[!example]+ Esempio (dall'esame di gennaio)
> $\mathcal E$ è la base canonica di $\mathbb R^2$, $B=\left\langle\begin{pmatrix}1&1\\0&0\end{pmatrix},\begin{pmatrix}0&0\\1&1\end{pmatrix}\right\rangle$ e $M_{\mathcal E,B}(f)=\begin{pmatrix}0&2\\-3&1\end{pmatrix}$.
>
> La prima colonna dice che
> $$f(\vec e_1)=0\cdot\begin{pmatrix}1&1\\0&0\end{pmatrix}-3\begin{pmatrix}0&0\\1&1\end{pmatrix}=\begin{pmatrix}0&0\\-3&-3\end{pmatrix}$$
>
> e la seconda che
> $$f(\vec e_2)=2\begin{pmatrix}1&1\\0&0\end{pmatrix}+1\begin{pmatrix}0&0\\1&1\end{pmatrix}=\begin{pmatrix}2&2\\1&1\end{pmatrix}$$
>
> Quindi
> $$f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}0&0\\-3&-3\end{pmatrix}+b\begin{pmatrix}2&2\\1&1\end{pmatrix}$$

>[!example]+ Altro esempio dello stesso tipo
> $B=\left\langle\begin{pmatrix}0&1\\0&0\end{pmatrix},\begin{pmatrix}0&0\\1&0\end{pmatrix}\right\rangle$ e $M_{\mathcal E,B}(f)=\begin{pmatrix}1&3\\-2&0\end{pmatrix}$.
> $$f(\vec e_1)=1\cdot\begin{pmatrix}0&1\\0&0\end{pmatrix}-2\begin{pmatrix}0&0\\1&0\end{pmatrix}=\begin{pmatrix}0&1\\-2&0\end{pmatrix},\qquad f(\vec e_2)=3\begin{pmatrix}0&1\\0&0\end{pmatrix}=\begin{pmatrix}0&3\\0&0\end{pmatrix}$$
>
> $$f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}0&1\\-2&0\end{pmatrix}+b\begin{pmatrix}0&3\\0&0\end{pmatrix}$$

>[!warning]+ Errori tipici
> Nelle risposte sbagliate di solito succede una di queste cose: la matrice viene letta per righe invece che per colonne (e così si scambiano i ruoli di $a$ e $b$), i coefficienti vengono usati come se fossero già i vettori senza moltiplicarli per la base, oppure si scambiano $B$ e $D$.
>
> Spesso basta calcolare solo $f(\vec\beta_1)$ e confrontarlo con le opzioni per scartarne due.

## Ogni matrice è un'applicazione lineare

>[!tip]+ Teorema
> Ogni matrice $m\times n$ rappresenta un'applicazione lineare tra spazi di dimensione $n$ e $m$, rispetto a qualsiasi coppia di basi.

In particolare ogni matrice $A$ di dimensione $m\times n$ definisce l'applicazione $\vec x\mapsto A\vec x$ da $\mathbb R^n$ a $\mathbb R^m$.

>[!tip]+ Teorema
> Il rango di una matrice è uguale al rango di qualsiasi applicazione lineare che rappresenta.

Quindi, se $h$ è rappresentata da $H$ di dimensione $m\times n$:
- $h$ è suriettiva se e solo se il rango di $H$ è $m$ (il numero di righe)
- $h$ è iniettiva se e solo se il rango di $H$ è $n$ (il numero di colonne)

Un'applicazione non singolare (cioè un isomorfismo) è rappresentata da una matrice quadrata, e una matrice quadrata rappresenta applicazioni non singolari se e solo se è una matrice non singolare.

Nucleo e immagine si possono calcolare direttamente dalla matrice. Il nucleo si trova risolvendo $H\vec c=\vec 0$: ogni soluzione $\vec c$ dà il vettore $c_1\vec\beta_1+\dots+c_n\vec\beta_n$ del nucleo. Lo spazio colonna di $H$ dà le coordinate (in base $D$) dei vettori dell'immagine. Con le basi canoniche il nucleo sono semplicemente le soluzioni di $H\vec x=\vec 0$ e l'immagine è lo spazio colonna.

>[!todo]+ Esercizi
> Gli esercizi 29 e 35–39 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Three.III.1: 1.13, 1.17, 1.19, 1.21, 1.22, 1.27, 1.30, 1.32, 1.34
> - Three.III.2: 2.14, 2.15, 2.16, 2.19, 2.22, 2.26, 2.29

---

[[09 - Applicazioni lineari, nucleo e immagine|← Precedente]] · [[Linear algebra|↑ Indice]] · [[11 - Operazioni tra matrici e inverse|Successivo: Operazioni tra matrici →]]
