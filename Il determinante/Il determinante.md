# Capitolo 5 — Il determinante

**Riferimento:** Elisa Postinghel, *Geometria e Algebra Lineare*, §§ 5.1–5.1.1, pp. 108–111 della dispensa; collegamenti ai §§ 5.2–5.3.  
**Ambito:** riepilogo degli argomenti studiati finora.

## 5.1 — Definizione e calcolo

Il determinante associa a ogni matrice quadrata reale un numero reale:

```math
\det:M_n(\mathbb R)\longrightarrow\mathbb R.
```

Indicando con $A_{ij}$ la sottomatrice ottenuta eliminando la riga $i$ e la colonna $j$ di $A$, la Definizione 45 della dispensa definisce ricorsivamente il determinante:

- Per $n=1$, $\det(A)=a_{11}$.
- Per $n\geq2$, si sviluppa lungo la prima colonna:

```math
\det(A)=\sum_{i=1}^{n}(-1)^{i+1}a_{i1}\det(A_{i1}).
```

### Matrici 2×2

```math
A=\begin{pmatrix}a&b\\c&d\end{pmatrix},
\qquad \det(A)=ad-bc.
```

Si sottrae il prodotto della diagonale secondaria da quello della diagonale principale.

```math
\begin{pmatrix}\colorbox{#DCFCE7}{$\color{#166534}{\strut\;a\;}$}&\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;b\;}$}\\
\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;c\;}$}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;d\;}$}\end{pmatrix}
\qquad
\det(A)=\color{green}{ad}-\color{red}{bc}
```

🟢 Diagonale principale: prodotto da aggiungere.  
🔴 Diagonale secondaria: prodotto da sottrarre.

```math
\det\begin{pmatrix}3&2\\1&4\end{pmatrix}=3\cdot4-2\cdot1=10.
```

Nota: nell'Esempio 67 della dispensa compare un refuso; il secondo prodotto corretto è $a_{12}a_{21}$.

Per una matrice triangolare superiore o diagonale, il determinante è il prodotto degli elementi della diagonale principale:

```math
\det(A)=\prod_{i=1}^{n}a_{ii}.
```

## 5.1.1 — Teorema di Laplace

Il Teorema 5.1.1.1 (p. 110) generalizza la definizione precedente: si può sviluppare il determinante lungo **qualsiasi riga o colonna**, ottenendo sempre lo stesso risultato.

Sviluppo lungo la colonna $j$ fissata (formula 5.1 della dispensa):

```math
\det(A)=\sum_{i=1}^{n}(-1)^{i+j}a_{ij}\det(A_{ij}).
```

Analogamente, lungo la riga $i$ fissata:

```math
\det(A)=\sum_{j=1}^{n}(-1)^{i+j}a_{ij}\det(A_{ij}).
```

### Procedimento

1. Scegliere una riga o una colonna, preferibilmente quella con più zeri.
2. Per ogni elemento $a_{ij}$, eliminare la sua riga e la sua colonna.
3. Calcolare il determinante della sottomatrice $A_{ij}$, detto minore.
4. Moltiplicarlo per $a_{ij}$ e per il segno $(-1)^{i+j}$.
5. Sommare tutti i contributi. Gli elementi nulli non contribuiscono.

Schema dei segni:

```math
\begin{pmatrix}
\colorbox{#DCFCE7}{$\color{#166534}{\strut\;+\;}$}&\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;-\;}$}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;+\;}$}\\
\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;-\;}$}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;+\;}$}&\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;-\;}$}\\
\colorbox{#DCFCE7}{$\color{#166534}{\strut\;+\;}$}&\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;-\;}$}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;+\;}$}
\end{pmatrix}
```

### Sviluppo lungo la prima riga di una matrice 3×3

```math
A=\begin{pmatrix}a&b&c\\d&e&f\\g&h&i\end{pmatrix}
```

```math
\begin{aligned}
\det(A)&=a(ei-fh)-b(di-fg)\\
&\quad+c(dh-eg).
\end{aligned}
```

Esempio del ripasso:

```math
A=\begin{pmatrix}2&1&0\\1&3&2\\0&1&2\end{pmatrix}
```

🟢 **Primo elemento: +2**

Si elimina la prima riga e la prima colonna. Lo sfondo verde evidenzia l'elemento scelto e le celle del minore corrispondente; in grigio gli elementi esclusi. Nei passaggi con segno negativo lo sfondo è rosso.

```math
\begin{pmatrix}
\colorbox{#DCFCE7}{$\color{#166534}{\strut\;2\;}$}&\color{gray}{1}&\color{gray}{0}\\
\color{gray}{1}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;3\;}$}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;2\;}$}\\
\color{gray}{0}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;1\;}$}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;2\;}$}
\end{pmatrix}
\qquad
\color{green}{+2}\begin{vmatrix}3&2\\1&2\end{vmatrix}
=2(6-2)=8
```

🔴 **Secondo elemento: −1**

Si elimina la prima riga e la seconda colonna.

```math
\begin{pmatrix}
\color{gray}{2}&\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;1\;}$}&\color{gray}{0}\\
\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;1\;}$}&\color{gray}{3}&\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;2\;}$}\\
\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;0\;}$}&\color{gray}{1}&\colorbox{#FEE2E2}{$\color{#991B1B}{\strut\;2\;}$}
\end{pmatrix}
\qquad
\color{red}{-1}\begin{vmatrix}1&2\\0&2\end{vmatrix}
=-1(2-0)=-2
```

🟢 **Terzo elemento: +0**

Si elimina la prima riga e la terza colonna. Poiché il coefficiente è zero, il contributo è nullo.

```math
\begin{pmatrix}
\color{gray}{2}&\color{gray}{1}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;0\;}$}\\
\colorbox{#DCFCE7}{$\color{#166534}{\strut\;1\;}$}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;3\;}$}&\color{gray}{2}\\
\colorbox{#DCFCE7}{$\color{#166534}{\strut\;0\;}$}&\colorbox{#DCFCE7}{$\color{#166534}{\strut\;1\;}$}&\color{gray}{2}
\end{pmatrix}
\qquad
\color{green}{+0}\begin{vmatrix}1&3\\0&1\end{vmatrix}=0
```

**Risultato finale**

```math
\det(A)=\color{green}{8}\color{red}{-2}+0=\boxed{6}
```

### Esempio 69 della dispensa

```math
B=\begin{pmatrix}1&0&1\\-1&-1&2\\0&0&1\end{pmatrix}
```

Conviene sviluppare lungo la terza riga: contiene due zeri, quindi basta un solo termine.

```math
\det(B)=(-1)^{3+3}\cdot1\cdot
\begin{vmatrix}1&0\\-1&-1\end{vmatrix}=-1.
```

Si ottiene lo stesso risultato sviluppando lungo la prima colonna, come nell'Esempio 68.

Conseguenze immediate (Osservazioni 22 e 23, p. 111):

- Una riga o colonna interamente nulla implica $\det(A)=0$, perché tutti i termini dello sviluppo sono nulli.
- $\det(A^T)=\det(A)$, perché sviluppare lungo una colonna di $A$ equivale a sviluppare lungo la corrispondente riga di $A^T$.

## 5.2 — Determinante, rango e invertibilità

Per una matrice quadrata $n\times n$:

```math
\det(A)\neq0\iff\operatorname{rg}(A)=n\iff A\text{ invertibile}.
```

Se il determinante è nullo, la matrice non è invertibile e il rango è minore di $n$. Il determinante nullo non permette da solo di conoscere il rango esatto.

Se le colonne sono $n$ vettori di $\mathbb R^n$, il determinante non nullo equivale alla loro indipendenza lineare e al fatto che costituiscano una base di $\mathbb R^n$.

## 5.3 — Applicazioni

### Sistemi lineari

Dato $Ax=b$ con $A$ quadrata:

- Se $\det(A)\neq0$, esiste un'unica soluzione per ogni $b$, data da $x=A^{-1}b$.
- Se $\det(A)=0$, esistono infinite soluzioni oppure nessuna soluzione.

Nel secondo caso si usa Rouché–Capelli: il sistema è compatibile se e solo se

```math
\operatorname{rg}(A)=\operatorname{rg}(A\mid b).
```

Se i ranghi coincidono e sono inferiori al numero $n$ di incognite, le soluzioni dipendono da $n-\operatorname{rg}(A)$ parametri liberi.

### Significato geometrico

In $\mathbb R^2$, dati due vettori $v,w$, l'area del parallelogramma da essi generato è

```math
S=|\det(v,w)|.
```

L'area del triangolo avente quei vettori come lati uscenti dallo stesso vertice è metà:

```math
S_{\mathrm{triangolo}}=\frac12|\det(v,w)|.
```

In $\mathbb R^3$, dati tre vettori $u,v,w$, il volume del parallelepipedo è

```math
V=|\det(u,v,w)|.
```

I vettori sono disposti come colonne della matrice. Il valore assoluto rende area e volume non negativi; il segno del determinante indica l'orientazione. Se il determinante è nullo, i vettori sono linearmente dipendenti e la figura ha area o volume nullo.

## Riepilogo

| Condizione | Rango | Invertibilità | Soluzioni di $Ax=b$ |
|---|---|---|---|
| $\det(A)\neq0$ | $n$ | Sì | Una per ogni $b$ |
| $\det(A)=0$ | Minore di $n$ | No | Nessuna o infinite |

Per calcolare il determinante conviene scegliere la riga o colonna con più zeri. Per una matrice triangolare basta moltiplicare gli elementi diagonali.
