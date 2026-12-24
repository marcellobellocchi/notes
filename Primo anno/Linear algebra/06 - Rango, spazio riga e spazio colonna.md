---
title: 06 - Rango, spazio riga e spazio colonna
tags:
  - algebra-lineare
  - matrici
---
# Rango, spazio riga e spazio colonna

Questa parte collega gli spazi vettoriali ai sistemi lineari del primo capitolo. Il concetto chiave è il rango di una matrice, che dice quante righe (o colonne) sono davvero indipendenti.

## Spazio riga

>[!info]+ Definizione
> Lo spazio riga di una matrice è lo span delle sue righe. Il rango per righe è la dimensione di questo spazio, cioè il numero massimo di righe indipendenti.

>[!tip]+ Lemma
> Le operazioni elementari non cambiano lo spazio riga. Quindi due matrici equivalenti per righe hanno lo stesso spazio riga e lo stesso rango per righe.

>[!tip]+ Lemma
> Le righe non nulle di una matrice a scala sono linearmente indipendenti.

Mettendo insieme i due lemmi: per trovare una base dello spazio riga si riduce a scala e si prendono le righe non nulle. Il rango per righe è il numero di pivot.

## Spazio colonna e trasposta

>[!info]+ Definizione
> Lo spazio colonna di una matrice è lo span delle sue colonne, e il rango per colonne è la sua dimensione.

Lo spazio colonna è importante perché
$$A\vec x = x_1\cdot(\text{colonna }1)+\dots+x_n\cdot(\text{colonna }n)$$

quindi il sistema $A\vec x=\vec d$ ha soluzione se e solo se $\vec d$ sta nello spazio colonna di $A$.

>[!info]+ Definizione
> La trasposta $A^T$ di una matrice si ottiene scambiando righe e colonne, cioè l'elemento $(i,j)$ di $A^T$ è l'elemento $(j,i)$ di $A$. Una matrice $m\times n$ diventa $n\times m$:
> $$\begin{pmatrix}1&2&3\\4&5&6\end{pmatrix}^T=\begin{pmatrix}1&4\\2&5\\3&6\end{pmatrix}$$

Per la trasposta valgono $(A^T)^T=A$, $(A+B)^T=A^T+B^T$, $(rA)^T=rA^T$ e $(AB)^T=B^TA^T$ (con l'ordine invertito).

>[!tip]+ Lemma
> Le operazioni di riga non cambiano il rango per colonne.

Attenzione: lo spazio colonna può cambiare, è solo la sua dimensione che resta uguale. Per questo, per trovare una base dello spazio colonna, si riduce a scala, si guarda in quali colonne ci sono i pivot e si prendono quelle colonne **della matrice di partenza**.

## Il rango

>[!tip]+ Teorema
> In ogni matrice il rango per righe è uguale al rango per colonne.

>[!info]+ Definizione
> Il rango di una matrice, $\operatorname{rk}(A)$, è il suo rango per righe (o per colonne, che è lo stesso).

Si calcola contando i pivot della forma a scala. Ovviamente non può superare né il numero di righe né quello di colonne, e $\operatorname{rk}(A)=\operatorname{rk}(A^T)$.

>[!example]+ Esempio
> $$
> A=\begin{pmatrix}1&2&3\\2&4&6\\1&0&1\end{pmatrix}
> \xrightarrow[-\rho_1+\rho_3]{-2\rho_1+\rho_2}
> \begin{pmatrix}1&2&3\\0&0&0\\0&-2&-2\end{pmatrix}
> \xrightarrow{\rho_2\leftrightarrow\rho_3}
> \begin{pmatrix}1&2&3\\0&-2&-2\\0&0&0\end{pmatrix}
> $$
> Ci sono due pivot, quindi il rango è 2. Una base dello spazio riga è $\{(1,2,3),(0,-2,-2)\}$. I pivot sono nella prima e nella seconda colonna, quindi una base dello spazio colonna è data dalla prima e dalla seconda colonna di $A$: $(1,2,1)$ e $(2,4,0)$.

## Rango e sistemi

>[!tip]+ Teorema
> Per un sistema con $n$ incognite e matrice dei coefficienti $A$, sono equivalenti:
> 1. il rango di $A$ è $r$
> 2. lo spazio delle soluzioni del sistema omogeneo associato ha dimensione $n-r$

Quindi, se il sistema ha almeno una soluzione, il numero di parametri liberi è $n-r$.

Questo è quello che in molti corsi si chiama teorema di Rouché-Capelli: il sistema $A\vec x=\vec d$ ha soluzione se e solo se $A$ e la matrice completa $(A|\vec d)$ hanno lo stesso rango. Più nel dettaglio:
- se il rango di $A$ è minore di quello di $(A|\vec d)$ il sistema è impossibile (nella forma a scala compare $0=c$)
- se sono uguali e valgono $n$ c'è una sola soluzione
- se sono uguali ma minori di $n$ ci sono infinite soluzioni

Riprendendo l'esempio di sopra, $A\vec x=\vec 0$ ha uno spazio di soluzioni di dimensione $3-2=1$. Da $x+2y+3z=0$ e $-2y-2z=0$ si ha $y=-z$ e $x=-z$, cioè le soluzioni sono i multipli di $(-1,-1,1)$.

## Matrici quadrate

Per le matrici quadrate tante proprietà diverse finiscono per essere la stessa cosa.

>[!tip]+ Corollario
> Per una matrice $A$ di dimensione $n\times n$ sono equivalenti:
> 1. il rango di $A$ è $n$
> 2. $A$ è non singolare
> 3. le righe di $A$ sono linearmente indipendenti
> 4. le colonne di $A$ sono linearmente indipendenti
> 5. ogni sistema con matrice dei coefficienti $A$ ha una e una sola soluzione

Andando avanti nel corso se ne aggiungono altre, sempre equivalenti a queste:
- $A$ è invertibile ([[11 - Operazioni tra matrici e inverse]])
- $\det A\neq0$ ([[14 - Determinanti]])
- la forma a scala ridotta di $A$ è l'identità
- l'applicazione $\vec x\mapsto A\vec x$ è un isomorfismo ([[09 - Applicazioni lineari, nucleo e immagine]])
- 0 non è un autovalore di $A$ ([[17 - Autovalori e autovettori]])

>[!todo]+ Esercizi
> Gli esercizi 23 e 24 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Two.III.3: 3.17, 3.18, 3.19, 3.20, 3.21, 3.23, 3.26, 3.29, 3.32, 3.34, 3.39

---

[[05 - Basi e dimensione|← Precedente]] · [[Linear algebra|↑ Indice]] · [[07 - Somma e somma diretta di sottospazi|Successivo: Somma diretta →]]
