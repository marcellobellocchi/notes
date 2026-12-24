---
title: 04 - Indipendenza lineare
tags:
  - algebra-lineare
  - spazi-vettoriali
---
# Indipendenza lineare

Quando si genera uno spazio con un insieme di vettori, può capitare che qualche vettore sia di troppo, cioè che lo span resti uguale anche togliendolo. L'indipendenza lineare serve proprio a dire quando un insieme non ha vettori di troppo.

## Vettori superflui

>[!tip]+ Lemma
> Se $V$ è uno spazio vettoriale, $S\subseteq V$ e $\vec v\in V$, allora
> $$[S\cup\{\vec v\}]=[S]\iff\vec v\in[S]$$

Cioè aggiungere un vettore non allarga lo span se e solo se quel vettore ci stava già dentro. Allo stesso modo, togliere un vettore da $S$ non riduce lo span se e solo se quel vettore è combinazione lineare degli altri.

## Definizione

>[!info]+ Definizione
> Un insieme di vettori è linearmente indipendente se nessuno dei suoi elementi è combinazione lineare degli altri. Altrimenti è linearmente dipendente.

Controllare la definizione così com'è sarebbe lungo, perché bisognerebbe provare un vettore alla volta. Per fortuna c'è un modo equivalente:

>[!tip]+ Lemma
> Un insieme $\{\vec s_1,\dots,\vec s_n\}$ è linearmente indipendente se e solo se l'unico modo di ottenere il vettore nullo
> $$c_1\vec s_1+c_2\vec s_2+\dots+c_n\vec s_n=\vec 0$$
>
> è con tutti i coefficienti uguali a zero, $c_1=\dots=c_n=0$.

>[!abstract]- Dimostrazione
> Se un vettore è combinazione degli altri, $\vec s_i = \sum_{j\neq i}c_j\vec s_j$, spostando tutto a sinistra si ottiene una combinazione uguale a $\vec 0$ in cui il coefficiente di $\vec s_i$ è $-1$, quindi non tutti i coefficienti sono nulli.
> Viceversa, se $c_1\vec s_1+\dots+c_n\vec s_n=\vec 0$ con qualche $c_i\neq0$, si divide per $c_i$ e si ricava $\vec s_i$ come combinazione degli altri.

All'esame c'era una domanda su questo: se $\vec v_1,\dots,\vec v_n$ sono indipendenti e $a_1\vec v_1+\dots+a_n\vec v_n=\vec 0$, allora tutti gli $a_i$ sono 0, ed è semplicemente la definizione. Le risposte sbagliate dicevano cose come "basta che non siano tutti nulli" (è il contrario) oppure "alcuni si annullano e altri no".

## Casi da sapere

- Un solo vettore $\{\vec v\}$ è indipendente se e solo se $\vec v\neq\vec 0$.
- Un insieme che contiene $\vec 0$ è sempre dipendente, perché $1\cdot\vec 0=\vec 0$.
- Due vettori non nulli sono indipendenti se e solo se uno non è multiplo dell'altro, cioè se non sono paralleli.
- In $\mathbb R^n$ più di $n$ vettori sono sempre dipendenti (lo si vede in [[05 - Basi e dimensione]]).
- L'insieme vuoto è indipendente.

Due vettori non sono "sempre indipendenti se $n\ge2$": $(1,2)$ e $(2,4)$ sono dipendenti. E con tre o più vettori non basta controllarli a coppie: $(1,0)$, $(0,1)$ e $(1,1)$ non sono paralleli a due a due, ma $(1,1)=(1,0)+(0,1)$.

## Come si controlla

Si scrive $c_1\vec s_1+\dots+c_n\vec s_n=\vec 0$ come sistema omogeneo, mettendo i vettori come colonne della matrice, e si risolve con Gauss. Se viene solo la soluzione nulla (nessuna variabile libera) i vettori sono indipendenti. Se c'è almeno una variabile libera sono dipendenti, e una soluzione non nulla dà proprio la relazione tra loro.

>[!example]+ Esempio
> $\vec s_1=(1,2,3)$, $\vec s_2=(4,5,6)$, $\vec s_3=(7,8,9)$.
> $$
> \begin{pmatrix}1&4&7\\2&5&8\\3&6&9\end{pmatrix}
> \xrightarrow[-3\rho_1+\rho_3]{-2\rho_1+\rho_2}
> \begin{pmatrix}1&4&7\\0&-3&-6\\0&-6&-12\end{pmatrix}
> \xrightarrow{-2\rho_2+\rho_3}
> \begin{pmatrix}1&4&7\\0&-3&-6\\0&0&0\end{pmatrix}
> $$
> $c_3$ è libera. Con $c_3=1$ viene $c_2=-2$ e $c_1=1$, quindi $\vec s_1-2\vec s_2+\vec s_3=\vec 0$, cioè $\vec s_3=2\vec s_2-\vec s_1$. Sono dipendenti.

>[!example]+ Esempio con i polinomi
> $\{1+x,\ 1-x,\ x^2\}$ in $\mathcal P_2$. Se $c_1(1+x)+c_2(1-x)+c_3x^2=0$, uguagliando i coefficienti dei termini dello stesso grado:
> $$c_1+c_2=0,\qquad c_1-c_2=0,\qquad c_3=0$$
>
> quindi tutti i $c_i$ sono 0 e i polinomi sono indipendenti.

Per $n$ vettori di $\mathbb R^n$ c'è anche la scorciatoia del determinante: sono indipendenti se e solo se la matrice che li ha come colonne ha determinante diverso da 0 (vedi [[14 - Determinanti]]).

## Altri risultati

>[!tip]+ Lemma
> Se $S$ è indipendente e $\vec v\notin S$, allora $S\cup\{\vec v\}$ è indipendente se e solo se $\vec v\notin[S]$.

>[!tip]+ Corollario
> Ogni insieme finito di vettori contiene un sottoinsieme indipendente che ha lo stesso span. Basta togliere uno alla volta i vettori che sono combinazione degli altri.

>[!tip]+ Corollario
> $\{\vec s_1,\dots,\vec s_n\}$ è dipendente se e solo se uno dei vettori è combinazione lineare di quelli che lo precedono, $\vec s_1,\dots,\vec s_{i-1}$.

>[!tip]+ Lemma
> Un sottoinsieme di un insieme indipendente è indipendente. Un insieme che contiene un insieme dipendente è dipendente.

Gli altri due casi non si possono dire in generale: un pezzo di un insieme dipendente può essere sia dipendente sia indipendente, e lo stesso vale se si aggiungono vettori a un insieme indipendente.

>[!todo]+ Esercizi
> Gli esercizi 17–19 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Two.II.1: 1.21, 1.22, 1.24, 1.25, 1.28, 1.40, 1.44

---

[[03 - Spazi vettoriali e sottospazi|← Precedente]] · [[Linear algebra|↑ Indice]] · [[05 - Basi e dimensione|Successivo: Basi e dimensione →]]
