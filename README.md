# Exact worst-case reflexivity of planar point sets by weighted walks

## Original statement

For every $n\ge 3$, show that every such set admits a polygonalization with at most $F(n)$ reflex vertices and that some set requires at least $F(n)$.

## Source or original work

Arkin and coauthors introduced reflexivity. TOPP asks for its worst value. The weighted walk formula is proposed here to evaluate each order.

## Definitions and assumptions

Let $S$ consist of $n\ge 3$ distinct points of the real plane with no three collinear. A polygonalization is a simple closed polygon visiting each point exactly once and no others as vertices. A reflex vertex has interior angle greater than $\pi$. Let $\rho(S)$ minimize the number of reflex vertices over these polygons and $\rho(n)$ maximize this minimum over all such sets. Set $R=2^{2^{80n}}$, $w=128R^2$ and $b=(w+1)^{2n}+2^{n^2}n^n+1$. Sum over all labeled placements $p$ in the integer square $[0,w]^2$ in general position with label zero uniquely leftmost. For each simple noncrossing graph $g$ on these labels use both orientations of each edge. For every label subset $A$ index $M_A$ by ordered label pairs. Only steps $(i,j)\to(j,h)$ along arcs of $g$ with $i\ne h$ and $j\in A$ can be nonzero. Left turns weigh $b^2$. Right turns weigh one except at label zero, where they weigh zero. Put $Z(p)=\left|\sum_g\sum_A(-1)^{n-|A|}\operatorname{tr}(M_A^n)\right|$ and $F(n)=\left\lfloor\log_{b^2}\left(\sum_p\left\lfloor b^{2n+1}/Z(p)\right\rfloor\right)\right\rfloor$.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Reflexivity of Point Sets

https://raw.githubusercontent.com/edemaine/topp/f351b28cdf824f3863ab526ae230303789cee27f/Problems/P.000066

File SHA-256: 1f227b08df7a57963e4fce5ecbbe7fa6c7e090c15fa7e0a58d38db366c5a4aa8

Problem 66, Statement, worst-case value

Let $\rho(S)$ be the fewest number of reflex vertices
in a polygonization of a 2D point set $S$,
i.e., the fewest reflexivities of any simple polygon whose
vertex set is $S$.
Let $\rho(n)$ be the maximum of $\rho(S)$ over all
sets $S$ with $n$ points.
What is $\rho(n)$?
