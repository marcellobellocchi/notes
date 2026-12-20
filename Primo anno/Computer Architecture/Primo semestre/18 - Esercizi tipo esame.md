---
title: 18 - Esercizi tipo esame
tags:
  - architettura
  - semestre-1
  - esercizi
---
# Esercizi tipo esame

I primi sei sono un esame completo, con gli stessi tipi di esercizio e gli stessi punteggi dell'appello di gennaio 2026 (2 ore e mezza, senza calcolatrice). Gli altri coprono gli argomenti che a gennaio non sono usciti.

## Simulazione

### Esercizio 1 (7 punti)

Progettare un circuito sequenziale con due ingressi $x_1,x_0$, che codificano i caratteri A, B, C come in tabella. Il circuito ha due uscite: $z_1=1$ quando riceve la sequenza CAB, $z_0=1$ quando riceve la sequenza BB. Le sovrapposizioni sono ammesse. Disegnare il diagramma della FSM, scrivere la tabella di transizione e realizzare il circuito con una ROM.

| $x_1x_0$ | carattere |
|---|---|
| 00 | A |
| 01 | B |
| 1- | C |

Dire anche lo stato di reset e lo stato dopo le sequenze C, CC, CCA, CCAB, CCABB, CCABBA, CCABBAC.

>[!success]- Soluzione
> Stati: R (reset), C e CA (inizi di CAB), B (inizio di BB).
>
> Transizioni (Mealy, uscite $z_1z_0$):
> - R: A → R, B → B, C → C
> - C: A → CA, B → B, C → C
> - CA: A → R ("CAA" non ha suffissi utili), B → B con $z_1=1$ ("CAB" riconosciuta, e "B" è prefisso di BB), C → C
> - B: A → R, B → B con $z_0=1$ ("BB" riconosciuta, e "B" resta prefisso), C → C
>
> Le altre uscite sono 00.
>
> ```mermaid
> stateDiagram-v2
>     direction LR
>     [*] --> R
>     R --> R : A/00
>     R --> B : B/00
>     R --> C : C/00
>     C --> CA : A/00
>     C --> B : B/00
>     C --> C : C/00
>     CA --> R : A/00
>     CA --> B : B/10
>     CA --> C : C/00
>     B --> R : A/00
>     B --> B : B/01
>     B --> C : C/00
> ```
>
> Reset R; dopo C: C; CC: C; CCA: CA; CCAB: B (con $z_1=1$); CCABB: B (con $z_0=1$); CCABBA: R; CCABBAC: C.
>
> Codifica: R = 00, C = 01, CA = 10, B = 11.
>
> ROM: indirizzo $S_1S_0x_1x_0$, dato $S'_1S'_0z_1z_0$. La C occupa due righe (10 e 11).
>
> | Stato | $S_1S_0x_1x_0$ | $S'_1S'_0z_1z_0$ |
> |---|---|---|
> | R, A | 0000 | 0000 |
> | R, B | 0001 | 1100 |
> | R, C | 0010 / 0011 | 0100 |
> | C, A | 0100 | 1000 |
> | C, B | 0101 | 1100 |
> | C, C | 0110 / 0111 | 0100 |
> | CA, A | 1000 | 0000 |
> | CA, B | 1001 | 1110 |
> | CA, C | 1010 / 1011 | 0100 |
> | B, A | 1100 | 0000 |
> | B, B | 1101 | 1101 |
> | B, C | 1110 / 1111 | 0100 |
>
> Circuito: ROM da 16 parole di 4 bit, un decoder 4:16 sull'indirizzo $S_1S_0x_1x_0$, quattro bitline $S'_1,S'_0,z_1,z_0$,, un punto per ogni 1. $S'_1S'_0$ vanno in un registro da 2 bit con reset, che riporta $S_1S_0$ sull'indirizzo.

### Esercizio 2 (4 punti)

Progettare un controllore per una ventola. L'ingresso è la temperatura $T=t_3t_2t_1t_0$, un numero in complemento a due su 4 bit. L'uscita $Y=y_1y_0$ vale:
- OFF (00) se $T<-2$
- LOW (01) se $-2\le T\le1$
- HIGH (10) se $2\le T\le5$
- TURBO (11) se $T>5$

Scrivere la tabella di verità e le forme SOP e POS minime.

>[!success]- Soluzione
> Tabella (in complemento a due $1000=-8$, ..., $1111=-1$):
>
> | $t_3t_2t_1t_0$ | $T$ | $y_1y_0$ | | $t_3t_2t_1t_0$ | $T$ | $y_1y_0$ |
> |---|---|---|---|---|---|---|
> | 0000 | 0 | 01 | | 1000 | −8 | 00 |
> | 0001 | 1 | 01 | | 1001 | −7 | 00 |
> | 0010 | 2 | 10 | | 1010 | −6 | 00 |
> | 0011 | 3 | 10 | | 1011 | −5 | 00 |
> | 0100 | 4 | 10 | | 1100 | −4 | 00 |
> | 0101 | 5 | 10 | | 1101 | −3 | 00 |
> | 0110 | 6 | 11 | | 1110 | −2 | 01 |
> | 0111 | 7 | 11 | | 1111 | −1 | 01 |
>
> $y_1$ vale 1 solo con $t_3=0$, tranne in 0000 e 0001. Nella K-map ($t_3t_2$ sulle colonne, $t_1t_0$ sulle righe) gli 1 sono le colonne 00 e 01 tranne le caselle 0000 e 0001.
> $$y_1=\overline{t_3}t_2+\overline{t_3}t_1\qquad\qquad y_1=\overline{t_3}(t_2+t_1)$$
>
> La POS si ottiene cerchiando gli 0: le colonne 11 e 10 danno $\overline{t_3}$, le caselle 0000 e 0001 (con 1000 e 1001) danno $t_2+t_1$.
>
> $y_0$ vale 1 in 0000, 0001, 0110, 0111, 1110, 1111.
> - 0000 e 0001: $\overline{t_3}\,\overline{t_2}\,\overline{t_1}$
> - 0110, 0111, 1110, 1111: $t_2t_1$
>
> $$y_0=\overline{t_3}\,\overline{t_2}\,\overline{t_1}+t_2t_1$$
>
> Cerchiando gli 0:
> $$y_0=(t_2+\overline{t_1})(\overline{t_2}+t_1)(\overline{t_3}+t_1)$$
>
> Controllo su 1101 ($-3$): $t_2=1$, $t_1=0$, quindi il secondo fattore vale 0 e $y_0=0$.

### Esercizio 3 (6 punti)

Un circuito sequenziale ha un ingresso $A$, tre flip-flop $S_2S_1S_0$ con reset a 000 e un'uscita $Q$. Leggendo lo schema si ottengono le equazioni
$$S'_2=A\oplus S_0\qquad S'_1=S_2\overline A\qquad S'_0=S_1A\qquad Q=S_0A$$

Scrivere la tabella dello stato successivo e il diagramma degli stati. È una Moore o una Mealy? Qual è la sequenza d'ingressi più corta che porta dal reset a uno stato con $S_0=1$?

(All'esame c'è il disegno del circuito e le equazioni vanno ricavate.)

>[!success]- Soluzione
> Stato $S_2S_1S_0$, uscita $Q$ tra parentesi:
>
> | Stato | $A=0$ | $A=1$ |
> |---|---|---|
> | 000 | 000 (0) | 100 (0) |
> | 001 | 100 (0) | 000 (1) |
> | 010 | 000 (0) | 101 (0) |
> | 011 | 100 (0) | 001 (1) |
> | 100 | 010 (0) | 100 (0) |
> | 101 | 110 (0) | 000 (1) |
> | 110 | 010 (0) | 101 (0) |
> | 111 | 110 (0) | 001 (1) |
>
> Da 000 si raggiungono solo 000, 100, 010, 101, 110; 001, 011 e 111 non vanno nel diagramma.
>
> ```mermaid
> stateDiagram-v2
>     direction LR
>     [*] --> S000
>     S000 --> S000 : 0/0
>     S000 --> S100 : 1/0
>     S100 --> S010 : 0/0
>     S100 --> S100 : 1/0
>     S010 --> S000 : 0/0
>     S010 --> S101 : 1/0
>     S101 --> S110 : 0/0
>     S101 --> S000 : 1/1
>     S110 --> S010 : 0/0
>     S110 --> S101 : 1/0
> ```
>
> È una Mealy, perché $Q$ dipende anche da $A$.
>
> Sequenza più corta, ragionando all'indietro: per avere $S_0=1$ serve $S_1=1$ e $A=1$ al ciclo prima; per avere $S_1=1$ serve $S_2=1$ e $A=0$; per avere $S_2=1$ partendo da 000 serve $A=1$. La sequenza è **101**: 000 → 100 → 010 → 101. Con due soli ingressi non si può, perché dopo due passi da 000 si arriva solo a 000, 100 o 010.

### Esercizio 4 (5 punti)

Un circuito ha ingressi $a,b,c,d$. Uno XOR calcola $s=b\oplus d$. Un mux 2:1 con selezione $s$ ha come ingressi $D_0=a\cdot c$ (un AND) e $D_1=\overline a+c$ (un OR con $a$ negato), e la sua uscita è $f$.
- Scrivere l'espressione booleana di $f$.
- Portarla in forma SOP minima con assiomi e teoremi dell'algebra booleana.
- Quanto vale $f$ per $(a,b,c,d)=0100$? E per $1101$?

>[!success]- Soluzione
> Il mux dà $f=\overline sD_0+sD_1$, quindi
> $$f=\overline{(b\oplus d)}\,ac+(b\oplus d)(\overline a+c)$$
>
> $$
> \begin{aligned}
> f&=(bd+\overline b\,\overline d)ac+(b\overline d+\overline bd)(\overline a+c) &&\text{XOR e XNOR}\\
> &=abcd+a\overline bc\overline d+\overline ab\overline d+bc\overline d+\overline a\,\overline bd+\overline bcd &&\text{T8}
> \end{aligned}
> $$
> Ora si spezzano $bc\overline d$ e $\overline bcd$ con $a+\overline a=1$:
> $$bc\overline d=abc\overline d+\overline abc\overline d\qquad\overline bcd=a\overline bcd+\overline a\,\overline bcd$$
>
> I quattro termini con $a$ e $c$ ($abcd$, $abc\overline d$, $a\overline bc\overline d$, $a\overline bcd$) coprono tutte le combinazioni di $b$ e $d$, quindi si combinano (T10 due volte) in $ac$. Restano $\overline ab\overline d+\overline abc\overline d$, che per copertura (T9') dà $\overline ab\overline d$, e $\overline a\,\overline bd+\overline a\,\overline bcd$, che dà $\overline a\,\overline bd$.
> $$f=ac+\overline ab\overline d+\overline a\,\overline bd$$
>
> Per $0100$: $\overline ab\overline d=1\cdot1\cdot1=1$, quindi $f=1$. Per $1101$: $c=0$ e $a=1$, tutti i termini sono 0, quindi $f=0$.
> Controllo sul circuito: per $0100$, $s=1\oplus0=1$, il mux sceglie $\overline a+c=1$. Per $1101$, $s=1\oplus1=0$, il mux sceglie $ac=0$.

### Esercizio 5 (4 punti)

Convertire $X=-13{,}75$ in IEEE 754 half precision e scriverlo in esadecimale. Poi interpretare $Y=$ `0x4A80` come numero half precision. Calcolare $Z=X+Y$ in half precision e scriverlo in esadecimale.

>[!success]- Soluzione
> Half precision: 1 bit di segno, 5 di esponente (bias 15), 10 di frazione.
>
> $X$: $13{,}75=1101{,}11_2=1{,}10111\cdot2^3$. $S=1$, $E=3+15=18=10010$, $F=1011100000$.
> $$X=1\,10010\,1011100000=1100\,1010\,1110\,0000=\texttt{0xCAE0}$$
>
> $Y$: `0x4A80` $=0100\,1010\,1000\,0000=0\,10010\,1010000000$. $E=18$, esponente vero $3$, mantissa $1{,}101$.
> $$Y=1{,}101\cdot2^3=1101_2=13$$
>
> $Z$: stesso esponente (3) e segni diversi, quindi si sottrae e si tiene il segno di $X$:
> $$1{,}10111-1{,}10100=0{,}00011$$
>
> $Z=-0{,}00011\cdot2^3=-1{,}1\cdot2^{-1}=-0{,}75$. $S=1$, $E=-1+15=14=01110$, $F=1000000000$.
> $$Z=1\,01110\,1000000000=1011\,1010\,0000\,0000=\texttt{0xBA00}$$
>
> Controllo: $-13{,}75+13=-0{,}75$.

### Esercizio 6 (4 punti)

Data $f=\overline{(a\overline b)\oplus(b+c)}+ac$, portarla in forma SOP canonica usando teoremi e assiomi dell'algebra booleana. Poi realizzare $f$ con sole porte NAND e NOT.

>[!success]- Soluzione
> Con $P=a\overline b$ e $Q=b+c$: $\overline{P\oplus Q}=PQ+\overline P\,\overline Q$.
> - $PQ=a\overline b(b+c)=a\overline bb+a\overline bc=a\overline bc$ (T8, T5, T1)
> - $\overline P=\overline a+b$ e $\overline Q=\overline b\,\overline c$ (De Morgan), quindi $\overline P\,\overline Q=(\overline a+b)\overline b\,\overline c=\overline a\,\overline b\,\overline c$ (T8, T5)
>
> $$f=a\overline bc+\overline a\,\overline b\,\overline c+ac=ac+\overline a\,\overline b\,\overline c$$
>
> ($a\overline bc$ è coperto da $ac$, T9'.) Questa è la forma minima.
>
> Per la canonica, in $ac$ manca $b$: $ac=ac(b+\overline b)=abc+a\overline bc$.
> $$f=\overline a\,\overline b\,\overline c+a\overline bc+abc=\Sigma(0,5,7)$$
>
> Con soli NAND, negando due volte e applicando De Morgan:
> $$f=\overline{\overline{ac}\cdot\overline{\overline a\,\overline b\,\overline c}}$$
>
> Servono tre NOT (per $\overline a,\overline b,\overline c$), un NAND a 2 ingressi ($a$, $c$), un NAND a 3 ingressi ($\overline a,\overline b,\overline c$) e un NAND finale a 2 ingressi. Se la domanda chiede di partire dalla forma canonica, il NAND finale ha 3 ingressi, uno per mintermine.

## Altri esercizi

**Esercizio 7 (numeri interi).** Dati $A=-24$ e $B=37$, scriverli in complemento a due e calcolare $A+B$ e $A-B$, controllando i risultati in base 10. Usare il numero minimo di bit che rende rappresentabili $A$, $B$, $A+B$ e $A-B$.

>[!success]- Soluzione
> $A+B=13$ e $A-B=-61$. Con 7 bit si va da $-64$ a $63$, con 6 solo da $-32$ a $31$: servono 7 bit.
> - $B=37=0100101$
> - $24=0011000$, quindi $A=-24=1100111+1=1101000$
> - $-B=1011010+1=1011011$
>
> $$A+B=1101000+0100101={\scriptstyle(1)}0001101=13$$
>
> $$A-B=1101000+1011011={\scriptstyle(1)}1000011=-64+3=-61$$
>
> Nella seconda somma gli addendi sono negativi e il risultato è negativo: niente overflow.

**Esercizio 8 (virgola fissa).** Scrivere $-5{,}25$ con 4 bit interi e 4 frazionari, in modulo e segno e in complemento a due, in esadecimale.

>[!success]- Soluzione
> $5{,}25=0101{,}0100$.
> - modulo e segno: $1101{,}0100=$ `0xD4`
> - complemento a due: $1010{,}1011+0{,}0001=1010{,}1100=$ `0xAC`
>
> Controllo: $-8+2+0{,}5+0{,}25=-5{,}25$.

**Esercizio 9 (K-map a 4 variabili).** Data $f(A,B,C,D)=\Sigma(0,1,2,5,8,9,10)$, trovare la SOP e la POS minime.

>[!success]- Soluzione
> $$
> \begin{array}{c|cccc}
> CD\backslash AB & 00 & 01 & 11 & 10\\\hline
> 00 & 1 & 0 & 0 & 1\\
> 01 & 1 & 1 & 0 & 1\\
> 11 & 0 & 0 & 0 & 0\\
> 10 & 1 & 0 & 0 & 1
> \end{array}
> $$
> SOP: $\overline B\,\overline C$ (0, 1, 8, 9), $\overline B\,\overline D$ (i quattro angoli), $\overline A\,\overline CD$ (1, 5).
> $$f=\overline B\,\overline C+\overline B\,\overline D+\overline A\,\overline CD$$
>
> POS: colonna 11 ($\overline A+\overline B$), riga 11 ($\overline C+\overline D$), colonne 01 e 11 nelle righe 00 e 10 ($\overline B+D$).
> $$f=(\overline A+\overline B)(\overline C+\overline D)(\overline B+D)$$

**Esercizio 10 (multiplexer).** Realizzare $f(A,B,C)=\Sigma(1,2,6,7)$ con un mux 4:1 (selezione $AB$) e poi con soli mux 2:1.

>[!success]- Soluzione
> Per ogni coppia $AB$: 00 → $C$, 01 → $\overline C$, 10 → 0, 11 → 1. Quindi $D_0=C$, $D_1=\overline C$, $D_2=0$, $D_3=1$.
> Con mux 2:1 (Shannon su $A$): $f(0,B,C)=B\oplus C$, cioè un mux con selezione $B$ e ingressi $C$, $\overline C$; $f(1,B,C)=B$. Un mux finale con selezione $A$ sceglie tra i due.

**Esercizio 11 (FSM sulle terne).** Un ingresso $x$, due uscite. Sia $s$ il numero formato dagli ultimi tre bit (il più recente è il meno significativo). $z_1=1$ se $s$ in complemento a due è negativo e dispari, $z_0=1$ se $s$ unsigned è multiplo di 3. Con sovrapposizioni; nei primi due cicli le uscite valgono 00. Esempio: $x=0101100111$ dà $z_1=0001000001$ e $z_0=0000110010$. (È l'esercizio delle slide 10.)

>[!success]- Soluzione
> $z_1=1$ per 101 e 111; $z_0=1$ per 000, 011, 110.
> Mealy con stati = ultimi due bit (S00, S01, S10, S11), più R, S?0, S?1 per i primi due bit. Da $Sab$ con ingresso $x$ si va in $Sbx$ con l'uscita della terna $abx$.
>
> | Stato | $x=0$ | $x=1$ |
> |---|---|---|
> | R | S?0 / 00 | S?1 / 00 |
> | S?0 | S00 / 00 | S01 / 00 |
> | S?1 | S10 / 00 | S11 / 00 |
> | S00 | S00 / 01 | S01 / 00 |
> | S01 | S10 / 00 | S11 / 01 |
> | S10 | S00 / 00 | S01 / 10 |
> | S11 | S10 / 01 | S11 / 10 |
>
> Sui quattro stati principali ($S_1S_0=ab$): $S'_1=S_0$, $S'_0=x$, $z_1=S_1x$, $z_0=\overline{S_1}\,\overline{S_0}\,\overline x+\overline{S_1}S_0x+S_1S_0\overline x$.

**Esercizio 12 (timing).** Flip-flop con $t_{pcq}=40$ ps, $t_{ccq}=25$ ps, $t_{setup}=30$ ps, $t_{hold}=20$ ps; porte con $t_{pd}=50$ ps e $t_{cd}=30$ ps. Il percorso più lento tra due registri ha 4 porte, il più veloce una.
(a) Frequenza massima? (b) Hold rispettato? (c) Rifare con uno skew di 40 ps.

>[!success]- Soluzione
> (a) $T_c\ge40+200+30=270$ ps, $f\le1000/270\approx3{,}70$ GHz.
> (b) $25+30=55>20$: sì.
> (c) $T_c\ge310$ ps, $f\le3{,}23$ GHz. Hold: $55>60$? No. Con un buffer sul percorso corto $25+60=85>60$, e la frequenza resta 3,23 GHz.

**Esercizio 13 (pipeline e memorie).**
(a) Un circuito con ritardo 12 ns viene diviso in 3 stadi da 3, 5 e 4 ns, e ogni registro aggiunge 0,5 ns. Latenza e throughput prima e dopo?
(b) Bit di indirizzo e byte di una memoria da 16 K parole di 32 bit?
(c) Che ROM serve per una funzione con 5 ingressi e 3 uscite?

>[!success]- Soluzione
> (a) Prima: 12 ns, circa 83 MHz. Dopo: $T_c=5{,}5$ ns, circa 182 MHz, latenza $3\cdot5{,}5=16{,}5$ ns.
> (b) $2^{14}$ parole, 14 bit di indirizzo; $2^{14}\cdot4$ byte $=64$ KB.
> (c) $2^5=32$ parole da 3 bit, 96 bit.

## Domande di ripasso

Per le eventuali domande chiuse.

**Domanda 1.** Quanto vale $10000000_2$ in complemento a due su 8 bit? (a) $-0$ (b) $-128$ (c) $128$

>[!success]- Soluzione
> (b). Il MSB pesa $-2^7$. $-0$ esiste solo in modulo e segno.

**Domanda 2.** In complemento a due c'è overflow quando: (a) c'è riporto in uscita (b) gli addendi hanno segno diverso (c) gli addendi hanno lo stesso segno e il risultato segno opposto

>[!success]- Soluzione
> (c). Con segni diversi l'overflow è impossibile.

**Domanda 3.** In IEEE 754 esponente tutto 0 e frazione diversa da 0 indica: (a) NaN (b) un denormale (c) zero

>[!success]- Soluzione
> (b), con valore $(-1)^S\cdot0{,}F\cdot2^{1-\text{bias}}$.

**Domanda 4.** Nella somma in virgola mobile: (a) è associativa (b) si sposta a destra la mantissa con l'esponente più piccolo (c) si sposta a sinistra quella con l'esponente più grande

>[!success]- Soluzione
> (b).

**Domanda 5.** Un latch D con $CLK=0$: (a) copia $D$ (b) tiene il valore (c) va nello stato non valido

>[!success]- Soluzione
> (b).

**Domanda 6.** Una FSM con 5 stati in codifica binaria: quanti flip-flop e quanti stati irraggiungibili? (a) 3 e 3 (b) 5 e 0 (c) 3 e 0

>[!success]- Soluzione
> (a). 3 bit danno 8 combinazioni, 3 non usate.

**Domanda 7.** Un circuito viola l'hold. Cosa lo risolve? (a) abbassare la frequenza (b) buffer sul percorso corto (c) flip-flop con setup più piccolo

>[!success]- Soluzione
> (b). Il vincolo di hold non contiene $T_c$.

**Domanda 8.** Quale memoria va rinfrescata? (a) SRAM (b) DRAM (c) ROM

>[!success]- Soluzione
> (b).

**Domanda 9.** Una ROM con 6 bit di indirizzo e parole da 4 bit realizza: (a) qualsiasi funzione con 6 ingressi e 4 uscite (b) con 4 ingressi e 6 uscite (c) solo SOP minime

>[!success]- Soluzione
> (a).

---

[[17 - Formulario|← Precedente]] · [[Computer Architecture|↑ Indice]]
