---
title: 20 - Esercizi tipo esame
tags:
  - algebra-lineare
  - esercizi
---
# Esercizi tipo esame

Esercizi sullo stile dello scritto di gennaio (risposta multipla con tre opzioni), con numeri diversi. Alcuni sono di calcolo, altri di teoria. Sono divisi per argomento, nell'ordine delle note, e in fondo a ogni nota c'è l'elenco di quelli che la riguardano. Le soluzioni sono chiuse: conviene provare prima da soli e poi aprirle.

Qualche consiglio per la risposta multipla:
- prima si scartano le opzioni assurde (operazioni che non sono elementari, autovalori uguali alla somma degli elementi, ecc.)
- nei calcoli spesso basta una colonna o un solo valore per distinguere le opzioni
- si controlla sempre il risultato: gli autovalori con traccia e determinante, una matrice associata ricostruendo un'immagine, un'inversa moltiplicando una riga per una colonna
- nelle domande di teoria bisogna stare attenti alle frasi con "sempre" o "mai" e alle "dimostrazioni" che ripetono la tesi

## Sistemi e metodo di Gauss

**Esercizio 1.** Quale sequenza è una riduzione a scala valida di $M=\begin{pmatrix}2&1\\6&5\end{pmatrix}$?
- a. $\rho_2:=\rho_2-3\rho_1\to\begin{pmatrix}2&1\\0&2\end{pmatrix}$, poi $\rho_2:=\frac12\rho_2\to\begin{pmatrix}2&1\\0&1\end{pmatrix}$
- b. $\rho_2:=\rho_1\cdot\rho_2\to\begin{pmatrix}2&1\\12&5\end{pmatrix}$, poi $\rho_2:=\rho_2-6\rho_1\to\begin{pmatrix}2&1\\0&-1\end{pmatrix}$
- c. $\rho_1:=\rho_1-\rho_1\to\begin{pmatrix}0&0\\6&5\end{pmatrix}$, poi $\rho_1\leftrightarrow\rho_2$

>[!success]- Soluzione
> La a: $5-3\cdot1=2$, e moltiplicare per $\frac12$ va bene perché non è zero.
> La b moltiplica due righe tra loro, che non è un'operazione elementare. La c somma a una riga un multiplo di sé stessa, che equivale a moltiplicarla per 0.

**Esercizio 2.** Quale sequenza fa correttamente il pivoting parziale su $\begin{pmatrix}2&1\\4&3\end{pmatrix}$?
- a. $\begin{pmatrix}2&1\\4&3\end{pmatrix}\to\begin{pmatrix}2&1\\0&1\end{pmatrix}$
- b. $\begin{pmatrix}2&1\\4&3\end{pmatrix}\to\begin{pmatrix}4&3\\2&1\end{pmatrix}\to\begin{pmatrix}4&3\\0&-\frac12\end{pmatrix}$
- c. $\begin{pmatrix}2&1\\4&3\end{pmatrix}\to\begin{pmatrix}1&\frac12\\4&3\end{pmatrix}\to\begin{pmatrix}1&\frac12\\0&1\end{pmatrix}$

>[!success]- Soluzione
> La b. Nella prima colonna $|4|>|2|$, quindi si scambiano le righe e poi si fa $\rho_2-\frac12\rho_1$, che dà $1-\frac32=-\frac12$.
> La a e la c fanno conti giusti ma senza pivoting: usano il 2 come pivot anche se sotto c'è un 4 (la c in più divide la prima riga per 2).

**Esercizio 3.** Risolvere
$$\begin{cases}x+y-z=0\\2x-y+z=3\\x+2y+z=8\end{cases}$$

>[!success]- Soluzione
> $$
> \xrightarrow[-\rho_1+\rho_3]{-2\rho_1+\rho_2}
> \begin{cases}x+y-z=0\\-3y+3z=3\\y+2z=8\end{cases}
> \xrightarrow{\frac13\rho_2+\rho_3}
> \begin{cases}x+y-z=0\\-3y+3z=3\\3z=9\end{cases}
> $$
> Quindi $z=3$, poi $-3y=3-9$ cioè $y=2$, e $x=-2+3=1$. La soluzione è $(1,2,3)$.

**Esercizio 4.** Quale affermazione è vera?
- a. Il pivoting parziale garantisce soluzioni esatte in virgola mobile.
- b. Gli errori di arrotondamento si accumulano e possono essere amplificati se la matrice è mal condizionata.
- c. Gli errori di arrotondamento compaiono solo nell'ultimo passo dell'eliminazione.

>[!success]- Soluzione
> La b. Il pivoting riduce gli errori ma non li elimina, e gli arrotondamenti avvengono a ogni operazione. Vedi l'ultima parte di [[01 - Sistemi lineari e metodo di Gauss]].

**Esercizio 5.** Quale sequenza fa correttamente il pivoting parziale su $\begin{pmatrix}1&2\\5&3\end{pmatrix}$?
- a. $\begin{pmatrix}1&2\\5&3\end{pmatrix}\to\begin{pmatrix}1&2\\0&-7\end{pmatrix}$
- b. $\begin{pmatrix}1&2\\5&3\end{pmatrix}\to\begin{pmatrix}5&3\\1&2\end{pmatrix}\to\begin{pmatrix}5&3\\0&\frac75\end{pmatrix}$
- c. $\begin{pmatrix}1&2\\5&3\end{pmatrix}\to\begin{pmatrix}5&3\\1&2\end{pmatrix}\to\begin{pmatrix}5&3\\-24&-13\end{pmatrix}$

>[!success]- Soluzione
> La b. Il 5 ha valore assoluto più grande dell'1, quindi si scambiano le righe e poi si fa $\rho_2-\frac15\rho_1$: $2-\frac35=\frac75$.
> La a non scambia le righe. La c scambia ma poi fa $\rho_2-5\rho_1$, che non annulla l'elemento sotto il pivot.

**Esercizio 6.** Quale di queste non è un'operazione elementare sulle righe?
- a. $\rho_2:=\rho_2+3\rho_1$
- b. $\rho_1\leftrightarrow\rho_3$
- c. $\rho_2:=0\cdot\rho_2$

>[!success]- Soluzione
> La c. Moltiplicare una riga per uno scalare è elementare solo se lo scalare non è zero, altrimenti si perde informazione e l'operazione non si può invertire.

**Esercizio 7.** Quale matrice è in forma a scala ridotta?
- a. $\begin{pmatrix}1&0&2\\0&1&3\end{pmatrix}$
- b. $\begin{pmatrix}1&3&0\\0&2&1\end{pmatrix}$
- c. $\begin{pmatrix}0&1&0\\1&0&0\end{pmatrix}$

>[!success]- Soluzione
> La a: i pivot valgono 1 e sopra e sotto ogni pivot ci sono solo zeri.
> La b è a scala ma il secondo pivot vale 2. La c non è nemmeno a scala, perché il pivot della seconda riga sta a sinistra di quello della prima.

**Esercizio 8.** Per quali $k$ il sistema
$$\begin{cases}x+2y=1\\2x+ky=3\end{cases}$$
non ha soluzioni?
- a. $k=4$
- b. $k=2$
- c. per nessun $k$

>[!success]- Soluzione
> La a. $-2\rho_1+\rho_2$ dà $(k-4)y=1$. Se $k\neq4$ c'è una sola soluzione, se $k=4$ viene $0=1$ e non ci sono soluzioni.

**Esercizio 9.** Risolvere
$$\begin{cases}x+y+z=2\\x+2y+3z=5\\2x+3y+4z=7\end{cases}$$

>[!success]- Soluzione
> $$
> \xrightarrow[-2\rho_1+\rho_3]{-\rho_1+\rho_2}
> \begin{cases}x+y+z=2\\y+2z=3\\y+2z=3\end{cases}
> \xrightarrow{-\rho_2+\rho_3}
> \begin{cases}x+y+z=2\\y+2z=3\\0=0\end{cases}
> $$
> $z$ è libera: $y=3-2z$ e $x=2-y-z=-1+z$. L'insieme delle soluzioni è
> $$\left\{\begin{pmatrix}-1\\3\\0\end{pmatrix}+z\begin{pmatrix}1\\-2\\1\end{pmatrix}\;\middle|\;z\in\mathbb R\right\}$$
>
> cioè una soluzione particolare più le soluzioni del sistema omogeneo.

**Esercizio 10.** Perché si usa il pivoting parziale?
- a. Per non dividere per pivot piccoli, che amplificano gli errori di arrotondamento.
- b. Perché senza pivoting il metodo di Gauss sbaglia anche con l'aritmetica esatta.
- c. Perché riduce il numero di operazioni da fare.

>[!success]- Soluzione
> La a. In aritmetica esatta Gauss funziona con qualunque pivot non nullo, e il numero di operazioni è lo stesso. Il problema nasce solo in virgola mobile.

**Esercizio 11.** Il sistema $x+y=2$, $x+1.0001y=2.0001$ ha soluzione $(1,1)$. Se il secondo termine noto diventa $2.0002$, la soluzione diventa $(0,2)$. Cosa mostra questo esempio?
- a. Che il metodo di Gauss è sbagliato.
- b. Che il sistema è mal condizionato: piccoli cambiamenti nei dati cambiano molto la soluzione.
- c. Che il sistema ha infinite soluzioni.

>[!success]- Soluzione
> La b. Le due rette sono quasi parallele, quindi spostarne una di poco sposta molto il punto di intersezione. Con dati arrotondati, una matrice così dà risultati poco affidabili qualunque sia il metodo.

## Geometria dei vettori

**Esercizio 12.** Quanto vale l'angolo tra $(1,0,1)$ e $(0,1,1)$?
- a. $\frac\pi3$
- b. $\frac\pi2$
- c. $\frac\pi4$

>[!success]- Soluzione
> La a. Il prodotto scalare è 1 e le norme sono $\sqrt2$ tutte e due, quindi $\cos\theta=\frac12$.

**Esercizio 13.** Quale affermazione è vera per ogni $\vec u,\vec v\in\mathbb R^n$?
- a. $|\vec u\cdot\vec v|\le\|\vec u\|\,\|\vec v\|$
- b. $\|\vec u+\vec v\|=\|\vec u\|+\|\vec v\|$
- c. $\vec u\cdot\vec v=0$ solo se uno dei due è il vettore nullo

>[!success]- Soluzione
> La a, la disuguaglianza di Cauchy-Schwarz. La b vale solo se i vettori hanno la stessa direzione e lo stesso verso (in generale vale $\le$). La c è falsa: due vettori ortogonali non nulli hanno prodotto scalare 0.

## Spazi vettoriali e indipendenza

**Esercizio 14.** Quale di questi insiemi è un sottospazio?
- a. $\{p\in\mathcal P_2\mid p(0)=1\}$
- b. $\{A\in\mathcal M_{2\times2}\mid\operatorname{tr}A=0\}$
- c. $\{(x,y)\in\mathbb R^2\mid x\ge0\}$

>[!success]- Soluzione
> La b. La traccia è lineare, $\operatorname{tr}(rA+sB)=r\operatorname{tr}A+s\operatorname{tr}B$, quindi una combinazione di matrici a traccia nulla ha traccia nulla, e la matrice nulla ha traccia 0. Ha dimensione 3, con base $\begin{pmatrix}1&0\\0&-1\end{pmatrix},\begin{pmatrix}0&1\\0&0\end{pmatrix},\begin{pmatrix}0&0\\1&0\end{pmatrix}$.
> La a non contiene il polinomio nullo, la c non è chiusa per il prodotto con numeri negativi.

**Esercizio 15.** Dimostrare che l'insieme $S$ delle soluzioni di un sistema omogeneo $A\vec x=\vec 0$ è un sottospazio di $\mathbb R^n$.

>[!success]- Soluzione
> $A\vec0=\vec0$, quindi $\vec0\in S$. Se $\vec x,\vec y\in S$ e $\alpha,\beta\in\mathbb R$,
> $$A(\alpha\vec x+\beta\vec y)=\alpha A\vec x+\beta A\vec y=\alpha\vec0+\beta\vec0=\vec0$$
>
> quindi anche $\alpha\vec x+\beta\vec y$ sta in $S$, e per il criterio dei sottospazi $S$ è un sottospazio.
> Il punto importante è far vedere che la combinazione sta in $S$, non solo in $\mathbb R^n$.

**Esercizio 16.** $U$ e $W$ sono sottospazi di $V$. Quando $U\cup W$ è un sottospazio?
- a. Sempre.
- b. Mai.
- c. Solo quando uno dei due è contenuto nell'altro.

>[!success]- Soluzione
> La c. Nel piano, l'asse $x$ e l'asse $y$ sono sottospazi, ma $(1,0)+(0,1)=(1,1)$ non sta in nessuno dei due, quindi la loro unione non è chiusa per la somma. L'intersezione invece è sempre un sottospazio.

**Esercizio 17.** I vettori $(1,2,-1)$, $(0,1,1)$ e $(2,5,-1)$ sono linearmente indipendenti?

>[!success]- Soluzione
> No, perché $2\cdot(1,2,-1)+(0,1,1)=(2,5,-1)$. Con Gauss si troverebbe una variabile libera, oppure si vede che il determinante della matrice con i tre vettori in colonna è 0.

**Esercizio 18.** Tre vettori di $\mathbb R^2$:
- a. sono sempre linearmente dipendenti
- b. sono indipendenti se nessuno è multiplo di un altro
- c. sono indipendenti se nessuno è il vettore nullo

>[!success]- Soluzione
> La a. In uno spazio di dimensione 2 un insieme indipendente ha al massimo 2 vettori. Per esempio $(1,0),(0,1),(1,1)$ non sono multipli l'uno dell'altro, ma $(1,1)=(1,0)+(0,1)$.

**Esercizio 19.** Quale dimostrazione è corretta per "un insieme che contiene il vettore nullo è linearmente dipendente"?
- a. Il vettore nullo non ha direzione, quindi non può far parte di una base, quindi l'insieme è dipendente.
- b. Se $S=\{\vec0,\vec v_2,\dots,\vec v_k\}$, allora $1\cdot\vec0+0\cdot\vec v_2+\dots+0\cdot\vec v_k=\vec0$ è una combinazione lineare nulla con un coefficiente diverso da zero.
- c. Ogni combinazione lineare di vettori di $S$ contiene $\vec 0$, quindi vale sempre $\vec 0$.

>[!success]- Soluzione
> La b: per la definizione basta trovare una combinazione nulla con almeno un coefficiente diverso da zero.
> La a usa parole vaghe ("non ha direzione") al posto della definizione. La c è falsa: $0\cdot\vec0+1\cdot\vec v_2=\vec v_2$.

**Esercizio 20.** Quali sono le coordinate di $\vec w=(3,1)$ rispetto alla base $B=\langle(1,1),(1,-1)\rangle$?
- a. $(2,1)$
- b. $(3,1)$
- c. $(1,2)$

>[!success]- Soluzione
> La a. Da $a(1,1)+b(1,-1)=(3,1)$ viene $a+b=3$ e $a-b=1$, quindi $a=2$, $b=1$. Controllo: $2(1,1)+(1,-1)=(3,1)$.

**Esercizio 21.** $B$ è una base di $V$ e $\vec w\in V$. Quale affermazione è vera?
- a. $\vec w$ si scrive in un solo modo come combinazione dei vettori di $B$.
- b. $\vec w$ si scrive in infiniti modi come combinazione dei vettori di $B$.
- c. $\vec w$ si scrive come combinazione dei vettori di $B$ solo se non è il vettore nullo.

>[!success]- Soluzione
> La a. Che si possa scrivere viene dal fatto che $B$ genera $V$. Che il modo sia uno solo viene dall'indipendenza: due scritture diverse, sottratte, darebbero una combinazione nulla con coefficienti non tutti nulli. Il vettore nullo ha coordinate tutte zero.

**Esercizio 22.** Qual è la dimensione di $S=\{(x,y,z,w)\in\mathbb R^4\mid x+y=0,\ z=2w\}$?
- a. 1
- b. 2
- c. 3

>[!success]- Soluzione
> La b. $y$ e $w$ sono libere, $x=-y$ e $z=2w$, quindi $(x,y,z,w)=y(-1,1,0,0)+w(0,0,2,1)$. I due vettori sono indipendenti e formano una base. In generale: 4 incognite meno 2 equazioni indipendenti.

**Esercizio 23.** Qual è il rango di $\begin{pmatrix}1&2&3\\2&4&6\\1&0&1\end{pmatrix}$?
- a. 1
- b. 2
- c. 3

>[!success]- Soluzione
> La b. La seconda riga è il doppio della prima, mentre la terza non è multipla della prima. Con Gauss: $-2\rho_1+\rho_2$ dà una riga di zeri, $-\rho_1+\rho_3$ dà $(0,-2,-2)$, quindi restano due pivot.

**Esercizio 24.** $A$ è una matrice $5\times9$. Quale affermazione è sicuramente vera?
- a. Le righe sono linearmente dipendenti.
- b. Le colonne sono linearmente dipendenti.
- c. Il rango è 9.

>[!success]- Soluzione
> La b. Le colonne sono 9 vettori di $\mathbb R^5$, e in $\mathbb R^5$ non ci sono più di 5 vettori indipendenti. Il rango è al massimo 5, quindi la c è falsa; le righe sono 5 e possono essere indipendenti.

**Esercizio 25.** Quale dimostrazione è corretta per "se $U$ e $W$ sono sottospazi di $V$, allora $U+W$ è un sottospazio"?
- a. $U+W$ contiene $U$ e $W$, che sono sottospazi, quindi è un sottospazio.
- b. Presi $\vec u_1+\vec w_1$ e $\vec u_2+\vec w_2$ in $U+W$ e $\alpha,\beta\in\mathbb R$, la combinazione vale $(\alpha\vec u_1+\beta\vec u_2)+(\alpha\vec w_1+\beta\vec w_2)$, che è un vettore di $U$ più uno di $W$. Inoltre $\vec0=\vec0+\vec0\in U+W$.
- c. La somma di due vettori di $V$ sta in $V$, quindi $U+W$ è chiuso per la somma.

>[!success]- Soluzione
> La b, che usa il criterio dei sottospazi e il fatto che $U$ e $W$ sono chiusi per combinazioni lineari.
> La a non dimostra niente: anche $U\cup W$ contiene $U$ e $W$, e non è un sottospazio. La c fa vedere che la somma sta in $V$, non in $U+W$.

**Esercizio 26.** $W_1=\operatorname{span}\{(1,0,0),(0,1,0)\}$ e $W_2=\operatorname{span}\{(1,1,1)\}$. Allora:
- a. $\mathbb R^3=W_1\oplus W_2$
- b. $W_1+W_2=W_1$
- c. $W_1\cap W_2$ ha dimensione 1

>[!success]- Soluzione
> La a. $(1,1,1)$ non sta nel piano $z=0$, quindi $W_1\cap W_2=\{\vec0\}$, e $\dim(W_1+W_2)=2+1-0=3$. Equivalentemente, i tre vettori messi in colonna danno determinante 1, quindi formano una base di $\mathbb R^3$.

**Esercizio 27.** $U$ e $W$ sono sottospazi di $\mathbb R^4$ di dimensione 3. Cosa si può dire di $U\cap W$?
- a. È sempre $\{\vec0\}$.
- b. Ha dimensione almeno 2.
- c. Ha dimensione esattamente 3.

>[!success]- Soluzione
> La b. Per la formula di Grassmann $\dim(U\cap W)=3+3-\dim(U+W)$, e $\dim(U+W)\le4$, quindi $\dim(U\cap W)\ge2$. È 3 solo se $U=W$.

## Applicazioni lineari e matrici associate

**Esercizio 28.** Quale coppia di spazi non è isomorfa?
- a. $\mathcal P_3$ e $\mathbb R^4$
- b. $\mathcal M_{2\times3}$ e $\mathbb R^6$
- c. $\mathbb R^2$ e $\mathbb R^3$

>[!success]- Soluzione
> La c. Due spazi di dimensione finita sono isomorfi se e solo se hanno la stessa dimensione: $\mathcal P_3$ ha dimensione 4 come $\mathbb R^4$, $\mathcal M_{2\times3}$ ha dimensione 6 come $\mathbb R^6$. Invece $\mathbb R^2$ è isomorfo a ogni piano per l'origine di $\mathbb R^3$, anche se non è un suo sottospazio.

**Esercizio 29.** $h:\mathbb R^3\to\mathbb R^3$ è data da $h(\vec x)=H\vec x$ con $H=\begin{pmatrix}1&2&1\\0&1&1\\1&3&2\end{pmatrix}$. Trovare una base del nucleo e una dell'immagine, e controllare il teorema del rango.

>[!success]- Soluzione
> $-\rho_1+\rho_3$ dà $(0,1,1)$, poi $-\rho_2+\rho_3$ dà una riga di zeri, quindi il rango è 2.
> Nucleo: $y+z=0$ e $x+2y+z=0$, quindi $y=-z$ e $x=z$. Una base è $\{(1,-1,1)\}$ e la nullità è 1.
> Immagine: i pivot sono nelle colonne 1 e 2, quindi una base è $\{(1,0,1),(2,1,3)\}$.
> $2+1=3$, che è la dimensione di $\mathbb R^3$.

**Esercizio 30.** $T:V\to W$ è lineare e $\dim V=\dim W$. Quale affermazione è vera?
- a. Ogni $T$ suriettiva ha nucleo non banale.
- b. Ogni $T$ iniettiva è un isomorfismo.
- c. Ogni $T$ è suriettiva.

>[!success]- Soluzione
> La b: iniettiva vuol dire nullità 0, quindi rango uguale a $\dim V=\dim W$, quindi suriettiva. Vedi [[09 - Applicazioni lineari, nucleo e immagine]].

**Esercizio 31.** Quale di queste funzioni $\mathbb R^2\to\mathbb R^2$ è lineare?
- a. $f(x,y)=(x+1,y)$
- b. $f(x,y)=(xy,x)$
- c. $f(x,y)=(2x-y,3y)$

>[!success]- Soluzione
> La c, perché ogni componente è una combinazione lineare di $x$ e $y$.
> La a manda $\vec0$ in $(1,0)$, e un'applicazione lineare manda sempre $\vec0$ in $\vec0$. La b ha un prodotto tra variabili: $f(2,2)=(4,2)$ ma $2f(1,1)=(2,2)$.

**Esercizio 32.** $T:V\to W$ è lineare. Quale affermazione è vera?
- a. $\operatorname{Im}T$ è un sottospazio di $W$.
- b. $\operatorname{Im}T$ è un sottospazio di $V$.
- c. $\operatorname{Im}T$ contiene sempre un vettore non nullo.

>[!success]- Soluzione
> La a: l'immagine sta nel codominio, il nucleo nel dominio. La c è falsa per l'applicazione nulla, la cui immagine è $\{\vec0\}$.

**Esercizio 33.** $T:\mathbb R^5\to\mathbb R^3$ è lineare e suriettiva. Quanto vale $\dim\ker T$?
- a. 0
- b. 2
- c. 3

>[!success]- Soluzione
> La b. Suriettiva vuol dire rango 3, e per il teorema del rango $\dim\ker T=5-3=2$. In particolare $T$ non può essere iniettiva.

**Esercizio 34.** Quale affermazione su un'applicazione lineare $T$ è vera?
- a. $T$ è iniettiva se e solo se $\ker T=\{\vec0\}$.
- b. $T$ è iniettiva se e solo se $\operatorname{Im}T=\{\vec0\}$.
- c. $T$ è iniettiva se e solo se il dominio e il codominio hanno la stessa dimensione.

>[!success]- Soluzione
> La a. Se $T\vec u=T\vec v$ allora $T(\vec u-\vec v)=\vec0$, quindi $\vec u-\vec v\in\ker T$: se il nucleo è banale, $\vec u=\vec v$. La c è falsa, per esempio l'inclusione di $\mathbb R^2$ in $\mathbb R^3$ è iniettiva.

**Esercizio 35.** $\mathcal E$ è la base canonica di $\mathbb R^2$, $B=\left\langle\begin{pmatrix}1&0\\0&1\end{pmatrix},\begin{pmatrix}0&1\\1&0\end{pmatrix}\right\rangle$ e $M_{\mathcal E,B}(f)=\begin{pmatrix}1&-1\\2&0\end{pmatrix}$. Chi è $f$?
- a. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&-1\\-1&1\end{pmatrix}+b\begin{pmatrix}2&0\\0&2\end{pmatrix}$
- b. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&2\\2&1\end{pmatrix}+b\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$
- c. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&-1\\2&0\end{pmatrix}+b\begin{pmatrix}0&0\\1&1\end{pmatrix}$

>[!success]- Soluzione
> La b. La prima colonna dà $f(\vec e_1)=1\cdot\begin{pmatrix}1&0\\0&1\end{pmatrix}+2\cdot\begin{pmatrix}0&1\\1&0\end{pmatrix}=\begin{pmatrix}1&2\\2&1\end{pmatrix}$, la seconda $f(\vec e_2)=-1\cdot\begin{pmatrix}1&0\\0&1\end{pmatrix}=\begin{pmatrix}-1&0\\0&-1\end{pmatrix}$.
> La a legge la matrice per righe invece che per colonne.

**Esercizio 36.** Calcolare $M_{\mathcal E,D}(f)$ con $f\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}x+y\\2x\end{pmatrix}$ e $D=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}0\\2\end{pmatrix}\right\rangle$.

>[!success]- Soluzione
> $f(\vec e_1)=(1,2)=a(1,1)+b(0,2)$: $a=1$ e $1+2b=2$, quindi $b=\frac12$.
> $f(\vec e_2)=(1,0)$: $a=1$ e $1+2b=0$, quindi $b=-\frac12$.
> $$M_{\mathcal E,D}(f)=\begin{pmatrix}1&1\\\frac12&-\frac12\end{pmatrix}$$

**Esercizio 37.** $\mathcal E$ è la base canonica di $\mathbb R^2$, $B=\left\langle\begin{pmatrix}1&1\\0&0\end{pmatrix},\begin{pmatrix}0&0\\1&1\end{pmatrix}\right\rangle$ e $M_{\mathcal E,B}(f)=\begin{pmatrix}1&0\\2&-1\end{pmatrix}$. Chi è $f$?
- a. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&1\\0&0\end{pmatrix}+b\begin{pmatrix}2&2\\-1&-1\end{pmatrix}$
- b. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&1\\2&2\end{pmatrix}+b\begin{pmatrix}0&0\\-1&-1\end{pmatrix}$
- c. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}1&0\\2&-1\end{pmatrix}+b\begin{pmatrix}0&0\\1&1\end{pmatrix}$

>[!success]- Soluzione
> La b. Prima colonna: $f(\vec e_1)=1\cdot\begin{pmatrix}1&1\\0&0\end{pmatrix}+2\cdot\begin{pmatrix}0&0\\1&1\end{pmatrix}=\begin{pmatrix}1&1\\2&2\end{pmatrix}$. Seconda colonna: $f(\vec e_2)=0\cdot\begin{pmatrix}1&1\\0&0\end{pmatrix}-1\cdot\begin{pmatrix}0&0\\1&1\end{pmatrix}=\begin{pmatrix}0&0\\-1&-1\end{pmatrix}$.
> La a legge la matrice per righe. La c copia la matrice invece di usarla come coordinate.

**Esercizio 38.** $B=\left\langle\begin{pmatrix}0&1\\0&0\end{pmatrix},\begin{pmatrix}0&0\\1&0\end{pmatrix}\right\rangle$ e $M_{\mathcal E,B}(f)=\begin{pmatrix}2&-1\\0&4\end{pmatrix}$. Chi è $f$?
- a. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}0&2\\0&0\end{pmatrix}+b\begin{pmatrix}0&-1\\4&0\end{pmatrix}$
- b. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}0&2\\-1&0\end{pmatrix}+b\begin{pmatrix}0&0\\4&0\end{pmatrix}$
- c. $f\begin{pmatrix}a\\b\end{pmatrix}=a\begin{pmatrix}0&0\\2&0\end{pmatrix}+b\begin{pmatrix}0&4\\-1&0\end{pmatrix}$

>[!success]- Soluzione
> La a. $f(\vec e_1)=2\cdot\begin{pmatrix}0&1\\0&0\end{pmatrix}+0\cdot\begin{pmatrix}0&0\\1&0\end{pmatrix}$, $f(\vec e_2)=-1\cdot\begin{pmatrix}0&1\\0&0\end{pmatrix}+4\cdot\begin{pmatrix}0&0\\1&0\end{pmatrix}$.
> La b legge per righe, la c scambia i due vettori della base.

**Esercizio 39.** Calcolare $M_{\mathcal E,D}(f)$ con $D=\left\langle\begin{pmatrix}1\\2\end{pmatrix},\begin{pmatrix}0\\1\end{pmatrix}\right\rangle$ e $f\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}x+y\\3x\end{pmatrix}$.
- a. $\begin{pmatrix}1&1\\1&-2\end{pmatrix}$
- b. $\begin{pmatrix}1&1\\3&0\end{pmatrix}$
- c. $\begin{pmatrix}1&1\\-2&1\end{pmatrix}$

>[!success]- Soluzione
> La a. $f(\vec e_1)=(1,3)=a(1,2)+b(0,1)$: $a=1$, $b=3-2=1$. $f(\vec e_2)=(1,0)$: $a=1$, $b=0-2=-2$.
> La b è $M_{\mathcal E,\mathcal E}(f)$, cioè la matrice nella base canonica, che qui non è richiesta.

**Esercizio 40.** $f:U\to V$ e $g:V\to W$ sono lineari, con basi $B$, $C$, $D$. Qual è la matrice di $g\circ f$?
- a. $M_{B,D}(g\circ f)=M_{C,D}(g)\,M_{B,C}(f)$
- b. $M_{B,D}(g\circ f)=M_{B,C}(f)\,M_{C,D}(g)$
- c. $M_{B,D}(g\circ f)=M_{C,D}(g)+M_{B,C}(f)$

>[!success]- Soluzione
> La a. Si applica prima $f$, quindi la sua matrice sta a destra, vicino al vettore: $g(f(\vec v))$ corrisponde a $G(F\vec v)=(GF)\vec v$. Le basi "si incastrano": $C$ compare in mezzo a tutte e due.

**Esercizio 41.** Calcolare l'inversa di $A=\begin{pmatrix}1&0&1\\0&1&0\\1&0&2\end{pmatrix}$.

>[!success]- Soluzione
> Gauss-Jordan su $(A\mid I)$: $-\rho_1+\rho_3$ dà $(0,0,1\mid-1,0,1)$, poi $-\rho_3+\rho_1$ dà $(1,0,0\mid2,0,-1)$.
> $$A^{-1}=\begin{pmatrix}2&0&-1\\0&1&0\\-1&0&1\end{pmatrix}$$
>
> Controllo: la prima riga di $A$ per la prima colonna di $A^{-1}$ fa $2-1=1$, per la terza colonna $-1+1=0$.

## Cambi di base

**Esercizio 42.** Calcolare $M_{C,D}(\operatorname{id})$ con $C=\left\langle\begin{pmatrix}1\\2\end{pmatrix},\begin{pmatrix}3\\1\end{pmatrix}\right\rangle$ e $D=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}1\\-1\end{pmatrix}\right\rangle$.

>[!success]- Soluzione
> $[D]^{-1}=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}$, quindi
> $$M_{C,D}(\operatorname{id})=[D]^{-1}[C]=\frac12\begin{pmatrix}1&1\\1&-1\end{pmatrix}\begin{pmatrix}1&3\\2&1\end{pmatrix}=\begin{pmatrix}\frac32&2\\-\frac12&1\end{pmatrix}$$
>
> Controllo: $\frac32(1,1)-\frac12(1,-1)=(1,2)$ e $2(1,1)+(1,-1)=(3,1)$.

**Esercizio 43.** Calcolare $M_{C,D}(\operatorname{id})$ con $C=\left\langle\begin{pmatrix}1\\1\end{pmatrix},\begin{pmatrix}2\\3\end{pmatrix}\right\rangle$ e $D=\left\langle\begin{pmatrix}1\\0\end{pmatrix},\begin{pmatrix}1\\1\end{pmatrix}\right\rangle$.
- a. $\begin{pmatrix}0&-1\\1&3\end{pmatrix}$
- b. $\begin{pmatrix}3&1\\-1&0\end{pmatrix}$
- c. $\begin{pmatrix}0&1\\-1&3\end{pmatrix}$

>[!success]- Soluzione
> La a. Le colonne sono le coordinate dei vettori di $C$ rispetto a $D$: $(1,1)=0\cdot(1,0)+1\cdot(1,1)$ e $(2,3)=-1\cdot(1,0)+3\cdot(1,1)$.
> La b è $M_{D,C}(\operatorname{id})$, cioè l'inversa. La c è la trasposta.

**Esercizio 44.** Calcolare $M_{C,D}(\operatorname{id})$ con $C=\left\langle\begin{pmatrix}2\\1\end{pmatrix},\begin{pmatrix}1\\3\end{pmatrix}\right\rangle$ e $D=\left\langle\begin{pmatrix}1\\2\end{pmatrix},\begin{pmatrix}3\\1\end{pmatrix}\right\rangle$.
- a. $\begin{pmatrix}\frac15&\frac35\\\frac85&-\frac15\end{pmatrix}$
- b. $\begin{pmatrix}5&10\\5&5\end{pmatrix}$
- c. $\begin{pmatrix}\frac15&\frac85\\\frac35&-\frac15\end{pmatrix}$

>[!success]- Soluzione
> La c. $[D]^{-1}=-\frac15\begin{pmatrix}1&-3\\-2&1\end{pmatrix}$, e
> $$[D]^{-1}[C]=-\frac15\begin{pmatrix}1&-3\\-2&1\end{pmatrix}\begin{pmatrix}2&1\\1&3\end{pmatrix}=\begin{pmatrix}\frac15&\frac85\\\frac35&-\frac15\end{pmatrix}$$
>
> Controllo sulla prima colonna: $\frac15(1,2)+\frac35(3,1)=(2,1)$.
> La a è la trasposta, la b è $[D][C]$ senza l'inversa. Con frazioni come queste conviene controllare una colonna invece di rifare tutto il conto.

**Esercizio 45.** Quali sono le coordinate di $(5,1)$ rispetto a $D=\langle(1,1),(1,-1)\rangle$, cioè $M_{\mathcal E,D}(\operatorname{id})\begin{pmatrix}5\\1\end{pmatrix}$?

>[!success]- Soluzione
> $a+b=5$ e $a-b=1$, quindi $(3,2)$. Controllo: $3(1,1)+2(1,-1)=(5,1)$.

**Esercizio 46.** $f$ ha matrice $A$ nella base canonica di $\mathbb R^n$, e $P$ è la matrice con in colonna i vettori di una base $B$. Qual è $M_{B,B}(f)$?
- a. $P^{-1}AP$
- b. $PAP^{-1}$
- c. $P^TAP$

>[!success]- Soluzione
> La a. $P=M_{B,\mathcal E}(\operatorname{id})$ porta le coordinate in $B$ in coordinate canoniche, poi $A$ applica $f$, poi $P^{-1}$ riporta in coordinate rispetto a $B$. La c coincide con la a solo se $P$ è ortogonale.

**Esercizio 47.** $f\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}x+2y\\3y\end{pmatrix}$ e $B=\langle(1,0),(1,1)\rangle$. Calcolare $M_{B,B}(f)$.

>[!success]- Soluzione
> $A=\begin{pmatrix}1&2\\0&3\end{pmatrix}$, $P=\begin{pmatrix}1&1\\0&1\end{pmatrix}$, $P^{-1}=\begin{pmatrix}1&-1\\0&1\end{pmatrix}$.
> $$P^{-1}AP=\begin{pmatrix}1&-1\\0&1\end{pmatrix}\begin{pmatrix}1&3\\0&3\end{pmatrix}=\begin{pmatrix}1&0\\0&3\end{pmatrix}$$
>
> Viene diagonale perché $B$ è fatta di autovettori: $f(1,0)=(1,0)$ e $f(1,1)=(3,3)$.

**Esercizio 48.** Che relazione c'è tra $M_{C,D}(\operatorname{id})$ e $M_{D,C}(\operatorname{id})$?
- a. Sono una l'inversa dell'altra.
- b. Sono una la trasposta dell'altra.
- c. Sono uguali.

>[!success]- Soluzione
> La a. Il loro prodotto è $M_{C,C}(\operatorname{id})=I$, perché passare da $C$ a $D$ e poi tornare a $C$ non cambia niente.

## Proiezioni e Gram-Schmidt

**Esercizio 49.** Calcolare la proiezione ortogonale di $\vec v=(1,2)$ sulla retta generata da $\vec s=(1,1)$.

>[!success]- Soluzione
> $$\frac{\vec v\cdot\vec s}{\vec s\cdot\vec s}\,\vec s=\frac32(1,1)=\left(\tfrac32,\tfrac32\right)$$
>
> Controllo: $\vec v$ meno la proiezione fa $\left(-\frac12,\frac12\right)$, che è ortogonale a $(1,1)$.

**Esercizio 50.** Applicare Gram-Schmidt a $\langle(1,1,0),(1,0,1)\rangle$.

>[!success]- Soluzione
> $\vec k_1=(1,1,0)$. Poi
> $$\vec k_2=(1,0,1)-\frac{(1,0,1)\cdot(1,1,0)}{(1,1,0)\cdot(1,1,0)}(1,1,0)=(1,0,1)-\frac12(1,1,0)=\left(\tfrac12,-\tfrac12,1\right)$$
>
> Controllo: $\vec k_1\cdot\vec k_2=\frac12-\frac12=0$. Per una base ortonormale si divide per le norme, $\sqrt2$ e $\sqrt{3/2}$.

## Determinanti e inverse

**Esercizio 51.** Per quali $k$ la matrice $\begin{pmatrix}1&k\\k&4\end{pmatrix}$ è invertibile? Calcolare l'inversa per $k=1$.

>[!success]- Soluzione
> Il determinante è $4-k^2$, quindi è invertibile per $k\neq\pm2$.
> Per $k=1$ l'inversa è $\frac13\begin{pmatrix}4&-1\\-1&1\end{pmatrix}$.

**Esercizio 52.** Calcolare l'inversa di $\begin{pmatrix}3&1\\5&2\end{pmatrix}$.

>[!success]- Soluzione
> Il determinante è $6-5=1$. Per le $2\times2$ si scambiano gli elementi sulla diagonale, si cambia segno agli altri due e si divide per il determinante:
> $$\begin{pmatrix}2&-1\\-5&3\end{pmatrix}$$

**Esercizio 53.** Quanto vale $\det\begin{pmatrix}1&2&3\\2&4&1\\3&6&5\end{pmatrix}$?
- a. 0
- b. dipende dal fattore di proporzionalità
- c. il prodotto delle norme delle colonne

>[!success]- Soluzione
> 0. La seconda colonna è il doppio della prima, e visto che $\det A=\det A^T$ colonne proporzionali danno determinante nullo, come le righe.

**Esercizio 54.** Se in una matrice quadrata si scambiano due righe, il determinante:
- a. cambia segno
- b. non cambia
- c. diventa zero

>[!success]- Soluzione
> La a. Le altre due operazioni: moltiplicare una riga per $k$ moltiplica il determinante per $k$, sommare a una riga un multiplo di un'altra non lo cambia.

**Esercizio 55.** $A$ è $3\times3$ con $\det A=5$. Quanto vale $\det(2A)$?
- a. 10
- b. 30
- c. 40

>[!success]- Soluzione
> La c. $2A$ ha tutte e tre le righe moltiplicate per 2, quindi $\det(2A)=2^3\det A=40$. In generale $\det(kA)=k^n\det A$.

**Esercizio 56.** $A$ e $B$ sono $n\times n$ e $A$ è invertibile. Quale affermazione è vera?
- a. $\det(AB)=\det A\cdot\det B$ e $\det(A^{-1})=\frac1{\det A}$
- b. $\det(A+B)=\det A+\det B$
- c. $\det(AB)=\det A+\det B$

>[!success]- Soluzione
> La a. Il determinante non è lineare: con $A=B=I_2$ viene $\det(A+B)=4$ ma $\det A+\det B=2$.

**Esercizio 57.** Calcolare $\det\begin{pmatrix}2&0&1\\1&3&2\\1&1&2\end{pmatrix}$.

>[!success]- Soluzione
> Sviluppando lungo la prima riga, che ha uno zero:
> $$2\begin{vmatrix}3&2\\1&2\end{vmatrix}-0+1\begin{vmatrix}1&3\\1&1\end{vmatrix}=2\cdot4+(-2)=6$$

**Esercizio 58.** Per quali $x$ la matrice $\begin{pmatrix}1&1&1\\1&x&1\\1&1&x\end{pmatrix}$ è singolare?

>[!success]- Soluzione
> $-\rho_1+\rho_2$ e $-\rho_1+\rho_3$ danno una matrice triangolare con diagonale $1$, $x-1$, $x-1$, e queste operazioni non cambiano il determinante. Quindi $\det=(x-1)^2$, che è zero solo per $x=1$. Si vede anche senza conti: con $x=1$ le tre righe sono uguali.

**Esercizio 59.** $A$ è $n\times n$. Quale condizione non equivale a "$A$ è invertibile"?
- a. $\det A\neq0$
- b. $\operatorname{rk}A=n$
- c. Tutti gli elementi di $A$ sono diversi da zero.

>[!success]- Soluzione
> La c. $\begin{pmatrix}1&1\\1&1\end{pmatrix}$ ha tutti gli elementi non nulli ma determinante 0, mentre $I$ ha tanti zeri ed è invertibile. Equivalgono invece anche: $A\vec x=\vec0$ ha solo la soluzione nulla, le colonne sono indipendenti, 0 non è un autovalore.

**Esercizio 60.** Risolvere con la regola di Cramer $2x+y=5$, $x+3y=5$.

>[!success]- Soluzione
> $\det A=6-1=5$.
> $$x=\frac{\begin{vmatrix}5&1\\5&3\end{vmatrix}}{5}=\frac{10}{5}=2,\qquad y=\frac{\begin{vmatrix}2&5\\1&5\end{vmatrix}}{5}=\frac55=1$$

## Similitudine, autovalori, diagonalizzazione

**Esercizio 61.** Trovare gli autovalori di $A=\begin{pmatrix}1&-2\\1&3\end{pmatrix}$.

>[!success]- Soluzione
> $(1-\lambda)(3-\lambda)+2=\lambda^2-4\lambda+5=0$. Il discriminante è $16-20=-4$, quindi $\lambda=\frac{4\pm2i}{2}=2\pm i$. Con una matrice reale gli autovalori complessi arrivano sempre in coppie coniugate. Controllo: somma 4 come la traccia, prodotto $4+1=5$ come il determinante.

**Esercizio 62.** Diagonalizzare $A=\begin{pmatrix}4&1\\2&3\end{pmatrix}$ e calcolare $A^n$.

>[!success]- Soluzione
> $p(\lambda)=\lambda^2-7\lambda+10=(\lambda-2)(\lambda-5)$.
> Per $\lambda=5$: $A-5I=\begin{pmatrix}-1&1\\2&-2\end{pmatrix}$, autovettore $(1,1)$.
> Per $\lambda=2$: $A-2I=\begin{pmatrix}2&1\\2&1\end{pmatrix}$, autovettore $(1,-2)$.
>
> $P=\begin{pmatrix}1&1\\1&-2\end{pmatrix}$, $D=\begin{pmatrix}5&0\\0&2\end{pmatrix}$, $P^{-1}=\frac13\begin{pmatrix}2&1\\1&-1\end{pmatrix}$, quindi
> $$A^n=PD^nP^{-1}=\frac13\begin{pmatrix}2\cdot5^n+2^n&5^n-2^n\\2\cdot5^n-2\cdot2^n&5^n+2\cdot2^n\end{pmatrix}$$
>
> Con $n=1$ viene $\frac13\begin{pmatrix}12&3\\6&9\end{pmatrix}=A$.

**Esercizio 63.** Se $A$ è simile a $B$, cosa si può dire di $A^k$ e $B^k$ (con $k\ge1$ intero)?
- a. Sono simili.
- b. Non sono necessariamente simili.
- c. $A^k=B^k$.

>[!success]- Soluzione
> La a: se $B=PAP^{-1}$ allora $B^k=PA^kP^{-1}$. Vedi [[16 - Similitudine e diagonalizzazione]].

**Esercizio 64.** $\begin{pmatrix}1&2\\0&3\end{pmatrix}$ e $\begin{pmatrix}2&0\\0&2\end{pmatrix}$ sono simili?

>[!success]- Soluzione
> No. I determinanti sono 3 e 4, e basta questo (anche se le tracce sono uguali, tutte e due 4). In più $2I$ è simile solo a sé stessa.

**Esercizio 65.** $A$ è $3\times3$ e ha autovalori $1$, $2$ e $5$. Allora:
- a. $A$ è diagonalizzabile.
- b. $A$ non è necessariamente diagonalizzabile.
- c. $A$ non è invertibile.

>[!success]- Soluzione
> La a. Autovettori di autovalori distinti sono indipendenti, quindi ce ne sono 3 indipendenti, cioè una base di autovettori. È anche invertibile, perché 0 non è un autovalore ($\det A=1\cdot2\cdot5=10$).

**Esercizio 66.** Diagonalizzare $A=\begin{pmatrix}2&0&0\\0&1&1\\0&1&1\end{pmatrix}$.

>[!success]- Soluzione
> $p(\lambda)=(2-\lambda)\big[(1-\lambda)^2-1\big]=-\lambda(\lambda-2)^2$, quindi gli autovalori sono $0$ e $2$ (doppio).
> Per $\lambda=2$: $A-2I=\begin{pmatrix}0&0&0\\0&-1&1\\0&1&-1\end{pmatrix}$ ha rango 1, quindi la molteplicità geometrica è 2, uguale a quella algebrica. Autovettori $(1,0,0)$ e $(0,1,1)$.
> Per $\lambda=0$: autovettore $(0,1,-1)$.
>
> $P=\begin{pmatrix}1&0&0\\0&1&1\\0&1&-1\end{pmatrix}$, $D=\begin{pmatrix}2&0&0\\0&2&0\\0&0&0\end{pmatrix}$, con $A=PDP^{-1}$.

**Esercizio 67.** Calcolare $A^n$ per $A=\begin{pmatrix}1&1\\0&2\end{pmatrix}$.

>[!success]- Soluzione
> Autovalori 1 e 2 (è triangolare). Autovettori: $(1,0)$ per 1 e $(1,1)$ per 2.
> $$A^n=\begin{pmatrix}1&1\\0&1\end{pmatrix}\begin{pmatrix}1&0\\0&2^n\end{pmatrix}\begin{pmatrix}1&-1\\0&1\end{pmatrix}=\begin{pmatrix}1&2^n-1\\0&2^n\end{pmatrix}$$
>
> Con $n=1$ si ritrova $A$.

**Esercizio 68.** $A$ e $B$ sono simili. Cosa non hanno necessariamente in comune?
- a. Gli autovalori.
- b. Il determinante e la traccia.
- c. Gli autovettori.

>[!success]- Soluzione
> La c. Il polinomio caratteristico è lo stesso, quindi lo sono anche autovalori, traccia e determinante. Gli autovettori invece cambiano: se $B=P^{-1}AP$ e $A\vec v=\lambda\vec v$, l'autovettore di $B$ è $P^{-1}\vec v$.

**Esercizio 69.** Quale dimostrazione è corretta per "se $A$ è simile a $B$ e $A$ è invertibile, allora $B$ è invertibile"?
- a. $B=PAP^{-1}$, quindi $\det B=\det P\cdot\det A\cdot\frac1{\det P}=\det A\neq0$.
- b. Matrici simili sono uguali a meno di un cambio di base, quindi sono la stessa matrice e $B=A$ è invertibile.
- c. $A$ è invertibile, quindi anche $P$ lo è, quindi anche $B$.

>[!success]- Soluzione
> La a. La b è falsa: matrici simili rappresentano la stessa applicazione in basi diverse, ma non sono uguali. La c non usa nessuna proprietà di $A$: $P$ è invertibile per definizione di similitudine.

**Esercizio 70.** Trovare gli autovalori di $A=\begin{pmatrix}2&3\\1&4\end{pmatrix}$.
- a. Sono gli elementi sulla diagonale, 2 e 4.
- b. Soddisfano $\det(A-\lambda I)=(2-\lambda)(4-\lambda)-3=0$.
- c. $\lambda=2+3+1+4=10$.

>[!success]- Soluzione
> La b. Viene $\lambda^2-6\lambda+5=0$, cioè $\lambda=1$ e $\lambda=5$. Controllo: la somma è 6 come la traccia, il prodotto è 5 come il determinante.

**Esercizio 71.** $A=\begin{pmatrix}3&0&0\\0&3&1\\0&0&3\end{pmatrix}$ è diagonalizzabile?

>[!success]- Soluzione
> No. È triangolare, quindi ha solo l'autovalore 3, con molteplicità algebrica 3. $A-3I=\begin{pmatrix}0&0&0\\0&0&1\\0&0&0\end{pmatrix}$ ha rango 1, quindi la molteplicità geometrica è $3-1=2$, minore di 3.

**Esercizio 72.** Trovare gli autovalori di $A=\begin{pmatrix}1&2\\3&2\end{pmatrix}$.
- a. Sono gli elementi sulla diagonale, 1 e 2.
- b. Soddisfano $\det(A-\lambda I)=(1-\lambda)(2-\lambda)-6=0$.
- c. Sono gli elementi fuori dalla diagonale, 2 e 3.

>[!success]- Soluzione
> La b. Viene $\lambda^2-3\lambda-4=0$, cioè $\lambda=4$ e $\lambda=-1$. Controllo: somma 3 come la traccia, prodotto $-4$ come il determinante $2-6$.

**Esercizio 73.** La rotazione di $\frac\pi2$, $R=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$, ha autovalori reali?
- a. Sì, 1 e $-1$.
- b. No, sono $\pm i$.
- c. Sì, 0 con molteplicità 2.

>[!success]- Soluzione
> La b: $\lambda^2+1=0$. Si vede anche geometricamente: una rotazione di 90° non manda nessun vettore non nullo in un suo multiplo.

**Esercizio 74.** $A=\begin{pmatrix}2&5&-1\\0&-3&7\\0&0&4\end{pmatrix}$. Quali sono gli autovalori?
- a. $2,-3,4$
- b. $5,-1,7$
- c. Bisogna sviluppare un polinomio di terzo grado senza scorciatoie.

>[!success]- Soluzione
> La a. $A-\lambda I$ è triangolare, quindi il suo determinante è il prodotto della diagonale: $(2-\lambda)(-3-\lambda)(4-\lambda)$.

**Esercizio 75.** $\lambda$ è un autovalore di $A$ invertibile, con autovettore $\vec v$. Quale affermazione è vera?
- a. $\vec v$ è autovettore di $A^2$ con autovalore $\lambda^2$, e di $A^{-1}$ con autovalore $\frac1\lambda$.
- b. $\vec v$ è autovettore di $A^2$ con autovalore $2\lambda$.
- c. $A^{-1}$ ha gli stessi autovalori di $A$.

>[!success]- Soluzione
> La a. $A^2\vec v=A(\lambda\vec v)=\lambda^2\vec v$. Da $A\vec v=\lambda\vec v$, applicando $A^{-1}$ si ha $\vec v=\lambda A^{-1}\vec v$, e $\lambda\neq0$ perché $A$ è invertibile.

## Applicazioni

**Esercizio 76.** Nel sistema $\vec x(n+1)=A\vec x(n)$ con $A=\begin{pmatrix}0.5&0\\0&2\end{pmatrix}$ e $\vec x(0)=(4,1)$, quanto vale $\vec x(n)$ e cosa succede per $n$ grande?

>[!success]- Soluzione
> $\vec x(n)=A^n\vec x(0)=(4\cdot0.5^n,\ 2^n)$. La prima componente va a 0 perché $|0.5|<1$, la seconda cresce in modo esponenziale perché $|2|>1$.

**Esercizio 77.** Quale affermazione sulla matrice di adiacenza $A$ di un grafo non orientato è corretta?
- a. I suoi autovalori sono sempre distinti.
- b. I suoi autovalori sono tutti reali.
- c. I suoi autovalori sono tutti non negativi.

>[!success]- Soluzione
> La b, perché $A$ è reale e simmetrica. Il triangolo (tre vertici tutti collegati) ha autovalori $2,-1,-1$, che smentisce sia la a sia la c.

**Esercizio 78.** In $\vec x(n+1)=A\vec x(n)$, $A$ è diagonalizzabile con autovalori $0.9$ e $0.5$. Cosa succede per $n$ grande?
- a. $\vec x(n)\to\vec0$ per ogni $\vec x(0)$.
- b. $\vec x(n)$ cresce senza limite.
- c. $\vec x(n)$ resta uguale a $\vec x(0)$.

>[!success]- Soluzione
> La a. Scrivendo $\vec x(0)=c_1\vec v_1+c_2\vec v_2$ negli autovettori, $\vec x(n)=c_1\,0.9^n\vec v_1+c_2\,0.5^n\vec v_2$, e tutti e due i termini vanno a 0 perché gli autovalori hanno modulo minore di 1.

**Esercizio 79.** Come prima, ma con autovalori $1$ e $0.5$. Cosa succede?
- a. $\vec x(n)\to\vec0$.
- b. $\vec x(n)$ tende a $c_1\vec v_1$, la componente di $\vec x(0)$ lungo l'autovettore di 1.
- c. $\vec x(n)$ oscilla senza convergere.

>[!success]- Soluzione
> La b: $\vec x(n)=c_1\vec v_1+c_2\,0.5^n\vec v_2\to c_1\vec v_1$. È quello che succede nelle catene di Markov, che hanno sempre l'autovalore 1.

**Esercizio 80.** Quanto vale $J^n$ per il blocco di Jordan $J=\begin{pmatrix}2&1\\0&2\end{pmatrix}$?
- a. $\begin{pmatrix}2^n&1\\0&2^n\end{pmatrix}$
- b. $\begin{pmatrix}2^n&n\,2^{n-1}\\0&2^n\end{pmatrix}$
- c. $\begin{pmatrix}2^n&0\\0&2^n\end{pmatrix}$

>[!success]- Soluzione
> La b. Con $J=2I+N$ e $N^2=0$, $J^n=2^nI+n\,2^{n-1}N$. Per $n=5$ viene $\begin{pmatrix}32&80\\0&32\end{pmatrix}$. Il fattore $n$ è il "termine polinomiale" che la forma di Jordan aggiunge rispetto al caso diagonale.

**Esercizio 81.** $A$ è la matrice di adiacenza di un grafo. Cosa conta l'elemento $(A^k)_{ij}$?
- a. Il numero di cammini di lunghezza $k$ da $i$ a $j$.
- b. Il numero di vertici a distanza $k$ da $i$.
- c. La lunghezza del cammino più corto da $i$ a $j$.

>[!success]- Soluzione
> La a. Per il cammino $1-2-3$, $A=\begin{pmatrix}0&1&0\\1&0&1\\0&1&0\end{pmatrix}$ e $A^2=\begin{pmatrix}1&0&1\\0&2&0\\1&0&1\end{pmatrix}$: da 1 a 3 c'è un solo cammino di lunghezza 2 (passando per 2), e da 2 a 2 ce ne sono due (andata e ritorno verso 1 o verso 3). Gli autovalori di questa $A$ sono $0$ e $\pm\sqrt2$, reali come per ogni grafo non orientato.

**Esercizio 82.** Una matrice di Markov ha elementi non negativi e ogni colonna ha somma 1. Quale autovalore ha sempre?
- a. 0
- b. 1
- c. $-1$

>[!success]- Soluzione
> La b. La somma delle righe di $A-I$ è zero (ogni colonna di $A-I$ ha somma $1-1=0$), quindi le righe sono dipendenti e $\det(A-I)=0$.

---

[[19 - Formulario|← Formulario]] · [[Linear algebra|↑ Indice]]
