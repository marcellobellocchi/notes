---
title: 01 - Sistemi lineari e metodo di Gauss
tags:
  - algebra-lineare
  - sistemi-lineari
---
# Sistemi lineari e metodo di Gauss

Il primo capitolo del libro parte dai sistemi lineari, perché quasi tutto quello che viene dopo (spazi vettoriali, basi, applicazioni lineari) alla fine si riduce a risolvere un sistema. Il metodo per risolverli è quello di Gauss.

## Equazioni e sistemi lineari

>[!info]+ Definizione
> Una combinazione lineare delle variabili $x_1,\dots,x_n$ è un'espressione del tipo
> $$a_1x_1 + a_2x_2 + \dots + a_nx_n$$
>
> dove i numeri $a_1,\dots,a_n\in\mathbb R$ sono i coefficienti. Un'equazione lineare è un'equazione della forma
> $$a_1x_1 + a_2x_2 + \dots + a_nx_n = d$$
>
> dove $d\in\mathbb R$ è il termine noto (o costante).

Una n-tupla $(s_1,\dots,s_n)$ è una soluzione dell'equazione se, mettendo gli $s_i$ al posto delle $x_i$, l'uguaglianza è vera. Una n-tupla risolve un sistema se risolve tutte le equazioni del sistema allo stesso tempo.

In generale un sistema di $m$ equazioni in $n$ incognite si scrive così:
$$
\begin{cases}
a_{1,1}x_1 + a_{1,2}x_2 + \dots + a_{1,n}x_n = d_1\\
a_{2,1}x_1 + a_{2,2}x_2 + \dots + a_{2,n}x_n = d_2\\
\qquad\vdots\\
a_{m,1}x_1 + a_{m,2}x_2 + \dots + a_{m,n}x_n = d_m
\end{cases}
$$

Lineare vuol dire che le incognite compaiono solo alla prima potenza e non vengono moltiplicate tra loro: $3x-2y=1$ è lineare, mentre $xy=1$ o $x^2+y=0$ non lo sono.

## Il metodo di Gauss

Per risolvere un sistema lo si trasforma in uno più semplice, facendo attenzione a non cambiare le soluzioni. Le operazioni che si possono fare sono tre.

>[!tip]+ Teorema (metodo di Gauss)
> Se un sistema lineare viene trasformato in un altro con una di queste operazioni:
> 1. si scambiano due equazioni ($\rho_i\leftrightarrow\rho_j$)
> 2. si moltiplicano entrambi i lati di un'equazione per una costante diversa da zero ($k\rho_i$, con $k\neq0$)
> 3. si sostituisce un'equazione con la somma di sé stessa e di un multiplo di un'altra equazione ($k\rho_i+\rho_j$, con $i\neq j$)
>
> allora i due sistemi hanno lo stesso insieme di soluzioni.

Queste si chiamano operazioni elementari (o gaussiane): scambio, riscalamento e combinazione. $\rho_i$ (si legge "rho") indica la riga $i$; in $k\rho_i+\rho_j$ la riga che viene modificata è quella scritta per seconda.

>[!warning]+ Attenzione alle restrizioni
> Non si può moltiplicare una riga per 0, perché si perde un'equazione e le soluzioni possono cambiare. Per lo stesso motivo non si può sommare a una riga un multiplo di sé stessa: $-1\cdot\rho_i+\rho_i$ è come moltiplicarla per 0.
> Anche cose come $\rho_2:=\rho_1\cdot\rho_2$ (moltiplicare due righe tra loro) non sono operazioni elementari.
>
> All'esame è uscita proprio una domanda in cui bisognava riconoscere quale tra tre sequenze di passaggi era una riduzione valida: conviene controllare passaggio per passaggio che ognuno sia di uno dei tre tipi.

### Forma a scala

>[!info]+ Definizione
> In ogni riga, la prima variabile con coefficiente diverso da zero è la variabile principale (*leading variable*, o pivot). Un sistema è in forma a scala se ogni variabile principale sta a destra della variabile principale della riga sopra, e le righe fatte solo di zeri stanno in fondo.
>
> Le variabili che non sono principali si chiamano variabili libere.

L'idea del metodo è arrivare alla forma a scala e poi risolvere partendo dall'ultima equazione e risalendo (sostituzione all'indietro).

>[!example]+ Esempio (dal libro)
> $$
> \begin{cases} x + y + z = 9\\ 2x+4y-3z = 1\\ 3x+6y-5z=0\end{cases}
> \xrightarrow[-3\rho_1+\rho_3]{-2\rho_1+\rho_2}
> \begin{cases} x + y + z = 9\\ \phantom{x+{}}2y-5z = -17\\ \phantom{x+{}}3y-8z=-27\end{cases}
> \xrightarrow{-\frac32\rho_2+\rho_3}
> \begin{cases} x + y + z = 9\\ \phantom{x+{}}2y-5z = -17\\ \phantom{x+2y}-\frac12 z=-\frac32\end{cases}
> $$
> Dall'ultima equazione $z=3$, poi $2y=-17+15$ quindi $y=-1$, e infine $x=9+1-3=7$. La soluzione è $(7,-1,3)$.

### Notazione con le matrici

Scrivere ogni volta le $x$ e le $y$ è scomodo, quindi si usa la matrice completa del sistema: a sinistra della barra i coefficienti, a destra i termini noti.
$$
\begin{cases}
2x + y - z = 3 \\
x - 2y + 3z = 1 \\
3x + y + 2z = 7
\end{cases}
\quad\longrightarrow\quad
\left(\begin{array}{ccc|c}
2 & 1 & -1 & 3 \\
1 & -2 & 3 & 1 \\
3 & 1 & 2 & 7
\end{array}\right)
$$

>[!info]+ Definizione
> Una matrice $m\times n$ è una tabella di numeri con $m$ righe e $n$ colonne (si dicono sempre prima le righe). Il numero nella riga $i$ e nella colonna $j$ è l'elemento $a_{i,j}$. L'insieme delle matrici $m\times n$ si indica con $\mathcal M_{m\times n}$.
>
> Un vettore colonna (o semplicemente vettore) è una matrice con una sola colonna, un vettore riga una matrice con una sola riga. I suoi elementi si chiamano componenti, e il vettore con tutte le componenti uguali a zero è il vettore nullo $\vec 0$.

Somma e prodotto per uno scalare si fanno componente per componente:
$$
\vec u+\vec v=\begin{pmatrix}u_1+v_1\\ \vdots\\ u_n+v_n\end{pmatrix},\qquad
r\cdot\vec v=\begin{pmatrix}rv_1\\ \vdots\\ rv_n\end{pmatrix}
$$
e lo stesso vale per le matrici della stessa dimensione.

## Come sono fatte le soluzioni

Una volta arrivati alla forma a scala ci sono tre possibilità:
- compare un'equazione impossibile del tipo $0=c$ con $c\neq0$: il sistema non ha soluzioni
- non ci sono equazioni impossibili e nessuna variabile è libera: c'è una sola soluzione
- non ci sono equazioni impossibili e almeno una variabile è libera: ci sono infinite soluzioni

Quando ci sono variabili libere si usano come parametri, cioè si scrivono le variabili principali in funzione di quelle libere.

>[!example]+ Esempio con infinite soluzioni
> $$
> \begin{cases} x + y + z = 4\\ 2x+2y+3z = 11\end{cases}
> \xrightarrow{-2\rho_1+\rho_2}
> \begin{cases} x + y + z = 4\\ \phantom{x+y+{}}z = 3\end{cases}
> $$
> Si ha $z=3$, la $y$ è libera e $x=1-y$. Scritto con i vettori:
> $$
> \left\{ \begin{pmatrix}1\\0\\3\end{pmatrix} + y\begin{pmatrix}-1\\1\\0\end{pmatrix} \;\middle|\; y\in\mathbb R \right\}
> $$
> che geometricamente è una retta in $\mathbb R^3$.

>[!example]+ Esempio senza soluzioni
> $$
> \begin{cases} x + y = 1\\ 2x+2y = 3\end{cases}
> \xrightarrow{-2\rho_1+\rho_2}
> \begin{cases} x + y = 1\\ 0 = 1\end{cases}
> $$
> $0=1$ è falsa, quindi il sistema è impossibile (sono due rette parallele).

## Soluzione generale = particolare + omogenea

>[!info]+ Definizione
> Un'equazione lineare è omogenea se il termine noto è 0. Dato un sistema qualsiasi, il sistema omogeneo associato è quello che si ottiene mettendo 0 al posto di tutti i termini noti.

Un sistema omogeneo ha sempre almeno la soluzione $\vec 0$, quindi non è mai impossibile.

>[!tip]+ Teorema
> L'insieme delle soluzioni di un sistema lineare ha la forma
> $$
> \{\,\vec p + c_1\vec\beta_1 + \dots + c_k\vec\beta_k \mid c_1,\dots,c_k\in\mathbb R\,\}
> $$
> dove $\vec p$ è una qualsiasi soluzione particolare e il numero $k$ di vettori $\vec\beta_i$ è uguale al numero di variabili libere dopo la riduzione di Gauss.

Il libro lo divide in due lemmi:

>[!tip]+ Lemma 1
> Per ogni sistema omogeneo esistono dei vettori $\vec\beta_1,\dots,\vec\beta_k$ tali che le soluzioni sono tutte e sole le combinazioni $c_1\vec\beta_1+\dots+c_k\vec\beta_k$, dove $k$ è il numero di variabili libere.

>[!tip]+ Lemma 2
> Se $\vec p$ è una soluzione particolare di un sistema, allora le soluzioni del sistema sono esattamente i vettori $\vec p+\vec h$, dove $\vec h$ è una soluzione del sistema omogeneo associato.

>[!abstract]- Dimostrazione (Lemma 2)
> Se $\vec s$ è una soluzione, allora $\vec s-\vec p$ risolve l'omogeneo, perché in ogni equazione viene $d_i-d_i=0$. Viceversa, se $\vec h$ risolve l'omogeneo, sostituendo $\vec p+\vec h$ in ogni equazione viene $d_i+0=d_i$.

>[!example]+ Esempio
> $x+y+z=3$: una soluzione particolare è $(3,0,0)$, mentre $y$ e $z$ sono libere.
> $$
> \begin{pmatrix}x\\y\\z\end{pmatrix}
> =\underbrace{\begin{pmatrix}3\\0\\0\end{pmatrix}}_{\vec p}
> + s\underbrace{\begin{pmatrix}-1\\1\\0\end{pmatrix}}_{\vec\beta_1}
> + t\underbrace{\begin{pmatrix}-1\\0\\1\end{pmatrix}}_{\vec\beta_2},\qquad s,t\in\mathbb R
> $$

Una conseguenza è che un sistema lineare può avere nessuna soluzione, una sola, oppure infinite. Non può averne, per esempio, esattamente due.

### Matrici singolari e non singolari

>[!info]+ Definizione
> Una matrice quadrata è non singolare se è la matrice dei coefficienti di un sistema omogeneo che ha un'unica soluzione (quella nulla). Altrimenti, cioè se il sistema omogeneo ha infinite soluzioni, è singolare.

Se $A$ è non singolare, ogni sistema $A\vec x=\vec b$ ha una e una sola soluzione, qualunque sia $\vec b$. Se è singolare, a seconda di $\vec b$ il sistema ha nessuna soluzione oppure infinite. Più avanti si vede che essere non singolare equivale a un sacco di altre cose (rango massimo, colonne indipendenti, matrice invertibile, determinante diverso da zero...), sono tutte raccolte nella nota sul [[06 - Rango, spazio riga e spazio colonna|rango]].

## Forma a scala ridotta (Gauss-Jordan)

>[!info]+ Definizione
> Una matrice è in forma a scala ridotta se è a scala e in più ogni pivot vale 1 ed è l'unico elemento diverso da zero nella sua colonna.

La riduzione di Gauss-Jordan va avanti dopo la forma a scala: si dividono le righe per rendere i pivot uguali a 1 e si azzerano anche gli elementi sopra i pivot. Si fanno più conti, ma alla fine la soluzione si legge direttamente.

>[!example]+ Esempio
> $$
> \left(\begin{array}{cc|c}1&2&4\\3&4&10\end{array}\right)
> \xrightarrow{-3\rho_1+\rho_2}
> \left(\begin{array}{cc|c}1&2&4\\0&-2&-2\end{array}\right)
> \xrightarrow{-\frac12\rho_2}
> \left(\begin{array}{cc|c}1&2&4\\0&1&1\end{array}\right)
> \xrightarrow{-2\rho_2+\rho_1}
> \left(\begin{array}{cc|c}1&0&2\\0&1&1\end{array}\right)
> $$
> Quindi $x=2$ e $y=1$.

Con le variabili libere la lettura funziona così:
$$
\left(\begin{array}{cccc|c} 1 & 0 & 2 & 0 & 3\\ 0 & 1 & -1 & 0 & 4\\ 0&0&0&1&5 \end{array}\right)
\quad\Longrightarrow\quad
\begin{pmatrix}x_1\\x_2\\x_3\\x_4\end{pmatrix}=\begin{pmatrix}3\\4\\0\\5\end{pmatrix}+x_3\begin{pmatrix}-2\\1\\1\\0\end{pmatrix}
$$

### Matrici equivalenti per righe

Le operazioni elementari si possono sempre disfare (uno scambio con lo stesso scambio, $k\rho_i$ con $\frac1k\rho_i$, $k\rho_i+\rho_j$ con $-k\rho_i+\rho_j$), quindi "si riduce a" è una relazione di equivalenza tra matrici.

>[!info]+ Definizione
> Due matrici sono equivalenti per righe se si può passare dall'una all'altra con operazioni elementari.

>[!tip]+ Lemma della combinazione lineare
> Una combinazione lineare di combinazioni lineari è ancora una combinazione lineare. Di conseguenza, se una matrice si riduce a un'altra, ogni riga della seconda è combinazione lineare delle righe della prima.

>[!tip]+ Lemma
> In una matrice a scala nessuna riga non nulla è combinazione lineare delle altre righe non nulle.

>[!tip]+ Teorema
> Ogni matrice è equivalente per righe a una e una sola matrice in forma a scala ridotta.

Quindi due matrici sono equivalenti per righe se e solo se hanno la stessa forma ridotta, e qualunque strada si segua con Gauss si trovano sempre le stesse variabili libere. La forma a scala normale invece non è unica: due persone possono arrivare a matrici a scala diverse partendo dalla stessa.

## Problemi numerici: pivoting e arrotondamenti

Questo è un *Topic* del primo capitolo (*Accuracy of Computations*), ma all'esame ci sono state domande teoriche su questo.

Un computer lavora in virgola mobile, cioè tiene solo un numero limitato di cifre significative. Ogni operazione introduce un piccolo errore di arrotondamento, e durante l'eliminazione questi errori si accumulano.

>[!example]+ Sistema quasi singolare
> $$\begin{cases} x + 2y = 3\\ 1.00000001\,x + 2y = 3.00000001\end{cases}$$
>
> La soluzione è $(1,1)$, ma un computer con 8 cifre significative legge la seconda equazione come $1.0000000x+2y=3.0000000$ e conclude che il sistema è singolare. In più, cambiando $3.00000001$ in $3.00000003$ la soluzione diventa $(3,0)$: le due rette sono quasi uguali e basta pochissimo per spostare l'intersezione.

Un problema in cui piccole variazioni dei dati producono grandi variazioni della soluzione si dice mal condizionato (*ill-conditioned*). Il numero di condizionamento misura proprio di quanto può venire amplificato un errore nei dati. In un sistema mal condizionato gli errori di arrotondamento vengono amplificati.

Il secondo problema sono i pivot piccoli.

>[!example]+ Pivot piccolo (con 2 cifre significative)
> $$\begin{cases} 0.001x + y = 1\\ x - y = 0\end{cases}$$
>
> La soluzione vera è $x=y=\frac{1}{1.001}$, cioè quasi 1. Usando $0.001$ come pivot, $-1000\rho_1+\rho_2$ dà $-1001y=-1000$, che arrotondato diventa $-1000y=-1000$. Quindi $y=1$ e dalla prima equazione $x=0$, che è completamente sbagliato.
>
> Se invece si usa come pivot l'1 della seconda equazione e si fa $-0.001\rho_2+\rho_1$, viene $1.001y=1$, cioè $y=1$, e poi $x=1$, che va bene.

>[!info]+ Pivoting parziale
> A ogni passo si guarda la colonna corrente, dal pivot in giù, si prende l'elemento con valore assoluto più grande e si scambia la sua riga con quella corrente. Poi si elimina come al solito. Una variante ancora migliore è il pivoting parziale scalato.

>[!example]+ Riconoscere il pivoting parziale
> $$
> \begin{pmatrix}1&4\\3&2\end{pmatrix}
> \xrightarrow{\rho_1\leftrightarrow\rho_2}
> \begin{pmatrix}3&2\\1&4\end{pmatrix}
> \xrightarrow{-\frac13\rho_1+\rho_2}
> \begin{pmatrix}3&2\\0&\frac{10}{3}\end{pmatrix}
> $$
> Nella prima colonna $|3|>|1|$, quindi prima si porta su la riga con il 3. Se si usa direttamente l'1 come pivot i conti sono giusti, ma non è pivoting parziale.

Le affermazioni da ricordare, perché le domande d'esame girano intorno a queste:
- Gauss senza pivoting può essere numericamente instabile per certe matrici.
- Gli errori di arrotondamento si accumulano a ogni passo (non solo alla fine) e vengono amplificati se la matrice è mal condizionata.
- Il pivoting parziale riduce gli errori ma non li elimina, quindi non dà soluzioni esatte.
- Usare la doppia precisione (16 cifre) aiuta, ma lo stesso problema si ripresenta alla diciassettesima cifra.

>[!todo]+ Esercizi
> Gli esercizi 1–11 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - One.I.1: 1.17, 1.19, 1.21, 1.22, 1.24, 1.27, 1.32, 1.35
> - One.I.2: 2.15, 2.16, 2.17, 2.18, 2.21, 2.25, 2.27, 2.29
> - One.I.3: 3.15, 3.17, 3.18, 3.20, 3.21, 3.24
> - One.III.1: 1.8, 1.10, 1.12, 1.14, 1.15, 1.19
> - One.III.2: 2.11, 2.14, 2.20, 2.21, 2.22, 2.24
> - gli esercizi alla fine del Topic *Accuracy of Computations* (p. 75)

---

[[Linear algebra|↑ Indice]] · [[02 - Geometria dei vettori|Successivo: Geometria dei vettori →]]
