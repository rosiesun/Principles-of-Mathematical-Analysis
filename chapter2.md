Principles of Mathematical Analysis - Chapter 2 <br>
Basic Topology
=====================================================
Rosie Sun <br>
Nov 29, 2026


# Finite, Countable, and Uncountable Sets 

### 2.3 Definition
If there exists a 1-1 mapping of $A$ onto $B$, we say that $A$ and $B$ can be put in 1-1 correspondence, or that $A$ and $B$ have the same cardinal number, or, briefly, that $A$ and $B$ are equivalent, and we write $A \tilde B$. This relation has the following properties:

It is reflexive: $A \tilde A$.

It is symmetric: If $A \tilde B$, then $B \tilde A$.

It is transitive: If $A \tilde B$ and $B \tilde C$, then $A \tilde C$.

Any relation with these three properties is called an equivalence relation.


### 2.4 Definition
For any positive integer $n$, let $J_n$ be the set whose elements are the integers 1, 2, ..., $n$; let $\mathbb{N}$ be the set consisting of all positive integers. For For any set $A$, we say:

(a) $A$ is finite if $A \tilde J_n$ for some $n$ (the empty set is also considered to be finite).

(b) $A$ is infinite if $A$ is not finite.

(c) $A$ is countable if $A \tilde \mathbb{N}$.

(d) $A$ is uncountable if $A$ is neither finite nor countable.

(e) $A$ is at most countable if $A$ is either finite or countable.


### 2.7 Definition
By a sequence, we mean a function defined on the set $\mathbb{N}$. If $f(n) = x_n$ for $n \in \mathbb{N}$, it is customary to denote the sequence $f$ by the symbol $\\{x_n\\}$.


### 2.8 Theorem 
Every infinite subset of a countable set $A$ is countable.


### 2.9 Definition
Let $A$ and $\Sigma$ be sets, and suppose that with each element $\alpha$ of $A$ there is associated a subset of $\Sigma$ which we denote by $E_\alpha$.


### 2.12 Theorem
Let $\\{E_n\\}, n = 1, 2, ...$ be a sequence of countable sets, and put $S = \cup_{n=1}^\infty E_n$. Then $S$ is countable.


### 2.13 Theorem
Let $A$ be a countable set, and let $B_n$ be the set of all n-tuples $(a_1, ..., a_n)$, where $a_k \in A, k = 1, ..., n$, and the elements $a_1, ..., a_n$ need not be distinct. Then $B_n$ is countable.


### Corollary
The set of all rational numbers is countable.


### 2.14 Theorem
Let $A$ be the set of all sequences whose elements are the digits 0 and 1. This set $A$ is uncountable.




# Metric Spaces

### 2.15 Definition
A set $X$, whose elements we shall call points, is said to be a metric space if with any two points $p$ and $q$ of $X$ there is associated a real number $d(p, q)$, called the distance from $p$ to $q$, such that 

(a) $d(p, q) > 0$ if $p \neq q$; $d(p, p) = 0$;

(b) $d(p, q) = d(q, p)$;

(c) $d(p, q) \leq d(p, r) + d(r, q)$, for any $r \in X$.

Any function with these three properties is called a distance function, or a metric.


### 2.17 Definition
If $a_i < b_i$ for $i = 1, ..., k$, the set of all points $x = (x_1, ..., x_k) \in \mathbb{R}^k$ whose coordinates satisfy the inequalities $a_i \leq x_i \leq b_i$ is called a k-cell.

If $x \in \mathbb{R}^k$ and $r > 0$, the open (or closed) ball $B$ with center at $x$ and radius $r$ is defined to be the set of all $y \in \mathbb{R}^k$ such that $\lVert y - x \rVert < r$ (or $\lVert y - x \rVert \leq r$).

We call a set $E \subseteq \mathbb{R}^k$ convex if $\lambda x + (1 - \lambda) y \in E$ whenever $x, y \in E$, and $0 < \lambda < 1$.


### 2.18 Definition
Let $X$ be a metric space.

(a) A neighborhood of $p$ is a set $N_r(p)$ consisting of all $q$ such that $d(p, q) < r$, for some $r > 0$. The number $r$ is called the radius of $N_r(p)$.

(b) A point $p$ is a limit point of the set $E$ if every neighborhood of $p$ contains a point $q \neq p$ such that $q \in E$.

(c) If $p \in E$ and $p$ is not a limit point of $E$, then $p$ is called an isolated point of $E$.

(d) $E$ is closed if every limit point of $E$ is a point of $E$.

(e) A point $p$ is an interior point of $E$ if there is a neighborhood $N(p)$ such that $N(p) \subseteq E$.

(f) $E$ is open if every point of $E$ is an interior point of $E$.

(g) The complement of $E$, denoted $E^c$, is the set of all points $p \in X$ such that $p \notin E$.

(h) $E$ is perfect if $E$ is closed and if every point of $E$ is a limit point of $E$.

(i) $E$ is bounded if there is a real number $M$ and a point $q \in X$ such that $d(p, q) < M$ for all $p \in E$.

(j) $E$ is dense in $X$ if every point of $X$ is a limit point of $E$, or a point of $E$ (or both).


### 2.19 Theorem \textit{Every neighborhood is an open set.}


### 2.20 Theorem \textit{If $p$ is a limit point of a set $E$, then every neighborhood of $p$ contains infinitely many points of $E$.}


### 2.22 Theorem
Let $\\{E_\alpha\\}$ be a finite or infinite collection of sets. Then 

$$(\bigcup_\alpha E_\alpha)^c = \bigcap_\alpha (E_\alpha)^c$$


### 2.23 Theorem \textit{A set $E$ is open if and only if its complement is closed.}


### Corollary \textit{A set $F$ is closed if and only if its complement is open.}


### 2.24 Theorem
(a) For any collection $\\{G_\alpha\\}$ of open sets, $\cup_\alpha G_\alpha$ is open.

(b) For any collection $\\{F_\alpha\\}$ of closed sets, $\cap_\alpha F_\alpha$ is closed.

(c) For any finite collection $G_1, ..., G_n$ of open sets, $\cap_{i=1}^n G_i$ is open.

(d) For any finite collection $F_1, ..., F_n$ of closed sets, $\cap_{i=1}^n F_i$ is closed.


### 2.26 Definition
If $X$ is a metric space, if $E \subseteq X$, and if $E'$ denotes the set of all limit points of $E$
in $X$, then the closure of $E$ is the set $\overline{E} = E \cup E'$.


### 2.27 Theorem
If $X$ is a metric space and $E \subseteq X$, then 

(a) $\overline{E}$ is closed,

(b) $E = \overline{E}$ if and only if $E$ is closed,

(c) $\overline{E} \subseteq F$ for every closed set $F \subseteq X$ such that $E \subseteq F$.

By (a) and (c), $\overline{E}$ is the smallest closed subset of $X$ that contains $E$.


### 2.28 Theorem \textit{Let $E$ be a nonempty set of real numbers which is bounded above. Let $y = \sup E$. Then $y \in \overline{E}$. Hence $y \in E$ if $E$ is closed.}


### 2.30 Theorem \textit{Suppose $Y \subset X$. A subset $E$ of $Y$ is open relative to $Y$ if and only if $E = Y \cap G$ for some open subset $G$ of $X$.}

Proof:




# Compact Sets

### 2.31 Definition
By an open cover of a set $E$ in a metric space $X$ we mean a collection $\\{G_\alpha\\}$ of open subsets of $X$ such that $E \subseteq \cup_\alpha G_\alpha$.


### 2.32 Definition
A subset $K$ of a metric space $X$ is said to be compact if every open cover of $K$ contains a finite subcover.


### 2.33 Theorem \textit{Suppose $K \subseteq Y \subseteq X$. Then $K$ is compact relative to $X$ if and only if $K$ is compact relative to $Y$.}

Proof:

$\Rightarrow$ 

Suppose $K$ is compact relative to $X$. 

Let $\\{V_\alpha\\}$ be a collection of sets, open relative to $Y$, such that $K \subseteq \cup_\alpha V_\alpha$. 

By theorem 2.30, there are sets $G_\alpha$, open relative to $X$, such that $V_\alpha = Y \cap G_\alpha$, for all $\alpha$. 

Then $K \subseteq \cup_\alpha (Y \cap G_\alpha)$, which we can rewrite as $K \subseteq Y \cap (\cup_\alpha G_\alpha)$. Thus $\\{G_\alpha\\}$ is an open cover of $K$.

Since $K$ is compact relative to $X$, we have 

$$(22) \quad K \subseteq G_{\alpha_1} \cup ... \cup G_{\alpha_n}$$ 

for some finitely many indices $\alpha_1, ..., \alpha_n$.

Since $K \subseteq Y$, (22) implies 

$$(23) \quad K \subseteq V_{\alpha_1} \cup ... \cup V_{\alpha_n}$$ 

This proves that $K$ is compact relative to $Y$.

$\Leftarrow$

Suppose $K$ is compact relative to $Y$. 

Let $\\{G_\alpha\\}$ be a collection of open subsets of $X$ which covers $K$. Let $V_\alpha = Y \cap G_\alpha$. By theorem 2.30 $V_\alpha$ is open relative to $Y$. 

Since $K \subseteq Y$ and $K \subseteq \cup_\alpha G_\alpha$, we have $K \subseteq Y \cap (\cup_\alpha G_\alpha)$, which we can rewrite as $K \subseteq \cup_\alpha (Y \cap G_\alpha)$. Thus $\\{V_\alpha\\}$ is an open cover of $K$ in $Y$.

Since $K$ is compact relative to $Y$, (23) holds for some choice of $\alpha_1, ..., \alpha_n$.

Since $V_\alpha \subseteq G_\alpha$, (23) implies (22). 

Thus $K$ is compact relative to $X$.



### 2.34 Theorem \textit{Compact subsets of metric spaces are closed.}

Proof:

Let $K$ be a compact subset of a metric space $X$. We will prove that $K^c$ is open in $X$.

Suppose $p \in K^c$ and $q \in K$. 

Consider the neighborhood $V_{r_q}(q)$ where $r_q < \frac{1}{2} d(p, q)$. Then $\cup_{q \in K} V_{r_q}(q)$ is an open cover of $K$.

Since $K$ is compact, there are finitely many points $q_1, ..., q_n \in K$ such that 

$$K \subseteq V_{r_1}(q_1) \cup ... \cup V_{r_n}(q_n) = W$$

where $r_i = d(p, q_i)$ for $i = 1, ..., n$.

Consider 

$$V_{r_1}(p) \cap ... \cap V_{r_n}(p) = V_r(p)$$ 

where $r = \min \\{r_1, ..., r_n\\}$. Then $V$ is a neighborhood of $p$ which does not intersect $W$. 

Hence $V \subseteq K^c$, so $p$ is an interior point of $K^c$. Thus $K^c$ is open and we conclude $K$ is closed.



### 2.35 Theorem \textit{Closed subsets of compact sets are compact.}

Proof:

Suppose $F \subseteq K \subseteq X$, $F$ is closed relative to $X$, and $K$ is compact. We want to show that $F$ is compact.

Let $\\{V_\alpha\\}$ be an open cover of $F$. 

If $F^c$ is adjoined to $\\{V_\alpha\\}$, we obtain an open cover $\Sigma$ of $K$.

Since $K$ is compact, there is a finite subcollection $\Phi$ of $\Sigma$ which covers $K$, and hence $F$.

If $F^c$ is a member of $\Phi$, we may remove it from $\Phi$ and still retain an open cover of $F$. We have thus shown that a finite subcollection of $\\{V_\alpha\\}$ covers $F$. Hence $F$ is compact.



### Corollary \textit{If $F$ is closed and $K$ is compact, then $F \cap K$ is compact.}

Proof:

By theorem 2.34 $K$ is closed. By theorem 2.24 $F \cap K$ is closed. 

Since $F \cap K \subseteq K$, theorem 2.35 shows that $F \cap K$ is compact.



### 2.36 Theorem \textit{If $\\{K_\alpha\\}$ is a collection of compact subsets of a metric space $X$ such that the intersection of every finite subcollection of $\\{K_\alpha\\}$ is nonempty, then $\cap K_\alpha$ is nonempty.}

Proof:

Assume towards contradiction that $\cap K_\alpha$ is empty.

Fix a member $K_1$ of $\\{K_\alpha\\}$. Let $G_\alpha = (K_\alpha)^c$. $G_\alpha$ is open by theorem 2.34 and 2.23.

WLOG assume that no point of $K_1$ belongs to every $K_\alpha$. i.e. $K_1 \cap K_\alpha = \emptyset$. $K_1 \subseteq \cup (K_\alpha)^c$.

Then the sets $G_\alpha$ form an open cover of $K_1$. 

Since $K_1$ is compact, there are finitely many indices such that $K_1 \subseteq G_{\alpha_1} \cup ... \cup G_{\alpha_n}$. 

In other words $K_1$ is not in one of the $K_{alpha}$'s.

But this means that 

$$K_1 \cap K_{\alpha_1} \cap ... \cap K_{\alpha_n}$$

is empty, in contradiction to our hypothesis that the intersection of every finite subcollection of $\\{K_\alpha\\}$ is nonempty.



### Corollary \textit{If $\\{K_n\\}$ is a sequence of nonempty compact sets such that $K_{n+1} \subseteq K_n, n = 1, 2, ...$, then $\cap_{n=1}^\infty K_n$ is not empty.}


### 2.37 Theorem \textit{If $E$ is an infinite subset of a compact set $K$, then $E$ has a limit point in $K$.}

Proof:

Assume towards contradiction that $E$ has no limit point in $K$.

Let $q \in K$.

Since $q$ is not a limit point of $E$, it has a neighborhood $V(q)$ which contains at most one point of $E$ (namely $q$ if $q \in E$). 

Consider the open cover of $K$ which is the collection of all such neighborhoods, $\\{V(q)\\}$ for all $q \in K$. 

Then no finite subcollection can cover $E$ since $E$ is infinite. Thus no finite subcollection can cover $K$ since $E \subseteq K$. This contradicts the compactness of $K$.



### 2.38 Theorem \textit{If $\\{I_n\\}$ is a sequence of intervals in $\mathbb{R}$, such that $I_{n+1} \subseteq I_n, n = 1, 2, ...$, then $\cap_{n=1}^\infty I_n$ is not empty.}

Proof:

If $I_n = [a_n, b_n]$, let $E$ be the set of all $a_n$. 

Then $E$ is nonempty and bounded above by $b_1$. Let $x = \sup E$. 

If $m, n \in \mathbb{N}$, then 

$$a_n \leq a_{m+n} \leq b_{m+n} \leq b_m$$

so that $x \leq b_m$ for each $m$. 

Since $a_m \leq x$, we see that $x \in I_m$ for $m = 1, 2, ...$



### 2.39 Theorem \textit{Let $k \in \mathbb{N}$. If $\\{I_n\\}$ is a sequence of k-cells such that $I_{n+1} \subseteq I_n, n = 1, 2, ...$, then $\cap_{n=1}^\infty I_n$ is not empty.}

Proof:

Let $I_n$ consist of all points $x = (x_1, ..., x_k)$ such that $a_{n, j} \leq x_j \leq b_{n, j}$, $1 \leq j \leq k, n = 1, 2, ...$

Let $I_{n, j} = [a_{n, j}, b_{n, j}]$. For each $j$, the sequence $\\{I_{n, j}\\}$ satisfies the hypotheses of theorem 2.38. Hence there are real numbers $y_j$, $1 \leq j \leq k$ such that 

$$a_{n, j} \leq y_j \leq b_{n, j}, 1 \leq j \leq k, n = 1, 2, ...$$

Setting $y = (y_1, ..., y_k)$, we see that $y \in I_n$ for $n = 1, 2, ...$



### 2.40 Theorem \textit{Every k-cell is compact.}

Proof:

Let $I$ be a k-cell, consisting of all points $x = (x_1, ..., x_k)$ such that $a_j \leq x_j \leq b_j, 1 \leq j \leq k$. Let 

$$\delta = (\sum_{j=1}^k (b_j - a_j)^2 )^{1/2}$$

Then $\lVert x - y \rVert \leq \delta$ if $x, y \in I$.

Assume towards contradiction that $I$ is not compact. Then there exists an open cover $\\{G_\alpha\\}$ of $I$ which contains no finite subcover of $I$.

Let $c_j = \frac{a_j + b_j}{2}$. The intervals $[a_j, c_j]$ and $[c_j, b_j]$ then determine $2^k$ k-cells $Q_i$ whose union is $I$. 

At least one of these sets $Q_i$, call it $I_1$, cannot be covered by any finite subcollection of $\\{G_\alpha\\}$ (otherwise $I$ could be so covered). We next subdivide $I_1$ and continue the process. We obtain a sequence $\\{I_n\\}$ with the following properties:

(a) $I \supseteq I_1 \supseteq I_2 \supseteq ...$;

(b) $I_n$ is not covered by any finite subcollection of $\\{G_\alpha\\}$;

(c) if $x, y \in I_n$, then $\lVert x - y \rVert \leq \frac{\delta}{2^n}$.

By (a) and theorem 2.39, there is a point $x^*$ which lies in every $I_n$.

Since $x^* \in I$, $x^* \in G_\alpha$ for some $\alpha$. Since $G_\alpha$ is open, there exists $r > 0$ such that $V_r(x^*) \subseteq G_\alpha$.

If $n$ is so large that $\frac{\delta}{2^n} < r$, then $I_n \subseteq V_r(x^*) \subseteq G_\alpha$. Then $I_n$ is covered by a finite subcover (namely, $G_\alpha$), which contradicts (b).



### 2.41 Theorem
If a set $E \subseteq \mathbb{R}^k$ has one of the following three properties, then it has the other two:

(a) $E$ is closed and bounded.

(b) $E$ is compact.

(c) Every infinite subset of $E$ has a limit point in $E$.

Proof:

(a) $\to$ (b)

Suppose $E$ is closed and bounded. Then $E \subseteq I$ for some k-cell $I$. Since $I$ is compact by theorem 2.40 and $E$ is closed, $E$ is compact by theorem 2.35.

(b) $\to$ (c)

Theorem 2.37.

(c) $\to$ (a)

Assume towards contradiction that $E$ is not bounded.

Then $E$ contains points $x_n$ with $\lVert x_n \rVert > n$ for each $n \in \mathbb{N}$.

The set $S$ consisting of these points $x_n$ is infinite and has no limit point in $\mathbb{R}^k$, hence has none in $E$. This contradicts our hypothesis.

Assume towards contradiction that $E$ is not closed.

Then there is a point $x_0 \in \mathbb{R}^k$ which is a limit point of $E$ but not in $E$. There are points $x_n \in E$ such that $\lVert x_n - x_0 \rVert < 1/n$ for each $n \in \mathbb{N}$. 

Let $S$ be the set of these points $x_n$. Then $S$ is infinite. 

$S$ has $x_0$ as a limit point, and $S$ has no other limit point in $\mathbb{R}^k$. For if $y \in \mathbb{R}^k$, $y \neq x_0$, then by the reverse triangle inequality,

$$
\begin{aligned}
\lVert x_n - y \rVert 
    &= \lVert (x_n - x_0) - (y - x_0) \rVert \\
    &\geq | \lVert x_n - x_0 \rVert - \lVert x_0 - y \rVert | \\
    &= |  \lVert x_0 - y \rVert - \lVert x_n - x_0 \rVert | \\
    &\geq \lVert x_0 - y \rVert - \lVert x_n - x_0 \rVert \\
    &\geq \lVert x_0 - y \rVert - \frac{1}{n} \\
    &\geq \frac{1}{2} \lVert x_0 - y \rVert
\end{aligned}
$$

for all but finitely many $n$. This shows that $y$ is not a limit point of $S$ by theorem 2.20.

Thus $S$ has no limit point in $E$ which contradicts our hypothesis. Hence $E$ is closed.



### 2.42 Theorem (Weierstrass) \textit{Every bounded infinite subset of $\mathbb{R}^k$ has a limit point in $\mathbb{R}^k$.}

Proof:

Let $E \subseteq \mathbb{R}^k$ be a bounded infinite subset.

Since $E$ is bounded, $E$ is a subset of a k-cell $I \subseteq \mathbb{R}^k$. By theorem 2.40, $I$ is compact. By theorem 2.37, $E$ has a limit point in $I$.



# Exercises

### 2. A complex number $z$ is said to be algebraic if there are integers $a_0, ..., a_n$, not all zero, such that $a_0 z^n + a_1 z^{n-1} + ... + a_{n-1} z + a_n = 0$. Prove that the set of all algebraic numbers is countable. Hint: For every positive integer $N$ there are only finitely many equations with $n + |a_0| + |a_1| + ... + |a_n| = N$.


### 11. For $x, y \in \mathbb{R}$, define $d_1(x, y) = (x - y)^2$, $d_2(x, y) = \sqrt{|x-y|}$, $d_3(x, y) = |x^2 - y^2|$, $d_4(x, y) = |x - 2y|$, $d_5(x, y) = \frac{|x-y|}{1 + |x-y|}$.


### 12. Let $K \subset \mathbb{R}$ consist of 0 and the numbers $1/n, n \in \mathbb{N}$. Prove that $K$ is compact directly from the definition (without using the Heine-Borel theorem).

Let $\\{G_\alpha\\}$ be an open cover of $K$. 

Since $0 \in K$, $0 \in G_{\alpha_0}$ for some index $\alpha_0$. 

Since $G_{\alpha_0}$ is open, there exists $V_\delta(0)$ such that $V_\delta(0) \subseteq G_{\alpha_0}$. Since $K \subset \mathbb{R}$ this is just the open interval $(-\delta, \delta)$.

Find $\frac{1}{m} < \delta$ where $m$ is the smallest integer that holds for the inequality. Then $\\{\frac{1}{n}, n \geq m\\}$ are all covered by $G_{\alpha_0}$. 

Note that there are only finitely many points left ($1, \frac{1}{2}, ..., \frac{1}{m-1}$. Each of these points can be covered by some element in the open cover $G_{\alpha_i}, i = 1, ..., m-1$. Together with $G_{\alpha_0}$, they form a finite subcover of $K$.



### 16. Regard $\mathbb{Q}$, the set of all rational numbers, as a metric space, with $d(p, q) = |p - q|$. Let $E$ be the set of all $p \in \mathbb{Q}$ such that $2 < p^2 < 3$. Show that $E$ is closed and bounded in $\mathbb{Q}$, but that $E$ is not compact. Is $E$ open in $\mathbb{Q}$?


### 22. A metric space is called separable if it contains a countable dense subset. Show that $\mathbb{R}^k$ is separable. Hint: Consider the set of points which have only rational coordinates.


### 23. A collection $\\{V_\alpha\\}$ of open subsets of $X$ is said to be a base for $X$ if the following is true: For every $x \in X$ and every open set $G \subset X$ such that $x \in G$, we have $x \in V_\alpha \subset G$ for some $\alpha$. In other words, every open set in $X$ is the union of a subcollection of $\\{V_\alpha\\}$. Prove that every separable metric space has a countable base. Hint: Take all neighborhoods with rational radius and center in some countable dense subset of $X$. 


### 24. Let $X$ be a metric space in which every infinite subset has a limit point. Prove that $X$ is separable. Hint: $\delta > 0$, and pick $x_1 \in X$. Having chosen 


### 25. Prove that every compact metric space $K$ has a countable base, and that $K$ is therefore separable. Hint: For every positive integer $n$, there are finitely many neighborhoods of radius $1/n$ whose union covers $K$.


### 26. Let $X$ be a metric space in which every infinite subset has a limit point. Prove that $X$ is compact.


### 29. Prove that every open set in $\mathbb{R}$ is the union of an at most countable collection of disjoint segments. Hint: Use Exercise 22.

