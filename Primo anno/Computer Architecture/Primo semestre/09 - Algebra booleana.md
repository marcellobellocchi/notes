---
title: 09 - Algebra booleana
tags:
  - architettura
  - semestre-1
  - logica-combinatoria
---
# Algebra booleana

Le forme canoniche di [[08 - Porte logiche e forme canoniche]] funzionano sempre, ma di solito sono lunghe. Meno termini vuol dire meno porte, quindi un circuito più piccolo, più veloce, più economico e che consuma meno. L'algebra booleana dà le regole per semplificare.

È come l'algebra normale, ma più semplice perché le variabili valgono solo 0 o 1. Ogni regola ha una **duale**, che si ottiene scambiando AND con OR e 0 con 1.

## Assiomi

| | Assioma | Duale | Nome |
|---|---|---|---|
| A1 | $B=0$ se $B\neq1$ | $B=1$ se $B\neq0$ | campo binario |
| A2 | $\overline0=1$ | $\overline1=0$ | NOT |
| A3 | $0\cdot0=0$ | $1+1=1$ | AND/OR |
| A4 | $1\cdot1=1$ | $0+0=0$ | AND/OR |
| A5 | $0\cdot1=1\cdot0=0$ | $1+0=0+1=1$ | AND/OR |

## Teoremi di una variabile

| | Teorema | Duale | Nome |
|---|---|---|---|
| T1 | $B\cdot1=B$ | $B+0=B$ | identità |
| T2 | $B\cdot0=0$ | $B+1=1$ | elemento nullo |
| T3 | $B\cdot B=B$ | $B+B=B$ | idempotenza |
| T4 | $\overline{\overline B}=B$ | | involuzione |
| T5 | $B\cdot\overline B=0$ | $B+\overline B=1$ | complementi |

## Teoremi di più variabili

| | Teorema | Duale | Nome |
|---|---|---|---|
| T6 | $BC=CB$ | $B+C=C+B$ | commutativa |
| T7 | $(BC)D=B(CD)$ | $(B+C)+D=B+(C+D)$ | associativa |
| T8 | $B(C+D)=BC+BD$ | $B+CD=(B+C)(B+D)$ | distributiva |
| T9 | $B(B+C)=B$ | $B+BC=B$ | copertura (assorbimento) |
| T10 | $BC+B\overline C=B$ | $(B+C)(B+\overline C)=B$ | combinazione |
| T11 | $BC+\overline BD+CD=BC+\overline BD$ | $(B+C)(\overline B+D)(C+D)=(B+C)(\overline B+D)$ | consenso |
| T12 | $\overline{B_0B_1B_2\cdots}=\overline{B_0}+\overline{B_1}+\overline{B_2}+\dots$ | $\overline{B_0+B_1+B_2+\dots}=\overline{B_0}\,\overline{B_1}\,\overline{B_2}\cdots$ | De Morgan |

La duale della distributiva, T8', non vale nell'algebra normale: in booleana anche l'OR si distribuisce sull'AND, $B+CD=(B+C)(B+D)$. È la regola che serve di più per passare da SOP a POS.

Due conseguenze che si usano sempre:
- $B+\overline BC=B+C$ (da T8': $(B+\overline B)(B+C)=1\cdot(B+C)$)
- $B(\overline B+C)=BC$ (la duale)

## Come si dimostra un'uguaglianza

Ci sono due metodi, e all'esame possono chiedere tutti e due.

**Metodo 1, induzione perfetta** (o esaustione). Si scrive la tabella di verità dei due lati e si controlla che siano uguali in tutte le righe. Funziona sempre, perché le combinazioni di ingressi sono finite.

>[!example]+ Esempio
> T9, $B(B+C)=B$:
>
> | B | C | $B+C$ | $B(B+C)$ |
> |---|---|---|---|
> | 0 | 0 | 0 | 0 |
> | 0 | 1 | 1 | 0 |
> | 1 | 0 | 1 | 1 |
> | 1 | 1 | 1 | 1 |
>
> L'ultima colonna è uguale alla colonna $B$.

**Metodo 2, con assiomi e teoremi.** Si trasforma un lato fino a farlo diventare uguale all'altro, scrivendo a ogni passo la regola usata.

>[!example]+ Esempio
> T9 con i teoremi:
> $$
> \begin{aligned}
> B(B+C)&=BB+BC &&\text{T8 distributiva}\\
> &=B+BC &&\text{T3 idempotenza}\\
> &=B(1+C) &&\text{T8 distributiva}\\
> &=B\cdot1 &&\text{T2' elemento nullo}\\
> &=B &&\text{T1 identità}
> \end{aligned}
> $$

>[!example]+ Esempio
> T10: $BC+B\overline C=B(C+\overline C)=B\cdot1=B$ (T8, T5', T1).

>[!abstract]- Dimostrazione del consenso (T11)
> $$
> \begin{aligned}
> BC+\overline BD+CD&=BC+\overline BD+CD(B+\overline B) &&\text{T1, T5'}\\
> &=BC+\overline BD+BCD+\overline BCD &&\text{T8}\\
> &=BC(1+D)+\overline BD(1+C) &&\text{T8}\\
> &=BC+\overline BD &&\text{T2', T1}
> \end{aligned}
> $$
> $CD$ è già "coperto" da $BC$ quando $B=1$ e da $\overline BD$ quando $B=0$.

>[!abstract]- Dimostrazione di De Morgan (due variabili)
> Per induzione perfetta:
>
> | B | C | $\overline{BC}$ | $\overline B+\overline C$ | $\overline{B+C}$ | $\overline B\,\overline C$ |
> |---|---|---|---|---|---|
> | 0 | 0 | 1 | 1 | 1 | 1 |
> | 0 | 1 | 1 | 1 | 0 | 0 |
> | 1 | 0 | 1 | 1 | 0 | 0 |
> | 1 | 1 | 0 | 0 | 0 | 0 |
>
> L'esercizio 2.23 del libro chiede la stessa cosa con tre variabili: la tabella ha 8 righe.

## Semplificare

Una SOP è minima quando ha il minor numero possibile di implicanti, e ogni implicante ha il minor numero possibile di letterali. Le regole si possono applicare anche al contrario: a volte conviene "complicare" un'espressione (aggiungere un termine, moltiplicare per $B+\overline B$) per poter semplificare dopo.

>[!example]+ Esempio
> $$
> \begin{aligned}
> Y&=A(AB+ABC)\\
> &=A(AB(1+C)) &&\text{T8}\\
> &=A(AB) &&\text{T2', T1}\\
> &=(AA)B &&\text{T7}\\
> &=AB &&\text{T3}
> \end{aligned}
> $$

>[!example]+ Esempio
> $P\overline A+A=P+A$. Con T8': $A+P\overline A=(A+P)(A+\overline A)=(A+P)\cdot1=A+P$.

>[!example]+ Esempio
> $$
> \begin{aligned}
> Y&=\overline A\,\overline B\,\overline C+A\overline B\,\overline C+A\overline BC\\
> &=\overline B\,\overline C(\overline A+A)+A\overline BC &&\text{T8}\\
> &=\overline B\,\overline C+A\overline BC &&\text{T5', T1}\\
> &=\overline B(\overline C+AC) &&\text{T8}\\
> &=\overline B(\overline C+A) &&\text{perché } \overline C+CA=\overline C+A\\
> &=\overline B\,\overline C+A\overline B
> \end{aligned}
> $$

>[!example]+ Esempio
> Un trucco frequente è duplicare un termine con l'idempotenza ($X=X+X$) per usarlo due volte:
> $$
> \begin{aligned}
> Y&=A\overline BC+ABC+\overline ABC\\
> &=A\overline BC+ABC+ABC+\overline ABC &&\text{T3'}\\
> &=AC+BC &&\text{T10 due volte}
> \end{aligned}
> $$

### Da POS a SOP e viceversa

Da POS a SOP si moltiplica (T8), oppure si usa T8' al contrario se si riconosce la forma $(W+X)(W+Z)=W+XZ$:
$$(A+C+D+E)(A+B)=A+(C+D+E)B=A+BC+BD+BE$$

Da SOP a POS si usa T8' in avanti, $W+XZ=(W+X)(W+Z)$, più volte:
$$A+\overline BCDE=(A+\overline B)(A+C)(A+D)(A+E)$$

Un'espressione è in forma POS quando ogni somma contiene solo letterali: $(A+B)(C+D)(\overline E+F)$ sì, $(D+E)(\overline F+GH)$ no.

## De Morgan e bubble pushing

De Morgan dice che il complemento di un prodotto è la somma dei complementi, e viceversa. In termini di porte:
- un NAND è un OR con gli ingressi negati: $\overline{AB}=\overline A+\overline B$
- un NOR è un AND con gli ingressi negati: $\overline{A+B}=\overline A\,\overline B$

>[!example]+ Esempio
> $$
> \begin{aligned}
> Y&=\overline{(A+\overline BD)\,\overline C}\\
> &=\overline{A+\overline BD}+C &&\text{De Morgan e T4}\\
> &=\overline A\cdot\overline{\overline BD}+C &&\text{De Morgan}\\
> &=\overline A(B+\overline D)+C &&\text{De Morgan e T4}\\
> &=\overline AB+\overline A\,\overline D+C
> \end{aligned}
> $$

**Bubble pushing.** Il pallino (bubble) su un ingresso o su un'uscita è un NOT. Con De Morgan i pallini si possono spostare:
- spingendo un pallino dall'uscita indietro verso gli ingressi, la porta cambia (AND ↔ OR) e il pallino compare su tutti gli ingressi
- spingendo i pallini dagli ingressi in avanti, la porta cambia e il pallino va sull'uscita

Per leggere un circuito pieno di NAND e NOR: si parte dall'uscita e si va verso gli ingressi, ridisegnando le porte in modo che i pallini si cancellino a due a due (due NOT di fila si annullano).

>[!example]+ Esempio
> Due NAND che entrano in un terzo NAND. Il NAND finale si ridisegna come OR con gli ingressi negati, e quei pallini cancellano quelli in uscita dai primi due NAND:
> $$Y=\overline{\overline{AB}\cdot\overline{CD}}=AB+CD$$

## NAND e NOR sono universali

Con sole porte NAND (oppure sole NOR) si costruisce qualsiasi funzione:
- NOT: $\overline A=\overline{AA}$, un NAND con i due ingressi uniti
- AND: un NAND seguito da un NOT (fatto anche lui con un NAND)
- OR: $A+B=\overline{\overline A\,\overline B}$, un NAND con gli ingressi negati

In tecnologia CMOS i NAND e i NOR costano meno degli AND e degli OR, quindi si convertono i circuiti.

**SOP → NAND-NAND.** Una SOP a due livelli (AND poi OR) diventa una rete di soli NAND: si nega due volte e si applica De Morgan.
$$AB+CD=\overline{\overline{AB+CD}}=\overline{\overline{AB}\cdot\overline{CD}}$$

**POS → NOR-NOR.** Allo stesso modo:
$$(A+B+C)(\overline A+B+\overline C)=\overline{\overline{A+B+C}+\overline{\overline A+B+\overline C}}$$

NAND e NOR non sono associativi: $\overline{\overline{AB}\,C}\neq\overline{A\,\overline{BC}}$. Un NAND a tre ingressi non è uguale a due NAND a due ingressi in cascata.

## XOR

$$A\oplus B=\overline AB+A\overline B\qquad\qquad\overline{A\oplus B}=AB+\overline A\,\overline B$$

Quando in una semplificazione compare $AC+\overline A\,\overline C$, si può scrivere come $\overline{A\oplus C}$.

Lo stesso vale con espressioni intere al posto delle variabili:
$$P\oplus Q=\overline PQ+P\overline Q\qquad\qquad\overline{P\oplus Q}=PQ+\overline P\,\overline Q$$

e poi si calcolano $\overline P$ e $\overline Q$ con De Morgan.

## Dalla forma semplificata alla SOP canonica

Per passare da una SOP qualsiasi a quella canonica ([[08 - Porte logiche e forme canoniche]]), ogni implicante a cui manca una variabile $X$ si moltiplica per $(X+\overline X)=1$ e si distribuisce, poi si tolgono i doppioni (T3').

>[!example]+ Esempio
> $$
> \begin{aligned}
> f&=\overline{(a+\overline b)\oplus(bc)}+\overline ac\\
> &=(a+\overline b)bc+\overline{(a+\overline b)}\cdot\overline{bc}+\overline ac &&\overline{P\oplus Q}=PQ+\overline P\,\overline Q\\
> &=abc+\overline ab(\overline b+\overline c)+\overline ac &&\text{T8, T5, De Morgan}\\
> &=abc+\overline ab\overline c+\overline ac &&\text{T5, T1}
> \end{aligned}
> $$
> Per la forma canonica manca $b$ nell'ultimo termine: $\overline ac=\overline ac(b+\overline b)=\overline abc+\overline a\,\overline bc$.
> $$f=abc+\overline ab\overline c+\overline abc+\overline a\,\overline bc=\Sigma(1,2,3,7)$$
>
> La forma minima invece è $f=\overline ab+\overline ac+bc$.

>[!todo]+ Esercizi
> Dal libro (capitolo 2):
> - 2.13, 2.14 (semplificare con i teoremi)
> - 2.15, 2.16, 2.17, 2.18 (semplificare e disegnare il circuito)
> - 2.22, 2.23 (dimostrare per induzione perfetta)
> - 2.26, 2.27 (bubble pushing)
> - 2.9, 2.10, 2.11, 2.12 (circuiti solo con AND/OR/NOT o solo con NAND/NOR)
>
> Dal set *Ex 05* del prof:
> - semplificare $\overline ABC+\overline A$, $A\overline BC+ABC+\overline ABC$, $AB+BC+\overline B\,\overline D+A\overline C\,\overline D$, $(A+BC)(A+DE)$ (soluzioni: $\overline A$, $AC+BC$, $AB+BC+\overline B\,\overline D$, $A+BCDE$)
> - dimostrare che $A\overline BC+ABC+BC+AB\overline C=\overline ABC+A(B+C)$
>
> Dalle slide: semplificare $\overline ABC+\overline{B\overline C}+BC$ (viene $\overline B+C$) e $\overline{A+B+C}\,D+AD+B$ (viene $\overline CD+AD+B$).

---

[[08 - Porte logiche e forme canoniche|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[10 - Mappe di Karnaugh|Successivo: Mappe di Karnaugh →]]
