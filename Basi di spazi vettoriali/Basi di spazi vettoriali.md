# Capitolo 6 — Basi di spazi vettoriali

**Riferimento:** Elisa Postinghel, *Geometria e Algebra Lineare*, § 6.1, pp. 126–128 della dispensa.

In questo capitolo approfondiamo le basi degli spazi vettoriali già introdotte nel Capitolo 4. Fissata una base ordinata di uno spazio vettoriale finitamente generato, a ogni vettore si può associare un'unica ennupla di coefficienti. Questa rappresentazione permette di ricondurre problemi in spazi vettoriali generici a problemi in spazi di ennuple.

## Indice

- [6.1 — Esistenza delle basi ed estrazione di una base](#61--esistenza-delle-basi-ed-estrazione-di-una-base)
  - [Definizione 50 — Base di uno spazio vettoriale](#definizione-50--base-di-uno-spazio-vettoriale)
  - [Esempio 76 — Basi di spazi vettoriali](#esempio-76--basi-di-spazi-vettoriali)
  - [Teorema 6.1.0.1 — Esistenza e caratterizzazione di una base](#teorema-6101--esistenza-e-caratterizzazione-di-una-base)
  - [Dimostrazione](#dimostrazione)
  - [Teoremi da ricordare](#teoremi-da-ricordare)

## 6.1 — Esistenza delle basi ed estrazione di una base

### Definizione 50 — Base di uno spazio vettoriale

Sia $V$ uno spazio vettoriale finitamente generato. Un insieme ordinato di vettori

```math
\large B=\{v_1,v_2,\ldots,v_n\}
```

è detto **base di V** se è contemporaneamente:

- Un sistema di generatori di $V$.
- Un insieme linearmente indipendente.

#### Sistema di generatori

```math
\large \mathrm{Span}(v_1,\ldots,v_n)=V.
```

Ogni vettore di $V$ può essere scritto come combinazione lineare dei vettori di $B$.

```math
\large v=\lambda_1v_1+\cdots+\lambda_nv_n.
```

#### Indipendenza lineare

L'unica combinazione lineare dei vettori di $B$ che restituisce il vettore nullo è quella con tutti i coefficienti nulli:

```math
\large
\lambda_1v_1+\cdots+\lambda_nv_n=0
\quad\Longrightarrow\quad
\lambda_1=\cdots=\lambda_n=0.
```

Nessun vettore della base può essere espresso come combinazione lineare degli altri. In particolare, nel piano, due vettori linearmente indipendenti hanno direzioni non parallele e generano tutto il piano.

**Da ricordare:** una base è un sistema di generatori privo di vettori superflui. L'ordine dei vettori è importante quando si esprimono le coordinate rispetto alla base.

### Esempio 76 — Basi di spazi vettoriali

#### 1. Base canonica di R^n

La base canonica di $\mathbb R^n$ è costituita dagli $n$ vettori con un solo elemento uguale a 1 e tutti gli altri uguali a 0.

In $\mathbb R^3$:

```math
\large
e_1=\color{blue}{(1,0,0)},\qquad
e_2=\color{orange}{(0,1,0)},\qquad
e_3=\color{green}{(0,0,1)}.
```

```math
\large B=\{e_1,e_2,e_3\}.
```

Qualsiasi vettore di $\mathbb R^3$ si scrive come combinazione lineare di questi vettori:

```math
\large (a,b,c)=ae_1+be_2+ce_3.
```

Per esempio:

```math
\large (4,2,7)=\color{blue}{4e_1}+\color{orange}{2e_2}+\color{green}{7e_3}.
```

#### 2. Base dello spazio delle matrici 2×2

Consideriamo lo spazio vettoriale $V=M_2(\mathbb R)$.

Una base è costituita dalle quattro matrici:

```math
\large
M_1=\begin{pmatrix}\color{green}{1}&0\\0&0\end{pmatrix},
\qquad
M_2=\begin{pmatrix}0&\color{green}{1}\\0&0\end{pmatrix}
```

```math
\large
M_3=\begin{pmatrix}0&0\\\color{green}{1}&0\end{pmatrix},
\qquad
M_4=\begin{pmatrix}0&0\\0&\color{green}{1}\end{pmatrix}.
```

Infatti, qualsiasi matrice 2×2 può essere scritta come combinazione lineare di queste quattro matrici:

```math
\large
\begin{pmatrix}a&b\\c&d\end{pmatrix}
=aM_1+bM_2+cM_3+dM_4.
```

I quattro coefficienti sono determinati univocamente dalle quattro entrate della matrice. Gli elementi della base, in questo caso, sono matrici e non ennuple.

#### 3. Base dello spazio dei polinomi

Consideriamo lo spazio dei polinomi reali di grado minore o uguale a $d$:

```math
\large V=\mathbb R_d[x].
```

Una sua base è:

```math
\large \boxed{B=\{1,x,x^2,\ldots,x^d\}}.
```

Ad esempio, nello spazio dei polinomi di grado al massimo 2:

```math
\large B=\{1,x,x^2\}.
```

Il polinomio

```math
\large p(x)=\color{blue}{3}+\color{orange}{5}x-\color{green}{2}x^2
```

è la combinazione lineare degli elementi della base con coefficienti $(3,5,-2)$.

### Teorema 6.1.0.1 — Esistenza e caratterizzazione di una base

**Enunciato (p. 127).** Sia $V$ uno spazio vettoriale reale finitamente generato, con $V\neq\{0\}$. Allora:

1. $V$ ammette una base.
2. Un insieme ordinato $B=\{v_1,\ldots,v_n\}$ è una base di $V$ se e solo se ogni vettore $v\in V$ si scrive in modo unico come combinazione lineare degli elementi di $B$.

```math
\large v=\sum_{i=1}^{n}\lambda_i v_i.
```

L'esistenza della scrittura è garantita dal fatto che i vettori della base generano lo spazio. L'unicità è garantita dall'indipendenza lineare.

### Dimostrazione

#### Primo punto — Esistenza di una base

Poiché $V$ è finitamente generato, esiste un sistema finito di generatori:

```math
\large \{v_1,\ldots,v_m\}.
```

Se i generatori sono linearmente indipendenti, costituiscono già una base.

Altrimenti, almeno uno di essi può essere scritto come combinazione lineare dei rimanenti. Lo eliminiamo senza modificare lo spazio generato. Ripetiamo il procedimento fino a ottenere un sistema di generatori linearmente indipendente.

Il procedimento termina in un numero finito di passaggi perché il sistema iniziale è finito. Inoltre, poiché $V\neq\{0\}$, non eliminiamo tutti i generatori.

**Esempio illustrativo.** In $\mathbb R^2$ consideriamo:

```math
\large
v_1=\color{blue}{(1,0)},\qquad
v_2=\color{orange}{(0,1)},\qquad
v_3=\color{red}{(1,1)}.
```

Il terzo vettore è superfluo:

```math
\large \color{red}{v_3}=\color{blue}{v_1}+\color{orange}{v_2}.
```

Perciò possiamo eliminarlo:

```math
\large
\mathrm{Span}(v_1,v_2,\color{red}{v_3})
=\mathrm{Span}(v_1,v_2)=\mathbb R^2.
```

I due vettori rimasti sono linearmente indipendenti e costituiscono una base dello stesso spazio.

#### Secondo punto — Unicità della combinazione lineare

**Implicazione diretta:** se $B$ è una base, ogni vettore di $V$ ha un'unica rappresentazione.

Poiché $B$ genera $V$, ogni vettore $v\in V$ può essere espresso come combinazione lineare dei suoi elementi.

Supponiamo che esistano due rappresentazioni dello stesso vettore:

```math
\large
v=\sum_{i=1}^{n}\lambda_i v_i,
\qquad
v=\sum_{i=1}^{n}\mu_i v_i.
```

Sottraendo:

```math
\large 0=v-v=\sum_{i=1}^{n}(\lambda_i-\mu_i)v_i.
```

Poiché gli elementi di $B$ sono linearmente indipendenti, tutti i coefficienti devono essere nulli:

```math
\large \lambda_i-\mu_i=0\qquad i=1,\ldots,n.
```

```math
\large \boxed{\lambda_i=\mu_i\qquad i=1,\ldots,n}
```

Le due rappresentazioni coincidono: la combinazione lineare è unica.

**Implicazione inversa:** se ogni vettore di $V$ ha un'unica rappresentazione, allora $B$ è una base.

Per ipotesi, ogni vettore è una combinazione lineare degli elementi di $B$: quindi $B$ è un sistema di generatori.

Anche il vettore nullo ammette una rappresentazione unica. Sappiamo che esiste la rappresentazione:

```math
\large 0=0v_1+\cdots+0v_n.
```

Per unicità non ne esistono altre. Pertanto:

```math
\large \sum_{i=1}^{n}\lambda_i v_i=0
\quad\Longrightarrow\quad
\lambda_1=\cdots=\lambda_n=0.
```

Quindi $B$ è linearmente indipendente. Essendo anche un sistema di generatori, è una base.

### Teoremi da ricordare

| Riferimento | Enunciato |
|---|---|
| Definizione 50 | Una base è un insieme ordinato di generatori linearmente indipendenti. |
| Teorema 6.1.0.1, punto 1 | Ogni spazio vettoriale reale non nullo finitamente generato ammette una base. |
| Teorema 6.1.0.1, punto 2 | Un insieme ordinato è una base se e solo se ogni vettore dello spazio ha un'unica rappresentazione come combinazione lineare dei suoi elementi. |

---

**Prossima lezione:** 6.1.1 — Estrazione di una base da un insieme di generatori di R^n (p. 128 della dispensa).
