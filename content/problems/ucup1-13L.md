**Problem.** Given a multiset $A$ consist of $n$ non-negative integers that sums to $S$, and there are at least $S/5$ ones in it. Find the number of pair of $(\text{subset size}, \text{subset sum})$ that is feasible. ($n, S \le 2 \cdot 10^5$)

Let's consider the subtask where $a$ only consist of positive integers first.

**What does the special constraint means?**

Consider finding feasible sets of $(\text{subset sum} - \text{subset size}, \text{subset size}) = (x, y)$ on elements greater than $1$. Then the $S/5$ constraint means we don't need much information for a fixed $x$. Precisely speaking, for a fixed $x$, if $y_i < y_j < y_k$ are feasible and $y_k - y_i \le S/5$, then we can discard $y_j$ without lossing correctness. and since fesible $y$ is bounded by $x$, which is bounded by $S$, there are $O(1)$ fesible pairs needed to store for a fixed $x$, and there are $O(S)$ such pairs in total. We call such set of feasible pairs a ***relaxed set***.

**Compress number of elements.**

And since we care about size of subset, it's natural to think it as subset sum problem with two-dimension, as mentioned above. So each element $x \in A$ become $(x - 1, 1)$. Since we only care about feasibleness, whenever there is an element $(u, v)$ appears $>2$ times, we can take two of them and compress it into $(2u, 2v)$, then the number of elements is bounded by $O(\sqrt{S})$.

> [!proof]- proof
>
> Let $A_t$ denote the multiset of elements got compressed exactly $t$ times, then for each $(x, y) \in A_t,\; 2^t \mid x$ holds and sum over $x$ is bounded by $S$, and no element can appear $>2$ times in it. Then $\frac{x}{2^t}$ remain integer and $\sum\limits_{(x, y) \in A_t} \frac{x}{2^t} \le \frac{S}{2^t} \Rightarrow |A_t| \le 2 \sqrt{\frac{2S}{2^t}}$ since there can be at most $\sqrt{2X}$ distinct elements in a multiset of positive integers sums to $X$.
> Then sum over all $|A_t|$ bound the number of elements and gives $\sum\limits_{t \ge 0}|A_t| \le \sum\limits_{t \ge 0} 2 \sqrt{\frac{2S}{2^t}} = 2\sqrt{2S} \sum\limits_{t \ge 0}2^{-t/2} = 2\sqrt{2S} \frac{1}{1 - 2^{-1/2}} \in O(\sqrt{S})$.

Then we can find the relaxed set with DP in $O(S\sqrt{S})$ and the actual set is obtained by replace each $(x, y)$ in relaxed set with $\{(x, y + j)\}_{j = 0}^C$ where $C$ is the number of ones in the original $A$.

**Full Solution.**

Then consider the case where $0$ can appear in $A$, this just replace elements in the relaxed set with $\{(x - i, y + i + j) \mid 0 \le i \le B, 0 \le j \le C\}$, where $B$ is the number of zeros in the original $A$. Which forms a parallelogram on the two dimensional plane and can be deal with a modified version of [area of union of rectangles](https://judge.yosupo.jp/problem/area_of_union_of_rectangles). The total time complexity is $O(S\sqrt{S} + (n + S)\log(n + S))$.
