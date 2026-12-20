---
title: 15 - Numeri complessi e polinomi
tags:
  - algebra-lineare
  - numeri-complessi
---
# Numeri complessi e polinomi

Il quinto capitolo parla di autovalori, che sono le radici di un polinomio. Un polinomio a coefficienti reali però non ha sempre radici reali, quindi prima serve un ripasso su polinomi e numeri complessi.

## Polinomi

>[!tip]+ Teorema (divisione tra polinomi)
> Se $p(x)$ è un polinomio e $d(x)$ un polinomio non nullo, esistono un quoziente $q(x)$ e un resto $r(x)$ tali che
> $$p(x)=d(x)\cdot q(x)+r(x)$$
>
> con il grado di $r$ minore del grado di $d$.

Due conseguenze (è il teorema di Ruffini):
- il resto della divisione di $p(x)$ per $x-\lambda$ è il numero $p(\lambda)$
- $\lambda$ è una radice di $p$, cioè $p(\lambda)=0$, se e solo se $x-\lambda$ divide $p(x)$

Se $(x-\lambda)^m$ divide $p$ ma $(x-\lambda)^{m+1}$ no, si dice che $\lambda$ è una radice di molteplicità $m$.

>[!tip]+ Teorema
> I polinomi costanti e di primo grado non si possono scomporre. Un polinomio di secondo grado non si può scomporre sui reali se e solo se ha discriminante negativo. Un polinomio di grado 3 o più si può sempre scomporre sui reali.

Quindi ogni polinomio a coefficienti reali si scrive (in modo unico) come prodotto di fattori di primo grado e di fattori di secondo grado con discriminante negativo.

Due cose che tornano utili con gli autovalori:
- le radici di $ax^2+bx+c$ sono $x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}$
- in $x^2-sx+p$ la somma delle radici è $s$ e il prodotto è $p$. In generale, per un polinomio monico di grado $n$, la somma delle radici è l'opposto del coefficiente di $x^{n-1}$ e il prodotto è $(-1)^n$ per il termine noto.

## Numeri complessi

>[!info]+ Definizione
> I numeri complessi sono le espressioni $z=a+bi$ con $a,b\in\mathbb R$ e $i^2=-1$. $a$ è la parte reale e $b$ la parte immaginaria. L'insieme dei complessi si indica con $\mathbb C$.

Le operazioni sono quelle che ci si aspetta, ricordandosi che $i^2=-1$:
$$(a+bi)+(c+di)=(a+c)+(b+d)i$$

$$(a+bi)(c+di)=(ac-bd)+(ad+bc)i$$

Il coniugato di $a+bi$ è $a-bi$, e $z\bar z=a^2+b^2$. Il modulo è $|z|=\sqrt{a^2+b^2}$. Per dividere si moltiplica sopra e sotto per il coniugato del denominatore: $\frac{1}{a+bi}=\frac{a-bi}{a^2+b^2}$.

>[!example]+ Esempi
> $(2+3i)(1-i)=2-2i+3i-3i^2=5+i$
>
> $\frac{1+i}{1-i}=\frac{(1+i)^2}{(1-i)(1+i)}=\frac{2i}{2}=i$
>
> $x^2-4x+13=0$ ha discriminante $16-52=-36$, quindi $x=\frac{4\pm6i}{2}=2\pm3i$

Se un polinomio ha coefficienti reali e $a+bi$ è una sua radice, anche il coniugato $a-bi$ lo è. Le radici non reali vengono quindi sempre in coppia.

>[!tip]+ Teorema fondamentale dell'algebra
> Ogni polinomio a coefficienti complessi di grado $n\ge1$ si scompone in $n$ fattori di primo grado:
> $$p(x)=c\,(x-\lambda_1)(x-\lambda_2)\cdots(x-\lambda_n)$$
>
> e la scomposizione è unica. In particolare ha sempre almeno una radice complessa.

## Spazi vettoriali complessi

Tutto quello che abbiamo fatto finora funziona allo stesso modo se gli scalari sono numeri complessi invece che reali: $\mathbb C^n$, basi, dimensione, applicazioni lineari, matrici, determinanti, e Gauss con l'aritmetica complessa.

Serve perché una matrice reale può non avere autovalori reali. La rotazione di $90°$ in $\mathbb R^2$, $\begin{pmatrix}0&-1\\1&0\end{pmatrix}$, non lascia ferma nessuna direzione: il suo polinomio caratteristico è $x^2+1$, che ha come radici $\pm i$. Lavorando sui complessi invece gli autovalori ci sono sempre.

>[!todo]+ Esercizi
> In questa sezione il libro non segna esercizi con la X. Conviene ripassare il calcolo delle radici di polinomi di secondo grado, anche con discriminante negativo, e le operazioni tra numeri complessi, perché servono per gli autovalori.

---

[[14 - Determinanti|← Precedente]] · [[Linear algebra|↑ Indice]] · [[16 - Similitudine e diagonalizzazione|Successivo: Similitudine →]]
