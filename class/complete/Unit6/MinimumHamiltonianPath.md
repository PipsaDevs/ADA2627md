---
title: Problem statement

---

## Problem statement


Assume that we have a graph s.t. $G(V,\overset{\underbrace{E= V\times V}_ {\text{(Complete)}}}{E},W)$

We can assume that the graph is complete, so:

For any $u, v \in V$, $w(u, v)\colon \text{the length of the edge (u, v)}$

We want to find the **minimum hamiltonian path**: a path that goes to all the vertices of the graph w/out repetition; we don't have to go back to the initial vertex

$|V| = n$

## 1. Solutions

The solution will be formed by a set of vertices $S = \langle s_1, \dots, s_n\rangle \in \mathbb{P}_1$

$$
\begin{aligned}
\forall i \in \{1,\dots, n\}\colon & s_i \in V \\
\forall i,j \in \{1,\dots, n\}\colon & (S_i = S_j) \iff i = j
\end{aligned}
$$

Symmetry: Given $S = <S_1, \dots, S_n>$
$S' = \langle s_n, s_{n-1}, \dots, s_1\rangle \text{ is equivalent}$

### Symmetry-breaking
- $S_1<S_n$
- $\forall i \in \{1,\dots, n\}\colon (S_i=2) \Rightarrow\exists j \in \{1,\dots, i-1\}: S_j = 1$

## 2. Objective function
$$\min f(S) = \sum_{i=1}^{n-1}w(S_i, S_{i+1})$$

## 3. Decisions

- Which vertex should be visited next? (Multi-way)

## 4. States 

- Initial state: 
$$\begin{gathered}S=\langle\rangle \\ C=\{1..n\}\smallsetminus \{2\}\end{gathered}$$

- Partial state : 
$$ \begin{gathered}
S = \langle s_1, \dots, s_n\rangle \\ C = 
\begin{cases}
\{1,\dots,n\} \setminus\{s_1,\dots,s_k\} & \exists i\colon s_i = 1 \\
\{1,\dots,n\} \setminus(\{s_1, \dots, s_k\}\cup \{2\}) & \nexists i \colon s_i = 1
\end{cases} \\
\begin{aligned}
\forall i \in \{1, \dots, k\} ; &S_i \in\{1, \dots, n\} \\
&\nexists j \in \{1, \dots, i-1\} : S_i = S_j
\end{aligned}
\end{gathered}$$

- Final state: 
Partial state with $k = n, c = \varnothing$


## 5. Branching
![algorithm shi](https://hackmd.io/_uploads/ByF3GDagme.jpg)


$$
(\underset S {\langle S_i, \dots, S_k\rangle}, C) \underset{V\in C}\in 
(\underset{\stackrel{S::\langle V \rangle}{S+\langle V \rangle}}{\langle S_1,\dots , S_k, v \rangle}, C\smallsetminus\{v\}\cup\{2|v=1\})
$$

## 6. Pseudocode

```pascal
proc hamiltonianPath(\downarrow \uparrow S: List<\N>, \downarrow C: Set<\N>, \downarrow L: \N, \downarrow G: Graph, \uparrow OK: \B)
variables

begin

    n <- G.numVertices()
    if S.length() = n then
        d <- 0
        for i <- 1 to n-1 do
            d <- d + G.w(S.get(i), S.get(i+1))
        endfor
        OK <- (d <= L)
    else
        OK <- false
        for V \in C do
            S.add(v)
            C' <- C \ {v} 
            if v = 1 then 
                C' <- C' \cup {2}
            endif
            
            hamiltonianPath(S, C', L, G, OK)
            if not OK then
                S.removeLast()
            else 
                break
            endif
        endfor
    endif
end

```

### IMPROVING THE ALGORITHM A BIT:

## 6. Pseudocode

```pascal
proc hamiltonianPath(\downarrow \uparrow S: List<\N>, \downarrow C: Set<\N>, \downarrow d: \R, \downarrow L: \N, \downarrow G: Graph, \uparrow OK: \B)
variables

begin

    n <- G.numVertices()
    if S.length() = n then
        d <- 0
        for i <- 1 to n-1 do
            d <- d + G.w(S.get(i), S.get(i+1))
        endfor
        OK <- (d <= L)
    else
        OK <- false
        if (d <= L) then
                K <- S.length()
            for V \in C do
                S.add(v)
                C' <- C \ {v} 
                if v = 1 then 
                    C' <- C' \cup {2}
                endif

                hamiltonianPath(S, C', d+G.w(S.get(K), v) L, G, OK)
                if not OK then
                    S.removeLast()
                else 
                    break
                endif
            endfor
        endif
    endif
end

```

## Bounding function
Lower bound

$\hat f (\langle S_i, \dots, S_k \rangle , C ) = \underbrace{g(S,C)}_{\sum_{i=1}^{k-1} w(S_i, S_{i+1})} + h(S,C)$

$C' = C \cup \{2\}$

<svg viewBox="0 0 180 120" fill="pink" stroke="pink">
  <defs>
    <marker id="a" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
      <path d="M0,0 L6,3 L0,6 Z"/>
    </marker>
  </defs>

  <!-- Set g( ) -->
  <ellipse cx="48" cy="60" rx="22" ry="48" transform="rotate(-18 48 60)" fill="none"/>
  <text x="22" y="108" font-size="11" font-style="italic" stroke="none">g( )</text>

  <!-- Directed path s1 -> s2 -> s3 -> s4 -->
  <line x1="32" y1="52" x2="48" y2="27" marker-end="url(#a)"/>
  <line x1="50" y1="26" x2="54" y2="55" marker-end="url(#a)"/>
  <line x1="55" y1="60" x2="66" y2="83" marker-end="url(#a)"/>

  <circle cx="30" cy="55" r="2"/>
  <text x="25" y="45" font-size="9" stroke="none">s1</text>

  <circle cx="50" cy="24" r="2"/>
  <text x="50" y="18" font-size="9" stroke="none">s2</text>

  <circle cx="54" cy="58" r="2"/>
  <text x="42" y="68" font-size="9" stroke="none">s3</text>

  <circle cx="68" cy="86" r="2"/>
  <text x="58" y="96" font-size="9" stroke="none">s4</text>

  <!-- Set h(..) -->
  <ellipse cx="105" cy="55" rx="24" ry="42" fill="none"/>
  <text x="128" y="95" font-size="11" font-style="italic" stroke="none">h(..)</text>

  <!-- Unconnected dots -->
  <circle cx="92" cy="30" r="2"/>
  <circle cx="118" cy="30" r="2"/>
  <circle cx="92" cy="50" r="2"/>
  <circle cx="106" cy="60" r="2"/>
  <circle cx="94" cy="72" r="2"/>
</svg>





* Select a connection for each vertex in C'
$C' \leftarrow C \cup \{2\} \setminus \{s_1,\dots,s_k\}$
$h(S,C) = \sum_{v\in C'} \underset{u \in C' \cup\{s_K\}}{\min w(v,u)}$

* I need to connect $S_k$ to some $v \in C'$

$h(S,C) = \underset{v\in C}{\min} w(S_k, v) + \sum_{V\in C'} \underset{u \in C'}{\min} - \underset{v\in C'}{\max}\underset{u \in C'}{\min} w(v,u)$

* Each vertex in C' has two edges except the last one


$\alpha_{C'}(u)$ = minimum edge weight from u to $v\in C'$
$\beta_{C'}(u)$ = second

$h(S,C)= \alpha_C(S_k) + \left[\sum_{V\in C'}\left(\alpha_{c'}(v)+ \beta_{C'} (v)\right)\right] \setminus 2$
