# Quinielas

A quiniela is a gamble in a match: $Q = \{1, X, 2\}$, where $1$ means home win, $X$ means tie, and $2$ means away win. A variant is whenever it is $X \lor 2$.

We want to generate every quiniela of 14 matches with exactly $K$ variants.

## 1. Solutions

For 14 matches we deduce that the solution will be:

$$S = \langle s_1, \dots, s_{14}\rangle \mid s_i \in Q$$

Our restrictions will be the following:

- $K \in \mathbb{N}$
- $|S| = 14$
- $|\{s \in S \mid s = X \lor s = 2\}| = K \le 14$

## 2. Decisions

Which choice do I make for the $i$-th match? (Multi-way)

## 3. Elements of the solution

Before writing down the states, let us define the following variables:

- $l =$ Current amount of variants already present in the solution
- $i =$ Current match index

### Initial state

$S = \varnothing \land C = Q \land i = 0 \land l = 0$

### Partial state

$$S = \langle s_1, \dots, s_t\rangle \land C = \begin{cases}
\{1\} & l = K \\
\{X, 2\} & 14 - i = K - l \\
Q & l < K \land 14 - i > K - l
\end{cases} \land l = K' \le K \land i = t$$

### Final state

$S = \langle s_1, \dots, s_{14}\rangle \land C = \varnothing \land l = K \land i = 14$

### Branching

$$(S, C, l, i) \xrightarrow{c \in C} \left(\langle s_1, \dots, s_i, c\rangle, C, \begin{cases}
l + 1 & c \in \{X, 2\} \\
l & c = 1
\end{cases}, i + 1\right)$$

## Pseudocode

```pascal
proc quinielasGen(\downarrow\uparrow T: Set<List<Q>>, \downarrow\uparrow S: List<Q>, \downarrow l: \N, \downarrow i: \N, \downarrow K: \N)
begin
    if i < 14 then
        if 14 - i > K - l then
            S[i] <- 1
            quinielasGen(T, S, l, i + 1, K)
        endif
        if l < K then
            S[i] <- X
            quinielasGen(T, S, l + 1, i + 1, K)
            S[i] <- 2
            quinielasGen(T, S, l + 1, i + 1, K)
        endif
    else if l = K then
        T.add(S)
    endif
end
```
