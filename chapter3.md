Principles of Mathematical Analysis - Chapter 3 <br>
Numerical Sequences and Series
=====================================================
Rosie Sun <br>
Dec 3, 2026


# Convergent Sequences

### 3.1 Definition
A sequence $\\{p_n\\}$ in a metric space $X$ is said to converge if there is a point $p \in X$ with the following property: For every $\epsilon > 0$, there is an integer $N$ such that $n \geq N$ implies that $d(p_n, p) < \epsilon$. If $\\{p_n\\}$ does not converge, it is said to diverge.


### 3.2 Theorem
Let $\\{p_n\\}$ be a sequence in a metric space $X$.

(a) $\\{p_n\\}$ converges to $p \in X$ if and only if every neighborhood of $p$ contains $p_n$ for all but finitely many $n$.

(b) If $p, p' \in X$, and if $\\{p_n\\}$ converges to $p$ and to $p'$, then $p' = p$.

(c) If $\\{p_n\\}$ converges, then $\\{p_n\\}$ is bounded.

(d) If $E \subseteq X$ and if $p$ is a limit point of $E$, then there is a sequence $\\{p_n\\}$ in $E$ such that $p = \lim_{n \to \infty} p_n$.

Proof:




### 3.3 Theorem
Suppose $\\{s_n\\}$, $\\{t_n\\}$ are complex sequences, and $\lim_{n \to \infty} s_n = s$, $\lim_{n \to \infty} t_n = t$. Then

(a) 

(b)

(c)

(d)


### 3.4 Theorem


# Subsequences

### 3.5 Definition
Given a sequence $\\{p_n\\}$, consider a sequence $\\{n_k\\}$ of positive integers, such that $n_1 < n_2 < ...$. Then the sequence $\\{p_{n_i}\\}$ is called a subsequence of $\\{p_n\\}$. If $\\{p_{n_i}\\}$ converges, its limit is called a subsequential limit of $\\{p_n\\}$.


### 3.6 Theorem
(a)

(b)


### 3.7 Theorem
The subsequential limits of a sequence $\\{p_n\\}$ in a metric space $X$ form a closed subset of $X$.



# Cauchy Sequences

### 3.8 Definition
A sequence $\\{p_n\\}$ in a metric space $X$ is said to be a Cauchy sequence if for every $\epsilon > 0$, there is an integer $N$ such that $d(p_n, p_m) < \epsilon$ if $n \geq N$ and $m \geq N$.


### 3.9 Definition
Let $E$ be a nonempty subset of a metric space $X$, and let $S$ be the set of all real numbers of the form $d(p, q)$, with $p, q \in E$. $\sup S$ is called the diameter of $E$.


### 3.10 Theorem
(a) If $\overline{E}$ is the closure of a set $E$ in a metric space $X$, then $diam \overline{E} = diam E$.



### 3.11 Theorem
(a) In any metric space $X$, every convergent sequence is a Cauchy sequence.

(b) If $X$ is a compact metric space and if $\\{p_n\\}$ is a Cauchy ssequence in $X$, then $\\{p_n\\}$ converges to some point of $X$.

(c) In $\mathbb{R}^k$, every Cauchy sequence converges.



### 3.12 Definition
A metric space in which every Cauchy sequence converges is said to be complete.


### 3.13 Definition
A sequence $\\{s_n\\}$ of real numbers is said to be 

(a) monotonically increasing if $s_n \leq s_{n+1}$;

(b) monotically decreasing if $s_n \geq s_{n+1}$. 


### 3.14 Theorem
Suppose $\\{s_n\\}$ is monotonic. Then $\\{s_n\\}$ converges if and only if it is bounded.



# Upper and Lower Limits

### 3.15 Definition
Let $\\{s_n\\}$ be a sequence of real numbers with the following properties: For every real $M$ there is an integer $N$ such that $n \geq N$ implies $s_n \geq M$. We then write $s_n \to \infty$. Similarly, if for every real $M$ there is an integer $N$ such that $n \geq N$ implies $s_n \leq M$, we write $s_n \to -\infty$.


### 3.16 Definition
Let $\\{s_n\\}$ be a sequence of real numbers. Let $E$ be the set of numbers $x$ (in the extended real number system) such that $s_{n_k} \to x$ for some subsequence $\\{s_{n_k}\\}$. This set $E$ contains all subsequential limits as defined in Definition 3.5, plus possibly the numbers $\infty, - \infty$. Put $s^\ast = \sup E$ and $s_\ast = \inf E$. The numbers $s^\ast$ and $s_\ast$ are called the upper and lower limits of $\\{s_n\\}$; we use the notation $\limsup_{n \to \infty} s_n = s^\ast$ and $\liminf_{n \to \infty} s_n = s_\ast$.


### 3.17 Theorem


### 3.18 Examples


### 3.19 Theorem



# Series

### 3.20 Theorem
(a) If $p > 0$, then $\lim_{n \to \infty} \frac{1}{n^p} = 0$.

(b)

(c)

### 3.26 Theorem


### 3.27 Theorem


### 3.28 Theorem


### 3.29 Theorem


### 3.30 Definition
$$e = \sum_{n=0}^\infty \frac{1}{n!}$$


### 3.31 Theorem
$$\lim_{n \to \infty} (1 + \frac{1}{n})^n = e$$

Proof:


### 3.32 Theorem
$e$ is irrational.




# Exercises

### 1.


### 3.


### 5.


### 6.


### 7.


### 9.


### 20. 
*Suppose $\{p_n\}$ is a Cauchy sequence in a metric space $X$, and some subsequence $\\{p_{n_i}\\}$ converges to a point $p \in X$. Prove that the full sequence $\\{p_n\\}$ converges to $p$.*



### 21. 
*Prove the following analogue of Theorem 3.10(b): If $\\{E_n\\}$ is a sequence of closed nonempty and bounded sets in a complete metric space $X$, if $E_{n+1} \subset E_n$, and if $\lim_{n \to \infty} diam E_n = 0$, then $\cap_{n=1}^\infty E_n$ consists of exactly one point.*



### 22. 
*Suppose $X$ is a nonempty complete metric space, and $\\{G_n\\}$ is a sequence of dense open subsets of $X$. Prove Baire's theorem, namely, that $\cap_{n=1}^\infty$ is not empty. (In fact, it is dense in $X$.) Hint: Finding a shrinking sequence of neighborhoods $E_n$ such that $\overline{E_n} \subset G_n$, and apply Exercise 21.*



### 23. 
*Suppose $\\{p_n\\}$ and $\\{q_n\\}$ are Cauchy sequences in a metric space $X$. Show that the sequence $\\{d(p_n, q_n)\\}$ converges. Hint: For any $m, n$, $d(p_n, q_n) \leq d(p_n, p_m) + d(p_m, q_m) + d(q_m, q_n)$; it follows that $|d(p_n, q_n) - d(p_m, q_m)|$ is small if $m, n$ are large.*



### 24. 
*Let $X$ be a metric space.*

#### (a) 
*Call two Cauchy sequences $\\{p_n\\}, \\{q_n\\}$ in $X$ equivalent if $\lim_{n \to \infty} d(p_n, q_n) = 0$. Prove that this is an equivalence relation.*


#### (b) 
*Let $X^\ast$ be the set of all equivalence classes so obtained. If $P \in X^\ast$, $Q \in X^\ast$, $\\{p_n\\} \in P$, $\\{q_n\\} \in Q$, define $\Delta(P, Q) = \lim_{n \to \infty} d(p_n, q_n)$; by Exercise 23, this limit exists. Show that the number $\Delta(P, Q)$ is unchanged if $\\{p_n\\}$ and $\\{q_n\\}$ are replaced by equivalent sequences, and hence that $\Delta$ is a distance function in $X^\ast$.*


#### (c) 
*Prove that the resulting metric space $X^\ast$ is complete.*


#### (d) 
*For each $p \in X$, there is a Cauchy sequence all of whose terms are $p$; let $P_p$ be the element of $X^\ast$ which contains this sequence. Prove that $\Delta(P_p, P_q) = d(p, q)$ for all $p, q \in X$. In other words, the mapping $\phi$ defined by $\phi(p) = P_p$ is an isometry of $X$ into $X^\ast$.*


#### (e) 
*Prove that $\phi(X)$ is dense in $X^\ast$, and that $\phi(X) = X^\ast$ if $X$ is complete. By (d), we many identify $X$ and $\phi(X)$ and thus regard $X$ as embedded in the complete metric $X^\ast$. We call $X^\ast$ the completion of $X$.*

