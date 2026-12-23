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

(a)


### 3.3 Theorem


### 3.4 Theorem


# Subsequences

### 3.5 Definition


### 3.6 Theorem


### 3.7 Theorem


# Cauchy Sequences

### 3.8 Definition
A sequence $\\{p_n\\}$ in a metric space $X$ is said to be a Cauchy sequence if for every $\epsilon > 0$, there is an integer $N$ such that $d(p_n, p_m) < \epsilon$ if $n \geq N$ and $m \geq N$.


### 3.9 Definition
Let $E$ be a nonempty subset of a metric space $X$, and let $S$ be the set of all real numbers of the form $d(p, q)$, with $p, q \in E$. $\sup S$ is called the diameter of $E$.


### 3.10 Theorem
(a) If $\overline{E}$ is the closure of a set $E$ in a metric space $X$, then $diam \overline{E} = diam E$.


### 3.11 Theorem


### 3.12 Definition


### 3.13 Definition


### 3.14 Theorem


# Upper and Lower Limits

### 3.15 Definition


### 3.16 Definition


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


### 20. Suppose $\\{p_n\\}$ is a Cauchy sequence in a metric space $X$, and some subsequence $\\{p_{n_i}\\}$ converges to a point $p \in X$. Prove that the full sequence $\\{p_n\\}$ converges to $p$.



### 21. Prove the following analogue of Theorem 3.10(b): If $\\{E_n\\}$ is a sequence of closed nonempty and bounded sets in a complete metric space $X$, if $E_{n+1} \subset E_n$, and if $\lim_{n \to \infty} diam E_n = 0$, then $\cap_{n=1}^\infty E_n$ consists of exactly one point.



### 22. Suppose $X$ is a nonempty complete metric space, and $\\{G_n\\}$ is a sequence of dense open subsets of $X$. Prove Baire's theorem, namely, that $\cap_{n=1}^\infty$ is not empty. (In fact, it is dense in $X$.) Hint: Finding a shrinking sequence of neighborhoods $E_n$ such that $\overline{E_n} \subset G_n$, and apply Exercise 21.


### 23. Suppose $\\{p_n\\}$ and $\\{q_n\\}$ are Cauchy sequences in a metric space $X$. Show that the sequence $\\{d(p_n, q_n)\\}$ converges. Hint: For any $m, n$, $d(p_n, q_n) \leq d(p_n, p_m) + d(p_m, q_m) + d(q_m, q_n)$; it follows that $|d(p_n, q_n) - d(p_m, q_m)|$ is small if $m, n$ are large.


### 24. 
