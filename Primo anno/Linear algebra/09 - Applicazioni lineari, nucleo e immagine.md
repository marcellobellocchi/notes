---
title: 09 - Applicazioni lineari, nucleo e immagine
tags:
  - algebra-lineare
  - applicazioni-lineari
---
# Applicazioni lineari, nucleo e immagine

Se dalla definizione di isomorfismo si toglie la richiesta che la funzione sia biunivoca, resta solo "rispetta le operazioni". Sono le applicazioni lineari, e sono l'argomento centrale di tutto il corso.

## Applicazioni lineari

>[!info]+ Definizione
> Una funzione $h:V\to W$ tra spazi vettoriali è un'applicazione lineare (o omomorfismo, *linear map*) se
> $$h(\vec v_1+\vec v_2)=h(\vec v_1)+h(\vec v_2)\qquad\text{e}\qquad h(r\vec v)=r\,h(\vec v)$$
>
> o, detto in una volta sola, $h(c_1\vec v_1+c_2\vec v_2)=c_1h(\vec v_1)+c_2h(\vec v_2)$.

Un'applicazione lineare da uno spazio in sé stesso, $t:V\to V$, si chiama trasformazione lineare.

Ogni applicazione lineare manda $\vec 0$ in $\vec 0$. È il modo più veloce per accorgersi che una funzione non è lineare: $h(x)=x+1$ non lo è perché $h(0)=1$.

>[!example]+ Esempi
> Sono lineari:
> - $h:\mathbb R^3\to\mathbb R^2$, $h(x,y,z)=(x+y,\ y+z)$
> - la derivata $\mathcal P_3\to\mathcal P_2$, $a+bx+cx^2+dx^3\mapsto b+2cx+3dx^2$
> - la trasposta $\mathcal M_{m\times n}\to\mathcal M_{n\times m}$
> - la proiezione $(x,y,z)\mapsto(x,y)$, la funzione nulla e l'identità
>
> Non sono lineari:
> - $(x,y)\mapsto(x+1,y)$, perché non manda lo zero nello zero
> - $(x,y)\mapsto(x^2,y)$, perché $h(2\cdot(1,0))=(4,0)$ mentre $2h(1,0)=(2,0)$
> - $(x,y)\mapsto xy$, e anche il determinante sulle matrici $2\times2$

>[!tip]+ Teorema
> Un'applicazione lineare è determinata da cosa fa su una base. Se $\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ è una base di $V$ e $\vec w_1,\dots,\vec w_n$ sono vettori qualsiasi di $W$ (anche ripetuti), esiste una e una sola applicazione lineare $h:V\to W$ con $h(\vec\beta_i)=\vec w_i$, ed è
> $$h(c_1\vec\beta_1+\dots+c_n\vec\beta_n)=c_1\vec w_1+\dots+c_n\vec w_n$$

Si dice che $h$ si ottiene estendendo per linearità.

>[!example]+ Esempio
> Se $h:\mathbb R^2\to\mathbb R^2$ è lineare con $h(\vec e_1)=(1,3)$ e $h(\vec e_2)=(2,-1)$, allora
> $$h(x,y)=x\,h(\vec e_1)+y\,h(\vec e_2)=(x+2y,\ 3x-y)$$

Le applicazioni lineari da $V$ a $W$ formano a loro volta uno spazio vettoriale, $\mathcal L(V,W)$, con $(h+g)(\vec v)=h(\vec v)+g(\vec v)$ e $(rh)(\vec v)=r\,h(\vec v)$. Anche la composizione di due applicazioni lineari è lineare.

## Immagine

>[!info]+ Definizione
> L'immagine (*range space*) di $h:V\to W$ è
> $$\mathcal R(h)=\{h(\vec v)\mid\vec v\in V\}$$
>
> È un sottospazio del codominio $W$, e la sua dimensione si chiama rango di $h$.

Si scrive anche $h(V)$ o $\operatorname{Im}h$. Più in generale l'immagine di un qualsiasi sottospazio del dominio è un sottospazio del codominio.

Per calcolarla: se $\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ è una base di $V$, l'immagine è generata da $h(\vec\beta_1),\dots,h(\vec\beta_n)$. Questi vettori però possono essere dipendenti, quindi poi bisogna ridurli a una base.

## Nucleo

>[!info]+ Definizione
> Il nucleo (*null space* o *kernel*) di $h:V\to W$ è l'insieme dei vettori che vanno in zero:
> $$\mathcal N(h)=\ker h=\{\vec v\in V\mid h(\vec v)=\vec 0\}$$
>
> È un sottospazio del dominio $V$, e la sua dimensione si chiama nullità di $h$.

![[Linear algebra - nucleo e immagine.svg]]

*Il nucleo sta nel dominio: sono i vettori che $h$ manda tutti in $\vec 0$. L'immagine sta nel codominio: sono i vettori che vengono effettivamente raggiunti.*

All'esame c'era questa domanda: dato $T:V\to W$ lineare, cosa è vero? Il nucleo è sempre un sottospazio di $V$, cioè del dominio, perché contiene vettori di partenza. Non è un sottospazio di $W$, e non deve per forza contenere vettori non nulli (se $T$ è iniettiva il nucleo è solo $\{\vec 0\}$).

Se $h(\vec x)=A\vec x$, il nucleo è l'insieme delle soluzioni di $A\vec x=\vec 0$ e l'immagine è lo spazio colonna di $A$. In questi termini la regola "generale = particolare + omogenea" del primo capitolo diventa: i vettori che vanno in $\vec w$ sono $\vec p+\ker h$, dove $\vec p$ è uno qualsiasi di loro.

## Teorema del rango

>[!tip]+ Teorema (rango più nullità)
> Per ogni applicazione lineare $h:V\to W$
> $$\operatorname{rank}(h)+\operatorname{nullity}(h)=\dim V$$
>
> cioè $\dim\mathcal R(h)+\dim\mathcal N(h)$ è uguale alla dimensione del dominio.

>[!example]+ Esempio
> $h:\mathbb R^3\to\mathbb R^2$, $h(x,y,z)=(x+y,\ y+z)$.
> Nucleo: $x+y=0$ e $y+z=0$, quindi $x=-y$ e $z=-y$, cioè i multipli di $(-1,1,-1)$. La nullità è 1.
> Immagine: è generata da $h(\vec e_1)=(1,0)$, $h(\vec e_2)=(1,1)$, $h(\vec e_3)=(0,1)$, quindi è tutto $\mathbb R^2$ e il rango è 2.
> Infatti $2+1=3$.

>[!example]+ Esempio
> La derivata $\mathcal P_3\to\mathcal P_2$ ha come nucleo i polinomi costanti (dimensione 1) e come immagine tutto $\mathcal P_2$ (dimensione 3), e $3+1=4=\dim\mathcal P_3$.

Una conseguenza è che il rango non può superare la dimensione del dominio, e la raggiunge solo se il nucleo è banale. Per esempio non esiste nessuna applicazione lineare suriettiva da $\mathbb R^2$ a $\mathbb R^3$.

Un'applicazione lineare manda insiemi dipendenti in insiemi dipendenti, mentre l'indipendenza si può perdere: la derivata manda $\{1,x,x^2,x^3\}$ in $\{0,1,2x,3x^2\}$.

## Applicazioni iniettive

>[!tip]+ Teorema
> Se $\dim V=n$ e $h:V\to W$ è lineare, sono equivalenti:
> 1. $h$ è iniettiva
> 2. $h$ ha un'inversa lineare dalla sua immagine al dominio
> 3. il nucleo è $\{\vec 0\}$, cioè la nullità è 0
> 4. il rango di $h$ è $n$
> 5. se $\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ è una base di $V$, allora $\langle h(\vec\beta_1),\dots,h(\vec\beta_n)\rangle$ è una base dell'immagine

Un'applicazione lineare iniettiva e suriettiva si dice non singolare, ed è esattamente un isomorfismo.

>[!tip]+ Corollario
> Se $\dim V=\dim W$ e $h:V\to W$ è lineare, allora $h$ è iniettiva se e solo se è suriettiva, e in quel caso è un isomorfismo.

>[!abstract]- Dimostrazione
> Iniettiva vuol dire nullità 0, che per il teorema del rango vuol dire rango uguale a $\dim V=\dim W$. Ma un sottospazio di $W$ con la stessa dimensione di $W$ è tutto $W$, quindi l'immagine è $W$ e la funzione è suriettiva. Lo stesso ragionamento funziona al contrario.

Anche su questo c'era una domanda d'esame: con $\dim V=\dim W$, ogni applicazione lineare iniettiva è automaticamente un isomorfismo. Le risposte sbagliate erano "ogni applicazione suriettiva ha nucleo non banale" (è il contrario) e "ogni applicazione lineare è suriettiva" (la funzione nulla non lo è).

Riassumendo con le dimensioni, per $h:V\to W$:
- se $\dim V<\dim W$, $h$ non può essere suriettiva
- se $\dim V>\dim W$, $h$ non può essere iniettiva
- se $\dim V=\dim W$, iniettiva e suriettiva sono la stessa cosa

>[!todo]+ Esercizi
> Gli esercizi 29–34 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Three.II.1: 1.18, 1.19, 1.20, 1.25, 1.26, 1.30, 1.31, 1.39
> - Three.II.2: 2.21, 2.23, 2.24, 2.25, 2.26, 2.30, 2.31, 2.35, 2.39

---

[[08 - Isomorfismi|← Precedente]] · [[Linear algebra|↑ Indice]] · [[10 - Matrici associate alle applicazioni lineari|Successivo: Matrici associate →]]
