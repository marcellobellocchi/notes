---
title: 07 - Somma e somma diretta di sottospazi
tags:
  - algebra-lineare
  - spazi-vettoriali
---
# Somma e somma diretta di sottospazi

Nel libro questa sottosezione è segnata come opzionale, ma serve per capire le proiezioni e il modo in cui gli autospazi si mettono insieme.

## Somma di sottospazi

>[!info]+ Definizione
> Se $W_1,\dots,W_k$ sono sottospazi di $V$, la loro somma è lo span della loro unione:
> $$W_1+\dots+W_k=[W_1\cup\dots\cup W_k]$$
>
> In pratica sono tutti i vettori che si possono scrivere come $\vec w_1+\dots+\vec w_k$ con $\vec w_i\in W_i$.

È il sottospazio più piccolo che li contiene tutti, mentre l'unione da sola in genere non è nemmeno un sottospazio (vedi [[03 - Spazi vettoriali e sottospazi]]).

Qualche esempio in $\mathbb R^3$:
- asse $x$ + asse $y$ = piano $xy$
- piano $xy$ + asse $z$ = $\mathbb R^3$
- piano $xy$ + piano $yz$ = $\mathbb R^3$, ma i due piani hanno in comune l'asse $y$

Per trovare una base della somma si mettono insieme le basi dei singoli sottospazi e si tolgono i vettori dipendenti (per esempio con Gauss).

Le dimensioni seguono la formula di Grassmann:
$$\dim(U+W)=\dim U+\dim W-\dim(U\cap W)$$

Nell'ultimo esempio: $2+2-1=3$.

## Somma diretta

>[!tip]+ Lemma
> Sia $V=W_1+\dots+W_k$ e siano $B_1,\dots,B_k$ basi dei $W_i$. Sono equivalenti:
> 1. ogni $\vec v\in V$ si scrive in un unico modo come $\vec w_1+\dots+\vec w_k$ con $\vec w_i\in W_i$
> 2. mettendo una dopo l'altra le basi $B_1,\dots,B_k$ (il libro la chiama concatenazione, $B_1{}^\frown\cdots{}^\frown B_k$) si ottiene una base di $V$
> 3. ogni relazione lineare tra vettori non nulli presi da $W_i$ diversi è banale

>[!info]+ Definizione
> I sottospazi $W_1,\dots,W_k$ sono indipendenti se nessun vettore non nullo di uno di loro è combinazione lineare di vettori degli altri.
> $V$ è somma diretta dei $W_i$ se $V=W_1+\dots+W_k$ e i $W_i$ sono indipendenti. Si scrive
> $$V=W_1\oplus W_2\oplus\dots\oplus W_k$$

In una somma diretta le dimensioni si sommano: $\dim(W_1\oplus\dots\oplus W_k)=\dim W_1+\dots+\dim W_k$.

Quando $V=W_1\oplus W_2$ i due sottospazi si dicono complementari.

>[!tip]+ Lemma
> $V$ è somma diretta di due sottospazi $W_1$ e $W_2$ se e solo se $V=W_1+W_2$ e $W_1\cap W_2=\{\vec 0\}$.

Con tre o più sottospazi però non basta controllare le intersezioni a coppie. In $\mathbb R^2$ l'asse $x$, l'asse $y$ e la retta $y=x$ si intersecano a due a due solo nell'origine, ma $(1,1)$ si scrive sia come vettore della retta $y=x$ sia come $(1,0)+(0,1)$, quindi la somma non è diretta.

>[!example]+ Esempi
> - $\mathbb R^3$ è somma diretta del piano $xy$ e dell'asse $z$: insieme danno tutto e si intersecano solo in $\vec 0$.
> - Il piano $xy$ e il piano $yz$ danno tutto $\mathbb R^3$, ma la somma non è diretta perché si intersecano nell'asse $y$.
> - Il complemento non è unico: anche la retta generata da $(1,1,1)$ è un complemento del piano $xy$.
> - Ogni matrice quadrata si scrive come somma di una simmetrica e di un'antisimmetrica, $A=\frac{A+A^T}{2}+\frac{A-A^T}{2}$, e le due parti formano una somma diretta.

>[!todo]+ Esercizi
> Gli esercizi 25–27 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Two.III.4: 4.20, 4.21, 4.23, 4.25, 4.33, 4.34

---

[[06 - Rango, spazio riga e spazio colonna|← Precedente]] · [[Linear algebra|↑ Indice]] · [[08 - Isomorfismi|Successivo: Isomorfismi →]]
