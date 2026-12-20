---
title: 10 - Mappe di Karnaugh
tags:
  - architettura
  - semestre-1
  - logica-combinatoria
---
# Mappe di Karnaugh

Semplificare con i teoremi di [[09 - Algebra booleana]] funziona, ma bisogna "vedere" quale regola applicare. Le mappe di Karnaugh (K-map) rendono la cosa grafica: si scrive la tabella di verità in una griglia e i termini da combinare diventano caselle vicine. Fino a 4 variabili è il metodo più veloce, ed è quello che si usa negli esercizi d'esame.

## Dalla tabella alla mappa

Tutto si basa su T10, $PA+P\overline A=P$: due mintermini che differiscono per una sola variabile si fondono, e quella variabile sparisce.

>[!info]+ Definizione
> Una K-map è la tabella di verità disposta in una griglia: le combinazioni di alcune variabili sulle colonne, quelle delle altre sulle righe. Ogni casella è un mintermine.
> Le combinazioni non sono in ordine binario ma in **codice Gray** (00, 01, 11, 10), in cui due combinazioni vicine differiscono per un solo bit. Così due caselle adiacenti differiscono sempre per una sola variabile.

La mappa "si chiude su sé stessa": la prima e l'ultima colonna sono adiacenti (00 e 10 differiscono per un bit), e lo stesso vale per la prima e l'ultima riga. Gli angoli di una mappa 4×4 sono tutti adiacenti tra loro.

## Le regole

>[!tip]+ Regole per la SOP minima
> - ogni 1 va cerchiato almeno una volta (anche più di una, se aiuta)
> - ogni cerchio deve contenere una potenza di 2 di caselle (1, 2, 4, 8), in forma di rettangolo
> - ogni cerchio deve essere il più grande possibile
> - i cerchi possono passare dai bordi e riprendere dall'altro lato
> - un don't care (X) si cerchia solo se aiuta a fare cerchi più grandi
>
> Ogni cerchio è un implicante: contiene solo le variabili che hanno **lo stesso valore** in tutte le caselle del cerchio (normale se vale 1, complementata se vale 0). La funzione è la somma dei cerchi.

Un cerchio di $2^k$ caselle elimina $k$ variabili. In una mappa a 4 variabili:
- una casella sola: 4 letterali
- un cerchio da 2: 3 letterali
- da 4: 2 letterali
- da 8: 1 letterale

I cerchi più grandi possibili si chiamano **implicanti primi**. La SOP minima è una somma di implicanti primi, ma non per forza di tutti (vedi più sotto).

## Esempio a 3 variabili

>[!example]+ Esempio
> | A | B | C | Y |
> |---|---|---|---|
> | 0 | 0 | 0 | 0 |
> | 0 | 0 | 1 | 0 |
> | 0 | 1 | 0 | 1 |
> | 0 | 1 | 1 | 1 |
> | 1 | 0 | 0 | 0 |
> | 1 | 0 | 1 | 0 |
> | 1 | 1 | 0 | 0 |
> | 1 | 1 | 1 | 1 |
>
> $$
> \begin{array}{c|cccc}
> C\backslash AB & 00 & 01 & 11 & 10\\\hline
> 0 & 0 & 1 & 0 & 0\\
> 1 & 0 & 1 & 1 & 0
> \end{array}
> $$
> Due cerchi da 2:
> - la colonna $AB=01$: $A=0$, $B=1$, $C$ cambia, quindi $\overline AB$
> - la riga $C=1$, colonne 01 e 11: $B=1$, $C=1$, $A$ cambia, quindi $BC$
>
> $$Y=\overline AB+BC$$

## Esempio a 4 variabili

![[Computer Architecture - mappa di Karnaugh.svg]]

*Righe $CD$, colonne $AB$, in codice Gray. Il numero piccolo in ogni casella è il mintermine. Il cerchio viola prende i quattro angoli, che sono adiacenti perché la mappa si chiude su sé stessa.*

La funzione vale 1 nei mintermini 0, 2, 3, 5, 6, 7, 8, 9, 10. I cerchi:
- blu, quattro caselle con $A=0$ e $C=1$: $\overline AC$
- verde, due caselle con $A=0$, $B=1$, $D=1$: $\overline ABD$
- rosso, due caselle con $A=1$, $B=0$, $C=0$: $A\overline B\,\overline C$
- viola, i quattro angoli, cioè $B=0$ e $D=0$: $\overline B\,\overline D$

$$Y=\overline AC+\overline ABD+A\overline B\,\overline C+\overline B\,\overline D$$

>[!warning]+ Errori comuni
> - dimenticare le adiacenze tra i bordi, soprattutto i quattro angoli
> - fare cerchi di 3 o 6 caselle: devono essere 1, 2, 4, 8, 16
> - scrivere le colonne in ordine binario (00, 01, 10, 11) invece che in codice Gray
> - aggiungere cerchi inutili: se tutti gli 1 di un cerchio sono già coperti da altri cerchi, quel cerchio si toglie

## Don't care

A volte il valore di un'uscita per certi ingressi non importa, perché quegli ingressi non possono capitare o perché l'uscita in quel caso viene ignorata. Nella tabella si scrive X (*don't care*), e nella K-map lo si tratta come 1 o come 0, a seconda di cosa conviene.

>[!example]+ Esempio
> Un circuito riceve una cifra decimale in BCD ($ABCD$, da 0 a 9) e dà $Y=1$ se la cifra è almeno 5. Le combinazioni da 10 a 15 non arrivano mai, quindi sono don't care.
> $$
> \begin{array}{c|cccc}
> CD\backslash AB & 00 & 01 & 11 & 10\\\hline
> 00 & 0 & 0 & X & 1\\
> 01 & 0 & 1 & X & 1\\
> 11 & 0 & 1 & X & X\\
> 10 & 0 & 1 & X & X
> \end{array}
> $$
> - le colonne 11 e 10 (tutte 1 o X) formano un cerchio da 8: $A$
> - colonne 01 e 11, righe 01 e 11: $BD$
> - colonne 01 e 11, righe 11 e 10: $BC$
>
> $$Y=A+BD+BC$$
>
> Senza i don't care servirebbero termini molto più lunghi, come $A\overline B\,\overline C$ al posto di $A$.

I don't care possono stare anche negli ingressi di una tabella, per scriverla più corta. Nel **circuito di priorità**, che accende l'uscita corrispondente all'ingresso a 1 più significativo, la riga $A_3A_2A_1A_0=1XXX$ vuol dire "se $A_3=1$ l'uscita è $Y_3=1$, qualunque siano gli altri".

## POS con le K-map

Per la forma POS minima si fa lo stesso lavoro sugli 0:
- si cerchiano gli 0 invece degli 1
- ogni cerchio è un maxtermine (una somma)
- nella somma una variabile compare normale se vale 0 nel cerchio, complementata se vale 1

>[!example]+ Esempio
> Stessa mappa BCD di prima. Gli 0 sono la colonna 00 (cerchio da 4: $A=0$, $B=0$, cioè $A+B$) e la casella $AB=01$, $CD=00$, che si può fondere con la casella sopra di lei nella colonna 00 ($A=0$, $C=0$, $D=0$, cioè $A+C+D$).
> $$Y=(A+B)(A+C+D)$$
>
> Moltiplicando si ritrova $A+BC+BD$.

## Implicanti primi che non servono

Non tutti gli implicanti primi finiscono nella forma minima. L'esempio classico è il consenso (T11):
$$Y=\overline AB+AC$$

Nella mappa c'è anche l'implicante primo $BC$ (due caselle a cavallo tra i due cerchi), ma i suoi 1 sono già coperti da $\overline AB$ e da $AC$, quindi non serve. È la risposta all'esercizio 2.21 del libro (ha ragione Ben: la forma minima non usa sempre tutti gli implicanti primi).

Per più di 4-5 variabili le mappe diventano scomode. Esiste un metodo a tabelle equivalente, l'algoritmo di Quine-McCluskey, che è quello che usano i programmi.

## Logica a due livelli e a più livelli

Una SOP si realizza con un livello di AND seguito da un OR: è la **logica a due livelli**, ed è anche la struttura di una PLA (vedi [[16 - Memorie e logica programmabile]]). A volte un circuito a più livelli usa meno porte: per esempio uno XOR a 8 ingressi in SOP avrebbe 128 mintermini, mentre con un albero di XOR a 2 ingressi ne bastano 7.

Regole per disegnare gli schemi:
- ingressi a sinistra (o in alto), uscite a destra (o in basso)
- le porte vanno da sinistra a destra
- due fili che si incrociano sono collegati solo se c'è un punto; a T sono sempre collegati

## X e Z

Lo 0 e l'1 sono in realtà tensioni: vicino a 0 V è 0, vicino a $V_{DD}$ (per esempio 1,2 V) è 1. In mezzo c'è una zona proibita in cui il valore non è definito.

>[!info]+ Definizione
> - **X** (contesa, *contention*): un nodo è pilotato contemporaneamente a 0 e a 1. Il valore finisce da qualche parte in mezzo, può cambiare con temperatura e rumore, e di solito il circuito consuma molto. Indica quasi sempre un errore.
> - **Z** (alta impedenza, *floating*): un nodo non è pilotato da nessuno. Il suo valore può essere qualsiasi cosa.

La X si usa sia per i don't care sia per la contesa. Si capisce dal contesto: nelle tabelle di verità e nelle K-map è un don't care.

Il **buffer tristate** ha un ingresso $A$, un enable $E$ e un'uscita $Y$: se $E=1$ allora $Y=A$, se $E=0$ allora $Y=Z$ (scollegato). Serve per i **bus condivisi**: più dispositivi sono collegati allo stesso filo, ma ne è attivo uno alla volta e gli altri sono in Z. Tra un nodo in Z e uno pilotato non c'è contesa: vince quello pilotato.

>[!todo]+ Esercizi
> Dal libro (capitolo 2):
> - 2.5, 2.6 (minimizzare le funzioni degli esercizi 2.1 e 2.2)
> - 2.28, 2.31 (K-map con don't care), 2.29, 2.32 (disegnare il circuito)
> - 2.21 (implicanti primi)
> - 2.33, 2.34, 2.35, 2.36 (problemi a parole da risolvere con le K-map)
> - 2.39, 2.40
>
> Dal set *Ex 06* del prof: trovare la forma minima di alcune espressioni, trasformare un circuito NAND/NOR in uno AND/OR/NOT, e analizzare circuiti (cioè ricavare l'equazione da uno schema).

---

[[09 - Algebra booleana|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[11 - Multiplexer, decoder e ritardi|Successivo: Multiplexer e decoder →]]
