# Capitolo 5 — Il determinante

**Riferimento:** Elisa Postinghel, *Geometria e Algebra Lineare*, §§ 5.1–5.1.3, pp. 108–111 della dispensa; collegamenti ai §§ 5.2–5.3.  
**Ambito:** riepilogo degli argomenti studiati finora.

## Indice

- [5.1 — Definizione e calcolo](#51--definizione-e-calcolo)
  - [5.1.1 — Teorema di Laplace](#511--teorema-di-laplace)
  - [5.1.2 — Il teorema di Binet](#512--il-teorema-di-binet)
  - [5.1.3 — Determinante e operazioni elementari](#513--determinante-e-operazioni-elementari)
- [5.2 — Determinante, rango e invertibilità](#52--determinante-rango-e-invertibilità)
  - [5.2.1 — Determinante e basi di R^n](#521--determinante-e-basi-di-rn)
- [5.3 — Applicazioni](#53--applicazioni)
  - [5.3.1 — Determinante e sistemi lineari: teorema di Cramer](#531--determinante-e-sistemi-lineari-teorema-di-cramer)
  - [5.3.2 — Calcolo della matrice inversa](#532--calcolo-della-matrice-inversa)
    - [1. Cofattore e matrice dei cofattori](#1-cofattore-e-matrice-dei-cofattori)
    - [2. Determinante di una matrice 1×1](#2-determinante-di-una-matrice-11)
    - [3. Proposizione 19 — Inversa mediante i cofattori](#3-proposizione-19--inversa-mediante-i-cofattori)
    - [4. Inversa di una matrice 2×2 (Esempio 73)](#4-inversa-di-una-matrice-22-esempio-73)
    - [5. Esempio numerico svolto](#5-esempio-numerico-svolto)
  - [5.3.3 — Il prodotto vettoriale di vettori geometrici](#533--il-prodotto-vettoriale-di-vettori-geometrici)
    - [1. Definizione 48](#1-definizione-48)
    - [2. Osservazione 25 — Il modulo come area](#2-osservazione-25--il-modulo-come-area)
    - [3. Proprietà](#3-proprietà)
    - [4. Prodotto vettoriale in coordinate](#4-prodotto-vettoriale-in-coordinate)
    - [5. Area di un triangolo](#5-area-di-un-triangolo)
    - [6. Esempio 75 della dispensa](#6-esempio-75-della-dispensa)
    - [7. Definizione 49 — Il prodotto misto](#7-definizione-49--il-prodotto-misto)
    - [8. Osservazione 27 — Prodotto misto e determinante](#8-osservazione-27--prodotto-misto-e-determinante)
    - [9. Osservazione 28 — Prodotto misto e volume](#9-osservazione-28--prodotto-misto-e-volume)
    - [10. Esempio numerico svolto](#10-esempio-numerico-svolto)
  - [Significato geometrico](#significato-geometrico)
- [Riepilogo](#riepilogo)

## 5.1 — Definizione e calcolo

Il determinante associa a ogni matrice quadrata reale un numero reale:

```math
\large
\det:M_n(\mathbb R)\longrightarrow\mathbb R.
```

Indicando con $A_{ij}$ la sottomatrice ottenuta eliminando la riga $i$ e la colonna $j$ di $A$, la Definizione 45 della dispensa definisce ricorsivamente il determinante:

- Per $n=1$, $\det(A)=a_{11}$.
- Per $n\geq2$, si sviluppa lungo la prima colonna:

```math
\large
\det(A)=\sum_{i=1}^{n}(-1)^{i+1}a_{i1}\det(A_{i1}).
```

### Matrici 2×2

```math
\large
A=\begin{pmatrix}a&b\\c&d\end{pmatrix},
\qquad \det(A)=ad-bc.
```

Si sottrae il prodotto della diagonale secondaria da quello della diagonale principale.

<p align="center">
  <img src="figure/diagonali.svg" alt="Diagonali evidenziate">
</p>

```math
\large
\det(A)=\color{green}{ad}-\color{red}{bc}
```

🟢 Diagonale principale: prodotto da aggiungere.  
🔴 Diagonale secondaria: prodotto da sottrarre.

```math
\large
\det\begin{pmatrix}3&2\\1&4\end{pmatrix}=3\cdot4-2\cdot1=10.
```

Nota: nell'Esempio 67 della dispensa compare un refuso; il secondo prodotto corretto è $a_{12}a_{21}$.

Per una matrice triangolare superiore o diagonale, il determinante è il prodotto degli elementi della diagonale principale:

```math
\large
\det(A)=\prod_{i=1}^{n}a_{ii}.
```

## 5.1.1 — Teorema di Laplace

Il Teorema 5.1.1.1 (p. 110) generalizza la definizione precedente: si può sviluppare il determinante lungo **qualsiasi riga o colonna**, ottenendo sempre lo stesso risultato.

Sviluppo lungo la colonna $j$ fissata (formula 5.1 della dispensa):

```math
\large
\det(A)=\sum_{i=1}^{n}(-1)^{i+j}a_{ij}\det(A_{ij}).
```

Analogamente, lungo la riga $i$ fissata:

```math
\large
\det(A)=\sum_{j=1}^{n}(-1)^{i+j}a_{ij}\det(A_{ij}).
```

### Procedimento

1. Scegliere una riga o una colonna, preferibilmente quella con più zeri.
2. Per ogni elemento $a_{ij}$, eliminare la sua riga e la sua colonna.
3. Calcolare il determinante della sottomatrice $A_{ij}$, detto minore.
4. Moltiplicarlo per $a_{ij}$ e per il segno $(-1)^{i+j}$.
5. Sommare tutti i contributi. Gli elementi nulli non contribuiscono.

Schema dei segni:

<p align="center">
  <img src="figure/segni.svg" alt="Schema dei segni">
</p>

### Sviluppo lungo la prima riga di una matrice 3×3

```math
\large
A=\begin{pmatrix}a&b&c\\d&e&f\\g&h&i\end{pmatrix}
```

```math
\large
\begin{aligned}
\det(A)&=a(ei-fh)-b(di-fg)\\
&\quad+c(dh-eg).
\end{aligned}
```

Esempio del ripasso:

```math
\large
A=\begin{pmatrix}2&1&0\\1&3&2\\0&1&2\end{pmatrix}
```

#### 🟢 Primo elemento: +2

Si elimina la prima riga e la prima colonna. Lo sfondo verde evidenzia l'elemento scelto e le celle del minore corrispondente; in grigio gli elementi esclusi. Nei passaggi con segno negativo lo sfondo è rosso.

<p align="center">
  <img src="figure/laplace-1.svg" alt="Celle evidenziate del passaggio 1">
</p>

```math
\large
\color{green}{+2}\begin{vmatrix}3&2\\1&2\end{vmatrix}
=2(6-2)=8
```

#### 🔴 Secondo elemento: −1

Si elimina la prima riga e la seconda colonna.

<p align="center">
  <img src="figure/laplace-2.svg" alt="Celle evidenziate del passaggio 2">
</p>

```math
\large
\color{red}{-1}\begin{vmatrix}1&2\\0&2\end{vmatrix}
=-1(2-0)=-2
```

#### 🟢 Terzo elemento: +0

Si elimina la prima riga e la terza colonna. Poiché il coefficiente è zero, il contributo è nullo.

<p align="center">
  <img src="figure/laplace-3.svg" alt="Celle evidenziate del passaggio 3">
</p>

```math
\large
\color{green}{+0}\begin{vmatrix}1&3\\0&1\end{vmatrix}=0
```

#### Risultato finale

```math
\large
\det(A)=\color{green}{8}\color{red}{-2}+0=\boxed{6}
```

### Esempio 69 della dispensa

```math
\large
B=\begin{pmatrix}1&0&1\\-1&-1&2\\0&0&1\end{pmatrix}
```

Conviene sviluppare lungo la terza riga: contiene due zeri, quindi basta un solo termine.

```math
\large
\det(B)=(-1)^{3+3}\cdot1\cdot
\begin{vmatrix}1&0\\-1&-1\end{vmatrix}=-1.
```

Si ottiene lo stesso risultato sviluppando lungo la prima colonna, come nell'Esempio 68.

Conseguenze immediate (Osservazioni 22 e 23, p. 111):

- Una riga o colonna interamente nulla implica $\det(A)=0$, perché tutti i termini dello sviluppo sono nulli.
- $\det(A^T)=\det(A)$, perché sviluppare lungo una colonna di $A$ equivale a sviluppare lungo la corrispondente riga di $A^T$.

## 5.1.2 — Il teorema di Binet

**Riferimento:** Teorema 5.1.2.1 e Corollario 1, p. 111 della dispensa.

### Enunciato

Siano $A,B\in M_n(\mathbb R)$ due matrici quadrate dello stesso ordine. Il determinante del prodotto righe per colonne coincide con il prodotto dei determinanti:

```math
\large
\boxed{\det(AB)=\det(A)\cdot\det(B)}
```

Se conosciamo i determinanti delle due matrici, non occorre calcolare il prodotto $AB$ per determinarne il determinante.

### Esempio

```math
\large
A=\begin{pmatrix}2&1\\0&3\end{pmatrix}
\qquad
B=\begin{pmatrix}1&2\\3&4\end{pmatrix}
```

Calcoliamo separatamente:

```math
\large
\begin{aligned}
\det(A)&=2\cdot3-1\cdot0=6\\
\det(B)&=1\cdot4-2\cdot3=-2
\end{aligned}
```

Applicando Binet:

```math
\large
\det(AB)=6\cdot(-2)=\boxed{-12}
```

### Corollario 1 — Determinante della matrice inversa

Se $A$ è invertibile, allora:

```math
\large
\boxed{\det(A^{-1})=\frac{1}{\det(A)}}
```

Non occorre calcolare la matrice inversa per conoscerne il determinante. Ad esempio, se $\det(A)=6$, allora $\det(A^{-1})=\frac{1}{6}$.

### Dimostrazione

Per definizione di matrice inversa, $AA^{-1}=I_n$. Poiché il determinante della matrice identità è $1$, applicando il teorema di Binet otteniamo:

```math
\large
\det(A)\det(A^{-1})=\det(AA^{-1})=\det(I_n)=1.
```

Essendo $A$ invertibile, $\det(A)\neq0$. Dividendo entrambi i membri per $\det(A)$:

```math
\large
\boxed{\det(A^{-1})=\frac{1}{\det(A)}}
```

### Formule da ricordare

Vedi anche il [formulario generale](../Teoremi%20da%20ricordare.md).

| Operazione | Determinante |
|---|---|
| Prodotto di matrici | $\det(AB)=\det(A)\det(B)$ |
| Matrice inversa | $\det(A^{-1})=\frac{1}{\det(A)}$ |
| Matrice identità | $\det(I_n)=1$ |

## 5.1.3 — Determinante e operazioni elementari

**Riferimento:** Osservazione 24 e Proposizione 17, p. 112 della dispensa.

Per le matrici delle operazioni elementari valgono le identità:

```math
\large
\det(S_{ij})=-1,\qquad
\det(D_i(\lambda))=\lambda,\qquad
\det(E_{ij}(\mu))=1.
```

Applicando Binet si ricavano i tre casi seguenti. In tutti i casi $B$ è la matrice ottenuta da $A$ dopo l'operazione.

### 1. Scambio di due righe

```math
\large
\boxed{\det(B)=-\det(A)}
```

Lo scambio cambia il segno, ma non il valore assoluto.

```math
\large
A=\begin{pmatrix}1&2\\3&4\end{pmatrix}
\xrightarrow{R_1\leftrightarrow R_2}
B=\begin{pmatrix}3&4\\1&2\end{pmatrix}
```

```math
\large
\det(A)=1\cdot4-2\cdot3=-2,\qquad
\det(B)=3\cdot2-4\cdot1=2.
```

### 2. Moltiplicazione di una riga per uno scalare

```math
\large
\boxed{\det(B)=\lambda\det(A)}
```

Moltiplicando una sola riga per $\lambda$ (non nullo per un'operazione elementare), il determinante viene moltiplicato per lo stesso fattore.

```math
\large
\begin{pmatrix}1&2\\3&4\end{pmatrix}
\xrightarrow{R_1\leftarrow 2R_1}
\begin{pmatrix}2&4\\3&4\end{pmatrix}
```

```math
\large
\det(B)=2\cdot4-4\cdot3=-4=2\det(A).
```

### 3. Somma di un multiplo di un'altra riga

```math
\large
\boxed{\det(B)=\det(A)}
```

Sommare a una riga un multiplo di un'altra lascia invariato il determinante.

```math
\large
\begin{pmatrix}1&2\\3&4\end{pmatrix}
\xrightarrow{R_2\leftarrow R_2-3R_1}
\begin{pmatrix}1&2\\0&-2\end{pmatrix}
```

```math
\large
\det(B)=1\cdot(-2)-2\cdot0=-2=\det(A).
```

### Calcolo del determinante mediante Gauss

Riduciamo $A$ a una matrice triangolare superiore $A'$ usando soltanto scambi di righe e somme di multipli di altre righe. Se $s$ è il numero di scambi, ogni scambio introduce un fattore $-1$, mentre le somme non modificano il determinante. Quindi:

```math
\large
\det(A')=(-1)^s\det(A).
```

Poiché $(-1)^s$ vale $1$ oppure $-1$ ed è uguale al proprio inverso:

```math
\large
\boxed{\det(A)=(-1)^s\det(A')}.
```

Essendo $A'$ triangolare, il suo determinante è il prodotto degli elementi della diagonale principale:

```math
\large
\boxed{\det(A)=(-1)^s\prod_{i=1}^{n}a'_{ii}}
```

#### Spiegazione della formula

| Simbolo | Significato |
|---|---|
| $A$ | Matrice originale |
| $A'$ | Matrice triangolare ottenuta con Gauss |
| $s$ | Numero di scambi di righe |
| $n$ | Ordine della matrice quadrata |
| $a'_{ii}$ | Elemento della diagonale principale in posizione $(i,i)$ |
| $\prod$ | Produttoria: moltiplica gli elementi indicati |

Per una matrice di ordine 3, la produttoria si sviluppa così:

```math
\large
\det(A)=(-1)^s a'_{11}a'_{22}a'_{33}.
```

Se gli scambi sono pari (anche zero), il fattore è $+1$; se sono dispari, è $-1$.

#### Esempio senza scambi

```math
\large
A=\begin{pmatrix}1&2&3\\2&5&8\\3&7&12\end{pmatrix}
```

Applicando $R_2\leftarrow R_2-2R_1$ e $R_3\leftarrow R_3-3R_1$:

```math
\large
\begin{pmatrix}1&2&3\\0&1&2\\0&1&3\end{pmatrix}
\xrightarrow{R_3\leftarrow R_3-R_2}
A'=\begin{pmatrix}1&2&3\\0&1&2\\0&0&1\end{pmatrix}
```

```math
\large
\det(A)=(-1)^0\cdot1\cdot1\cdot1=\boxed{1}.
```

#### Esempio con uno scambio

Supponiamo che, dopo un solo scambio e eventuali somme di multipli di righe, si ottenga:

```math
\large
A'=\begin{pmatrix}2&4&1\\0&3&5\\0&0&4\end{pmatrix}
```

Il prodotto della diagonale è $2\cdot3\cdot4=24$. Lo scambio impone di cambiare il segno:

```math
\large
\det(A)=(-1)^1\cdot24=\boxed{-24}.
```

**Attenzione:** la formula precedente presuppone che non siano state moltiplicate singole righe per scalari. Se si effettuano anche tali operazioni, bisogna dividere per il prodotto dei rispettivi fattori non nulli.

Il metodo di Gauss è generalmente più efficiente di Laplace per matrici di ordine elevato.

## 5.2 — Determinante, rango e invertibilità

**Riferimento:** Proposizione 18, p. 113 della dispensa.

Per ogni matrice quadrata $A\in M_n(\mathbb R)$ le seguenti condizioni sono equivalenti:

```math
\large\boxed{\det(A)\neq0\iff\mathrm{rg}(A)=n\iff A\text{ invertibile}}
```

Conoscendo una sola delle tre condizioni, sappiamo che anche le altre due sono verificate.

### Dimostrazione

L'equivalenza tra rango massimo e invertibilità è già stata dimostrata nei capitoli precedenti.

Riduciamo $A$ a una matrice a scalini $A'$ mediante operazioni elementari. La Proposizione 17 garantisce che ogni operazione lascia invariato il determinante oppure lo moltiplica per uno scalare non nullo. Di conseguenza:

```math
\large\det(A)\neq0\iff\det(A')\neq0.
```

La matrice quadrata a scalini $A'$ è triangolare superiore. Il suo determinante è il prodotto dei coefficienti sulla diagonale principale:

```math
\large\det(A')=\prod_{i=1}^{n}a'_{ii}.
```

Questo prodotto è diverso da zero se e solo se tutti gli elementi diagonali sono non nulli, ossia se $A'$ possiede $n$ pivot. Poiché le operazioni elementari conservano il rango:

```math
\large\det(A')\neq0\iff\mathrm{rg}(A')=n\iff\mathrm{rg}(A)=n.
```

Si ottiene così l'equivalenza richiesta.

### Esempi illustrativi

**Tre pivot: rango massimo.**

```math
\large A'=\begin{pmatrix}
\color{green}{2}&4&1\\
0&\color{green}{3}&5\\
0&0&\color{green}{4}
\end{pmatrix}
```

```math
\large\det(A')=2\cdot3\cdot4=24\neq0.
```

Il rango è 3 e la matrice originale è invertibile.

**Due pivot: rango non massimo.**

```math
\large A'=\begin{pmatrix}
\color{green}{2}&4&1\\
0&\color{green}{3}&5\\
0&0&\color{red}{0}
\end{pmatrix}
```

```math
\large\det(A')=2\cdot3\cdot0=0.
```

Il rango è 2 e la matrice originale non è invertibile.

**Attenzione:** se $\det(A)=0$, sappiamo soltanto che il rango è minore di $n$. Per determinare il rango esatto occorrono ulteriori calcoli.

## 5.2.1 — Determinante e basi di R^n

**Riferimento:** Corollario 2 ed Esempio 71, p. 113 della dispensa.

Una base è un sistema di generatori linearmente indipendenti. Dati esattamente $n$ vettori $v_1,\ldots,v_n\in\mathbb R^n$, disponiamoli per colonne:

```math
\large A=[v_1\mid\cdots\mid v_n].
```

Il rango di $A$ è massimo se e solo se i vettori costituiscono una base di $\mathbb R^n$. Applicando la Proposizione 18 otteniamo il Corollario 2:

```math
\large\boxed{\{v_1,\ldots,v_n\}\text{ base di }\mathbb R^n\iff\det(A)\neq0}
```

### Interpretazione geometrica

In $\mathbb R^2$, due vettori linearmente indipendenti generano tutto il piano e hanno determinante non nullo. Due vettori non nulli proporzionali generano soltanto una retta e hanno determinante nullo (se entrambi sono nulli, generano soltanto lo zero).

### Esempio 71 della dispensa

Dati

```math
\large v_1=(1,1,3),\quad v_2=(2,1,7),\quad v_3=(2,3,6-k),
```

determiniamo per quali valori di $k\in\mathbb R$ costituiscono una base di $\mathbb R^3$.

Costruiamo la matrice disponendo i vettori per colonne:

```math
\large A=\begin{pmatrix}
\color{green}{1}&\color{blue}{2}&\color{orange}{2}\\
\color{green}{1}&\color{blue}{1}&\color{orange}{3}\\
\color{green}{3}&\color{blue}{7}&\color{orange}{6-k}
\end{pmatrix}.
```

Sviluppiamo con Laplace lungo la prima riga:

```math
\large
\begin{aligned}
\det(A)&=1((6-k)-3\cdot7)\\
&\quad-2((6-k)-3\cdot3)+2(7-3)\\
&=(-15-k)-2(-3-k)+8\\
&=-15-k+6+2k+8\\
&=k-1.
\end{aligned}
```

Affinché i vettori costituiscano una base imponiamo:

```math
\large k-1\neq0\iff\boxed{k\neq1}.
```

Per $k=1$ sono linearmente dipendenti e non costituiscono una base.

### Teoremi da ricordare

| Proprietà (matrice quadrata di ordine $n$) | Condizione equivalente |
|---|---|
| Rango massimo | $\det(A)\neq0$ |
| Matrice invertibile | $\det(A)\neq0$ |
| $n$ colonne linearmente indipendenti | $\det(A)\neq0$ |
| Colonne che costituiscono una base di $\mathbb R^n$ | $\det(A)\neq0$ |
| Colonne linearmente dipendenti | $\det(A)=0$ |

Vedi anche [Teoremi da ricordare](../Teoremi%20da%20ricordare.md).

## 5.3 — Applicazioni

### Sistemi lineari — Richiamo

Dato $Ax=b$ con $A$ quadrata:

- Se $\det(A)\neq0$, esiste un'unica soluzione per ogni $b$, data da $x=A^{-1}b$.
- Se $\det(A)=0$, esistono infinite soluzioni oppure nessuna soluzione.

Nel secondo caso si usa Rouché–Capelli: il sistema è compatibile se e solo se

```math
\large
\mathrm{rg}(A)=\mathrm{rg}(A\mid b).
```

Se i ranghi coincidono e sono inferiori al numero $n$ di incognite, le soluzioni dipendono da $n-\mathrm{rg}(A)$ parametri liberi.

### 5.3.1 — Determinante e sistemi lineari: teorema di Cramer

**Riferimento:** Teorema 5.3.1.1 ed Esempio 72, pp. 114–115 della dispensa.

#### Enunciato

Dato un sistema lineare quadrato $Ax=b$ di ordine $n$, se $\det(A)\neq0$ il sistema ammette un'unica soluzione. Indicando con $A_j(b)$ la matrice ottenuta sostituendo la colonna $j$ di $A$ con la colonna dei termini noti $b$, si ha:

```math
\large\boxed{x_j=\frac{\det(A_j(b))}{\det(A)}}\qquad j=1,\ldots,n.
```

#### Procedimento

1. Calcolare il determinante della matrice originale $A$.
2. Verificare che sia diverso da zero.
3. Per ogni incognita $x_j$, sostituire la colonna corrispondente con $b$, lasciando inalterate tutte le altre colonne.
4. Calcolare il determinante della matrice modificata e dividerlo per $\det(A)$.

Il denominatore è sempre lo stesso: cambia solamente il numeratore. Non si calcola il determinante dell'incognita, ma quello della matrice modificata.

#### Esempio 72 della dispensa

```math
\large
\begin{cases}
x+y+z=3\\
3x-2z=-5\\
2x+y-z=0
\end{cases}
```

```math
\large A=\begin{pmatrix}1&1&1\\3&0&-2\\2&1&-1\end{pmatrix},
\qquad b=\begin{pmatrix}3\\-5\\0\end{pmatrix}
```

**Passaggio 1 — Determinante della matrice originale**

```math
\large
\begin{aligned}
\det(A)&=1(0\cdot(-1)-(-2)\cdot1)\\
&\quad-1(3\cdot(-1)-(-2)\cdot2)\\
&\quad+1(3\cdot1-0\cdot2)\\
&=2-1+3=\boxed{4}.
\end{aligned}
```

Poiché il determinante è diverso da zero, possiamo applicare Cramer.

**Passaggio 2 — Calcolo di x**

Sostituiamo la prima colonna (coefficienti di $x$) con il vettore dei termini noti, evidenziato in verde.

```math
\large A_1(b)=\begin{pmatrix}
\color{green}{3}&1&1\\
\color{green}{-5}&0&-2\\
\color{green}{0}&1&-1
\end{pmatrix}
```

Sviluppiamo con Laplace sulla prima riga.

Primo elemento:

```math
\large +3\begin{vmatrix}0&-2\\1&-1\end{vmatrix}
=3(0+2)=6
```

Secondo elemento:

```math
\large -1\begin{vmatrix}-5&-2\\0&-1\end{vmatrix}
=-1(5-0)=-5
```

Terzo elemento:

```math
\large +1\begin{vmatrix}-5&0\\0&1\end{vmatrix}
=1(-5-0)=-5
```

```math
\large \det(A_1(b))=6-5-5=-4,
\qquad \boxed{x=\frac{-4}{4}=-1}.
```

**Passaggio 3 — Calcolo di y**

Sostituiamo la seconda colonna.

```math
\large A_2(b)=\begin{pmatrix}
1&\color{green}{3}&1\\
3&\color{green}{-5}&-2\\
2&\color{green}{0}&-1
\end{pmatrix}
```

```math
\large
\begin{aligned}
\det(A_2(b))&=1(5-0)-3(-3+4)+1(0+10)\\
&=5-3+10=12.
\end{aligned}
```

```math
\large\boxed{y=\frac{12}{4}=3}
```

**Passaggio 4 — Calcolo di z**

Sostituiamo la terza colonna.

```math
\large A_3(b)=\begin{pmatrix}
1&1&\color{green}{3}\\
3&0&\color{green}{-5}\\
2&1&\color{green}{0}
\end{pmatrix}
```

```math
\large
\begin{aligned}
\det(A_3(b))&=1(0+5)-1(0+10)+3(3-0)\\
&=5-10+9=4.
\end{aligned}
```

```math
\large\boxed{z=\frac44=1}
```

**Soluzione finale**

```math
\large\boxed{(x,y,z)=(-1,3,1)}
```

Verifica nel sistema originale:

```math
\large
\begin{cases}
-1+3+1=3\\
3(-1)-2(1)=-5\\
2(-1)+3-1=0
\end{cases}
```

#### Dimostrazione del teorema

Sia $x$ l'unica soluzione di $Ax=b$ (esiste perché $A$ è invertibile). Indichiamo con $I_j(x)$ la matrice identità nella quale la colonna $j$ è sostituita dal vettore $x$.

Sviluppando lungo tale colonna, tutti i termini eccetto quello in posizione $(j,j)$ si annullano, e si ottiene:

```math
\large \det(I_j(x))=x_j.
```

Moltiplicando $A$ per $I_j(x)$, tutte le colonne di $A$ rimangono inalterate tranne la colonna $j$, che diventa $Ax=b$. Pertanto:

```math
\large AI_j(x)=A_j(b).
```

Per il teorema di Binet:

```math
\large
\det(A_j(b))=\det(AI_j(x))=\det(A)\det(I_j(x))=\det(A)x_j.
```

Poiché $\det(A)\neq0$, dividiamo entrambi i membri per $\det(A)$:

```math
\large\boxed{x_j=\frac{\det(A_j(b))}{\det(A)}}.
```

#### Teoremi da ricordare

| Proprietà | Formula |
|---|---|
| Condizione di applicabilità (sistema quadrato) | $\det(A)\neq0$ |
| Prima incognita | $x_1=\frac{\det(A_1(b))}{\det(A)}$ |
| Generica incognita | $x_j=\frac{\det(A_j(b))}{\det(A)}$ |

Cramer è particolarmente utile per calcolare una singola incognita. Se $\det(A)=0$, la regola non è applicabile e occorre studiare la compatibilità mediante Rouché–Capelli e Gauss.

Vedi anche [Teoremi da ricordare](../Teoremi%20da%20ricordare.md).

### 5.3.2 — Calcolo della matrice inversa

**Riferimento:** Definizione 47, Proposizione 19 ed Esempio 73, p. 115 della dispensa.

#### 1. Cofattore e matrice dei cofattori

Sia $A=[a_{ij}]$ una matrice quadrata di ordine $n\geq2$. Il cofattore dell'elemento $a_{ij}$ è:

```math
\large\boxed{a'_{ij}=(-1)^{i+j}\det(A_{ij})}
```

Qui $A_{ij}$ è la sottomatrice ottenuta eliminando la riga $i$ e la colonna $j$. Il fattore $(-1)^{i+j}$ determina il segno. Il procedimento è quello dello sviluppo di Laplace, ma **senza moltiplicare per l'elemento selezionato**.

<p align="center">
  <img src="figure/segni.svg" alt="Schema alternato dei segni dei cofattori">
</p>

Per esempio, data la matrice

```math
\large A=\begin{pmatrix}2&1&3\\1&2&0\\0&1&2\end{pmatrix},
```

per calcolare $a'_{12}$ eliminiamo la prima riga e la seconda colonna:

```math
\large A_{12}=\begin{pmatrix}1&0\\0&2\end{pmatrix}.
```

```math
\large a'_{12}=(-1)^{1+2}\begin{vmatrix}1&0\\0&2\end{vmatrix}
=-1(1\cdot2-0\cdot0)=\boxed{-2}.
```

Ripetendo il procedimento per ogni posizione si ottiene la matrice dei cofattori $A'=[a'_{ij}]$.

#### 2. Determinante di una matrice 1×1

Il determinante di una matrice di ordine uno coincide con il suo unico elemento:

```math
\large\det([u])=u,\qquad \det([5])=5.
```

Questa è la base della definizione ricorsiva del determinante. Pertanto, nel calcolo dei cofattori di una matrice 2×2, dopo aver eliminato una riga e una colonna rimane un solo numero: basta applicargli il segno del cofattore. Non occorre moltiplicare diagonali.

- Matrice 3×3: ogni cofattore richiede un determinante 2×2.
- Matrice 2×2: ogni cofattore richiede un determinante 1×1.

#### 3. Proposizione 19 — Inversa mediante i cofattori

Sia $A$ una matrice quadrata invertibile e $A'$ la sua matrice dei cofattori. Allora:

```math
\large\boxed{A^{-1}=\frac{1}{\det(A)}(A')^T}
```

Il metodo è applicabile soltanto se $\det(A)\neq0$.

1. Calcolare il determinante della matrice originale.
2. Calcolare tutti i cofattori e costruire $A'$.
3. Trasporre $A'$, scambiando righe e colonne.
4. Dividere ogni elemento della trasposta per il determinante di $A$.

**Non dimenticare la trasposizione:** in generale la matrice dei cofattori non coincide con la sua trasposta.

#### 4. Inversa di una matrice 2×2 (Esempio 73)

```math
\large A=\begin{pmatrix}a&b\\c&d\end{pmatrix},\qquad \det(A)=ad-bc.
```

Calcoliamo i quattro cofattori:

```math
\large
\begin{aligned}
a'_{11}&=(-1)^2d=d\\
a'_{12}&=(-1)^3c=-c\\
a'_{21}&=(-1)^3b=-b\\
a'_{22}&=(-1)^4a=a.
\end{aligned}
```

La matrice dei cofattori e la sua trasposta sono:

```math
\large A'=\begin{pmatrix}d&-c\\-b&a\end{pmatrix},
\qquad (A')^T=\begin{pmatrix}d&-b\\-c&a\end{pmatrix}.
```

Dividendo per il determinante:

```math
\large\boxed{A^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}}
```

Scorciatoia per le matrici 2×2 invertibili: scambiare gli elementi della diagonale principale, cambiare il segno degli elementi della diagonale secondaria e dividere tutto per il determinante.

#### 5. Esempio numerico svolto

```math
\large A=\begin{pmatrix}3&2\\1&4\end{pmatrix},
\qquad \det(A)=3\cdot4-2\cdot1=10.
```

Calcoliamo i cofattori. Il numero colorato è quello che rimane dopo aver eliminato la riga e la colonna corrispondenti.

```math
\large
\begin{aligned}
a'_{11}&=(-1)^{1+1}\cdot\color{green}{4}=4\\
a'_{12}&=(-1)^{1+2}\cdot\color{red}{1}=-1\\
a'_{21}&=(-1)^{2+1}\cdot\color{red}{2}=-2\\
a'_{22}&=(-1)^{2+2}\cdot\color{green}{3}=3.
\end{aligned}
```

Matrice dei cofattori:

```math
\large A'=\begin{pmatrix}4&-1\\-2&3\end{pmatrix}.
```

Trasposta:

```math
\large (A')^T=\begin{pmatrix}4&-2\\-1&3\end{pmatrix}.
```

Dividiamo per 10:

```math
\large\boxed{A^{-1}=\begin{pmatrix}\frac25&-\frac15\\-\frac1{10}&\frac3{10}\end{pmatrix}}
```

Verifica:

```math
\large AA^{-1}=\begin{pmatrix}1&0\\0&1\end{pmatrix}.
```

#### Formule da ricordare

| Proprietà | Formula |
|---|---|
| Determinante di ordine uno | $\det([u])=u$ |
| Cofattore | $a'_{ij}=(-1)^{i+j}\det(A_{ij})$ |
| Matrice inversa | $A^{-1}=\frac{1}{\det(A)}(A')^T$ |
| Condizione di applicabilità | $\det(A)\neq0$ |

Vedi anche [Teoremi da ricordare](../Teoremi%20da%20ricordare.md).

### 5.3.3 — Il prodotto vettoriale di vettori geometrici

**Riferimento:** Definizioni 48–49, Osservazioni 25–28 ed Esempio 75, pp. 116–121 della dispensa.

Nel [Capitolo 1](../Geometria%20nello%20spazio%20tridimensionale/Geometria%20nello%20spazio%20tridimensionale.md) abbiamo visto la somma, il prodotto per uno scalare e il prodotto scalare. Il prodotto scalare restituisce un **numero**; il prodotto vettoriale, dati due vettori di $V^3$, restituisce un **vettore** perpendicolare a entrambi.

#### 1. Definizione 48

Siano $\mathbf v,\mathbf w\in V^3$.

- Se almeno uno dei due è il vettore nullo, $\mathbf v\times\mathbf w=\mathbf 0$.
- Altrimenti $\mathbf u=\mathbf v\times\mathbf w$ è il vettore che ha:
  - **modulo** $|\mathbf u|=|\mathbf v|\,|\mathbf w|\,\mathrm{sen}\,\theta$, dove $\theta\in[0,\pi]$ è l'angolo tra i due vettori applicati nello stesso punto;
  - **direzione** ortogonale sia a $\mathbf v$ sia a $\mathbf w$;
  - **verso** dato dalla regola della mano destra: dita lungo $\mathbf v$, piegate verso $\mathbf w$, il pollice indica $\mathbf v\times\mathbf w$.

Se i vettori sono paralleli, $\theta=0$ oppure $\theta=\pi$, quindi $\mathrm{sen}\,\theta=0$:

```math
\large\boxed{\mathbf v\parallel\mathbf w\implies\mathbf v\times\mathbf w=\mathbf 0}
```

In particolare $\mathbf v\times\mathbf v=\mathbf 0$ per ogni vettore.

#### 2. Osservazione 25 — Il modulo come area

Se $\mathbf v,\mathbf w$ sono non nulli e non paralleli, il modulo del prodotto vettoriale è l'area del parallelogramma da essi individuato:

```math
\large\boxed{|\mathbf v\times\mathbf w|=\text{area del parallelogramma}}
```

<p align="center">
  <img src="figure/prodotto-vettoriale.svg" alt="Parallelogramma generato da v e w e prodotto vettoriale ortogonale">
</p>

**Dimostrazione.** Prendiamo $\mathbf v$ come base del parallelogramma. L'altezza è il cateto opposto all'angolo $\theta$ nel triangolo rettangolo di ipotenusa $|\mathbf w|$, quindi $h=|\mathbf w|\,\mathrm{sen}\,\theta$. Pertanto:

```math
\large\text{area}=|\mathbf v|\cdot h=|\mathbf v|\,|\mathbf w|\,\mathrm{sen}\,\theta=|\mathbf v\times\mathbf w|.
```

#### 3. Proprietà

Per ogni $\mathbf v,\mathbf w,\mathbf u\in V^3$ e $\lambda\in\mathbb R$:

| Proprietà | Formula |
|---|---|
| Anticommutativa | $\mathbf v\times\mathbf w=-\,\mathbf w\times\mathbf v$ |
| Omogeneità | $(\lambda\mathbf v)\times\mathbf w=\mathbf v\times(\lambda\mathbf w)=\lambda(\mathbf v\times\mathbf w)$ |
| Distributiva a destra | $(\mathbf v+\mathbf w)\times\mathbf u=\mathbf v\times\mathbf u+\mathbf w\times\mathbf u$ |
| Distributiva a sinistra | $\mathbf v\times(\mathbf w+\mathbf u)=\mathbf v\times\mathbf w+\mathbf v\times\mathbf u$ |

**Attenzione:** il prodotto vettoriale **non è commutativo**: scambiando l'ordine il vettore cambia verso.

#### 4. Prodotto vettoriale in coordinate

Siano $\mathbf i,\mathbf j,\mathbf k$ i versori degli assi $x$, $y$, $z$ (vettori di modulo $1$). I loro prodotti si ricavano direttamente dalla definizione. Per esempio, per $\mathbf i\times\mathbf j$:

- modulo: $1\cdot1\cdot\mathrm{sen}\,90°=1$;
- direzione: perpendicolare all'asse $x$ e all'asse $y$, quindi l'asse $z$;
- verso: dita lungo $x$, piegate verso $y$, il pollice va in su.

```math
\large \mathbf i\times\mathbf j=\mathbf k,\qquad \mathbf j\times\mathbf i=-\mathbf k\ \text{(anticommutativa)},\qquad \mathbf i\times\mathbf i=\mathbf 0\ \text{(paralleli)}.
```

Ripetendo il ragionamento si ottiene la tabella 5.2 della dispensa (riga $\times$ colonna):

| $\times$ | $\mathbf i$ | $\mathbf j$ | $\mathbf k$ |
|---|---|---|---|
| $\mathbf i$ | $\mathbf 0$ | $\mathbf k$ | $-\mathbf j$ |
| $\mathbf j$ | $-\mathbf k$ | $\mathbf 0$ | $\mathbf i$ |
| $\mathbf k$ | $\mathbf j$ | $-\mathbf i$ | $\mathbf 0$ |

Per ricordarla si scrivono i versori in cerchio, $\mathbf i\to\mathbf j\to\mathbf k\to\mathbf i$:

🟢 Moltiplicando nel verso delle frecce si ottiene il terzo versore con segno $+$ (es. $\mathbf j\times\mathbf k=\mathbf i$).  
🔴 Moltiplicando contro le frecce si ottiene con segno $-$ (es. $\mathbf k\times\mathbf j=-\mathbf i$).

**Osservazione 26.** Scrivendo $\mathbf v=v_1\mathbf i+v_2\mathbf j+v_3\mathbf k$ e $\mathbf w=w_1\mathbf i+w_2\mathbf j+w_3\mathbf k$ e usando la distributività e la tabella:

```math
\large\boxed{\mathbf v\times\mathbf w=(v_2w_3-v_3w_2,\;v_3w_1-v_1w_3,\;v_1w_2-v_2w_1)}
```

Ogni componente è il determinante di una matrice 2×2. La formula si ricorda come un determinante "formale" 3×3, con i versori nella prima riga, sviluppato con Laplace lungo la prima riga (§ 5.1.1). In blu le coordinate di $\mathbf v$, in arancione quelle di $\mathbf w$:

```math
\large
\mathbf v\times\mathbf w=\det\begin{pmatrix}\mathbf i&\mathbf j&\mathbf k\\\color{blue}{v_1}&\color{blue}{v_2}&\color{blue}{v_3}\\\color{orange}{w_1}&\color{orange}{w_2}&\color{orange}{w_3}\end{pmatrix}
```

```math
\large
\begin{aligned}
&=\color{green}{+}\,\mathbf i\begin{vmatrix}\color{blue}{v_2}&\color{blue}{v_3}\\\color{orange}{w_2}&\color{orange}{w_3}\end{vmatrix}
\color{red}{-}\,\mathbf j\begin{vmatrix}\color{blue}{v_1}&\color{blue}{v_3}\\\color{orange}{w_1}&\color{orange}{w_3}\end{vmatrix}\\
&\quad\color{green}{+}\,\mathbf k\begin{vmatrix}\color{blue}{v_1}&\color{blue}{v_2}\\\color{orange}{w_1}&\color{orange}{w_2}\end{vmatrix}.
\end{aligned}
```

🟢 Termini con segno $+$.  
🔴 Termine con segno $-$.

I segni seguono lo [schema dei segni](#511--teorema-di-laplace): **non dimenticare il segno meno davanti a $\mathbf j$.**

#### 5. Area di un triangolo

Dati tre punti non allineati $A,B,C$, il triangolo $ABC$ è metà del parallelogramma individuato da $\overrightarrow{AB}$ e $\overrightarrow{AC}$:

```math
\large\boxed{\mathrm{Area}(ABC)=\frac{|\overrightarrow{AB}\times\overrightarrow{AC}|}{2}}
```

#### 6. Esempio 75 della dispensa

Dati $A=(1,0,1)$, $B=(3,1,1)$, $C=(1,1,2)$, calcoliamo l'area del triangolo $ABC$.

```math
\large
\mathbf v=\overrightarrow{AB}=B-A=\color{blue}{(2,1,0)},\qquad
\mathbf w=\overrightarrow{AC}=C-A=\color{orange}{(0,1,1)}.
```

In blu la riga di $\overrightarrow{AB}$, in arancione quella di $\overrightarrow{AC}$:

```math
\large
\overrightarrow{AB}\times\overrightarrow{AC}=\det\begin{pmatrix}\mathbf i&\mathbf j&\mathbf k\\\color{blue}{2}&\color{blue}{1}&\color{blue}{0}\\\color{orange}{0}&\color{orange}{1}&\color{orange}{1}\end{pmatrix}
```

##### 🟢 Componente lungo i

Si eliminano la prima riga e la prima colonna. Lo sfondo verde evidenzia il versore scelto e le celle del minore corrispondente; in grigio gli elementi esclusi. Nei passaggi con segno negativo lo sfondo è rosso.

<p align="center">
  <img src="figure/prodotto-vettoriale-1.svg" alt="Celle evidenziate della componente 1">
</p>

```math
\large \color{green}{+}\,\mathbf i\begin{vmatrix}\color{blue}{1}&\color{blue}{0}\\\color{orange}{1}&\color{orange}{1}\end{vmatrix}=(1\cdot1-0\cdot1)\,\mathbf i=\mathbf i
```

##### 🔴 Componente lungo j

Si eliminano la prima riga e la seconda colonna.

<p align="center">
  <img src="figure/prodotto-vettoriale-2.svg" alt="Celle evidenziate della componente 2">
</p>

```math
\large \color{red}{-}\,\mathbf j\begin{vmatrix}\color{blue}{2}&\color{blue}{0}\\\color{orange}{0}&\color{orange}{1}\end{vmatrix}=-(2\cdot1-0\cdot0)\,\mathbf j=-2\mathbf j
```

##### 🟢 Componente lungo k

Si eliminano la prima riga e la terza colonna.

<p align="center">
  <img src="figure/prodotto-vettoriale-3.svg" alt="Celle evidenziate della componente 3">
</p>

```math
\large \color{green}{+}\,\mathbf k\begin{vmatrix}\color{blue}{2}&\color{blue}{1}\\\color{orange}{0}&\color{orange}{1}\end{vmatrix}=(2\cdot1-1\cdot0)\,\mathbf k=2\mathbf k
```

##### Risultato

```math
\large \overrightarrow{AB}\times\overrightarrow{AC}=\color{green}{\mathbf i}\color{red}{-2\mathbf j}\color{green}{+2\mathbf k}=(1,-2,2)
```

```math
\large |\overrightarrow{AB}\times\overrightarrow{AC}|=\sqrt{1+4+4}=3,
\qquad \boxed{\mathrm{Area}(ABC)=\frac32}
```

Verifica: il risultato è ortogonale a entrambi i vettori di partenza.

```math
\large
(1,-2,2)\cdot(2,1,0)=2-2+0=0,\qquad
(1,-2,2)\cdot(0,1,1)=0-2+2=0.
```

#### 7. Definizione 49 — Il prodotto misto

Dati $\mathbf v,\mathbf w,\mathbf u\in V^3$, il prodotto misto è lo **scalare**

```math
\large \mathbf v\cdot(\mathbf w\times\mathbf u).
```

Si calcola prima il prodotto vettoriale (un vettore), poi il prodotto scalare con $\mathbf v$ (un numero). L'ordine delle parentesi è obbligato: $(\mathbf v\cdot\mathbf w)\times\mathbf u$ non ha senso, perché $\mathbf v\cdot\mathbf w$ è un numero.

#### 8. Osservazione 27 — Prodotto misto e determinante

Con $\mathbf v=(v_1,v_2,v_3)$, $\mathbf w=(w_1,w_2,w_3)$, $\mathbf u=(u_1,u_2,u_3)$:

```math
\large\boxed{\color{blue}{\mathbf v}\cdot(\color{orange}{\mathbf w}\times\color{purple}{\mathbf u})=\det\begin{pmatrix}\color{blue}{v_1}&\color{blue}{v_2}&\color{blue}{v_3}\\\color{orange}{w_1}&\color{orange}{w_2}&\color{orange}{w_3}\\\color{purple}{u_1}&\color{purple}{u_2}&\color{purple}{u_3}\end{pmatrix}}
```

I tre vettori vanno disposti **per righe**, nello stesso ordine in cui compaiono nel prodotto misto: in blu $\mathbf v$, in arancione $\mathbf w$, in viola $\mathbf u$.

**Dimostrazione.** Per l'Osservazione 26:

```math
\large \mathbf w\times\mathbf u=(w_2u_3-w_3u_2,\;w_3u_1-w_1u_3,\;w_1u_2-w_2u_1).
```

Facendo il prodotto scalare con $\mathbf v$:

```math
\large
\begin{aligned}
\mathbf v\cdot(\mathbf w\times\mathbf u)&=\color{green}{+}\color{blue}{v_1}(w_2u_3-w_3u_2)\\
&\quad\color{red}{-}\color{blue}{v_2}(w_1u_3-w_3u_1)\\
&\quad\color{green}{+}\color{blue}{v_3}(w_1u_2-w_2u_1).
\end{aligned}
```

Il termine centrale è stato riscritto raccogliendo il segno: $v_2(w_3u_1-w_1u_3)=-v_2(w_1u_3-w_3u_1)$. È esattamente lo sviluppo di Laplace lungo la prima riga della matrice dell'enunciato, con gli elementi della prima riga (in blu) e i segni $\color{green}{+}\,\color{red}{-}\,\color{green}{+}$.

Nota: nella dimostrazione della dispensa compare un refuso; il prodotto da calcolare è $\mathbf w\times\mathbf u$, non $\mathbf v\times\mathbf w$.

**Conseguenza.**

```math
\large\boxed{\mathbf v\cdot(\mathbf w\times\mathbf u)=0\iff\mathbf v,\mathbf w,\mathbf u\text{ linearmente dipendenti}}
```

La matrice con i vettori per righe è la trasposta di quella con i vettori per colonne. Poiché $\det(A^T)=\det(A)$ (Osservazione 23), per il [Corollario 2](#521--determinante-e-basi-di-rn) il determinante è nullo se e solo se i tre vettori sono linearmente dipendenti.

Geometricamente: tre vettori dipendenti sono **complanari**, cioè giacciono su uno stesso piano.

#### 9. Osservazione 28 — Prodotto misto e volume

Se $\mathbf v,\mathbf w,\mathbf u$ sono linearmente indipendenti, individuano un parallelepipedo il cui volume è

```math
\large\boxed{V=|\mathbf v\cdot(\mathbf w\times\mathbf u)|}
```

La dispensa scrive l'uguaglianza senza valore assoluto; in generale il prodotto misto può essere negativo (dipende dall'orientazione dei tre vettori), mentre il volume è sempre positivo.

**Dimostrazione.** La base è il parallelogramma individuato da $\mathbf w$ e $\mathbf u$, di area $|\mathbf w\times\mathbf u|$ (Osservazione 25). Sia $\theta$ l'angolo tra $\mathbf v$ e $\mathbf w\times\mathbf u$, che è perpendicolare alla base. L'altezza è la proiezione di $\mathbf v$ su tale direzione, cioè $|\mathbf v|\,|\cos\theta|$. Quindi:

```math
\large V=|\mathbf w\times\mathbf u|\,|\mathbf v|\,|\cos\theta|=|\mathbf v\cdot(\mathbf w\times\mathbf u)|,
```

dove l'ultima uguaglianza segue dalla definizione di prodotto scalare.

#### 10. Esempio numerico svolto

Calcoliamo il volume del parallelepipedo individuato da

```math
\large \mathbf v=\color{blue}{(1,0,1)},\quad \mathbf w=\color{orange}{(2,1,0)},\quad \mathbf u=\color{purple}{(0,1,1)}.
```

Disponiamo i vettori per righe (blu, arancione, viola):

```math
\large \det\begin{pmatrix}\color{blue}{1}&\color{blue}{0}&\color{blue}{1}\\\color{orange}{2}&\color{orange}{1}&\color{orange}{0}\\\color{purple}{0}&\color{purple}{1}&\color{purple}{1}\end{pmatrix}
```

Sviluppiamo lungo la prima riga. Per ogni elemento della prima riga si eliminano la sua riga e la sua colonna.

##### 🟢 Primo elemento: +1

<p align="center">
  <img src="figure/prodotto-misto-1.svg" alt="Celle evidenziate del passaggio 1">
</p>

```math
\large \color{green}{+}\color{blue}{1}\begin{vmatrix}\color{orange}{1}&\color{orange}{0}\\\color{purple}{1}&\color{purple}{1}\end{vmatrix}=1(1\cdot1-0\cdot1)=1
```

##### 🔴 Secondo elemento: −0

<p align="center">
  <img src="figure/prodotto-misto-2.svg" alt="Celle evidenziate del passaggio 2">
</p>

```math
\large \color{red}{-}\color{blue}{0}\begin{vmatrix}\color{orange}{2}&\color{orange}{0}\\\color{purple}{0}&\color{purple}{1}\end{vmatrix}=0
```

Il coefficiente è zero, quindi il contributo è nullo.

##### 🟢 Terzo elemento: +1

<p align="center">
  <img src="figure/prodotto-misto-3.svg" alt="Celle evidenziate del passaggio 3">
</p>

```math
\large \color{green}{+}\color{blue}{1}\begin{vmatrix}\color{orange}{2}&\color{orange}{1}\\\color{purple}{0}&\color{purple}{1}\end{vmatrix}=1(2\cdot1-1\cdot0)=2
```

##### Risultato

```math
\large \det=\color{green}{1}\color{red}{-0}\color{green}{+2}=3
```

```math
\large \boxed{V=|3|=3}
```

Controllo: $\mathbf w\times\mathbf u=(1,-2,2)$ è lo stesso vettore dell'Esempio 75, e $\mathbf v\cdot(1,-2,2)=1+0+2=3$. Poiché il risultato è diverso da zero, i tre vettori sono anche linearmente indipendenti.

#### Formule da ricordare

| Proprietà | Formula |
|---|---|
| Modulo | $\lvert\mathbf v\times\mathbf w\rvert=\lvert\mathbf v\rvert\,\lvert\mathbf w\rvert\,\mathrm{sen}\,\theta$ |
| Vettori paralleli | $\mathbf v\times\mathbf w=\mathbf 0$ |
| Anticommutatività | $\mathbf v\times\mathbf w=-\,\mathbf w\times\mathbf v$ |
| In coordinate | $(v_2w_3-v_3w_2,\;v_3w_1-v_1w_3,\;v_1w_2-v_2w_1)$ |
| Area del parallelogramma | $\lvert\mathbf v\times\mathbf w\rvert$ |
| Area del triangolo $ABC$ | $\frac12\lvert\overrightarrow{AB}\times\overrightarrow{AC}\rvert$ |
| Prodotto misto | $\mathbf v\cdot(\mathbf w\times\mathbf u)=\det(\text{righe }\mathbf v,\mathbf w,\mathbf u)$ |
| Volume del parallelepipedo | $\lvert\mathbf v\cdot(\mathbf w\times\mathbf u)\rvert$ |
| Vettori complanari | $\mathbf v\cdot(\mathbf w\times\mathbf u)=0$ |

Vedi anche [Teoremi da ricordare](../Teoremi%20da%20ricordare.md).

### Significato geometrico

In $\mathbb R^2$, dati due vettori $v,w$, l'area del parallelogramma da essi generato è

```math
\large
S=|\det(v,w)|.
```

L'area del triangolo avente quei vettori come lati uscenti dallo stesso vertice è metà:

```math
\large
S_{\mathrm{triangolo}}=\frac12|\det(v,w)|.
```

In $\mathbb R^3$, dati tre vettori $u,v,w$, il volume del parallelepipedo è

```math
\large
V=|\det(u,v,w)|.
```

I vettori sono disposti come colonne della matrice. Il valore assoluto rende area e volume non negativi; il segno del determinante indica l'orientazione. Se il determinante è nullo, i vettori sono linearmente dipendenti e la figura ha area o volume nullo.

## Riepilogo

| Condizione | Rango | Invertibilità | Soluzioni di $Ax=b$ |
|---|---|---|---|
| $\det(A)\neq0$ | $n$ | Sì | Una per ogni $b$ |
| $\det(A)=0$ | Minore di $n$ | No | Nessuna o infinite |

Per calcolare il determinante conviene scegliere la riga o colonna con più zeri. Per una matrice triangolare basta moltiplicare gli elementi diagonali.
