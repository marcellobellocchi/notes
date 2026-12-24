---
title: 13 - Proiezioni e Gram-Schmidt
tags:
  - algebra-lineare
  - ortogonalità
---
# Proiezioni e Gram-Schmidt

Ultima parte del terzo capitolo (opzionale nel libro): si torna alla geometria e al prodotto scalare per parlare di proiezioni ortogonali e di basi fatte di vettori perpendicolari.

## Proiezione su una retta

L'idea è l'ombra di $\vec v$ sulla retta generata da $\vec s$, con la luce che arriva perpendicolare alla retta. Cerco un multiplo $c\vec s$ tale che $\vec v-c\vec s$ sia perpendicolare a $\vec s$:
$$(\vec v-c\vec s)\cdot\vec s=0\iff c=\frac{\vec v\cdot\vec s}{\vec s\cdot\vec s}$$

>[!info]+ Definizione
> La proiezione ortogonale di $\vec v$ sulla retta generata da $\vec s\neq\vec 0$ è
> $$\operatorname{proj}_{[\vec s]}(\vec v)=\frac{\vec v\cdot\vec s}{\vec s\cdot\vec s}\,\vec s$$

![[Linear algebra - proiezione su una retta.svg]]

*La proiezione è il punto della retta in cui cade la perpendicolare da $\vec v$: il resto $\vec v-\operatorname{proj}(\vec v)$ forma un angolo retto con la retta.*

Non dipende da quale vettore si sceglie per generare la retta (con $2\vec s$ viene uguale). Il vettore $\vec v-\operatorname{proj}_{[\vec s]}(\vec v)$ è perpendicolare a $\vec s$, la proiezione è il punto della retta più vicino a $\vec v$, e la distanza di $\vec v$ dalla retta è la lunghezza di $\vec v-\operatorname{proj}_{[\vec s]}(\vec v)$.

>[!example]+ Esempio
> $\vec v=(2,3)$ e $\vec s=(1,1)$: $\vec v\cdot\vec s=5$ e $\vec s\cdot\vec s=2$, quindi
> $$\operatorname{proj}_{[\vec s]}(\vec v)=\frac52\begin{pmatrix}1\\1\end{pmatrix}=\begin{pmatrix}5/2\\5/2\end{pmatrix}$$
>
> e infatti $\vec v-\operatorname{proj}=(-\frac12,\frac12)$ è perpendicolare a $(1,1)$.

## Basi ortogonali

>[!info]+ Definizione
> Dei vettori $\vec v_1,\dots,\vec v_k\in\mathbb R^n$ sono mutuamente ortogonali se $\vec v_i\cdot\vec v_j=0$ per ogni $i\neq j$. Una base ortogonale è una base fatta di vettori mutuamente ortogonali; se in più hanno tutti lunghezza 1 si dice ortonormale.

>[!tip]+ Teorema
> Un insieme di vettori non nulli e mutuamente ortogonali è linearmente indipendente. Quindi in uno spazio di dimensione $k$, $k$ vettori non nulli mutuamente ortogonali sono una base.

Il vantaggio di una base ortogonale $\langle\vec\kappa_1,\dots,\vec\kappa_k\rangle$ è che le coordinate si trovano senza risolvere sistemi:
$$\vec v=\sum_i\frac{\vec v\cdot\vec\kappa_i}{\vec\kappa_i\cdot\vec\kappa_i}\vec\kappa_i$$

## Gram-Schmidt

Il procedimento di Gram-Schmidt trasforma una base qualsiasi in una base ortogonale dello stesso spazio: a ogni vettore si tolgono le sue proiezioni sui vettori già costruiti.

>[!tip]+ Teorema (Gram-Schmidt)
> Se $\langle\vec\beta_1,\dots,\vec\beta_k\rangle$ è una base di un sottospazio di $\mathbb R^n$, i vettori
> $$
> \begin{aligned}
> \vec\kappa_1&=\vec\beta_1\\
> \vec\kappa_2&=\vec\beta_2-\operatorname{proj}_{[\vec\kappa_1]}(\vec\beta_2)\\
> \vec\kappa_3&=\vec\beta_3-\operatorname{proj}_{[\vec\kappa_1]}(\vec\beta_3)-\operatorname{proj}_{[\vec\kappa_2]}(\vec\beta_3)\\
> &\ \ \vdots\\
> \vec\kappa_k&=\vec\beta_k-\operatorname{proj}_{[\vec\kappa_1]}(\vec\beta_k)-\dots-\operatorname{proj}_{[\vec\kappa_{k-1}]}(\vec\beta_k)
> \end{aligned}
> $$
> formano una base ortogonale dello stesso sottospazio. Dividendo ogni vettore per la sua lunghezza si ottiene una base ortonormale.

>[!example]+ Esempio
> $\vec\beta_1=(1,1,0)$, $\vec\beta_2=(1,0,1)$, $\vec\beta_3=(0,1,1)$.
>
> $\vec\kappa_1=(1,1,0)$.
>
> $\vec\kappa_2=(1,0,1)-\frac{1}{2}(1,1,0)=\left(\frac12,-\frac12,1\right)$.
>
> Per $\vec\kappa_3$: $\vec\beta_3\cdot\vec\kappa_1=1$, $\vec\kappa_1\cdot\vec\kappa_1=2$, $\vec\beta_3\cdot\vec\kappa_2=\frac12$, $\vec\kappa_2\cdot\vec\kappa_2=\frac32$, quindi
> $$\vec\kappa_3=(0,1,1)-\frac12(1,1,0)-\frac13\left(\frac12,-\frac12,1\right)=\left(-\frac23,\frac23,\frac23\right)$$
>
> Controllo: $\vec\kappa_1\cdot\vec\kappa_3=0$ e $\vec\kappa_2\cdot\vec\kappa_3=-\frac13-\frac13+\frac23=0$. Si possono anche moltiplicare per togliere le frazioni, per esempio $(1,-1,2)$ e $(-1,1,1)$.

## Proiezione su un sottospazio

Se $V=M\oplus N$ (vedi [[07 - Somma e somma diretta di sottospazi]]), ogni $\vec v$ si scrive in un solo modo come $\vec m+\vec n$, e la proiezione di $\vec v$ su $M$ lungo $N$ è $\vec m$.

>[!info]+ Definizione
> Il complemento ortogonale di un sottospazio $M$ di $\mathbb R^n$ è l'insieme dei vettori perpendicolari a tutti i vettori di $M$:
> $$M^\perp=\{\vec v\in\mathbb R^n\mid\vec v\cdot\vec m=0\text{ per ogni }\vec m\in M\}$$
>
> La proiezione ortogonale su $M$ è la proiezione su $M$ lungo $M^\perp$.

>[!tip]+ Lemma
> $M^\perp$ è un sottospazio e $\mathbb R^n=M\oplus M^\perp$, quindi $\dim M+\dim M^\perp=n$. Inoltre $\vec v-\operatorname{proj}_M(\vec v)$ è perpendicolare a tutti i vettori di $M$.

Per calcolare $M^\perp$: se $M$ è generato dalle righe di una matrice $A$, allora $M^\perp$ è l'insieme delle soluzioni di $A\vec x=\vec 0$.

>[!tip]+ Teorema
> Se $A$ è la matrice che ha come colonne una base di $M$, allora
> $$\operatorname{proj}_M(\vec v)=A\,(A^TA)^{-1}A^T\,\vec v$$

Se la base di $M$ è ortogonale è più semplice: la proiezione è la somma delle proiezioni sulle singole rette.

>[!example]+ Esempio
> Si proietta $\vec v=(1,2,3)$ sul piano generato da $(1,1,0)$ e $(1,-1,2)$, che sono perpendicolari tra loro.
> $$\operatorname{proj}_M(\vec v)=\frac{3}{2}(1,1,0)+\frac{5}{6}(1,-1,2)=\left(\frac73,\frac23,\frac53\right)$$
>
> Il resto $\vec v-\operatorname{proj}_M(\vec v)=\left(-\frac43,\frac43,\frac43\right)$ è un multiplo di $(-1,1,1)$, che è perpendicolare al piano.

>[!todo]+ Esercizi
> Gli esercizi 49 e 50 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Three.VI.1: 1.6, 1.7, 1.9, 1.17, 1.19
> - Three.VI.2: 2.11, 2.12, 2.13, 2.15, 2.19, 2.22
> - Three.VI.3: 3.10, 3.11, 3.12, 3.13, 3.14, 3.21, 3.26, 3.27

---

[[12 - Cambiamento di base|← Precedente]] · [[Linear algebra|↑ Indice]] · [[14 - Determinanti|Successivo: Determinanti →]]
