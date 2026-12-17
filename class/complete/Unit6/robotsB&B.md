> darío and gabi i miss u good luck in the exam :face_holding_back_tears: 

> also i've started a revolution here. anything that's commented like this (like- a quote or whatever) is a RAFA EXPLANATION™︎ ((c) 2026-2026) uhh yea :sunglasses: :+1:  XDXDXD

# Problem
Imagine that we have distributed artificial intelligence systems $n$ agents that are doing the same task (to have redundancy and full tolerance)

At the end they will try to reach a consensus on the output of the task. For that, they will need to communicate, and due to the distribution, two agents may not be able to interact due to the constraints.

As such, each of the n agents can only communicate with a few

We need to find a subgroup of agents that are able to reach a consensus within themselves (meaning that all of them can communicate between each other). That is, the largest subgroup where they all communicate with each other

$Comm(i) \subset \{1,\dots, n\}$
## 1. Solutions
We have $n$ robots
We need to find $S \subseteq \{1\dots n\}$
$\underset{i\in S}{\cup}Comm(i) = S$

$\forall i \in S\colon S \setminus \{i\}\subseteq comm(i)$

> Basically, for every robot $i$ in the set, that robot must be communicated with every other robot in the set (that would be the set $S$ minus the current robot $i$). Because- I mean of course the robot can communicate with itself you nimwad. nimwad? was that a word? YEAH IT WAS XDXDXD

## 2. Objective function
$\max f(S) = |S|$

> We need to get the maximum amount of lil' fellas as we can in the set! ...did i just say lil' fellas to talk about robots? ong wth is wrong with me :sob: :pray: 

## 3. Decisions
Given a certain candidate, shall I include it in the set? (Binary)
What candidate should I include next? (Multi-way)

> we don't have simmetry lolololololololo (i'm not sure if it's necessary but just in case- specify it in the exam)

## 4. Elements of the solution
### Initial state: :flag-us: 
$S = \varnothing$, $C = \{1, \dots, n\}$
### Partial state: :flag-
$S \subseteq \{1\dots n\}$, $C$
$\forall i \in S\colon S \setminus \{i\} \subseteq comm(i)$
### Final state
Same as partial and $\forall j \in \{1,\dots, n\} \setminus S \colon \exists i \in S \colon j \not \in comm(i)$
$C = \varnothing$

> Uhhh sort of what the teacher said in a way. Basically, each partial state is already a solution in it of itself. As such, we need _something_ to know when we're done, when we've finished. To do _THAT_, we define C as the set of elements that we can still add to S.

### Branching

![branchingpart](https://hackmd.io/_uploads/HJXKcVYgmx.jpg)


## Pseudocode

```pascal
proc MaxConsensus(\downarrow S, C: Set<\N>, \downarrow\uparrow best: set<\N>)
variables

begin
    if C = \varnothing then
        if |S| > |best| then
            best <- S
        endif
    else
        for k \in C do
            C <- C \setminus {K}
            MaxConsensus(S\cup K, C\cap comm(i), best)
        endfor
    endif
end
            

```

```mermaid
block-beta
  columns 5
  n5(("5")) space n2(("2")) space n6(("6"))
  space n1(("1")) space:3
  n4(("4")) space n3(("3")) space n7(("7"))

  n5 --- n4
  n5 --- n2
  n4 --- n3
  n2 --- n3
  n5 --- n1
  n4 --- n1
  n1 --- n2
  n1 --- n3
  n2 --- n6
  n3 --- n7
  n6 --- n7
  n2 --- n7
  n3 --- n6
```

```mermaid
flowchart TD
    R["(∅, {1,2,3,4,5,6,7})"]

    %% Level 1
    R --- n1["({1}, {2,3,4,5})"]
    R --- n2["({2}, {3,5,6,7})"]
    R --- n3["({3}, {6,7})"]
    R --- n4["({4}, {5})"]
    R --- n5["({5}, ∅)"]
    R --- n6["({6}, {7})"]

    %% Branch 1
    n1 --- n12["({1,2}, {3,5})"]
    n1 --- n13["({1,3}, {4})"]
    n1 --- n14["({1,4}, {5})"]
    n1 --- n15["({1,5}, ∅)"]

    n12 --- n123["({1,2,3}, ∅)"]
    n12 --- n125["({1,2,5}, ∅)"]
    n13 --- n134["({1,3,4}, ∅)"]
    n14 --- n145["({1,4,5}, ∅)"]

    %% Branch 2
    n2 --- n25["({2,5}, ∅)"]
    n2 --- n23["({2,3}, {6,7})"]
    n2 --- n26["({2,6}, {7})"]
    n2 --- n27["({2,7}, ∅)"]

    n23 --- n236["({2,3,6}, {7})"]
    n23 --- n237["({2,3,7}, ∅)"]
    n236 --- n2367["({2,3,6,7}, ∅) ★ best"]
    n26 --- n267["({2,6,7}, ∅)"]

    %% Branch 3
    n3 --- n36["({3,6}, {7})"]
    n3 --- n37["({3,7}, ∅)"]
    n36 --- n367["({3,6,7}, ∅)"]

    %% Branch 4
    n4 --- n45["({4,5}, ∅)"]

    %% Branch 6
    n6 --- n67["({6,7}, ∅)"]
```

## Optimal
$f((S, C)) = |S| + |C| + \max S_c(i)+1$


![20261211_102447.jpg_compressed](https://hackmd.io/_uploads/SJoUPtheQe.jpg)
