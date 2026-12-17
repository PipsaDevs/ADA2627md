# Load balancing Problem

we have $m$ identical machines

we want to compile a program, consisting of $n$ tasks, $t_1, \dots,\underbrace{t_i}_{\text{time to complete task \#i}},\dots, t_n$

we want to distribute the load between the machines to minimize the compilation time

## 1. Solutions

$$S=\langle S_1,\dots,\underset{\text{machine to which task \#i} }{S_i},\dots, S_n\rangle$$

$\forall i \in \{1\dots n\}\colon 1 \le S_i \le m$

## 2. Objective function
$$L_j(S) = \sum_{\underset{s_i=j}{i=1}}^n t_i$$

$$\min f(S) =\underset{1\le i \le m}{\max} L_i(S)$$
### Symmetries

Any permutation (relobeling) of machines results in an identical solution (similar to the graph-coloring problem)


**choosing the canonical representation**
$$
\begin{align} \rightarrow \langle 1, 1, 2 \rangle \\
\langle 2, 2, 1 \rangle
\end{align}$$

$\forall i \in \{1 \dots n\}\colon 1 \le s_i \le \underset{1 \le j \le i}{\max} s_j + 1$

$\forall i \in \{1 \dots n \}\colon 1 \le s_i \le \underset{1\le j\le i}{\min(m, \max s_j + 1)}$

## 3. Decisions

- To which machine is the next task assigned? (multi-way)


## 4. Elements of the solution

- Initial state
  $S = \langle 1 \rangle$
  $L = \langle t_1, 0, \dots, 0\rangle$
  
 - Partial state :flag-
  $S = \langle S_1, \dots, S_k\rangle, k < n$
  $L=\langle L_1, \dots, L_m\rangle$
  $$\sum_{i=1}^m L_i = \sum_{i=1}^k t_i$$
  
- Final state
  $S=\langle S_1, \dots, S_n \rangle$
  $L=\langle L_1, \dots, L_m \rangle$
  $$\sum_{i=1}^m L_i = \sum_{i=1}^n t_i$$

### Branching
$$\langle S_1, \dots, S_k\rangle \begin{cases}
\overbrace{\langle L_1', \dots, L_m' \rangle}^{
\begin{aligned}
\forall j \in \{1\dots m\}: & (j\ne S_{k+1})\Rightarrow L_j' = L_j \\
& (j=S_{k+1}) \Rightarrow L_j' = L_j + t_{k+1}
\end{aligned}
} \\
\langle S_1, \dots, S_k, \underset{1 \le S_{k+1} \le \min(m, \underset{1\le j\le k}{\max} S_j+1)}{S_{k+1}}\rangle \\
\text{number of children :child:}
\end{cases}$$

```
proc LoadBalancing(\downarrow\uparrow sol: List<\N>, \downarrow, \uparrow L: List<\N>, \downarrow t: List<\N>, \downarrow \uparrow best: List<\N>, \uparrow \downarrow best_t : \N)
variables

begin
    K <- sol.length()
    if K = t.length() then
        time <- max(L)
        if time < best_t then
            best_t <- time
            best <- sol
        endif
    else
        max_m <- min(L.length(), max(Sol)+1)
        for i <- 1 to max_m do
            sol.add(i); 
            L.set(i, L.get(i)+t.get(k+1))
            LoadBalancing(sol, L, t, best, best_t)
            sol.removelast()
            L.set(i, L.get(i)-t.get(k+1))
        endfor
    endif
end
```

### Bound
$\underset{S_1, \dots, S_k}{f(S)} = \max(\underbrace{g(S)}_{\underset{i \le j \le m}{\max L_j}}, h(S))$

$\underset{1 \le j \le m}{\min L_j(S)} + \underset{K < i \le n}{\max t_i}$

L <- <3, 3, 2, 2>

```mermaid  
flowchart TD
    1("&lt;1&gt;<br/>&lt;3,0&gt;<br/>3")
    11("&lt;1,1&gt;<br/>&lt;6,0&gt;<br/>6")
    12("&lt;1,2&gt;<br/>&lt;3,3&gt;<br/>5")
    111("&lt;1,1,1&gt;<br/>&lt;8,0&gt;<br/>8")
    112("&lt;1,1,2&gt;<br/>&lt;6,2&gt;<br/>6")
    121("&lt;1,2,1&gt;<br/>&lt;5,3&gt;<br/>5")
    122("&lt;1,2,2&gt;<br/>&lt;3,5&gt;<br/>5")
    1211("&lt;1,2,1,1&gt;<br/>&lt;7,3&gt;<br/>7")
    1212("&lt;1,2,1,2&gt;<br/>&lt;5,5&gt;<br/>7")
    1221("&lt;1,2,2,1&gt;<br/>&lt;5,5&gt;<br/>7")
    1222("&lt;1,2,2,2&gt;<br/>&lt;3,7&gt;<br/>7")

    1 --- 11
    1 --- 12
    11 --- 111
    11 --- 112
    12 --- 121
    12 --- 122
    121 --- 1211
    121 --- 1212
    122 --- 1221
    122 --- 1222

```
