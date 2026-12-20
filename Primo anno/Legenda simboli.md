---
title: Legenda simboli
tags:
  - legenda
---
# Legenda simboli

I simboli che si usano negli appunti, divisi per argomento, con un esempio di come si leggono.

## Logica

| Simbolo | Significato | Esempio |
|---|---|---|
| $\forall$ | per ogni | $\forall x\in\mathbb R,\ x^2\ge0$: per ogni $x$ reale, $x^2$ è maggiore o uguale a 0 |
| $\exists$ | esiste | $\exists x\in\mathbb R : x^2=2$: esiste un $x$ reale con $x^2=2$ |
| $\exists!$ | esiste un unico | $\exists!\,x : 2x=4$ |
| $\nexists$ | non esiste | $\nexists\,x\in\mathbb R : x^2=-1$ |
| $\land$ | e | $x>0\land x<1$ |
| $\lor$ | o (almeno uno dei due) | $x<0\lor x>1$ |
| $\lnot$ | non | $\lnot(x>0)$ vuol dire $x\le0$ |
| $\Rightarrow$ | implica, se ... allora | $x>2\Rightarrow x^2>4$ |
| $\iff$ | se e solo se | $x^2=0\iff x=0$ |
| $:=$ | è definito come | $f(x):=x^2+1$ |
| $\equiv$ | identicamente uguale | $f\equiv0$: $f$ vale 0 ovunque |
| $\blacksquare$ | fine della dimostrazione | |

## Insiemi

| Simbolo | Significato | Esempio |
|---|---|---|
| $\in$ | appartiene a | $2\in\mathbb N$ |
| $\notin$ | non appartiene a | $-1\notin\mathbb N$ |
| $\{\dots\mid\dots\}$ | l'insieme degli elementi tali che | $\{x\in\mathbb R\mid x>0\}$: i reali positivi |
| $\subseteq$ | è sottoinsieme di (anche uguale) | $\mathbb N\subseteq\mathbb Z$ |
| $\subset$ | è sottoinsieme proprio di | $\mathbb Q\subset\mathbb R$ |
| $\cup$ | unione | $A\cup B$: gli elementi che stanno in $A$ o in $B$ |
| $\cap$ | intersezione | $A\cap B$: gli elementi che stanno sia in $A$ sia in $B$ |
| $\setminus$ | differenza | $A\setminus B$: gli elementi di $A$ che non stanno in $B$ |
| $A^c$ | complementare | gli elementi che non stanno in $A$ |
| $\varnothing$ | insieme vuoto | $A\cap B=\varnothing$: $A$ e $B$ non hanno elementi in comune |
| $A\times B$ | prodotto cartesiano | le coppie $(a,b)$ con $a\in A$ e $b\in B$ |
| $\lvert A\rvert$ | numero di elementi (cardinalità) | $\lvert\{1,2,3\}\rvert=3$ |

## Insiemi numerici

| Simbolo | Significato |
|---|---|
| $\mathbb N$ | numeri naturali $0,1,2,\dots$ |
| $\mathbb Z$ | numeri interi $\dots,-1,0,1,\dots$ |
| $\mathbb Q$ | numeri razionali (frazioni) |
| $\mathbb R$ | numeri reali |
| $\mathbb C$ | numeri complessi |
| $\mathbb R^+$ | reali positivi |
| $\mathbb R^n$ | vettori con $n$ componenti reali |
| $[a,b]$, $(a,b)$ | intervallo chiuso (estremi compresi), aperto (estremi esclusi) |

## Confronti e ordinamento

| Simbolo | Significato |
|---|---|
| $=$, $\neq$ | uguale, diverso |
| $<$, $>$ | minore, maggiore |
| $\le$, $\ge$ | minore o uguale, maggiore o uguale |
| $\approx$ | circa uguale |
| $\max$, $\min$ | massimo e minimo (elementi che appartengono all'insieme) |
| $\sup$, $\inf$ | estremo superiore e inferiore (possono non appartenere all'insieme) |

## Funzioni e analisi

| Simbolo | Significato | Esempio |
|---|---|---|
| $f:A\to B$ | funzione da $A$ (dominio) a $B$ (codominio) | $f:\mathbb R\to\mathbb R$ |
| $x\mapsto f(x)$ | $x$ viene mandato in $f(x)$ | $x\mapsto x^2$ |
| $g\circ f$ | composizione: prima $f$, poi $g$ | $(g\circ f)(x)=g(f(x))$ |
| $f^{-1}$ | funzione inversa | |
| $\lvert x\rvert$ | valore assoluto | $\lvert-3\rvert=3$ |
| $\sum_{i=1}^n$ | sommatoria | $\sum_{i=1}^3 i=1+2+3$ |
| $\prod_{i=1}^n$ | produttoria | $\prod_{i=1}^3 i=1\cdot2\cdot3$ |
| $n!$ | fattoriale | $4!=24$ |
| $\lim_{x\to a}$ | limite per $x$ che tende ad $a$ | |
| $\to$ | tende a | $x\to+\infty$ |
| $f'$, $f''$ | derivata prima, seconda | |
| $o(x^n)$ | o piccolo: va a zero più in fretta di $x^n$ | usato negli sviluppi di Taylor |

## Algebra lineare

| Simbolo | Significato |
|---|---|
| $\vec v$, $\vec 0$ | vettore, vettore nullo |
| $\vec u\cdot\vec v$ | prodotto scalare |
| $\lvert\vec v\rvert$ | lunghezza (norma) di un vettore |
| $\rho_i$ | riga $i$ di una matrice |
| $[S]$ | span di $S$ |
| $\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ | base (l'ordine conta) |
| $\operatorname{Rep}_B(\vec v)$ | coordinate di $\vec v$ rispetto alla base $B$ |
| $M_{B,D}(f)$, $\operatorname{Rep}_{B,D}(f)$ | matrice di $f$ rispetto alle basi $B$ (dominio) e $D$ (codominio) |
| $\ker f$, $\mathcal N(f)$ | nucleo |
| $\operatorname{Im}f$, $\mathcal R(f)$ | immagine |
| $\operatorname{rk}A$ | rango |
| $A^T$, $A^{-1}$ | trasposta, inversa |
| $\det A$, $\lvert A\rvert$ | determinante |
| $\operatorname{tr}A$ | traccia |
| $V\cong W$ | spazi isomorfi |
| $U\oplus W$ | somma diretta |
| $\lambda$, $V_\lambda$ | autovalore, autospazio |

## Lettere greche più usate

| | | | | | |
|---|---|---|---|---|---|
| $\alpha$ alfa | $\beta$ beta | $\gamma$ gamma | $\delta$ delta | $\varepsilon$ epsilon | $\zeta$ zeta |
| $\theta$ theta | $\kappa$ kappa | $\lambda$ lambda | $\mu$ mu | $\pi$ pi | $\rho$ rho |
| $\sigma$ sigma | $\tau$ tau | $\varphi$ phi | $\psi$ psi | $\omega$ omega | $\Delta$ Delta |
