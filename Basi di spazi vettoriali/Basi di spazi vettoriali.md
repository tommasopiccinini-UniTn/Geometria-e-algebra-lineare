# Capitolo 6 — Basi di spazi vettoriali

**Riferimento:** Elisa Postinghel, *Geometria e Algebra Lineare*, §§ 6.1–6.3, pp. 126–132 della dispensa.

In questo capitolo approfondiamo le basi degli spazi vettoriali già introdotte nel Capitolo 4. Fissata una base ordinata di uno spazio vettoriale finitamente generato, a ogni vettore si può associare un'unica ennupla di coefficienti. Questa rappresentazione permette di ricondurre problemi in spazi vettoriali generici a problemi in spazi di ennuple.

## Indice

- [6.1 — Esistenza delle basi ed estrazione di una base](#61--esistenza-delle-basi-ed-estrazione-di-una-base)
  - [Definizione 50 — Base di uno spazio vettoriale](#definizione-50--base-di-uno-spazio-vettoriale)
  - [Esempio 76 — Basi di spazi vettoriali](#esempio-76--basi-di-spazi-vettoriali)
  - [Teorema 6.1.0.1 — Esistenza e caratterizzazione di una base](#teorema-6101--esistenza-e-caratterizzazione-di-una-base)
  - [Dimostrazione](#dimostrazione)
  - [Teoremi da ricordare](#teoremi-da-ricordare)
  - [6.1.1 — Estrazione di una base da un insieme di generatori di R^n](#611--estrazione-di-una-base-da-un-insieme-di-generatori-di-rn)
    - [Procedimento 1](#procedimento-1--estrazione-mediante-gauss)
    - [Esempio 77](#esempio-77--estrazione-di-una-base-di-r3)
    - [Esempio 78](#esempio-78--estrazione-di-una-base-di-un-sottospazio)
- [6.2 — Dimensione di uno spazio vettoriale e completamento ad una base](#62--dimensione-di-uno-spazio-vettoriale-e-completamento-ad-una-base)
  - [Teorema 6.2.0.1](#teorema-6201--completamento-ad-una-base)
  - [Corollario 3](#corollario-3--numero-massimo-di-vettori-indipendenti)
  - [Corollario 4](#corollario-4--numero-di-elementi-di-una-base)
  - [Definizione 51](#definizione-51--dimensione-di-uno-spazio-vettoriale)
  - [Esempio 79](#esempio-79--dimensioni-degli-spazi-vettoriali)
  - [Relazione tra dimensione, rango e basi](#relazione-tra-dimensione-rango-e-basi)
  - [6.2.1 — Completamento ad una base](#621--completamento-ad-una-base-di-un-insieme-di-vettori-linearmente-indipendenti-di-rn)
    - [Procedimento mediante Gauss](#procedimento-di-completamento-mediante-gauss)
    - [Esempio 80](#esempio-80--completamento-ad-una-base-di-r4)
    - [Quali vettori si aggiungono?](#quali-vettori-si-aggiungono)
    - [Estrazione e completamento a confronto](#estrazione-e-completamento-a-confronto)
- [6.3 — Spazio delle colonne e spazio delle righe di una matrice](#63--spazio-delle-colonne-e-spazio-delle-righe-di-una-matrice)
  - [Spazio delle colonne](#spazio-delle-colonne)
  - [Osservazione 29](#osservazione-29--dimensione-dello-spazio-delle-colonne)
  - [Spazio delle righe](#spazio-delle-righe)
  - [Proposizione 20](#proposizione-20--dimensione-dello-spazio-delle-righe)
  - [Differenza tra il calcolo delle basi delle colonne e delle righe](#differenza-tra-il-calcolo-delle-basi-delle-colonne-e-delle-righe)
  - [Corollario 5](#corollario-5--invarianza-del-rango)
  - [Formule da ricordare](#formule-da-ricordare--spazio-delle-colonne-e-delle-righe)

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


## 6.1.1 — Estrazione di una base da un insieme di generatori di R^n

**Riferimento:** pp. 128–129 della dispensa, Procedimento 1 ed Esempi 77–78.

L'obiettivo è eliminare i generatori superflui, mantenendo invariato lo spazio generato.

### Procedimento 1 — Estrazione mediante Gauss

Dato un sistema di generatori $\{v_1,\ldots,v_m\}$ di $\mathbb R^n$, necessariamente $m\geq n$. Se $m=n$, i generatori costituiscono già una base. Se $m>n$, si procede così:

1. Disporre i vettori per colonne nella matrice $A=[v_1\mid\cdots\mid v_m]$.
2. Ridurre $A$ a scalini mediante Gauss (operazioni sulle righe).
3. Individuare le colonne contenenti i pivot.
4. Prelevare dalla matrice originale i vettori corrispondenti a tali colonne.

**Attenzione:** la matrice ridotta permette di individuare gli indici dei vettori da conservare. I vettori della base devono essere quelli originali, non le colonne modificate da Gauss.

Se non sappiamo ancora se i vettori generano $\mathbb R^n$, verifichiamo che il rango sia $n$. In generale, anche quando il rango è minore di $n$, le colonne originali corrispondenti ai pivot formano una base del sottospazio generato.

### Esempio 77 — Estrazione di una base di R^3

Consideriamo:

```math
\large
v_1=(1,1,0),\quad v_2=(2,0,-1),\quad
v_3=(1,-1,-1),\quad v_4=(1,1,1).
```

Verifichiamo che siano generatori di $\mathbb R^3$ ed estraiamone una base.

**Passaggio 1 — Matrice dei generatori**

```math
\large A=\begin{pmatrix}
\color{blue}{1}&\color{orange}{2}&\color{purple}{1}&\color{green}{1}\\
\color{blue}{1}&\color{orange}{0}&\color{purple}{-1}&\color{green}{1}\\
\color{blue}{0}&\color{orange}{-1}&\color{purple}{-1}&\color{green}{1}
\end{pmatrix}.
```

Ogni colonna corrisponde a un vettore.

**Passaggio 2 — Riduzione a scalini**

Applichiamo $E_{21}(-1)$, ossia $R_2\leftarrow R_2-R_1$:

```math
\large
\begin{pmatrix}
1&2&1&1\\
\color{green}{0}&\color{green}{-2}&\color{green}{-2}&\color{green}{0}\\
0&-1&-1&1
\end{pmatrix}.
```

Applichiamo $E_{32}(-1/2)$, ossia $R_3\leftarrow R_3-\frac12R_2$:

```math
\large
A'=\begin{pmatrix}
\color{green}{1}&2&1&1\\
0&\color{green}{-2}&-2&0\\
0&0&0&\color{green}{1}
\end{pmatrix}.
```

**Passaggio 3 — Individuazione dei pivot**

I pivot sono nelle colonne 1, 2 e 4. Poiché il rango è 3, i vettori generano tutto $\mathbb R^3$.

**Passaggio 4 — Estrazione della base**

Torniamo alla matrice originale. Le colonne verdi sono quelle da conservare, la rossa è quella da eliminare.

```math
\large A=\begin{pmatrix}
\color{green}{1}&\color{green}{2}&\color{red}{1}&\color{green}{1}\\
\color{green}{1}&\color{green}{0}&\color{red}{-1}&\color{green}{1}\\
\color{green}{0}&\color{green}{-1}&\color{red}{-1}&\color{green}{1}
\end{pmatrix}.
```

```math
\large\boxed{B=\{v_1,v_2,v_4\}=\{(1,1,0),(2,0,-1),(1,1,1)\}}
```

Il vettore $v_3$ è superfluo: infatti $v_3=v_2-v_1$.

### Esempio 78 — Estrazione di una base di un sottospazio

Sia $U$ il sottospazio di $\mathbb R^4$ generato da

```math
\large
v_1=(0,1,-1,1),\quad
v_2=(-1,2,-3,0),\quad
v_3=(1,0,1,2).
```

Costruiamo la matrice:

```math
\large A=\begin{pmatrix}0&-1&1\\1&2&0\\-1&-3&1\\1&0&2\end{pmatrix}.
```

Applichiamo lo scambio $S_{12}$:

```math
\large \begin{pmatrix}1&2&0\\0&-1&1\\-1&-3&1\\1&0&2\end{pmatrix}.
```

Applichiamo $E_{31}(1)$ e $E_{41}(-1)$:

```math
\large \begin{pmatrix}1&2&0\\0&-1&1\\0&-1&1\\0&-2&2\end{pmatrix}.
```

Infine applichiamo $E_{32}(-1)$ ed $E_{42}(-2)$:

```math
\large A'=\begin{pmatrix}\color{green}{1}&2&0\\0&\color{green}{-1}&1\\0&0&0\\0&0&0\end{pmatrix}.
```

Il rango è 2; i pivot sono nelle colonne 1 e 2. Conserviamo i vettori originali:

```math
\large \boxed{B=\{v_1,v_2\}=\{(0,1,-1,1),(-1,2,-3,0)\}}.
```

Questi vettori generano tutto $U$, ma non tutto $\mathbb R^4$. Il terzo vettore è superfluo (si può verificare che $v_3=2v_1-v_2$).

### Riepilogo del procedimento di estrazione

| Proprietà | Significato |
|---|---|
| Numero di pivot | Numero di vettori della base estratta |
| Colonna con pivot | Vettore originale da conservare |
| Colonna senza pivot | Vettore superfluo rispetto alle colonne pivot |
| Rango della matrice | Dimensione dello spazio generato |

**Regola fondamentale:** prendere le colonne originali corrispondenti ai pivot, non le colonne della matrice ridotta.


## 6.2 — Dimensione di uno spazio vettoriale e completamento ad una base

**Riferimento:** pp. 129–130 della dispensa.

Nel paragrafo precedente abbiamo estratto una base eliminando i generatori superflui. Ora affrontiamo il problema inverso: aggiungere vettori a un insieme linearmente indipendente per ottenere una base.

### Teorema 6.2.0.1 — Completamento ad una base

Sia $V$ uno spazio vettoriale reale finitamente generato, con $V\neq\{0\}$, e sia

```math
\large B=\{b_1,\ldots,b_n\}
```

una base di $V$. Dato un insieme di vettori linearmente indipendenti

```math
\large \{v_1,\ldots,v_m\}\subseteq V,\qquad m\leq n,
```

è possibile completarlo a una base di $V$ aggiungendo $n-m$ vettori opportunamente scelti da $B$.

```math
\large \boxed{\text{Numero di vettori da aggiungere}=n-m}
```

In particolare, se $m=n$, i vettori linearmente indipendenti costituiscono già una base di $V$.

#### Esempio illustrativo

In $\mathbb R^2$ consideriamo il vettore

```math
\large v_1=\color{blue}{(1,1)}
```

e la base canonica

```math
\large B=\{e_1,e_2\}=\{(1,0),(0,1)\}.
```

Il solo vettore $v_1$ genera una retta. Per ottenere una base di tutto il piano dobbiamo aggiungere $2-1=1$ vettore. Possiamo scegliere $e_1=(1,0)$, perché non è proporzionale a $v_1$.

```math
\large \boxed{B'=\{\color{blue}{(1,1)},\color{green}{(1,0)}\}}
```

I due vettori sono indipendenti e generano tutto $\mathbb R^2$.

### Corollario 3 — Numero massimo di vettori indipendenti

Sia $V$ uno spazio vettoriale reale finitamente generato con una base di $n$ elementi. Ogni insieme di $m$ vettori di $V$ con $m>n$ è linearmente dipendente.

```math
\large \boxed{m>n\quad\Longrightarrow\quad\text{dipendenza lineare}}
```

Se invece $m=n$, l'insieme può essere una base, purché sia linearmente indipendente.

### Corollario 4 — Numero di elementi di una base

Sia $V$ uno spazio vettoriale reale finitamente generato. Se $V$ ammette una base con $n$ elementi, ogni altra base di $V$ contiene esattamente $n$ elementi.

Ad esempio, le seguenti sono tre basi diverse di $\mathbb R^2$:

```math
\large
B_1=\{(1,0),(0,1)\},
\qquad B_2=\{(1,1),(-1,1)\}
```

```math
\large B_3=\{(2,1),(1,2)\}.
```

In tutti e tre i casi i vettori sono linearmente indipendenti e generano tutto il piano. Cambiano i vettori, ma non il loro numero.

### Definizione 51 — Dimensione di uno spazio vettoriale

La dimensione di uno spazio vettoriale reale finitamente generato non nullo è il numero di vettori che costituiscono una sua qualunque base.

Se $B=\{b_1,\ldots,b_n\}$ è una base di $V$:

```math
\large \boxed{\dim(V)=n}
```

Per lo spazio nullo:

```math
\large \boxed{\dim(\{0\})=0}
```

La dimensione è dunque un invariante dello spazio vettoriale: non dipende dalla particolare base scelta.

### Esempio 79 — Dimensioni degli spazi vettoriali

| Spazio vettoriale | Dimensione |
|---|---:|
| $\mathbb R^2$ | 2 |
| $\mathbb R^3$ | 3 |
| $\mathbb R^n$ | $n$ |
| $M_2(\mathbb R)$ — matrici 2×2 | 4 |
| $M_3(\mathbb R)$ — matrici 3×3 | 9 |
| $M_{m,n}(\mathbb R)$ — matrici m×n | $mn$ |
| $\mathbb R_d[x]$ — polinomi di grado al massimo d | $d+1$ |

I polinomi di grado al massimo $d$ hanno dimensione $d+1$ perché nella base canonica si conta anche il termine costante $1=x^0$.

Per esempio:

```math
\large B=\{\color{blue}{1},\color{orange}{x},\color{green}{x^2},\color{purple}{x^3}\}
```

```math
\large \boxed{\dim(\mathbb R_3[x])=4}
```

### Relazione tra dimensione, rango e basi

Riprendiamo l'Esempio 78: il sottospazio $U$ di $\mathbb R^4$ è generato da tre vettori, ma la matrice dei generatori ridotta a scalini ha soltanto due pivot.

```math
\large A'=\begin{pmatrix}
\color{green}{1}&2&0\\
0&\color{green}{-1}&1\\
0&0&0\\
0&0&0
\end{pmatrix}
```

Le due colonne pivot individuano due vettori originali che costituiscono una base di $U$.

```math
\large \boxed{\dim(U)=\mathrm{rg}(A)=2}
```

Lo spazio ambiente $\mathbb R^4$ ha dimensione 4, ma il sottospazio $U$ ha dimensione 2. La dimensione di un sottospazio non è il numero di componenti dei suoi vettori: è il numero di elementi di una sua base.

### Teoremi da ricordare — Dimensione e completamento

| Riferimento | Enunciato |
|---|---|
| Teorema 6.2.0.1 | Un insieme di $m$ vettori indipendenti può essere completato a una base di $n$ elementi aggiungendo $n-m$ vettori di una base nota. |
| Corollario 3 | Più di $n$ vettori in uno spazio di dimensione $n$ sono linearmente dipendenti. |
| Corollario 4 | Tutte le basi dello stesso spazio hanno lo stesso numero di elementi. |
| Definizione 51 | La dimensione è il numero di vettori di una qualunque base; lo spazio nullo ha dimensione zero. |

Vedi anche [Teoremi da ricordare](../Teoremi%20da%20ricordare.md).


## 6.2.1 — Completamento ad una base di un insieme di vettori linearmente indipendenti di R^n

**Riferimento:** pp. 130–131 della dispensa.

### Procedimento di completamento mediante Gauss

Siano $v_1,\ldots,v_m$ vettori linearmente indipendenti di $\mathbb R^n$, con $m\leq n$.

Se $m=n$, i vettori costituiscono già una base. Se $m<n$, dobbiamo aggiungere $n-m$ vettori.

1. Disporre i vettori iniziali per colonne.
2. Affiancare le colonne della matrice identità $I_n$, ossia i vettori della base canonica.
3. Ridurre la matrice complessiva a scalini mediante operazioni sulle righe.
4. Individuare i pivot e scegliere le corrispondenti colonne della matrice originale.

```math
\large
(A\mid I_n)=
[\color{blue}{v_1}\mid\cdots\mid\color{blue}{v_m}\mid
\color{green}{e_1}\mid\cdots\mid\color{green}{e_n}]
```

I primi $m$ pivot corrispondono ai vettori iniziali, perché sono linearmente indipendenti. I successivi $n-m$ pivot indicano quali vettori della base canonica aggiungere. La matrice complessiva ha rango $n$.

Si può affiancare anche una qualunque altra base nota di $\mathbb R^n$, ma la base canonica è generalmente la scelta più comoda.

### Esempio 80 — Completamento ad una base di R^4

Consideriamo:

```math
\large
v_1=(1,0,-1,1),\quad v_2=(0,1,2,-1),\quad
v_3=(1,-1,1,0).
```

Verifichiamo che siano linearmente indipendenti e completiamoli a una base di $\mathbb R^4$. Se sono indipendenti, dobbiamo aggiungere $4-3=1$ vettore.

**Passaggio 1 — Costruiamo la matrice**

Disponiamo i tre vettori a sinistra e i quattro vettori della base canonica a destra.

```math
\large
(A\mid I_4)=
\left(\begin{array}{ccc|cccc}
\color{blue}{1}&\color{blue}{0}&\color{blue}{1}&\color{green}{1}&0&0&0\\
\color{blue}{0}&\color{blue}{1}&\color{blue}{-1}&0&\color{green}{1}&0&0\\
\color{blue}{-1}&\color{blue}{2}&\color{blue}{1}&0&0&\color{green}{1}&0\\
\color{blue}{1}&\color{blue}{-1}&\color{blue}{0}&0&0&0&\color{green}{1}
\end{array}\right).
```

**Passaggio 2 — Riduciamo a scalini**

Applichiamo $E_{31}(1)$ ed $E_{41}(-1)$, ossia $R_3\leftarrow R_3+R_1$ e $R_4\leftarrow R_4-R_1$.

```math
\large
\left(\begin{array}{ccc|cccc}
1&0&1&1&0&0&0\\
0&1&-1&0&1&0&0\\
\color{green}{0}&2&2&1&0&1&0\\
\color{green}{0}&-1&-1&-1&0&0&1
\end{array}\right)
```

Applichiamo $E_{32}(-2)$ ed $E_{42}(1)$, ossia $R_3\leftarrow R_3-2R_2$ e $R_4\leftarrow R_4+R_2$.

```math
\large
\left(\begin{array}{ccc|cccc}
1&0&1&1&0&0&0\\
0&1&-1&0&1&0&0\\
0&\color{green}{0}&4&1&-2&1&0\\
0&\color{green}{0}&-2&-1&1&0&1
\end{array}\right)
```

Infine applichiamo $E_{43}(1/2)$, ossia $R_4\leftarrow R_4+\frac12R_3$.

```math
\large
\left(\begin{array}{ccc|cccc}
\color{blue}{1}&0&1&1&0&0&0\\
0&\color{blue}{1}&-1&0&1&0&0\\
0&0&\color{blue}{4}&1&-2&1&0\\
0&0&0&\color{green}{\boxed{-\frac12}}&0&\frac12&1
\end{array}\right)
```

**Passaggio 3 — Individuiamo i pivot**

Le prime tre colonne contengono tre pivot (in blu): dunque i vettori iniziali sono linearmente indipendenti. Il quarto pivot (in verde) è nella prima colonna della parte destra, ossia la quarta colonna della matrice complessiva.

**Passaggio 4 — Scegliamo il vettore da aggiungere**

Il quarto pivot corrisponde alla colonna originale $e_1$ della matrice identità:

```math
\large \boxed{e_1=(1,0,0,0)}
```

Non dobbiamo aggiungere la colonna modificata da Gauss, ma il vettore originale.

La base cercata è:

```math
\large \boxed{B=\{v_1,v_2,v_3,\color{green}{e_1}\}}
```

```math
\large
B=\{(1,0,-1,1),(0,1,2,-1),(1,-1,1,0),\color{green}{(1,0,0,0)}\}.
```

Anche scegliendo $e_3$ si ottiene una base valida, poiché l'ultima riga della matrice ridotta presenta un coefficiente non nullo nella relativa colonna; tuttavia il procedimento con i pivot, nell'ordine delle colonne indicato sopra, seleziona $e_1$.

### Quali vettori si aggiungono?

Se utilizziamo la base canonica per il completamento, i vettori aggiunti hanno sempre una sola componente uguale a 1 e tutte le altre uguali a 0. In $\mathbb R^4$ le possibilità sono:

```math
\large
e_1=(\color{green}{1},0,0,0),\qquad
e_2=(0,\color{green}{1},0,0)
```

```math
\large
e_3=(0,0,\color{green}{1},0),\qquad
e_4=(0,0,0,\color{green}{1}).
```

Gauss determina quali di questi vettori aggiungere. Non occorre inventare un vettore né utilizzare le entrate della colonna modificata. Questa forma semplice vale per la scelta della base canonica; utilizzando una base nota diversa, i vettori aggiunti potranno avere altre componenti.

**Consiglio pratico:** negli esercizi di completamento di una base di $\mathbb R^n$, affiancare la matrice identità $I_n$.

### Estrazione e completamento a confronto

| | Estrazione | Completamento |
|---|---|---|
| Partenza | Sistema di generatori | Vettori linearmente indipendenti |
| Operazione | Eliminazione dei vettori superflui | Aggiunta dei vettori mancanti |
| Metodo | Gauss sulla matrice dei generatori | Gauss con la base canonica affiancata |
| Risultato | Base dello spazio generato | Base dello spazio da completare |

**Regola comune:** conservare i vettori della matrice originale corrispondenti alle colonne con pivot.


## 6.3 — Spazio delle colonne e spazio delle righe di una matrice

**Riferimento:** pp. 131–132 della dispensa. Gli esempi numerici che seguono sono illustrativi e aggiuntivi.

### Spazio delle colonne

Data una matrice $A\in M_{m,n}(\mathbb R)$, lo spazio delle colonne $C(A)$ è il sottospazio di $\mathbb R^m$ generato dalle $n$ colonne della matrice:

```math
\large\boxed{C(A)=\mathrm{Span}(c_1,\ldots,c_n)\subseteq\mathbb R^m}
```

#### Esempio illustrativo

Consideriamo

```math
\large A=\begin{pmatrix}
\color{blue}{1}&\color{orange}{2}&\color{purple}{3}&\color{green}{1}\\
\color{blue}{0}&\color{orange}{1}&\color{purple}{1}&\color{green}{2}\\
\color{blue}{0}&\color{orange}{0}&\color{purple}{0}&\color{green}{0}
\end{pmatrix}.
```

Lo spazio delle colonne è

```math
\large C(A)=\mathrm{Span}\big((1,0,0),(2,1,0),(3,1,0),(1,2,0)\big).
```

Le colonne hanno tre componenti, quindi $C(A)\subseteq\mathbb R^3$.

### Osservazione 29 — Dimensione dello spazio delle colonne

La dimensione dello spazio delle colonne di una matrice è pari al suo rango.

```math
\large\boxed{\dim(C(A))=\mathrm{rg}(A)}
```

**Dimostrazione.** Per definizione, le colonne di $A$ generano $C(A)$. Riducendo $A$ a scalini, le posizioni dei pivot identificano le colonne originali che costituiscono una base. Il numero di elementi della base è quindi il numero dei pivot, ossia il rango di $A$.

Nell'esempio precedente la matrice è già a scalini:

```math
\large A=\begin{pmatrix}
\color{green}{\boxed{1}}&\color{green}{2}&\color{red}{3}&\color{red}{1}\\
\color{green}{0}&\color{green}{\boxed{1}}&\color{red}{1}&\color{red}{2}\\
\color{green}{0}&\color{green}{0}&\color{red}{0}&\color{red}{0}
\end{pmatrix}.
```

I pivot si trovano nelle prime due colonne. Una base è:

```math
\large\boxed{B_C=\{(1,0,0),(2,1,0)\}}
```

Pertanto $\dim(C(A))=2$. Per trovare una base dello spazio delle colonne si prendono sempre le colonne della matrice originale corrispondenti ai pivot.

### Spazio delle righe

Data una matrice $A\in M_{m,n}(\mathbb R)$, lo spazio delle righe $R(A)$ è il sottospazio di $\mathbb R^n$ generato dalle $m$ righe:

```math
\large\boxed{R(A)=\mathrm{Span}(r_1,\ldots,r_m)\subseteq\mathbb R^n}
```

Riprendiamo la stessa matrice, evidenziando le righe:

```math
\large A=\begin{pmatrix}
\color{blue}{1}&\color{blue}{2}&\color{blue}{3}&\color{blue}{1}\\
\color{orange}{0}&\color{orange}{1}&\color{orange}{1}&\color{orange}{2}\\
\color{purple}{0}&\color{purple}{0}&\color{purple}{0}&\color{purple}{0}
\end{pmatrix}.
```

```math
\large R(A)=\mathrm{Span}\big((1,2,3,1),(0,1,1,2),(0,0,0,0)\big).
```

Le righe hanno quattro componenti, quindi $R(A)\subseteq\mathbb R^4$.

### Proposizione 20 — Dimensione dello spazio delle righe

La dimensione dello spazio delle righe di una matrice è pari al suo rango.

```math
\large\boxed{\dim(R(A))=\mathrm{rg}(A)}
```

**Dimostrazione.** Supponiamo dapprima che $A$ sia a scalini e siano $r_1,\ldots,r_p$ le sue righe non nulle. Il pivot di ciascuna riga si trova in una posizione in cui tutte le righe successive hanno uno zero. In una combinazione lineare nulla delle righe, esaminando in ordine le colonne dei pivot, si ricava che tutti i coefficienti sono nulli. Pertanto le righe non nulle sono linearmente indipendenti e costituiscono una base dello spazio delle righe. La dimensione è $p=\mathrm{rg}(A)$.

Se $A$ non è a scalini, sia $A'$ una sua forma a scalini. Ogni riga di $A'$ è combinazione lineare delle righe di $A$, perché è ottenuta tramite operazioni elementari. Quindi:

```math
\large R(A')\subseteq R(A).
```

Le operazioni elementari sono reversibili. Anche ogni riga di $A$ è combinazione lineare delle righe di $A'$:

```math
\large R(A)\subseteq R(A').
```

Dalle due inclusioni segue:

```math
\large\boxed{R(A)=R(A')}
```

Le righe non nulle di $A'$ costituiscono dunque una base anche dello spazio delle righe di $A$. Il loro numero coincide con il rango.

Nell'esempio precedente:

```math
\large\boxed{B_R=\{(1,2,3,1),(0,1,1,2)\}}
```

Pertanto $\dim(R(A))=2$.

### Differenza tra il calcolo delle basi delle colonne e delle righe

Consideriamo una nuova matrice non ancora ridotta a scalini:

```math
\large A=\begin{pmatrix}1&2&3\\2&4&6\\1&3&4\end{pmatrix}.
```

Applichiamo $E_{21}(-2)$ ed $E_{31}(-1)$ e scambiamo la seconda e la terza riga con $S_{23}$:

```math
\large A'=\begin{pmatrix}
\boxed{1}&2&3\\
0&\boxed{1}&1\\
0&0&0
\end{pmatrix}.
```

Il rango è 2.

**Base dello spazio delle colonne.** I pivot sono nelle prime due colonne: si prelevano le prime due colonne della matrice originale.

```math
\large A=\begin{pmatrix}
\color{green}{1}&\color{green}{2}&\color{red}{3}\\
\color{green}{2}&\color{green}{4}&\color{red}{6}\\
\color{green}{1}&\color{green}{3}&\color{red}{4}
\end{pmatrix}
```

```math
\large\boxed{B_C=\{(1,2,1),(2,4,3)\}}
```

**Base dello spazio delle righe.** Si prelevano direttamente le righe non nulle della matrice ridotta.

```math
\large A'=\begin{pmatrix}
\color{green}{1}&\color{green}{2}&\color{green}{3}\\
\color{green}{0}&\color{green}{1}&\color{green}{1}\\
\color{red}{0}&\color{red}{0}&\color{red}{0}
\end{pmatrix}
```

```math
\large\boxed{B_R=\{(1,2,3),(0,1,1)\}}
```

| Proprietà | Spazio delle colonne | Spazio delle righe |
|---|---|---|
| Notazione | $C(A)$ | $R(A)$ |
| Spazio ambiente | $\mathbb R^m$ | $\mathbb R^n$ |
| Matrice da cui estrarre la base | Originale | Ridotta a scalini |
| Vettori da conservare | Colonne originali corrispondenti ai pivot | Righe non nulle della matrice ridotta |
| Dimensione | $\mathrm{rg}(A)$ | $\mathrm{rg}(A)$ |

### Corollario 5 — Invarianza del rango

Sia $A\in M_{m,n}(\mathbb R)$. Il numero di pivot di ogni forma a scalini di $A$ è lo stesso.

**Dimostrazione.** Qualunque forma a scalini di $A$ ha lo stesso spazio delle righe di $A$. Il numero dei pivot coincide con la dimensione di questo spazio e quindi non dipende dalla particolare sequenza di operazioni elementari utilizzata.

### Formule da ricordare — Spazio delle colonne e delle righe

```math
\large\boxed{\dim(C(A))=\dim(R(A))=\mathrm{rg}(A)}
```

Se $A'$ è una forma a scalini di $A$:

```math
\large\boxed{R(A)=R(A')}
```

In generale non si può invece concludere che $C(A)=C(A')$: Gauss conserva lo spazio delle righe, ma non necessariamente lo spazio delle colonne.

**Regola pratica:** per le colonne si torna alla matrice originale; per le righe si utilizzano direttamente le righe non nulle della matrice a scalini.

---

**Prossima lezione:** 6.4 — Coordinate (pp. 132–133 della dispensa).
