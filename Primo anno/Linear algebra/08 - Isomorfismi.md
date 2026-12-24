---
title: 08 - Isomorfismi
tags:
  - algebra-lineare
  - applicazioni-lineari
---
# Isomorfismi

Lo spazio $\mathcal P_2$ dei polinomi $a+bx+cx^2$ e $\mathbb R^3$ sembrano diversi, ma in realtà si comportano allo stesso modo: sommare due polinomi è come sommare le colonne dei loro coefficienti. Il terzo capitolo comincia proprio formalizzando l'idea di due spazi "uguali a meno dei nomi".

## Definizione

>[!info]+ Definizione
> Un isomorfismo tra due spazi vettoriali $V$ e $W$ è una funzione $f:V\to W$ che:
> 1. è biunivoca, cioè iniettiva e suriettiva
> 2. rispetta le operazioni: per ogni $\vec v_1,\vec v_2\in V$ e $r\in\mathbb R$
> $$f(\vec v_1+\vec v_2)=f(\vec v_1)+f(\vec v_2),\qquad f(r\vec v)=r\,f(\vec v)$$
>
> Se esiste un isomorfismo tra $V$ e $W$ si scrive $V\cong W$ e si dice che sono isomorfi.

Un isomorfismo da uno spazio in sé stesso si chiama automorfismo. In $\mathbb R^2$ sono automorfismi le rotazioni, le dilatazioni $\vec v\mapsto s\vec v$ con $s\neq0$ e le riflessioni rispetto a una retta per l'origine.

Per ricordare: iniettiva vuol dire che due vettori diversi vanno in due immagini diverse, suriettiva che ogni vettore di $W$ è immagine di qualcosa. Se è tutte e due le cose esiste la funzione inversa.

>[!example]+ Esempio
> La funzione $f:\mathcal P_2\to\mathbb R^3$ data da
> $$f(a+bx+cx^2)=\begin{pmatrix}a\\b\\c\end{pmatrix}$$
>
> è un isomorfismo. È iniettiva perché se due polinomi hanno la stessa immagine hanno gli stessi coefficienti, è suriettiva perché ogni $(a,b,c)$ viene da $a+bx+cx^2$, e rispetta somma e prodotto perché questi si fanno coefficiente per coefficiente.

Allo stesso modo $\mathcal M_{2\times2}\cong\mathbb R^4$ (si mettono i quattro elementi in colonna) e il piano $\{x+y+z=0\}$ è isomorfo a $\mathbb R^2$. In generale, se $B$ è una base di $V$ con $n$ elementi, la funzione $\vec v\mapsto\operatorname{Rep}_B(\vec v)$ è un isomorfismo tra $V$ e $\mathbb R^n$.

## Proprietà

>[!tip]+ Lemma
> Un isomorfismo manda il vettore nullo nel vettore nullo.

>[!abstract]- Dimostrazione
> $f(\vec 0)=f(0\cdot\vec v)=0\cdot f(\vec v)=\vec 0$.

>[!tip]+ Lemma
> Per una funzione $f:V\to W$ sono equivalenti:
> 1. $f$ rispetta somma e prodotto per scalare
> 2. $f(c_1\vec v_1+c_2\vec v_2)=c_1f(\vec v_1)+c_2f(\vec v_2)$
> 3. $f(c_1\vec v_1+\dots+c_n\vec v_n)=c_1f(\vec v_1)+\dots+c_nf(\vec v_n)$

L'inversa di un isomorfismo è ancora un isomorfismo, e l'essere isomorfi è una relazione di equivalenza tra spazi vettoriali.

Un isomorfismo manda insiemi indipendenti in insiemi indipendenti, insiemi che generano in insiemi che generano, e quindi basi in basi.

## La dimensione decide tutto

>[!tip]+ Teorema
> Due spazi vettoriali di dimensione finita sono isomorfi se e solo se hanno la stessa dimensione.

>[!abstract]- Dimostrazione (idea)
> Se sono isomorfi, l'isomorfismo manda una base di $V$ in una base di $W$, quindi le basi hanno lo stesso numero di elementi.
> Se hanno la stessa dimensione $n$, si prendono una base $\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ di $V$ e una base $\langle\vec\delta_1,\dots,\vec\delta_n\rangle$ di $W$ e si definisce
> $$c_1\vec\beta_1+\dots+c_n\vec\beta_n\;\longmapsto\;c_1\vec\delta_1+\dots+c_n\vec\delta_n$$
>
> che è ben definita perché le coordinate sono uniche, ed è un isomorfismo.

>[!tip]+ Corollario
> Ogni spazio vettoriale di dimensione $n$ è isomorfo a uno e un solo $\mathbb R^n$.

È per questo che tutti i conti su polinomi o matrici si possono fare in $\mathbb R^n$, passando alle coordinate. Per esempio $\mathcal P_3$, $\mathcal M_{2\times2}$ e $\mathbb R^4$ sono tutti isomorfi tra loro (dimensione 4), mentre $\mathbb R^2$ e $\mathbb R^3$ no, quindi nessuna funzione lineare da $\mathbb R^2$ a $\mathbb R^3$ può essere biunivoca.

>[!todo]+ Esercizi
> L'esercizio 28 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Three.I.1: 1.12, 1.13, 1.16, 1.17, 1.19, 1.21, 1.23, 1.33
> - Three.I.2: 2.10, 2.12, 2.14, 2.15, 2.16, 2.20, 2.21, 2.27

---

[[07 - Somma e somma diretta di sottospazi|← Precedente]] · [[Linear algebra|↑ Indice]] · [[09 - Applicazioni lineari, nucleo e immagine|Successivo: Applicazioni lineari →]]
