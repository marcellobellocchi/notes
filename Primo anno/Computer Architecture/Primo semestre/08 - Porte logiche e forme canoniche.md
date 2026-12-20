---
title: 08 - Porte logiche e forme canoniche
tags:
  - architettura
  - semestre-1
  - logica-combinatoria
---
# Porte logiche e forme canoniche

Da questa nota si passa dai numeri ai circuiti. Le porte logiche sono i circuiti più semplici: prendono uno o più bit in ingresso e ne calcolano uno in uscita.

## Notazione

- $\overline{A}$ (oppure $A'$) è il NOT di $A$, cioè il **complemento**
- $AB$ (oppure $A\cdot B$) è l'AND, detto anche **prodotto**
- $A+B$ è l'OR, detto anche **somma**
- $A\oplus B$ è lo XOR

>[!warning]+ Precedenza
> Prima il NOT, poi l'AND, poi l'OR. Quindi $Y=A+BC$ vuol dire $A+(BC)$, non $(A+B)C$.

## Le porte

![[Computer Architecture - porte logiche.svg]]

*I simboli delle porte. Il pallino sull'uscita indica la negazione.*

| A | B | AND | OR | XOR | NAND | NOR | XNOR |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

- **NOT**: inverte il bit. **BUF** (buffer): copia l'ingresso, a livello logico non fa niente ma serve per amplificare il segnale
- **AND**: 1 solo se tutti gli ingressi sono 1
- **OR**: 1 se almeno un ingresso è 1
- **XOR**: 1 se gli ingressi sono diversi
- **NAND, NOR, XNOR**: le negazioni di AND, OR, XOR

Le porte possono avere più di due ingressi. AND3 vale 1 solo per $111$, NOR3 solo per $000$. Lo XOR a più ingressi vale 1 quando il numero di ingressi a 1 è dispari: per questo si chiama anche porta di **parità**.

Con due ingressi esistono $2^4=16$ tabelle di verità diverse; con $N$ ingressi ne esistono $2^{2^N}$.

## Circuiti combinatori e sequenziali

Un circuito ha ingressi, uscite, una specifica funzionale (cosa calcola) e una specifica temporale (quanto ci mette). I fili si chiamano **nodi**, i blocchi **elementi**.

>[!info]+ Definizione
> - Un circuito **combinatorio** non ha memoria: le uscite dipendono solo dai valori attuali degli ingressi.
> - Un circuito **sequenziale** ha memoria: le uscite dipendono anche dai valori passati degli ingressi. Si vedono da [[12 - Latch e flip-flop]] in poi.

>[!tip]+ Regole di composizione dei circuiti combinatori
> Un circuito è sicuramente combinatorio se:
> - ogni elemento è combinatorio
> - ogni nodo è un ingresso del circuito oppure è collegato a esattamente un'uscita di un elemento
> - non ci sono cicli (percorsi che partono da un nodo e ci tornano)
>
> Sono condizioni sufficienti ma non necessarie: esistono circuiti con cicli che sono comunque combinatori (esercizio 2.20 del libro).

## Terminologia

- **letterale**: una variabile o il suo complemento ($A$, $\overline A$, $B$, ...)
- **implicante**: un prodotto di letterali ($ABC$, $A\overline C$, $B$)
- **mintermine**: un prodotto che contiene **tutte** le variabili, ognuna una volta ($\overline ABC$, $AB\overline C$)
- **maxtermine**: una somma che contiene tutte le variabili ($A+\overline B+C$)

## Somma di prodotti (SOP)

Ogni riga della tabella di verità ha un mintermine, che vale 1 solo in quella riga: la variabile compare normale se in quella riga vale 1, complementata se vale 0. I mintermini si numerano come le righe, $m_0,m_1,\dots$

>[!tip]+ Forma canonica SOP
> Una funzione è l'OR dei mintermini delle righe in cui vale 1. Si scrive anche con la $\Sigma$ e l'elenco delle righe.

>[!example]+ Esempio
> | A | B | Y | mintermine |
> |---|---|---|---|
> | 0 | 0 | 0 | $m_0=\overline A\,\overline B$ |
> | 0 | 1 | 1 | $m_1=\overline AB$ |
> | 1 | 0 | 0 | $m_2=A\overline B$ |
> | 1 | 1 | 1 | $m_3=AB$ |
>
> $$Y=\overline AB+AB=\Sigma(1,3)$$

## Prodotto di somme (POS)

È la versione duale. Ogni riga ha un maxtermine, che vale 0 solo in quella riga: qui la variabile compare normale se in quella riga vale **0**, complementata se vale 1.

>[!tip]+ Forma canonica POS
> Una funzione è l'AND dei maxtermini delle righe in cui vale 0. Si scrive con la $\Pi$.

>[!example]+ Esempio
> Stessa tabella di prima. Le righe a 0 sono la 0 ($A=0,B=0$) e la 2 ($A=1,B=0$):
> $$Y=(A+B)(\overline A+B)=\Pi(0,2)$$

Nei maxtermini i letterali sono "al contrario" rispetto ai mintermini. Riga $A=1,B=0$: il mintermine è $A\overline B$, il maxtermine è $\overline A+B$.

SOP e POS descrivono la stessa funzione. La SOP è più corta quando la funzione vale 1 in poche righe, la POS quando vale 0 in poche righe.

>[!example]+ Esempio
> Vado a pranzo in mensa ($E=1$) a meno che sia chiusa ($O=0$) o che ci siano solo corndog ($C=1$).
>
> | O | C | E |
> |---|---|---|
> | 0 | 0 | 0 |
> | 0 | 1 | 0 |
> | 1 | 0 | 1 |
> | 1 | 1 | 0 |
>
> - SOP: $E=O\overline C=\Sigma(2)$, un solo termine
> - POS: $E=(O+C)(O+\overline C)(\overline O+\overline C)=\Pi(0,1,3)$
>
> Qui la SOP è molto più corta perché c'è un solo 1.

>[!todo]+ Esercizi
> Dal libro (capitolo 1 e 2):
> - 1.71, 1.72, 1.73, 1.76, 1.77 (porte e tabelle di verità)
> - 2.1, 2.2 (SOP canonica), 2.3, 2.4 (POS canonica): sono nel set *Ex 04* del prof, con le soluzioni
> - 2.20 (ciclo in un circuito combinatorio)

---

[[07 - Formati numerici per AI|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[09 - Algebra booleana|Successivo: Algebra booleana →]]
