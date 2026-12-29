**Problem.** Given some positive integer interval $[l_i, r_i]$, for each of them, solve the following problem:

Consider a complete graph $G$ with vertex set $[l_i, r_i]$, and $w(u, v) = \omega(\text{lcm}(u, v))$, where $\omega(x)$ denote the number of distinct prime factor of $x$. Find the cost of MST of $G$. $(\sum r_i \le 10^6)$

**Solution.**

Assume there exist some prime $p$ in the interval $[l_i, r_i]$. (Otherwise the interval is small and you can apply your favorite MST algorithm to solve it)

Consider the **cut property of MST:**

- For any cut $(U, V \setminus U)$ of a connected graph $G$, among all edges cross the cut, let $e$ be the one with minimum weight, then there exist some MST contain $e$.

> [!proof]- proof
>
> Assume all of the MST not contain $e$, and $T$ be one of them, $f \in T$ be any edge cross the cut, then $T-f+e$ is a spanning tree and $w(e) \le w(f)$, thus it's a MST contain $e$.

Also consider the partial order set $P = (\mathbb{N}, \le_P)$, where $a \le_P b \Leftrightarrow (\text{sf}(a) \mid \text{sf}(b) \land \text{sf}(a) \neq \text{sf}(b)) \lor (\text{sf}(a) = \text{sf}(b) \land a \le b)$, where $\text{sf}(x)$ denote the product of all distinct prime divisor of $x$. (that is, the square-free part of $x$)

Then in the decreasing order of $v$, consider connecting it to any $u$ such that $u \le_P v$, if any. The correctness is given by applying cut property on $(CC(v), V \setminus CC(v))$, where $CC(v)$ denote the connected component $v$ belongs to right before the connection between $u$ and $v$.

Since $w(u, v) = \omega(v)$, which is the lower bound on the weight of edges incident to $v$ and due to the fact that $v \mid x, \forall x \in CC(v) \Rightarrow w(u, v)$ is the minimum weight edge cross the cut.

Then after all $v$ are considered, the result is a spanning forest where the set of elements from the minimum element in each components forms an antichain, thus connect all of them to $p$ is optimal and thus a mimimum spanning tree.

> [!things have been written but turns out unnecessary :P]- things have been written but turns out unnecessary :P
> **Claim.** for any edge $(u, v), p \notin \{u, v\}$ satisfy $w(u, v) > \omega(u) + 1 \land w(u, v) > \omega(v) + 1$ would not be included in any MST.
>
> Since there is a prime in the interval, connect $x$ to anything with weight greater than $\omega(x) + 1$ feels suboptimal. Let's prove it.
>
> > [!proof]- proof
> >
> > Consider the **cycle property of MST:**
> >
> > - For any cycle $C$ in any connected graph $G$, the edge $e = (u, v) \in C$ with unique maximum weight can't exist in any MST of $G$.
> >
> > > [!proof]- proof
> > >
> > > Assume there exist an MST $T$ contain $e$. Then there should be at least two edges in $C$ connect different component of $T - e$, let $f$ be the one that is not $e$, then $T-e+f$ forms a spanning tree with smaller cost, a contradiction. Thus $e$ can't belongs to any MST.
> >
> And for any edge $(u, v)$ satisfy the aforementioned condition, it is the unique maximum on the cycle $C = \{u, v, p\}$, and thus the claim holds by applying cycle property directly.

Note. By defining the POSET properly, it gives a more clear image on how the MST is constructed, and it become obvious that connect each element to an optimal smaller element won't produce cycles and why connecting the bottomost elements to $p$ is optimal.
