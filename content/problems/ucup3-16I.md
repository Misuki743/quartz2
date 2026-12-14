**Problem.** Given integer sequence $a_{n, m}$, for all $(nm)!$ permutation of $a$, prepare an empty $n \times m$ grid and fill $(i, j)$ with $a_{i, j}$ in the increasing order of value of $a$, and the score of such permutation is the smallest value filled that cause a row or column all filled with numbers. Find the sum of score over all permutations. $(n \times m \leq 2 \times 10^5)$

**Solution 1. (min-max inclusion exclusion)**

The problem can be rephrase as finding

$$\sum\limits_{b \in \text{perm}(a)} \min(\max\limits_i(R(b)_i), \max\limits_j(C(b)_j))$$

where $\text{perm}(a)$ denote the set of all $(nm)!$ permutation of $a$, $R(b)_i, C(b)_j$ denote the set of elements would be filled in $i$-th row and $j$-th column when fixing a integer sequece $b$.

By applying min-max exclusion, it can be formulate as

$$\sum\limits_{b \in \text{perm}(a)} \sum\limits_{\substack{I \subseteq [n], J \subseteq [m] \\[4pt] |I| + |J| > 0}} (-1)^{|I| + |J| + 1} \max(\max\limits_{i \in I}(R(b)_i), \max\limits_{j \in J}(C(b)_j))$$

$$= \sum\limits_{\substack{I \subseteq [n], J \subseteq [m] \\[4pt] |I| + |J| > 0}} (-1)^{|I| + |J| + 1} \sum\limits_{b \in \text{perm}(a)} \max(\max\limits_{i \in I}(R(b)_i), \max\limits_{j \in J}(C(b)_j))$$

$$= \sum\limits_{i = 0}^n \sum\limits_{j = 0}^m [i + j > 0] \binom{n}{i}\binom{m}{j}(-1)^{i + j + 1} \sum\limits_{b \in \text{perm}(a)} \max\limits_{k = 1}^{im+jn-ij}(b_k)$$

so the problem reduce to finding expected max of first $c$ element of $b$ over all permutation of $a$ for all $c$, which is a trivial counting problem and can be solved with convolution.

**Solution 2. (formal power series)**

Let $f_i$ denote the number of size $i$ subset of $nm$ cells without any full row and full column. W.L.O.G. assume $a$ is sorted in increasing order and $a_0 = 0$. Then the problem can be rephrase as finding

$$\sum\limits_{i = 0}^{nm - 1} (a_{i + 1} - a_i) f_{i} \cdot i! (nm-i)!$$

So problem reduce to finding all $f_i$. Let $F(x)$ denote the OGF of sequence $f$, and consider how to find $F(x)$.

Since it is easier to deal with constraint that some set of rows and columns are full, consider inclusion exclusion, then we got

$$F(x) = \sum\limits_{i = 0}^n \sum\limits_{j = 0}^m \binom{n}{i}\binom{m}{j} (-1)^{i + j} (1 + x)^{(n - i)(m - j)} x^{im + j(n - i)}$$

$$= \sum\limits_{i = 0}^n \binom{n}{i} (-1)^i x^{im} \sum\limits_{j = 0}^m \binom{m}{j}(-1)^j ((1+x)^{n-i})^{m-j}(x^{n-i})^j$$

$$= \sum\limits_{i = 0}^n \binom{n}{i}(-1)^i x^{im}((1+x)^{n-i} - x^{n-i})^m$$

$$= x^{nm} \sum\limits_{i = 0}^n \binom{n}{i}(-1)^i ((\frac{1+x}{x})^{n-i} - 1)^m$$

consider substitute $\frac{1+x}{x} = 1 + \frac{1}{x}$ with $y$, then we got

$$= x^{nm} \sum\limits_{i = 0}^n \binom{n}{i}(-1)^i (y^{n-i} - 1)^m$$

Then the latter part can be expand by binomial theorem in $O(nm)$, substitute $y$ back to $1 + \frac{1}{x}$ can be done by a single convolution, thus the problem is solved in $O(nm\log(nm))$.
