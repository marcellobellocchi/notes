---
title: 02 - Geometria dei vettori
tags:
  - algebra-lineare
  - vettori
---
# Geometria dei vettori

Prima di passare agli spazi vettoriali il libro fa una pausa sulla geometria: i vettori di $\mathbb R^2$ e $\mathbb R^3$ si possono disegnare, e questo aiuta a capire cosa sono rette, piani e angoli.

## Vettori come spostamenti

In geometria un vettore rappresenta uno spostamento. Conta di quanto e in che direzione ci si muove, non il punto da cui si parte: due frecce con la stessa lunghezza, direzione e verso sono lo stesso vettore.

Il vettore che va dal punto $(a_1,a_2)$ al punto $(b_1,b_2)$ è
$$
\begin{pmatrix} b_1-a_1\\ b_2-a_2\end{pmatrix}
$$

La somma $\vec u+\vec v$ si disegna mettendo le frecce una dopo l'altra (regola del parallelogramma). Il prodotto $r\vec v$ allunga o accorcia il vettore di un fattore $|r|$, e se $r<0$ ne inverte il verso.

![[Linear algebra - somma di vettori.svg]]

*Regola del parallelogramma: partendo dalla punta di $\vec v$ e aggiungendo $\vec u$, o viceversa, si arriva allo stesso punto $\vec u+\vec v$.*

### Rette e piani

>[!info]+ Rette e piani in forma parametrica
> La retta che passa per il punto $\vec p$ con direzione $\vec v\neq\vec 0$ è
> $$\{\vec p + t\vec v \mid t\in\mathbb R\}$$
>
> Il piano che passa per $\vec p$ e contiene le direzioni $\vec v_1,\vec v_2$ (non parallele) è
> $$\{\vec p + t\vec v_1 + s\vec v_2 \mid t,s\in\mathbb R\}$$

Sono esattamente le forme che escono fuori quando si risolve un sistema lineare (punto, retta, piano, ... oppure niente), come si vede nella parte su *generale = particolare + omogenea* in [[01 - Sistemi lineari e metodo di Gauss]].

>[!example]+ Esempio
> La retta per $P=(1,2,0)$ e $Q=(3,1,1)$ ha direzione $Q-P=(2,-1,1)$, quindi è
> $$\left\{\begin{pmatrix}1\\2\\0\end{pmatrix}+t\begin{pmatrix}2\\-1\\1\end{pmatrix}\;\middle|\; t\in\mathbb R\right\}$$

## Lunghezza e prodotto scalare

>[!info]+ Definizione
> La lunghezza (o norma) di un vettore $\vec v\in\mathbb R^n$ è
> $$|\vec v| = \sqrt{v_1^2+v_2^2+\dots+v_n^2}$$
>
> cioè il teorema di Pitagora esteso a $n$ componenti. Si scrive anche $\|\vec v\|$.

>[!info]+ Definizione
> Il prodotto scalare di due vettori $\vec u,\vec v\in\mathbb R^n$ è il numero
> $$\vec u\cdot\vec v = u_1v_1+u_2v_2+\dots+u_nv_n$$

Il risultato è un numero, non un vettore, ed è definito solo se i due vettori hanno lo stesso numero di componenti. Alcune proprietà utili:
- $\vec u\cdot\vec u = |\vec u|^2$
- $\vec u\cdot\vec v=\vec v\cdot\vec u$
- $(r\vec u+s\vec w)\cdot\vec v = r(\vec u\cdot\vec v)+s(\vec w\cdot\vec v)$
- $|r\vec v| = |r|\,|\vec v|$

Occhio ai nomi: il prodotto *per* uno scalare ($r\vec v$) dà un vettore, il prodotto scalare ($\vec u\cdot\vec v$) dà un numero.

## Disuguaglianza triangolare e Cauchy-Schwarz

>[!tip]+ Teorema (disuguaglianza triangolare)
> Per ogni $\vec u,\vec v\in\mathbb R^n$
> $$|\vec u+\vec v|\le|\vec u|+|\vec v|$$
>
> e vale l'uguaglianza solo se uno dei due vettori è un multiplo non negativo dell'altro.

In pratica dice che la strada più corta tra due punti è quella dritta.

>[!tip]+ Corollario (Cauchy-Schwarz)
> Per ogni $\vec u,\vec v\in\mathbb R^n$
> $$|\vec u\cdot\vec v|\le|\vec u|\,|\vec v|$$
>
> con l'uguaglianza solo se uno dei due è multiplo dell'altro.

Cauchy-Schwarz serve a garantire che $\frac{\vec u\cdot\vec v}{|\vec u||\vec v|}$ stia sempre tra $-1$ e $1$, così la definizione di angolo qui sotto ha senso.

## Angoli

>[!info]+ Definizione
> L'angolo tra due vettori non nulli $\vec u,\vec v\in\mathbb R^n$ è
> $$\theta=\arccos\left(\frac{\vec u\cdot\vec v}{|\vec u|\,|\vec v|}\right)$$
>
> (se uno dei due è il vettore nullo si prende per convenzione l'angolo retto).

Da qui segue che due vettori sono perpendicolari (ortogonali) se e solo se il loro prodotto scalare è 0, e sono paralleli con lo stesso verso se il prodotto scalare è uguale al prodotto delle lunghezze. Più in generale, se il prodotto scalare è positivo l'angolo è acuto, se è negativo è ottuso.

>[!example]+ Esempio
> $\vec u=(1,0,1)$ e $\vec v=(0,1,1)$: il prodotto scalare è $1$ e le lunghezze sono entrambe $\sqrt2$, quindi
> $$\theta=\arccos\frac{1}{2}=\frac{\pi}{3}$$

Per trovare un vettore perpendicolare a $(1,2,3)$ basta risolvere $x+2y+3z=0$, per esempio $(-2,1,0)$. Tutti i vettori perpendicolari a $(1,2,3)$ formano un piano che passa per l'origine.

>[!todo]+ Esercizi
> Gli esercizi 12 e 13 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - One.II.1: 1.1, 1.2, 1.3, 1.4, 1.7, 1.8
> - One.II.2: 2.11, 2.12, 2.13, 2.16, 2.21, 2.22, 2.25, 2.38

---

[[01 - Sistemi lineari e metodo di Gauss|← Precedente]] · [[Linear algebra|↑ Indice]] · [[03 - Spazi vettoriali e sottospazi|Successivo: Spazi vettoriali →]]
