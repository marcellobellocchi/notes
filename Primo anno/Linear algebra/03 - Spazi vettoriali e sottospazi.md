---
title: 03 - Spazi vettoriali e sottospazi
tags:
  - algebra-lineare
  - spazi-vettoriali
---
# Spazi vettoriali e sottospazi

Un vettore non deve per forza essere una colonna di numeri. Anche i polinomi, le matrici o le funzioni si possono sommare e moltiplicare per un numero, e si comportano allo stesso modo. Uno spazio vettoriale è un qualsiasi insieme dove le combinazioni lineari hanno senso.

## Definizione

>[!info]+ Definizione
> Uno spazio vettoriale (sui reali) è un insieme $V$ con due operazioni, la somma $+$ e il prodotto per uno scalare $\cdot$, tali che per ogni $\vec v,\vec w,\vec u\in V$ e ogni $r,s\in\mathbb R$:
> 1. $\vec v+\vec w\in V$ (chiusura rispetto alla somma)
> 2. $\vec v+\vec w=\vec w+\vec v$
> 3. $(\vec v+\vec w)+\vec u=\vec v+(\vec w+\vec u)$
> 4. esiste un vettore nullo $\vec 0\in V$ tale che $\vec v+\vec 0=\vec v$ per ogni $\vec v$
> 5. ogni $\vec v$ ha un opposto $\vec w\in V$ tale che $\vec w+\vec v=\vec 0$
> 6. $r\cdot\vec v\in V$ (chiusura rispetto al prodotto per scalare)
> 7. $(r+s)\cdot\vec v = r\cdot\vec v+s\cdot\vec v$
> 8. $r\cdot(\vec v+\vec w)=r\cdot\vec v+r\cdot\vec w$
> 9. $(rs)\cdot\vec v = r\cdot(s\cdot\vec v)$
> 10. $1\cdot\vec v=\vec v$

Sono tutte proprietà già note dai numeri reali. Da queste seguono anche $0\cdot\vec v=\vec 0$, $r\cdot\vec 0=\vec 0$ e che l'opposto di $\vec v$ è $(-1)\cdot\vec v$, che si scrive $-\vec v$.

Uno spazio con un solo elemento si chiama banale (*trivial*): l'unico elemento deve essere $\vec 0$. Uno spazio vettoriale vuoto invece non esiste, perché la condizione 4 chiede che ci sia almeno il vettore nullo.

### Esempi

Gli spazi che si usano di più:
- $\mathbb R^n$, le colonne di $n$ numeri reali
- $\mathcal P_n$, i polinomi di grado al massimo $n$, cioè $a_0+a_1x+\dots+a_nx^n$
- $\mathcal M_{m\times n}$, le matrici $m\times n$
- lo spazio banale $\{\vec 0\}$
- l'insieme di tutti i polinomi, o di tutte le funzioni $\mathbb R\to\mathbb R$ (questi però non hanno dimensione finita, vedi [[05 - Basi e dimensione]])

In tutti i casi le operazioni sono quelle naturali: si somma componente per componente, coefficiente per coefficiente, elemento per elemento.

Qualche insieme che invece **non** è uno spazio vettoriale:
- $\{(x,y)\mid x+y=1\}$ non contiene $(0,0)$
- il primo quadrante $\{(x,y)\mid x,y\ge0\}$ non è chiuso per il prodotto: $-1\cdot(1,1)=(-1,-1)$ esce dall'insieme
- l'unione dei due assi $\{(x,y)\mid xy=0\}$ non è chiusa per la somma: $(1,0)+(0,1)=(1,1)$ non sta su nessun asse

Per dimostrare che qualcosa non è uno spazio vettoriale basta un controesempio a una sola condizione, e di solito è la mancanza dello zero o una chiusura che non funziona. Per dimostrare che lo è conviene quasi sempre usare il criterio dei sottospazi qui sotto.

## Sottospazi

>[!info]+ Definizione
> Un sottospazio di uno spazio vettoriale $V$ è un sottoinsieme di $V$ che è a sua volta uno spazio vettoriale con le stesse operazioni di $V$.

Non serve ricontrollare tutte e dieci le condizioni, perché commutatività, associatività e le altre vengono ereditate da $V$.

>[!tip]+ Lemma
> Un sottoinsieme non vuoto $S$ di uno spazio vettoriale è un sottospazio se e solo se è chiuso per combinazioni lineari, cioè se per ogni $\vec s_1,\vec s_2\in S$ e $r_1,r_2\in\mathbb R$
> $$r_1\vec s_1+r_2\vec s_2\in S$$

In pratica si controlla che:
1. $\vec 0\in S$ (se non c'è, non è un sottospazio)
2. la somma di due elementi di $S$ sta in $S$
3. un multiplo di un elemento di $S$ sta in $S$

>[!example]+ Esempio
> $P=\{(x,y,z)\in\mathbb R^3\mid x+y+z=0\}$. Lo zero ci sta. Se $(x_1,y_1,z_1)$ e $(x_2,y_2,z_2)$ stanno in $P$, allora
> $$(r_1x_1+r_2x_2)+(r_1y_1+r_2y_2)+(r_1z_1+r_2z_2)=r_1\cdot 0+r_2\cdot 0=0$$
>
> quindi anche la combinazione sta in $P$. È un sottospazio, e risolvendo l'equazione si vede che
> $$P=\left\{y\begin{pmatrix}-1\\1\\0\end{pmatrix}+z\begin{pmatrix}-1\\0\\1\end{pmatrix}\;\middle|\;y,z\in\mathbb R\right\}$$

Lo stesso ragionamento dice che le soluzioni di un sistema omogeneo formano sempre un sottospazio di $\mathbb R^n$. Le soluzioni di un sistema non omogeneo invece no, perché non contengono $\vec 0$.

Altri esempi:
- $\{p\in\mathcal P_2\mid p(1)=0\}$ è un sottospazio, perché $(r_1p+r_2q)(1)=r_1p(1)+r_2q(1)=0$
- le matrici $2\times2$ simmetriche formano un sottospazio di $\mathcal M_{2\times2}$
- le matrici $2\times2$ con determinante 0 **non** formano un sottospazio: $\begin{pmatrix}1&0\\0&0\end{pmatrix}+\begin{pmatrix}0&0\\0&1\end{pmatrix}=I$, che ha determinante 1

Ogni spazio ha almeno due sottospazi, quello banale $\{\vec 0\}$ e sé stesso (che si dice improprio); gli altri si dicono propri. In $\mathbb R^3$ i sottospazi sono: l'origine, le rette per l'origine, i piani per l'origine e tutto $\mathbb R^3$. Una retta o un piano che non passa per l'origine non è un sottospazio.

## Span

>[!info]+ Definizione
> Lo span (o spazio generato) di un sottoinsieme non vuoto $S$ è l'insieme di tutte le combinazioni lineari di vettori di $S$:
> $$[S]=\{\,c_1\vec s_1+\dots+c_n\vec s_n\mid c_i\in\mathbb R,\ \vec s_i\in S\,\}$$
>
> Per convenzione lo span dell'insieme vuoto è $\{\vec 0\}$.

Il libro usa le parentesi quadre, ma si trova anche $\operatorname{span}(S)$ o $\langle S\rangle$.

>[!tip]+ Lemma
> Lo span di qualsiasi sottoinsieme è un sottospazio. Anzi, è il sottospazio più piccolo che contiene $S$.

Se $[S]=V$ si dice che $S$ genera $V$.

Per capire se un vettore $\vec v$ sta nello span di certi vettori si imposta un sistema che ha come colonne quei vettori e come termine noto $\vec v$: il vettore sta nello span se e solo se il sistema ha soluzione.

>[!example]+ Esempio
> $(1,5)$ sta nello span di $(1,1)$ e $(1,-1)$? Cerco $c_1,c_2$ con $c_1+c_2=1$ e $c_1-c_2=5$: viene $c_1=3$, $c_2=-2$, quindi sì.

>[!example]+ Esempio
> Lo span di $(1,0,1)$ e $(0,1,1)$ contiene i vettori $(x,y,z)$ con $c_1=x$, $c_2=y$ e $z=c_1+c_2$, quindi è il piano $z=x+y$.

## Intersezione e unione di sottospazi

>[!tip]+ Proposizione
> Se $U$ e $W$ sono sottospazi di $V$, anche $U\cap W$ è un sottospazio di $V$.

>[!abstract]- Dimostrazione
> $\vec 0$ sta sia in $U$ sia in $W$, quindi sta in $U\cap W$. Siano $\vec x,\vec y\in U\cap W$. Stanno entrambi in $U$, che è un sottospazio, quindi $\vec x+\vec y\in U$; allo stesso modo $\vec x+\vec y\in W$. Allora $\vec x+\vec y\in U\cap W$. Lo stesso per i multipli: per ogni $\alpha$, $\alpha\vec x\in U$ e $\alpha\vec x\in W$, quindi $\alpha\vec x\in U\cap W$.

>[!warning]+ Dimostrazioni sbagliate
> Nell'esame di gennaio c'era una domanda proprio su questa proposizione, con tre "dimostrazioni" tra cui scegliere. Due erano sbagliate:
> - "gli elementi di $U\cap W$ stanno in $V$, in $V$ la somma è definita, quindi la somma resta in $V$": questo dimostra solo che la somma sta in $V$, non che sta in $U\cap W$
> - "è un sottospazio perché le intersezioni preservano la struttura": ripete la tesi senza dimostrare niente
>
> Quella giusta è quella che fa vedere che la somma (e il multiplo) stanno in tutti e due i sottospazi.

L'unione invece in generale non è un sottospazio: l'asse $x$ e l'asse $y$ lo sono, ma $(1,0)+(0,1)=(1,1)$ non sta nella loro unione. Il sottospazio più piccolo che li contiene tutti e due è la somma, vedi [[07 - Somma e somma diretta di sottospazi]].

>[!todo]+ Esercizi
> Gli esercizi 14–16 in [[20 - Esercizi tipo esame]].
>
> Dal libro, quelli segnati con la X. Sono più avanzati degli argomenti d'esame (molti sono dimostrazioni o sviluppi teorici) e servono per approfondire, dopo quelli della nota 20. Le soluzioni sono nel volume *Answers to Exercises*, che si scarica dal sito di Hefferon.
> - Two.I.1: 1.18, 1.19, 1.21, 1.22, 1.28, 1.29, 1.30, 1.37
> - Two.I.2: 2.20, 2.21, 2.23, 2.26, 2.27, 2.28, 2.30, 2.45

---

[[02 - Geometria dei vettori|← Precedente]] · [[Linear algebra|↑ Indice]] · [[04 - Indipendenza lineare|Successivo: Indipendenza lineare →]]
