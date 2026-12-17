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




:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 
:lobster: :carrot: 

![hamiltonian lad](https://hackmd.io/_uploads/ByvGBv6lQl.png)

![him](https://i.ibb.co/yxDG5JY/Sin-t-tulo.gif)

![ñam](https://i.pinimg.com/736x/51/6a/cf/516acf20f06104902a1025d5b92c66c1.jpg)

![EL proferor layton o nose. no me lo he visto pero tiene un gorro asi creo y el maletin](https://i.pinimg.com/1200x/b3/c6/1b/b3c61b506ce843ce2fa4e76c6aca4d50.jpg)

![2 metros de Cable De Silicona De Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales](https://www.genvolt.com/wp-content/uploads/2023/10/TV-cables-5-min.png)

![estructura](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR_KFrnjR7n3NC7D1YFDDW5tie-j5F7c64rrZ3Pbd42LQ&s=10)

![darío](https://i.pinimg.com/736x/e8/38/4c/e8384ce6b6a47aa6be25c3dc76c1188d.jpg)

![rafa](https://i.pinimg.com/736x/26/cf/5a/26cf5ab6c7918ea804268e83433c8452.jpg)

![Gabriela](https://i.pinimg.com/736x/2f/40/80/2f4080cc3427a4b38794d9b1d4fb2366.jpg)

![Cinthia](https://i.pinimg.com/736x/ca/b9/c3/cab9c3ab8b45beed9adce820f2fdcbda.jpg)

![cinthia](https://hackmd.io/_uploads/HJQzaDpxQe.png)

![Dog](https://i.pinimg.com/736x/95/30/ba/9530bad34ef0ce74d7822709a362a71d.jpg)


ya llegó :face_holding_back_tears: 

Confío en tí cinthia XDXDXD

DEJAME
CINTHIA QUÉ PASA JASJSAJSAJ
PASA LA IMAGEN YO LA PONGO :sob: 

darío urgente
darío
qué cojones está haciendo
por qué ha borrado media pizarra

ahí llevas :star-struck: 
ow
como lo has hecho?
magia oscura
yesss :star-struck: XDXDXD

nah me metí en el enlace ese que pasaste, le di click derecho y copiar link a la imagen y- pues ahí ta

CINTHIA ME ESTÁ ENTRANDO HAMBRE AHORA :sob: :pray: 


q cruel
es un hamster
aplastadin

síiii muy cute :face_holding_back_tears: 

el... el...
el proferor layton... :face_holding_back_tears: 

layton no lleva fedora, lleva una top hat XDXDXD

lleva Cable De Silicona De Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales?

los cables tenían que ser de Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales?

Estás preguntando si layton los lleva?

si  lleva Cable De Silicona De Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales

creo que sí lleva Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales

no sé pregúntale si lleva Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales

también de paso pregúntale si quieres que te pase lo de estructura de datos aparte de si lleva los cables de silicona de Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales

he visto esas estructuras bro

taban bien
ah vale venga que las has puesto arriba XDXDXD

pa q no se pierdan

gracias gracias XDXDXD

@Xantia79 bebe agua

#elAguaEsGay
#noHomo

BRBOROBROBROBROBROBROBROBRO
POR QUÉ ERES HOMOFÓBICA????

noooo, aracnofobica

Si el agua es gay entonces yo soy- joder- no se me ocurre ni comparación vaya...

em....ok

perdón
eres aracnofóbica?

me dan asquito los bichos
en general
pero no me gustan las patas
...
y las arañas tienen muchas y largas
como 2 metros de Cable De Silicona De Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales

chicos sabesi que me encantan los Cables de ... ah... ya... silicona...
De alta tension Genvolt: De 10kV Para aplicaciones industriales y no me invitais a la conversacion???

Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales???? A mí también!!!

Ah no te gustan las patas???
darío yo te invito a la conversación wapo perdón mala mía :(

la conversacion estaba aqui simepre
solo te faltava llegar
bienvenido

gracias, estaba copiandillo un dibujillo de la pizarrilla

ahora estamos los 4 arriba qué cutes todos :face_holding_back_tears: 
qué puto grande darío cómo te lo has sacado en svg XDXDXD

al final he acabado pidiendo que me lo arregle gemini con una foto pq no me salia ajsdajkh

si, yo y evilcinthia
los 5, cierto :face_holding_back_tears: XDXDXD

JSAJSAJASJAS tan entendible illo es que es una barbaridad, pero iwalmente muy bien pensado es- FUCK HA BORRADO LO OTRO?? LE IBA A HACER FOTO PARA PASÁRSELO AL MERMAID SHIII

good boy dario :dog:  woof woof

HAHAHHAHAH DODO AAHD :dodo:
 el humor es lo mio jej :8ball: 
 
qué cute darío :face_holding_back_tears: 
cuchi cuchi

$\chi$
??? he visto eso
como regalo te voy a regalar un cable de Alta Tensión Genvolt: De 10kV A 50kV Para Aplicaciones Industriales

oye asunto rápido cinthia no sé si no te has dado cuenta- pero eso NO es un perro la última vez que comprobé

haha callate perra, ni voz ni voto, :dog: woof

![sh-](https://i.pinimg.com/736x/d5/c2/2f/d5c22f9cbff73cfefde5ba1eba9252cc.jpg)


KIWIIIIII :kiwifruit: 

que penita

:fox_face: rafa usa zen pq no es capaz de admitir lo que es :furry:

![fox](https://i.pinimg.com/736x/e1/4e/50/e14e5021a34a264b20238cad5dffcf23.jpg)

como que ni voz ni voto?? no puedo votar porque soy lesbiana?? okei ya veo cómo es...

KIWIII QUÉ CUTE ASJASJSAJ

no soy furro bruh uso zen porque me da paz y tranquilidad interior o algo así XDXDXD

agradezco la curvatura del zorro!!! qué locura los cilindros- cilindrísticos o algo echelian stairwell o algo idk



que sabio dios haciendolos perfectos 
asdadsa

como el perro :dodo: 
no me voy a rreir de ti 
no me voy a rreir de ti 
no me voy a rreir de ti 
no me voy a rreir de ti 
no me voy a rreir de ti 
no me voy a rreir de ti 
no me voy a rreir de ti 

lo copio 100 veces
no

se acabo el ser tan graciso
yo lo veo solo gay

trabajad


bro estoy trabajando wth
de hecho necesito ayuda hay mucho texto xDDD



ostia q agobio todo el rato asi
bumbumbumbum

hola quiero preguntar cómo :face_holding_back_tears: XDXDXD


dario hazelo
@mrdarip 
@mrdarip 
@mrdarip 

hazelo darío @mrdarip 
