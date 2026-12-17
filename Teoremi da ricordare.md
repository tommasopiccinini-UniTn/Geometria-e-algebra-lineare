# Teoremi da ricordare

Formulario sintetico di Geometria e Algebra Lineare, organizzato per capitoli e da integrare progressivamente durante lo studio.

## Capitolo 5 — Il determinante

### 5.1.2 — Teorema di Binet

Per $A,B$ matrici quadrate dello stesso ordine $n$:

**Prodotto di matrici**

```math
\large \boxed{\det(AB)=\det(A)\det(B)}
```

**Determinante della matrice inversa** (solo se $A$ è invertibile)

```math
\large \boxed{\det(A^{-1})=\frac{1}{\det(A)}}
```

**Determinante della matrice identità**

```math
\large \boxed{\det(I_n)=1}
```

Per la spiegazione, gli esempi e la dimostrazione: [Capitolo 5 — Il determinante](Il%20determinante/Il%20determinante.md#512--il-teorema-di-binet).

Riferimento: Elisa Postinghel, *Geometria e Algebra Lineare*, § 5.1.2, p. 111.


### 5.1.3 — Calcolo del determinante mediante Gauss (Proposizione 17)

Per una matrice quadrata $A$, le operazioni elementari producono una matrice $B$ con:

| Operazione | Effetto sul determinante |
|---|---|
| Scambio di due righe | $\det(B)=-\det(A)$ |
| Moltiplicazione di una riga per $\lambda\neq0$ | $\det(B)=\lambda\det(A)$ |
| Somma di un multiplo di un'altra riga | $\det(B)=\det(A)$ |

Se $A'$ è triangolare superiore, ottenuta soltanto con scambi di righe e somme di multipli di altre righe, e $s$ è il numero di scambi:

```math
\large\boxed{\det(A)=(-1)^s\det(A')=(-1)^s\prod_{i=1}^{n}a'_{ii}}
```

La produttoria indica il prodotto degli elementi della diagonale principale di $A'$. Il segno è positivo per un numero pari di scambi, negativo per un numero dispari.

Riferimento: § 5.1.3, p. 112 della dispensa. [Spiegazione ed esempi](Il%20determinante/Il%20determinante.md#513--determinante-e-operazioni-elementari).

### 5.2 — Determinante e rango (Proposizione 18)

Per ogni matrice quadrata $A\in M_n(\mathbb R)$:

```math
\large\boxed{\det(A)\neq0\iff\mathrm{rg}(A)=n\iff A\text{ invertibile}}
```

Se $\det(A)=0$, il rango è minore di $n$ e la matrice non è invertibile. Il determinante nullo non fornisce il rango esatto.

### 5.2.1 — Determinante e basi di R^n (Corollario 2)

Dati esattamente $n$ vettori $v_1,\ldots,v_n\in\mathbb R^n$, sia $A=[v_1\mid\cdots\mid v_n]$ la matrice che li contiene per colonne.

```math
\large\boxed{\{v_1,\ldots,v_n\}\text{ base di }\mathbb R^n\iff\det(A)\neq0}
```

| Proprietà | Condizione equivalente |
|---|---|
| Rango massimo | $\det(A)\neq0$ |
| Invertibilità | $\det(A)\neq0$ |
| Indipendenza lineare delle $n$ colonne | $\det(A)\neq0$ |
| Base di $\mathbb R^n$ | $\det(A)\neq0$ |
| Dipendenza lineare delle $n$ colonne | $\det(A)=0$ |

Riferimento: §§ 5.2–5.2.1, p. 113 della dispensa. [Dimostrazione ed esempi](Il%20determinante/Il%20determinante.md#52--determinante-rango-e-invertibilità).

### 5.3.1 — Teorema di Cramer (Teorema 5.3.1.1)

Dato un sistema lineare quadrato $Ax=b$ di ordine $n$, con $\det(A)\neq0$, il sistema ammette un'unica soluzione. Sia $A_j(b)$ la matrice ottenuta sostituendo la colonna $j$ di $A$ con il vettore dei termini noti $b$.

```math
\large\boxed{x_j=\frac{\det(A_j(b))}{\det(A)}}\qquad j=1,\ldots,n.
```

| Proprietà | Formula |
|---|---|
| Condizione di applicabilità (sistema quadrato) | $\det(A)\neq0$ |
| Prima incognita | $x_1=\frac{\det(A_1(b))}{\det(A)}$ |
| Generica incognita | $x_j=\frac{\det(A_j(b))}{\det(A)}$ |

Se $\det(A)=0$, Cramer non è applicabile: si utilizza Rouché–Capelli per stabilire la compatibilità del sistema.

Riferimento: § 5.3.1, pp. 114–115 della dispensa. [Dimostrazione ed esempio svolto](Il%20determinante/Il%20determinante.md#531--determinante-e-sistemi-lineari-teorema-di-cramer).

### 5.3.2 — Cofattori e calcolo della matrice inversa

**Determinante di ordine uno**

```math
\large\boxed{\det([u])=u}
```

**Definizione 47 — Cofattore**

```math
\large\boxed{a'_{ij}=(-1)^{i+j}\det(A_{ij})}
```

$A_{ij}$ si ottiene eliminando la riga $i$ e la colonna $j$. Per una matrice 2×2 il minore è il numero rimasto. La matrice dei cofattori è $A'=[a'_{ij}]$.

**Proposizione 19 — Inversa mediante i cofattori**

Se $A$ è quadrata e invertibile, con matrice dei cofattori $A'$:

```math
\large\boxed{A^{-1}=\frac{1}{\det(A)}(A')^T}
```

**Formula per matrici 2×2**

Se $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ e $ad-bc\neq0$:

```math
\large\boxed{A^{-1}=\frac{1}{ad-bc}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}}
```

Riferimento: § 5.3.2, p. 115 della dispensa. [Spiegazione ed esempi](Il%20determinante/Il%20determinante.md#532--calcolo-della-matrice-inversa).

### 5.3.3 — Prodotto vettoriale e prodotto misto

**Definizione 48 — Modulo del prodotto vettoriale** ($\theta$ angolo tra i vettori; direzione ortogonale a entrambi, verso con la regola della mano destra)

```math
\large\boxed{|\mathbf v\times\mathbf w|=|\mathbf v|\,|\mathbf w|\,\mathrm{sen}\,\theta}
```

**Osservazione 26 — Prodotto vettoriale in coordinate**

```math
\large\boxed{\mathbf v\times\mathbf w=\det\begin{pmatrix}\mathbf i&\mathbf j&\mathbf k\\v_1&v_2&v_3\\w_1&w_2&w_3\end{pmatrix}=(v_2w_3-v_3w_2,\;v_3w_1-v_1w_3,\;v_1w_2-v_2w_1)}
```

**Osservazione 27 — Prodotto misto** (vettori per righe)

```math
\large\boxed{\mathbf v\cdot(\mathbf w\times\mathbf u)=\det\begin{pmatrix}v_1&v_2&v_3\\w_1&w_2&w_3\\u_1&u_2&u_3\end{pmatrix}}
```

| Grandezza | Formula |
|---|---|
| Area del parallelogramma (Oss. 25) | $\lvert\mathbf v\times\mathbf w\rvert$ |
| Area del triangolo $ABC$ | $\frac12\lvert\overrightarrow{AB}\times\overrightarrow{AC}\rvert$ |
| Volume del parallelepipedo (Oss. 28) | $\lvert\mathbf v\cdot(\mathbf w\times\mathbf u)\rvert$ |
| Vettori paralleli | $\mathbf v\times\mathbf w=\mathbf 0$ |
| Vettori complanari (dipendenti) | $\mathbf v\cdot(\mathbf w\times\mathbf u)=0$ |

Il prodotto vettoriale è anticommutativo: $\mathbf v\times\mathbf w=-\,\mathbf w\times\mathbf v$.

Riferimento: § 5.3.3, pp. 116–121 della dispensa. [Spiegazione ed esempi](Il%20determinante/Il%20determinante.md#533--il-prodotto-vettoriale-di-vettori-geometrici).

## Capitolo 6 — Basi di spazi vettoriali

### 6.1 — Esistenza e caratterizzazione di una base

**Definizione 50.** Un insieme ordinato $B=\{v_1,\ldots,v_n\}$ di vettori di uno spazio vettoriale finitamente generato $V$ è una base se è un sistema di generatori di $V$ ed è linearmente indipendente.

**Teorema 6.1.0.1.** Sia $V$ uno spazio vettoriale reale finitamente generato, con $V\neq\{0\}$. Allora:

1. $V$ ammette una base.
2. Un insieme ordinato $B=\{v_1,\ldots,v_n\}$ è una base di $V$ se e solo se ogni $v\in V$ si scrive in modo unico come combinazione lineare dei vettori di $B$.

```math
\large v=\lambda_1v_1+\cdots+\lambda_nv_n
```

**Estrazione di una base (§ 6.1.1).** Disporre i generatori per colonne, ridurre a scalini mediante Gauss e prelevare dalla matrice originale le colonne corrispondenti ai pivot.

Riferimento: pp. 126–129. [Spiegazioni e dimostrazione](Basi%20di%20spazi%20vettoriali/Basi%20di%20spazi%20vettoriali.md#61--esistenza-delle-basi-ed-estrazione-di-una-base).

### 6.2 — Dimensione e completamento ad una base

**Teorema 6.2.0.1 — Completamento ad una base.** Sia $V$ uno spazio vettoriale reale finitamente generato non nullo e sia $B=\{b_1,\ldots,b_n\}$ una base di $V$. Ogni insieme di $m$ vettori linearmente indipendenti di $V$, con $m\leq n$, può essere completato a una base aggiungendo $n-m$ vettori scelti da $B$.

```math
\large \boxed{\text{Vettori da aggiungere}=n-m}
```

In particolare, $n$ vettori linearmente indipendenti in uno spazio di dimensione $n$ costituiscono una base.

**Corollario 3.** Se $V$ ha una base di $n$ elementi, ogni insieme di $m>n$ vettori di $V$ è linearmente dipendente.

```math
\large \boxed{m>n\quad\Longrightarrow\quad\text{dipendenza lineare}}
```

**Corollario 4.** Se $V$ ha una base formata da $n$ elementi, ogni altra base di $V$ è formata da esattamente $n$ elementi.

**Definizione 51 — Dimensione.** La dimensione di uno spazio vettoriale reale finitamente generato non nullo è il numero di vettori che formano una sua qualunque base. Se $B=\{b_1,\ldots,b_n\}$ è una base di $V$:

```math
\large \boxed{\dim(V)=n},\qquad \boxed{\dim(\{0\})=0}
```

| Spazio vettoriale | Dimensione |
|---|---:|
| $\mathbb R^n$ | $n$ |
| $M_{m,n}(\mathbb R)$ | $mn$ |
| $\mathbb R_d[x]$ | $d+1$ |
| $U=\mathrm{Span}(v_1,\ldots,v_m)\subseteq\mathbb R^n$ | $\mathrm{rg}([v_1\mid\cdots\mid v_m])$ |

Riferimento: § 6.2, pp. 129–130. [Spiegazioni ed esempi](Basi%20di%20spazi%20vettoriali/Basi%20di%20spazi%20vettoriali.md#62--dimensione-di-uno-spazio-vettoriale-e-completamento-ad-una-base).

### 6.2.1 — Completamento di una base mediante Gauss

Dati $m$ vettori linearmente indipendenti di $\mathbb R^n$, con $m<n$, affiancare alla matrice $A$ dei vettori per colonne la matrice identità:

```math
\large
(A\mid I_n)=[v_1\mid\cdots\mid v_m\mid e_1\mid\cdots\mid e_n].
```

Ridurre a scalini mediante Gauss. I primi $m$ pivot corrispondono ai vettori iniziali; gli altri $n-m$ pivot individuano i vettori della base canonica da aggiungere.

```math
\large
\boxed{B=\{v_1,\ldots,v_m,e_{j_1},\ldots,e_{j_{n-m}}\}}
```

**Attenzione:** scegliere i vettori originali della base canonica corrispondenti ai pivot, non le colonne modificate da Gauss. Ogni vettore canonico ha una componente uguale a 1 e tutte le altre uguali a 0. Si può usare anche un'altra base nota.

Riferimento: § 6.2.1, pp. 130–131. [Procedimento ed Esempio 80](Basi%20di%20spazi%20vettoriali/Basi%20di%20spazi%20vettoriali.md#621--completamento-ad-una-base-di-un-insieme-di-vettori-linearmente-indipendenti-di-rn).
