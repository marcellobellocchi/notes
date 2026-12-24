---
title: Algebra lineare
tags:
  - algebra-lineare
  - indice
---
# Algebra lineare

>[!tip] L'esame
>L'esame di algebra lineare (o Linear algebra in corsi in lingua inglese) ha come obiettivo formativo l'istruzione delle tecniche per il calcolo di problemi di natura lineare, e le approssimazioni linearizzate di problemi non lineari. Questo esame si svolge solo il primo semestre del primo anno

Il libro di riferimento è *Linear Algebra* di Jim Hefferon ([[Linear algebra - Hefferon.pdf|pdf]]). Il testo dell'esame di gennaio 2026 è in [[Linear algebra - esame 2026-01.pdf]]. Queste note arrivano fino al capitolo 5, sezione II compresa (similitudine, diagonalizzazione e autovalori), più qualche *Topic* del libro che è uscito all'esame.

## Come è fatto l'esame

Lo scritto è a risposta multipla, con tre opzioni per domanda. Ci sono esercizi di calcolo (riduzione di Gauss anche con pivoting, autovalori, matrici associate $M_{B,D}(f)$, matrici di cambiamento di base $M_{C,D}(\operatorname{id})$, determinanti), domande di teoria (definizioni, affermazioni vere o false, riconoscere quale dimostrazione è giusta) e qualche domanda sulle applicazioni (stabilità numerica, sistemi dinamici, grafi, forma di Jordan).

Le dimostrazioni dei teoremi vengono chieste solo all'orale, non allo scritto. Per questo nelle note le dimostrazioni sono chiuse in riquadri a tendina: per lo scritto bastano definizioni ed enunciati, e le dimostrazioni si aprono quando si prepara l'orale.

## Le note

Capitolo 1, sistemi lineari:
1. [[01 - Sistemi lineari e metodo di Gauss]]
2. [[02 - Geometria dei vettori]]

Capitolo 2, spazi vettoriali:

3. [[03 - Spazi vettoriali e sottospazi]]
4. [[04 - Indipendenza lineare]]
5. [[05 - Basi e dimensione]]
6. [[06 - Rango, spazio riga e spazio colonna]]
7. [[07 - Somma e somma diretta di sottospazi]]

Capitolo 3, applicazioni tra spazi:

8. [[08 - Isomorfismi]]
9. [[09 - Applicazioni lineari, nucleo e immagine]]
10. [[10 - Matrici associate alle applicazioni lineari]] ⭐
11. [[11 - Operazioni tra matrici e inverse]]
12. [[12 - Cambiamento di base]] ⭐
13. [[13 - Proiezioni e Gram-Schmidt]]

Capitolo 4, determinanti:

14. [[14 - Determinanti]]

Capitolo 5, similitudine (sezioni I e II):

15. [[15 - Numeri complessi e polinomi]]
16. [[16 - Similitudine e diagonalizzazione]] ⭐
17. [[17 - Autovalori e autovettori]] ⭐
18. [[18 - Applicazioni - sistemi dinamici, grafi e cenni su Jordan]]

Per il ripasso:

19. [[19 - Formulario]]
20. [[20 - Esercizi tipo esame]]

⭐ = gli argomenti che escono più spesso negli esercizi di calcolo.

>[!todo] Come studiare
> Una nota alla volta, e prima di passare alla successiva conviene fare gli esercizi indicati in fondo alla nota, che sono quelli tipo esame della nota 20. Sotto ci sono anche quelli del libro segnati con la X: sono più avanzati degli argomenti d'esame, perché molti sono dimostrazioni o sviluppi teorici mentre lo scritto è a risposta multipla, e servono solo per approfondire. Alla fine si ripassa con il formulario, si rifanno tutti gli esercizi tipo esame e si prova l'esame di gennaio 2026 a tempo.

## Come si collegano gli argomenti

```mermaid
graph TD
    A[Sistemi lineari e Gauss] --> B[Spazi vettoriali]
    B --> C[Indipendenza lineare]
    C --> D[Basi e dimensione]
    D --> E[Rango]
    A --> E
    D --> F[Applicazioni lineari]
    F --> G[Nucleo e immagine]
    E --> G
    F --> H[Matrici associate]
    H --> I[Cambiamento di base]
    H --> J[Determinanti]
    I --> K[Similitudine]
    J --> L[Autovalori e autovettori]
    K --> M[Diagonalizzazione]
    L --> M
    M --> N[Sistemi dinamici e Jordan]
```

## Notazione

Le notazioni del libro che si usano nelle note:
- $\rho_i$ è la riga $i$ di una matrice
- $\mathcal P_n$ sono i polinomi di grado al massimo $n$, $\mathcal M_{m\times n}$ le matrici $m\times n$
- $[S]$ è lo span di $S$
- $\langle\vec\beta_1,\dots,\vec\beta_n\rangle$ è una base (con le parentesi angolate perché l'ordine conta)
- $\mathcal E_n=\langle\vec e_1,\dots,\vec e_n\rangle$ è la base canonica di $\mathbb R^n$
- $\operatorname{Rep}_B(\vec v)$ sono le coordinate di $\vec v$ rispetto a $B$
- $\operatorname{Rep}_{B,D}(h)$ è la matrice di $h$ rispetto a $B$ (dominio) e $D$ (codominio); all'esame si scrive $M_{B,D}(h)$
- $\mathcal R(h)$ e $\mathcal N(h)$ sono immagine e nucleo ($\ker h$)
- $V\cong W$ vuol dire che gli spazi sono isomorfi, $U\oplus W$ è la somma diretta
- $|T|$ è il determinante di $T$, $\operatorname{tr}T$ la traccia
- $V_\lambda$ è l'autospazio dell'autovalore $\lambda$

Per i simboli logici e degli insiemi c'è la [[Legenda simboli]].
