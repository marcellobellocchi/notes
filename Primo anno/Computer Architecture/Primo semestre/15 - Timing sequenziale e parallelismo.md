---
title: 15 - Timing sequenziale e parallelismo
tags:
  - architettura
  - semestre-1
  - logica-sequenziale
  - timing
---
# Timing sequenziale e parallelismo

Un circuito sincrono funziona solo se i dati arrivano ai flip-flop né troppo tardi né troppo presto rispetto al fronte del clock. Da qui escono due vincoli, setup e hold, che servono a calcolare la frequenza massima di un circuito: è uno degli esercizi d'esame. Nella seconda parte c'è il parallelismo, cioè come fare più lavoro nello stesso tempo.

## Clock

- il **periodo** $T_c$ è il tempo tra due fronti di salita consecutivi
- la **frequenza** è $f_c=1/T_c$, in hertz (1 Hz = un ciclo al secondo)
- 1 kHz = $10^3$ Hz, 1 MHz = $10^6$ Hz, 1 GHz = $10^9$ Hz. Un periodo di 1 ns corrisponde a 1 GHz, uno di 1 ps a 1000 GHz

>[!warning]+ Conversioni
> $f=1/T$ con $T$ in secondi. Con i picosecondi: $f\,[\text{GHz}]=1000/T\,[\text{ps}]$. Per esempio $T_c=215$ ps dà $1000/215\approx4{,}65$ GHz.

## I tempi di un flip-flop

Un flip-flop campiona $D$ sul fronte del clock. Perché lo faccia bene, $D$ deve stare fermo in una finestra intorno al fronte.

>[!info]+ Definizione (vincoli sull'ingresso)
> - **tempo di setup** $t_{setup}$: quanto tempo prima del fronte $D$ deve essere stabile
> - **tempo di hold** $t_{hold}$: quanto tempo dopo il fronte $D$ deve restare stabile
> - **tempo di apertura** $t_a=t_{setup}+t_{hold}$: la finestra totale

>[!info]+ Definizione (ritardi sull'uscita)
> - **ritardo di propagazione** $t_{pcq}$: dopo quanto tempo dal fronte $Q$ è sicuramente stabile al nuovo valore
> - **ritardo di contaminazione** $t_{ccq}$: dopo quanto tempo dal fronte $Q$ può iniziare a cambiare

![[Computer Architecture - setup e hold.svg]]

*$D$ deve essere stabile da $t_{setup}$ prima del fronte fino a $t_{hold}$ dopo. $Q$ inizia a cambiare dopo $t_{ccq}$ e si stabilizza dopo $t_{pcq}$.*

Se $D$ cambia dentro la finestra, il flip-flop può andare in **metastabilità**: l'uscita resta per un tempo imprevedibile in un valore intermedio prima di andare a 0 o a 1.

>[!tip]+ Disciplina dinamica
> In un circuito sincrono gli ingressi di ogni flip-flop devono essere stabili per tutto il tempo di apertura intorno a ogni fronte del clock.

## Vincolo di setup

Si considerano due registri, R1 e R2, con della logica combinatoria in mezzo. Al fronte del clock R1 cambia uscita; il nuovo valore attraversa la logica e deve arrivare a R2 almeno $t_{setup}$ prima del fronte successivo. Conta il percorso più lento, quindi i ritardi di propagazione.

>[!tip]+ Vincolo di setup
> $$T_c\ge t_{pcq}+t_{pd}+t_{setup}$$
>
> dove $t_{pd}$ è il ritardo di propagazione della logica combinatoria (percorso critico). Equivalentemente
> $$t_{pd}\le T_c-(t_{pcq}+t_{setup})$$
>
> $t_{pcq}+t_{setup}$ si chiama *sequencing overhead*: è il tempo del ciclo che non resta per la logica.

Se il vincolo non è rispettato, si allunga il periodo (si abbassa la frequenza) oppure si accorcia il percorso critico.

## Vincolo di hold

Al fronte del clock R1 cambia uscita. Il nuovo valore non deve arrivare a R2 troppo presto, cioè prima che sia passato il tempo di hold di R2, altrimenti R2 campionerebbe il dato nuovo invece di quello vecchio. Conta il percorso più veloce, quindi i ritardi di contaminazione.

>[!tip]+ Vincolo di hold
> $$t_{ccq}+t_{cd}>t_{hold}$$
>
> cioè $t_{cd}>t_{hold}-t_{ccq}$, dove $t_{cd}$ è il ritardo di contaminazione della logica (percorso corto).

>[!warning]+ Attenzione
> Il vincolo di hold non dipende dal periodo del clock. Se è violato, rallentare il clock non serve: bisogna allungare il percorso corto, di solito aggiungendo buffer.

## Esempio completo

>[!example]+ Esempio
> Flip-flop: $t_{ccq}=30$ ps, $t_{pcq}=50$ ps, $t_{setup}=60$ ps, $t_{hold}=70$ ps.
> Porte: $t_{pd}=35$ ps, $t_{cd}=25$ ps ciascuna.
> Il percorso più lento tra due registri attraversa 3 porte, il più veloce una sola.
>
> **Setup.** $t_{pd}=3\cdot35=105$ ps.
> $$T_c\ge50+105+60=215\text{ ps}\qquad f_c\le\frac{1}{215\text{ ps}}\approx4{,}65\text{ GHz}$$
>
> **Hold.** $t_{cd}=25$ ps.
> $$t_{ccq}+t_{cd}=30+25=55\text{ ps}>70\text{ ps}?\quad\text{No}$$
>
> Il vincolo è violato.
>
> **Correzione.** Si aggiunge un buffer sul percorso corto, che diventa di 2 porte: $t_{cd}=2\cdot25=50$ ps e $30+50=80>70$, ora va bene. Il buffer non sta sul percorso critico, quindi $T_c$ resta 215 ps e la frequenza resta 4,65 GHz.

## Clock skew

Il clock non arriva a tutti i registri nello stesso istante, perché i fili hanno lunghezze e ritardi diversi. La differenza tra i due fronti è lo **skew**, $t_{skew}$. Si fa l'analisi nel caso peggiore.

**Setup con skew.** Il caso peggiore è quando il clock di R2 arriva prima di quello di R1: il dato ha meno tempo.
$$T_c\ge t_{pcq}+t_{pd}+t_{setup}+t_{skew}$$

**Hold con skew.** Il caso peggiore è quando il clock di R2 arriva dopo: R2 deve tenere il dato vecchio più a lungo.
$$t_{ccq}+t_{cd}>t_{hold}+t_{skew}$$

Lo skew peggiora tutti e due i vincoli.

## Parallelismo

>[!info]+ Definizione
> - **token**: un gruppo di ingressi che viene elaborato per produrre un gruppo di uscite
> - **latenza**: il tempo che impiega un token per attraversare il sistema dall'inizio alla fine
> - **throughput**: il numero di token prodotti per unità di tempo

Il throughput si migliora con il parallelismo, in due modi:
- **parallelismo spaziale**: più copie dell'hardware lavorano contemporaneamente su token diversi
- **parallelismo temporale** (*pipelining*): il lavoro si divide in stadi, come in una catena di montaggio. Ogni token passa per tutti gli stadi, ma stadi diversi lavorano nello stesso momento su token diversi

![[Computer Architecture - pipeline.svg]]

*Lo stesso circuito da 12 ns, prima e dopo la divisione in tre stadi.*

>[!example]+ I biscotti di Ben
> Ben impiega 5 minuti a stendere i biscotti su una teglia e 15 minuti a cuocerli.
> - **Senza parallelismo**: latenza $5+15=20$ minuti, throughput 1 teglia ogni 20 minuti = 3 teglie all'ora.
> - **Spaziale**: Alyssa lo aiuta con la sua teglia e il suo forno. La latenza resta 20 minuti, il throughput raddoppia: 6 teglie all'ora.
> - **Temporale**: Ben usa due teglie, e mentre una cuoce stende la successiva. Il forno è lo stadio più lento, quindi esce una teglia ogni 15 minuti: 4 teglie all'ora. La prima teglia ha latenza 20 minuti; nel disegno delle slide le teglie successive aspettano il forno libero, e la latenza arriva a $5+10+15=30$ minuti.
> - **Tutti e due**: 8 teglie all'ora.

>[!tip]+ Formule
> Per un compito con latenza $L$:
> - senza parallelismo il throughput è $1/L$
> - con $N$ copie dell'hardware (spaziale) è $N/L$
> - con $N$ stadi uguali (temporale) è $N/L$, usando una sola copia dell'hardware
> - in pratica gli stadi non sono mai uguali: se lo stadio più lento ha latenza $L_1$, il throughput è $1/L_1$

Nei circuiti gli stadi di una pipeline sono separati da registri, e il clock deve essere abbastanza lento per lo stadio più lento: $T_c$ è il massimo tra le latenze degli stadi (registri compresi). La latenza totale diventa numero di stadi × $T_c$, quindi può peggiorare.

>[!example]+ Esempio
> Un circuito ha latenza 9,5 ns (registri compresi): throughput $1/9{,}5\text{ ns}\approx105$ MHz.
> - Diviso in 2 stadi, il più lento da 5,5 ns: $T_c=5{,}5$ ns, latenza $2\cdot5{,}5=11$ ns, throughput $1/5{,}5\text{ ns}\approx182$ MHz.
> - Diviso in 3 stadi, il più lento da 4,5 ns: latenza $3\cdot4{,}5=13{,}5$ ns, throughput $\approx222$ MHz.
>
> Più stadi danno più throughput ma più latenza, anche perché ogni registro aggiunge $t_{pcq}+t_{setup}$.

>[!todo]+ Esercizi
> Dal libro (capitolo 3):
> - 3.33, 3.34 (frequenza massima, vincoli di setup e hold, skew)
> - 3.36, 3.37, 3.39 (sincronizzatori e metastabilità, se si vuole approfondire)
> - 3.35
>
> Poi rifare l'esempio completo di questa nota cambiando i numeri, per esempio con 4 porte sul percorso lento e uno skew di 20 ps.

---

[[14 - Progettare una FSM|← Precedente]] · [[Computer Architecture|↑ Indice]] · [[16 - Memorie e logica programmabile|Successivo: Memorie →]]
