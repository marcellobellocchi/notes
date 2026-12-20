---
title: Architettura dei computer
tags:
  - architettura
  - indice
---
# Architettura dei computer

>[!tip] L'esame
>L'esame di architettura dei computer (o Computer Architecture nei corsi in lingua inglese) ha come obiettivo formativo l'istruzione di informazioni fondamentali riguardo all'architettura dei dispositivi digitali moderni e alla programmazione di basso livello.

Il corso è diviso in due unità: Computer Architecture I nel primo semestre, con il prof. De Sensi, e Computer Architecture II nel secondo. Insieme fanno un unico esame da 12 CFU, e il voto si registra solo dopo aver superato tutte e due le unità.

Il libro di riferimento è *Digital Design and Computer Architecture, ARM Edition* di Harris & Harris. Slide ed esercizi sono su Google Classroom.

## Come è fatto l'esame

Lo scritto dura 2 ore e mezza, senza calcolatrice. Ci sono 6 esercizi per 30 punti, e per ognuno va scritto tutto il procedimento, non solo il risultato. Secondo le regole del corso possono esserci anche alcune domande chiuse prima degli esercizi; a gennaio 2026 non c'erano.

A gennaio 2026 gli esercizi erano: una FSM da progettare con una ROM, una tabella di verità con SOP e POS minime, l'analisi di un circuito sequenziale, un circuito con mux da semplificare con l'algebra booleana, una somma in IEEE 754 half precision e una funzione da portare in forma canonica e realizzare con soli NAND. Esami degli anni passati con le soluzioni sono sulle pagine Moodle del corso ([2025/26](https://elearning.uniroma1.it/course/view.php?id=19948), [2024/25](https://elearning.uniroma1.it/course/view.php?id=18513), [2023/24](https://elearning.uniroma1.it/course/view.php?id=16942), [2022/23](https://elearning.uniroma1.it/course/view.php?id=15290)).

Senza orale il voto massimo è 27. L'orale si fa nello stesso appello e fa media con lo scritto, quindi può anche abbassare il voto.

## Primo semestre

Il programma copre i capitoli 1, 2, 3 e parte del 5 del libro, fino alla memoria. Il capitolo 4 (linguaggi di descrizione dell'hardware) non è in programma.

Sistemi numerici (capitolo 1 e sezione 5.3):
1. [[01 - Basi numeriche e conversioni]]
2. [[02 - Somma, sottrazione e overflow]]
3. [[03 - Numeri con segno e shift]]
4. [[04 - Numeri in virgola fissa]]
5. [[05 - Virgola mobile IEEE 754]] ⭐
6. [[06 - Operazioni in virgola mobile e arrotondamento]] ⭐
7. [[07 - Formati numerici per AI]]

Logica combinatoria (capitolo 2):

8. [[08 - Porte logiche e forme canoniche]]
9. [[09 - Algebra booleana]] ⭐
10. [[10 - Mappe di Karnaugh]] ⭐
11. [[11 - Multiplexer, decoder e ritardi]] ⭐

Logica sequenziale (capitolo 3):

12. [[12 - Latch e flip-flop]]
13. [[13 - Macchine a stati finiti]] ⭐
14. [[14 - Progettare una FSM]] ⭐
15. [[15 - Timing sequenziale e parallelismo]]

Memorie (sezioni 5.5 e 5.6):

16. [[16 - Memorie e logica programmabile]]

Per il ripasso:

17. [[17 - Formulario]]
18. [[18 - Esercizi tipo esame]]

⭐ = argomenti usciti all'esame di gennaio 2026.

>[!todo] Come studiare
> Gli esercizi in fondo a ogni nota vanno fatti a mano, senza calcolatrice. Per il ripasso ci sono il formulario, la nota 18 e gli esami vecchi su Moodle, da fare a tempo.

## Come si collegano gli argomenti

```mermaid
graph TD
    A[Basi numeriche] --> B[Numeri con segno]
    B --> C[Virgola fissa]
    C --> D[IEEE 754]
    D --> E[Formati per AI]
    F[Porte logiche] --> G[Algebra booleana]
    G --> H[K-map]
    H --> I[Mux e decoder]
    I --> J[Latch e flip-flop]
    J --> K[FSM]
    H --> K
    K --> L[Timing e parallelismo]
    I --> M[Memorie]
    J --> M
```

## Secondo semestre

Ancora da fare.

## Notazione

- il complemento di $A$ si scrive $\overline A$ oppure $A'$ (le slide usano tutti e due)
- $AB$ è l'AND, $A+B$ l'OR, $A\oplus B$ lo XOR
- il pedice indica la base: $1101_2$, $4AF_{16}$; in esadecimale si usa anche `0x4AF`
- $\Sigma(\dots)$ e $\Pi(\dots)$ elencano i mintermini e i maxtermini delle forme canoniche
- X nelle tabelle è un don't care, Z è un nodo scollegato

Per i simboli logici e degli insiemi c'è la [[Legenda simboli]].
