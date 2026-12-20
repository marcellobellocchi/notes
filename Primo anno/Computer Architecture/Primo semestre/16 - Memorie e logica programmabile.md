---
title: 16 - Memorie e logica programmabile
tags:
  - architettura
  - semestre-1
  - memoria
---
# Memorie e logica programmabile

I registri fatti di flip-flop memorizzano pochi bit. Per memorizzarne tanti in poco spazio si usano gli **array di memoria**. È l'ultimo argomento del primo semestre (sezioni 5.5 e 5.6 del libro).

Più una memoria è grande, più è lenta e meno costa per bit: si va dai registri (pochi byte, velocissimi), alle cache, alla DRAM (gigabyte), ai dischi, fino alla memoria remota dei datacenter (petabyte e oltre, con latenze ancora più grandi).

## Array di memoria

>[!info]+ Definizione
> Un array di memoria ha un indirizzo di $N$ bit e legge o scrive una parola di $M$ bit alla volta.
> - **profondità**: il numero di righe, cioè di parole, $2^N$
> - **larghezza**: il numero di colonne, cioè i bit per parola, $M$
> - **dimensione**: profondità × larghezza $=2^N\times M$ bit

>[!example]+ Esempio
> Un array con indirizzi da 2 bit e parole da 3 bit ha $2^2=4$ righe da 3 bit, in tutto 12 bit. Se all'indirizzo 10 c'è la parola 100, leggendo l'indirizzo 10 si ottiene 100.

Negli esercizi capita di dover passare dalla dimensione ai bit di indirizzo: una memoria da 1024 parole ha $\log_2 1024=10$ bit di indirizzo, indipendentemente dalla larghezza delle parole. Per la dimensione in byte si moltiplica per la larghezza e si divide per 8.

### Com'è fatto dentro

È una griglia di **celle**, ognuna memorizza un bit.
- Ogni riga ha una **wordline**, che funziona come un enable. Un decoder (vedi [[11 - Multiplexer, decoder e ritardi]]) trasforma l'indirizzo in una sola wordline a 1.
- Ogni colonna ha una **bitline**, che porta il bit dentro o fuori dalla cella.
- Quando la wordline di una cella è a 1, il suo bit passa sulla bitline (lettura) o viene preso dalla bitline (scrittura). Quando è a 0, la cella è scollegata.

**Lettura** dell'indirizzo 10: le bitline sono lasciate libere (in Z), il decoder porta a 1 la wordline 2, e i bit di quella riga escono sulle bitline.

**Scrittura** di 001 all'indirizzo 11: le bitline vengono pilotate a 001, la wordline 3 va a 1 e le celle di quella riga memorizzano il valore.

## RAM e ROM

>[!info]+ Definizione
> - **RAM** (*random access memory*): **volatile**, perde i dati quando manca la corrente. Si legge e si scrive velocemente. La memoria principale dei computer è RAM.
> - **ROM** (*read only memory*): **non volatile**, tiene i dati senza corrente. Si legge velocemente, ma scrivere è impossibile o lento. La memoria flash di chiavette e fotocamere è una ROM in questo senso.

I nomi sono storici. "Random access" voleva dire che ogni parola si raggiunge con la stessa facilità, al contrario dei nastri, che si leggono in sequenza. "Read only" perché le prime ROM si scrivevano solo in fabbrica; oggi molte si possono riprogrammare.

### DRAM e SRAM

Le due RAM differiscono nel modo in cui memorizzano il bit.

**DRAM** (*dynamic*). Il bit è la carica di un **condensatore**, collegato alla bitline da un transistor nMOS che fa da interruttore comandato dalla wordline. Condensatore carico = 1, scarico = 0.
- leggere scarica il condensatore sulla bitline, quindi la lettura distrugge il dato, che va riscritto dopo ogni lettura
- anche senza letture la carica si perde lentamente, quindi i dati vanno **rinfrescati** periodicamente (nelle DDR3 ogni parola ogni 64 ms)

Da qui il nome "dinamica".

**SRAM** (*static*). Il bit è memorizzato in due invertitori in anello (un bistabile, vedi [[12 - Latch e flip-flop]]), con due transistor che li collegano alle bitline $bitline$ e $\overline{bitline}$. Non serve il refresh, perché gli invertitori rigenerano il valore da soli.

| | DRAM | SRAM |
|---|---|---|
| Cella | 1 transistor + 1 condensatore | 6 transistor |
| Refresh | sì | no |
| Area e costo per bit | bassi | alti |
| Latenza | più alta (la carica deve passare dal condensatore alla bitline) | più bassa |
| Uso tipico | memoria principale | cache, register file |

Più transistor vuol dire più area, più consumo e più costo. In generale, a parità di tutto il resto, una memoria più grande ha latenza più alta.

## Porte e register file

Una memoria può avere più **porte**, ognuna con il suo indirizzo. Per esempio una memoria a tre porte può:
- leggere con la porta 1 l'indirizzo $A_1$ e dare il dato su $RD_1$
- leggere con la porta 2 l'indirizzo $A_2$ e dare il dato su $RD_2$
- scrivere con la porta 3 il dato $WD_3$ all'indirizzo $A_3$, sul fronte del clock, se il write enable $WE_3$ è a 1

Un **register file** è l'insieme dei registri di un processore, che contengono le variabili temporanee. Di solito è una piccola SRAM multiporta (come quella dell'esempio: due letture e una scrittura nello stesso ciclo), che occupa meno area di un insieme di flip-flop.

## ROM

Nei disegni delle ROM si usa la **notazione a punti**: un punto all'incrocio tra una wordline e una bitline indica che la cella contiene 1 (nelle slide, che lì non c'è il transistor che tira la bitline a 0). Senza punto la cella contiene 0. Il contenuto è deciso dal cablaggio, quindi resta anche spegnendo il circuito.

![[Computer Architecture - ROM a punti.svg]]

*La ROM dell'esempio qui sotto, con $X=AB$, $Y=A+B$, $Z=A\overline B$.*

Le ROM vere si fanno con transistor, non con porte logiche, per ridurre area e costo.

## Logica con le memorie

Una memoria si può usare anche come circuito combinatorio: l'indirizzo è l'ingresso, il dato letto è l'uscita. Si memorizza in ogni riga il valore delle uscite per quella combinazione di ingressi, cioè l'intera tabella di verità. Si chiama **lookup table** (LUT).

>[!tip]+ Regola
> Una memoria da $2^N$ parole di $M$ bit realizza qualsiasi funzione combinatoria con $N$ ingressi e $M$ uscite.

>[!example]+ Esempio
> Realizzare con una ROM $2^2\times3$ le funzioni $X=AB$, $Y=A+B$, $Z=A\overline B$. Gli ingressi $A,B$ fanno da indirizzo, ogni bit della parola è una funzione:
>
> | Indirizzo $AB$ | $X$ | $Y$ | $Z$ |
> |---|---|---|---|
> | 00 | 0 | 0 | 0 |
> | 01 | 0 | 1 | 0 |
> | 10 | 0 | 1 | 1 |
> | 11 | 1 | 1 | 0 |
>
> Il contenuto della ROM è la tabella di verità.

## PLA e FPGA

>[!info]+ Definizione
> - Una **PLA** (*programmable logic array*) è un piano di AND seguito da un piano di OR. Realizza funzioni in forma SOP: il piano AND produce gli implicanti, il piano OR li somma. Fa solo logica combinatoria, e le connessioni interne sono fisse una volta programmate.
> - Una **FPGA** (*field programmable gate array*) è una griglia di elementi logici (LE), ognuno con una piccola LUT e un flip-flop, collegati da connessioni programmabili. Fa logica combinatoria e sequenziale, e si può riprogrammare.

Una PLA si descrive con tre numeri: $M$ ingressi, $N$ implicanti, $P$ uscite ($M\times N\times P$). Per esempio $X=\overline A\,\overline BC+AB\overline C$ e $Y=A\overline B$ richiedono una PLA con 3 ingressi, 3 implicanti e 2 uscite.

Una ROM è un caso particolare di PLA in cui il piano AND contiene tutti i mintermini (è il decoder): una ROM da $2^M$ parole di $N$ bit è una PLA $M\times2^M\times N$. La PLA di prima si potrebbe fare con una ROM da 8 parole di 2 bit, ma la PLA usa solo i 3 implicanti che servono invece di tutti gli 8 mintermini.

## Curiosità dalle slide

- anche gli SSD, che sono non volatili, possono perdere i dati se restano spenti per mesi
- gli SSD usano EEPROM; se considerarli ROM dipende da quanto è larga la definizione, l'importante è che sono non volatili
- volatile o no, i dati si possono corrompere (per esempio per le radiazioni). Succede di rado, e si usano codici di correzione degli errori

>[!todo]+ Esercizi
> Dal libro (capitolo 5):
> - 5.53 (memoria flash)
> - 5.55 (funzioni con una ROM $16\times3$), 5.56 (le stesse con una PLA)
> - 5.57 (dimensione della ROM per varie funzioni)
> - 5.58 (circuiti ROM)
> - 5.59, 5.60 (quanti elementi logici di una FPGA servono)

---

[[15 - Timing sequenziale e parallelismo|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[17 - Formulario|Successivo: Formulario →]]
