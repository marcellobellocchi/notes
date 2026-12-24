---
title: 12 - Cambiamento di base
tags:
  - algebra-lineare
  - matrici
  - cambio-di-base
---
# Cambiamento di base

Lo stesso vettore ha coordinate diverse in basi diverse, e la stessa applicazione lineare ha matrici diverse. Questa parte spiega come passare da una base all'altra. Le domande d'esame su $M_{C,D}(\operatorname{id})$ vengono da qui.

## Cambiare le coordinate di un vettore

>[!info]+ Definizione
> Se $B=\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ e $D$ sono due basi dello stesso spazio $V$, la matrice di cambiamento di base da $B$ a $D$ è la matrice dell'identità $\operatorname{id}:V\to V$ rispetto a $B$ e $D$:
> $$
> \operatorname{Rep}_{B,D}(\operatorname{id})=
> \left(\begin{array}{c|c|c}\operatorname{Rep}_D(\vec\beta_1)&\cdots&\operatorname{Rep}_D(\vec\beta_n)\end{array}\right)
> $$
> Le colonne sono le coordinate dei vettori della vecchia base $B$ rispetto alla nuova base $D$.

>[!tip]+ Lemma
> $$\operatorname{Rep}_{B,D}(\operatorname{id})\cdot\operatorname{Rep}_B(\vec v)=\operatorname{Rep}_D(\vec v)$$
>
> e ogni matrice che trasforma così le coordinate è una matrice di cambiamento di base.

Una matrice è di cambiamento di base se e solo se è non singolare, e la matrice per tornare indietro è l'inversa: $\operatorname{Rep}_{D,B}(\operatorname{id})=\operatorname{Rep}_{B,D}(\operatorname{id})^{-1}$.

### Come calcolarla in pratica

Sia $[B]$ la matrice che ha come colonne i vettori di $B$ scritti normalmente.
- Per andare da $B$ alla base canonica: $\operatorname{Rep}_{B,\mathcal E}(\operatorname{id})=[B]$, cioè basta mettere i vettori in colonna.
- Per andare dalla base canonica a $D$: $\operatorname{Rep}_{\mathcal E,D}(\operatorname{id})=[D]^{-1}$.
- Tra due basi qualsiasi si passa dalla canonica:
$$\operatorname{Rep}_{B,D}(\operatorname{id})=[D]^{-1}\,[B]$$

Un'alternativa che evita di calcolare l'inversa è ridurre con Gauss-Jordan la matrice affiancata $([D]\,|\,[B])$: quando a sinistra compare l'identità, a destra c'è $[D]^{-1}[B]$.

>[!example]+ Esempio
> $B=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}1\\-1\end{pmatrix}\right\rangle$.
> $$\operatorname{Rep}_{B,\mathcal E}(\operatorname{id})=\begin{pmatrix}1&1\\1&-1\end{pmatrix},\qquad
> \operatorname{Rep}_{\mathcal E,B}(\operatorname{id})=\begin{pmatrix}1&1\\1&-1\end{pmatrix}^{-1}=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}$$
> Per esempio per $\vec v=(3,1)$ viene $\frac12(4,2)=(2,1)$, che sono proprio le coordinate trovate in [[05 - Basi e dimensione]].

>[!example]+ Esempio (dall'esame di gennaio)
> $C=\left\langle\begin{pmatrix}-1\\4\end{pmatrix},\begin{pmatrix}-1\\1\end{pmatrix}\right\rangle$ e $D=\left\langle\begin{pmatrix}-3\\-1\end{pmatrix},\begin{pmatrix}-3\\2\end{pmatrix}\right\rangle$, calcolare $M_{C,D}(\operatorname{id})$.
>
> Si può fare vettore per vettore. Si scrive $(-1,4)=a(-3,-1)+b(-3,2)$: viene $-3a-3b=-1$ e $-a+2b=4$. Dalla prima $a+b=\frac13$, sostituendo $a=\frac13-b$ nella seconda si ha $3b=\frac{13}{3}$, quindi $b=\frac{13}{9}$ e $a=-\frac{10}{9}$. Per $(-1,1)$: $a+b=\frac13$ e $-a+2b=1$, da cui $b=\frac49$ e $a=-\frac19$.
>
> Oppure con la formula. $[D]=\begin{pmatrix}-3&-3\\-1&2\end{pmatrix}$ ha determinante $-9$, quindi $[D]^{-1}=-\frac19\begin{pmatrix}2&3\\1&-3\end{pmatrix}$ e
> $$
> M_{C,D}(\operatorname{id})=[D]^{-1}[C]=-\frac19\begin{pmatrix}2&3\\1&-3\end{pmatrix}\begin{pmatrix}-1&-1\\4&1\end{pmatrix}=-\frac19\begin{pmatrix}10&1\\-13&-4\end{pmatrix}=\begin{pmatrix}-\frac{10}{9}&-\frac19\\[2pt]\frac{13}{9}&\frac49\end{pmatrix}
> $$
> I due metodi danno lo stesso risultato.

## Cambiare la matrice di un'applicazione

Se un'applicazione $h:V\to W$ ha matrice $H$ rispetto a $B$ e $D$, la sua matrice rispetto ad altre due basi $\hat B$ e $\hat D$ si ottiene così: si passa dalle coordinate in $\hat B$ a quelle in $B$, si applica $H$, e poi si passa da $D$ a $\hat D$.
$$
\begin{array}{ccc}
V_{B} & \xrightarrow[\ H\ ]{h} & W_{D}\\[2pt]
{\scriptstyle\operatorname{id}}\uparrow & & \downarrow{\scriptstyle\operatorname{id}}\\[2pt]
V_{\hat B} & \xrightarrow[\ \hat H\ ]{h} & W_{\hat D}
\end{array}
$$

>[!tip]+ Teorema
> $$\hat H=\operatorname{Rep}_{D,\hat D}(\operatorname{id})\cdot H\cdot\operatorname{Rep}_{\hat B,B}(\operatorname{id})$$

Si legge da destra a sinistra, come le composizioni.

Il caso più importante è quello delle trasformazioni $t:V\to V$, dove si usa la stessa base in partenza e in arrivo. Se $T$ è la matrice rispetto a $B$ e $P=\operatorname{Rep}_{\hat B,B}(\operatorname{id})$ (cioè le colonne di $P$ sono i vettori della nuova base, scritti nella vecchia), la matrice nella nuova base è
$$\hat T=P^{-1}\,T\,P$$

Da qui nasce la similitudine, vedi [[16 - Similitudine e diagonalizzazione]].

>[!example]+ Esempio
> $t(x,y)=(y,x)$ è la riflessione rispetto alla retta $y=x$, e nella base canonica ha matrice $T=\begin{pmatrix}0&1\\1&0\end{pmatrix}$.
> Come nuova base si prende $\hat B=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}1\\-1\end{pmatrix}\right\rangle$, quindi $P=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ e $P^{-1}=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}$.
> $$\hat T=P^{-1}TP=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}\begin{pmatrix}1&-1\\1&1\end{pmatrix}=\begin{pmatrix}1&0\\0&-1\end{pmatrix}$$
>
> Torna: la riflessione lascia fermo $(1,1)$ e ribalta $(1,-1)$.

## Matrici equivalenti

>[!info]+ Definizione
> Due matrici della stessa dimensione $H$ e $\hat H$ sono equivalenti se esistono due matrici non singolari $P$ e $Q$ tali che $\hat H=PHQ$.

Matrici equivalenti rappresentano la stessa applicazione lineare rispetto a coppie di basi diverse.

>[!tip]+ Teorema
> Ogni matrice $m\times n$ di rango $k$ è equivalente alla matrice che ha 1 nelle prime $k$ posizioni della diagonale e 0 in tutte le altre:
> $$\begin{pmatrix}I_k&Z\\Z&Z\end{pmatrix}$$

Quindi due matrici della stessa dimensione sono equivalenti se e solo se hanno lo stesso rango.

Da non confondere con la similitudine. Nell'equivalenza si possono scegliere basi diverse in partenza e in arrivo, e l'unica cosa che resta uguale è il rango. Nella similitudine ($P^{-1}TP$) la base è la stessa da tutte e due le parti, e restano uguali molte più cose (determinante, traccia, autovalori).

>[!todo]+ Esercizi
> Gli esercizi 42–48 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Three.V.1: 1.7, 1.9, 1.10, 1.12, 1.17, 1.20, 1.21, 1.23, 1.24
> - Three.V.2: 2.11, 2.13, 2.16, 2.17, 2.18, 2.19, 2.25

---

[[11 - Operazioni tra matrici e inverse|← Precedente]] · [[Linear algebra|↑ Indice]] · [[13 - Proiezioni e Gram-Schmidt|Successivo: Proiezioni →]]
