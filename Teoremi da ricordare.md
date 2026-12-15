# Teoremi da ricordare

Formulario sintetico di Geometria e Algebra Lineare, organizzato per capitoli e da integrare progressivamente durante lo studio.

## Capitolo 5 — Il determinante

### 5.1.2 — Teorema di Binet

Per $A,B$ matrici quadrate dello stesso ordine $n$:

**Prodotto di matrici**

$$
\large \boxed{\det(AB)=\det(A)\det(B)}
$$

**Determinante della matrice inversa** (solo se $A$ è invertibile)

$$
\large \boxed{\det(A^{-1})=\frac{1}{\det(A)}}
$$

**Determinante della matrice identità**

$$
\large \boxed{\det(I_n)=1}
$$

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

$$
\large\boxed{\det(A)=(-1)^s\det(A')=(-1)^s\prod_{i=1}^{n}a'_{ii}}
$$

La produttoria indica il prodotto degli elementi della diagonale principale di $A'$. Il segno è positivo per un numero pari di scambi, negativo per un numero dispari.

Riferimento: § 5.1.3, p. 112 della dispensa. [Spiegazione ed esempi](Il%20determinante/Il%20determinante.md#513--determinante-e-operazioni-elementari).
