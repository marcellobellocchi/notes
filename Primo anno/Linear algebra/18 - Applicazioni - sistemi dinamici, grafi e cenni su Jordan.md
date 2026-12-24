---
title: 18 - Applicazioni - sistemi dinamici, grafi e cenni su Jordan
tags:
  - algebra-lineare
  - applicazioni
  - autovalori
---
# Applicazioni: sistemi dinamici, grafi e cenni su Jordan

Nell'esame ci sono anche domande teoriche su argomenti applicativi che nel libro stanno nei *Topic* (*Markov Chains*, *Linear Recurrences*, *Method of Powers*, *Page Ranking*) o nella sezione Five.IV sulla forma di Jordan. Qui c'è quello che serve per rispondere.

## Sistemi dinamici lineari

Un sistema dinamico lineare (discreto) è uno stato $\vec x(n)$ che a ogni passo viene aggiornato applicando sempre la stessa matrice:
$$\vec x(n+1)=A\,\vec x(n)$$

Facendo qualche passo:
$$\vec x(1)=A\vec x(0),\quad\vec x(2)=A\vec x(1)=A^2\vec x(0),\quad\dots\quad\vec x(n)=A^n\vec x(0)$$

quindi l'evoluzione del sistema dipende dalle potenze di $A$, e il comportamento dopo tanti passi dipende dai suoi autovalori.

All'esame la domanda era quale frase descrive il legame tra sistemi dinamici lineari e operazioni tra matrici. La risposta giusta è proprio questa: iterare $\vec x(n+1)=A\vec x(n)$ vuol dire applicare $A$ più volte, quindi $\vec x(n)=A^n\vec x(0)$ e il comportamento a lungo termine dipende dalle potenze di $A$. Le altre due parlavano di somme di matrici ($\vec x(n)=\vec x(n-1)+A$, oppure $A+A^2+\dots+A^n$), ma l'operazione che conta è il prodotto.

### Con la diagonalizzazione

Se $A$ è diagonalizzabile con autovettori $\vec v_1,\dots,\vec v_k$ e autovalori $\lambda_1,\dots,\lambda_k$, si scrive lo stato iniziale come combinazione degli autovettori, $\vec x(0)=c_1\vec v_1+\dots+c_k\vec v_k$, e allora
$$\vec x(n)=c_1\lambda_1^n\vec v_1+c_2\lambda_2^n\vec v_2+\dots+c_k\lambda_k^n\vec v_k$$

Da qui si legge il comportamento:
- se tutti gli autovalori hanno $|\lambda_i|<1$, lo stato tende a $\vec0$
- se qualche $|\lambda_i|>1$ (con $c_i\neq0$), cresce in modo esponenziale
- con $n$ grande vince l'autovalore con modulo più grande (autovalore dominante), e lo stato si allinea al suo autovettore. È l'idea del metodo delle potenze, che serve a calcolare numericamente l'autovalore dominante
- un autovalore uguale a 1 dà una parte che resta costante

>[!example]+ Fibonacci
> $F_{n+1}=F_n+F_{n-1}$ si scrive
> $$\begin{pmatrix}F_{n+1}\\F_n\end{pmatrix}=\begin{pmatrix}1&1\\1&0\end{pmatrix}\begin{pmatrix}F_n\\F_{n-1}\end{pmatrix}$$
>
> Il polinomio caratteristico è $\lambda^2-\lambda-1$, con radici $\varphi=\frac{1+\sqrt5}{2}\approx1.618$ e $\psi=\frac{1-\sqrt5}{2}\approx-0.618$. Diagonalizzando si arriva alla formula
> $$F_n=\frac{\varphi^n-\psi^n}{\sqrt5}$$
>
> e siccome $|\psi|<1$, per $n$ grande $F_n$ cresce come $\varphi^n$.

### Catene di Markov

Una catena di Markov descrive un sistema che passa da uno stato all'altro con certe probabilità. Nella matrice di transizione $M$ l'elemento $m_{i,j}$ è la probabilità di passare dallo stato $j$ allo stato $i$, quindi ogni colonna ha elementi non negativi che sommano a 1. Il vettore delle probabilità evolve come $\vec p(n+1)=M\vec p(n)$.

>[!example]+ Esempio
> $M=\begin{pmatrix}0.9&0.2\\0.1&0.8\end{pmatrix}$. Uno stato stazionario è un autovettore di autovalore 1 con componenti che sommano a 1. Da $(M-I)\vec p=\vec0$ viene $-0.1p_1+0.2p_2=0$, cioè $p_1=2p_2$, quindi $\vec p=\left(\frac23,\frac13\right)$.
> L'altro autovalore è $0.7$ (la traccia è $1.7$), che ha modulo minore di 1: da qualsiasi distribuzione iniziale si arriva a $\left(\frac23,\frac13\right)$.

Il PageRank di Google funziona in modo simile: il web è visto come una catena di Markov e il punteggio delle pagine è l'autovettore di autovalore 1 di una matrice costruita dai link.

## Grafi e matrici di adiacenza

La matrice di adiacenza di un grafo con $n$ vertici è la matrice $n\times n$ che ha $a_{i,j}=1$ se c'è un arco da $i$ a $j$ e $0$ altrimenti. Se il grafo non è orientato, $a_{i,j}=a_{j,i}$ e quindi la matrice è simmetrica.

Due fatti:
- l'elemento $(i,j)$ di $A^k$ conta i cammini di lunghezza $k$ dal vertice $i$ al vertice $j$
- se il grafo non è orientato la matrice è reale e simmetrica, quindi tutti i suoi autovalori sono reali (teorema spettrale, vedi [[17 - Autovalori e autovettori]]) ed è diagonalizzabile

>[!example]+ Il triangolo
> Il grafo con tre vertici tutti collegati ha matrice
> $$A=\begin{pmatrix}0&1&1\\1&0&1\\1&1&0\end{pmatrix}$$
>
> e autovalori $2,-1,-1$. Si vede che gli autovalori di una matrice di adiacenza non sono per forza distinti, e nemmeno tutti positivi (la traccia è 0, quindi se non sono tutti nulli qualcuno è negativo).

Era una domanda dell'esame: per un grafo non orientato gli autovalori della matrice di adiacenza sono tutti reali. Non sono sempre distinti, e non sono sempre non negativi.

## Cenni sulla forma di Jordan

La forma di Jordan è nella sezione Five.IV, quindi fuori dal programma fino al 5.II. Qui c'è solo l'idea, perché all'esame compare in una domanda sui sistemi dinamici.

Non tutte le matrici sono diagonalizzabili (vedi le molteplicità in [[17 - Autovalori e autovettori]]). La forma di Jordan è quello che si riesce a ottenere in generale: ogni matrice (sui complessi) è simile a una matrice di Jordan,
$$A=PJP^{-1}$$

dove $J$ è fatta di blocchi sulla diagonale, e ogni blocco ha un autovalore sulla diagonale e degli 1 subito sopra:
$$J_2(\lambda)=\begin{pmatrix}\lambda&1\\0&\lambda\end{pmatrix},\qquad J_3(\lambda)=\begin{pmatrix}\lambda&1&0\\0&\lambda&1\\0&0&\lambda\end{pmatrix}$$

Una matrice è diagonalizzabile se e solo se tutti i suoi blocchi sono $1\times1$.

Come con la diagonalizzazione, $A^n=PJ^nP^{-1}$. La differenza è che le potenze di un blocco contengono dei fattori polinomiali in $n$:
$$\begin{pmatrix}\lambda&1\\0&\lambda\end{pmatrix}^n=\begin{pmatrix}\lambda^n&n\lambda^{n-1}\\0&\lambda^n\end{pmatrix}$$

Quindi nel sistema dinamico compaiono termini come $n\lambda^{n-1}$. La crescita o la decrescita dipendono ancora da $|\lambda|$, ma con in più questi fattori polinomiali (per esempio con $|\lambda|=1$ si può avere una crescita lineare invece di un sistema stabile).

La domanda dell'esame: la frase giusta era che se $A=PJP^{-1}$ allora $A^n=PJ^nP^{-1}$, e le potenze dei blocchi di Jordan portano fattori polinomiali in $n$ che influenzano il comportamento a lungo termine. Le altre due erano sbagliate: Jordan non elimina la crescita esponenziale (i $\lambda^n$ restano), e non rende tutte le matrici uguali a diagonali con autovettori perpendicolari.

>[!todo]+ Esercizi
> Gli esercizi 76–82 in [[20 - Esercizi tipo esame]].
>
> Dal libro, gli esercizi dei Topic. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - *Markov Chains* (capitolo 3), *Linear Recurrences* e *Method of Powers* (capitolo 5)

---

[[17 - Autovalori e autovettori|← Precedente]] · [[Linear algebra|↑ Indice]] · [[19 - Formulario|Successivo: Formulario →]]
