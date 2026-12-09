# 11. Dirichlet Series and Euler Products

## 11.1 Introduction

In 1737 Euler proved Euclid's theorem on the existence of infinitely many primes by showing that the series 
$\sum{p^{-1}}$, extended over all primes, diverges. He deduced this from the fact that the zeta function $\zeta(s)$, 
given by

$$
\zeta(s) = \sum\limits_{n=1}^{\infty}{\frac{1}{n^s}} \qquad (1)
$$

for real $s \gt 1$, tends to $\infty$ as $s \to 1$. In 1837 Dirichlet proved his celebrated theorem on primes in 
arithmetical progressions by studying the series

$$
L(s,\chi) = \sum\limits_{n=1}^\infty{\frac{\chi(n)}{n^s}} \qquad (2)
$$

where $\chi$ is a Dirichlet character and $s \gt 1$.

The series in (1) and (2) are examples of series of the form

$$
\sum\limits_{n=1}^\infty{\frac{f(n)}{n^s}} \qquad (3)
$$

where $f(n)$ is an arithmetical function. These are called Dirichlet series with coefficients $f(n)$. They constitute 
one of the most useful tools in analytic number theory.

This chapter studies general properties of Dirichlet series. The next chapter makes a more detailed study of the 
Riemann zeta function $\zeta(s)$ and the Dirichlet $L$-functions $L(s,\chi)$.

**Notation** Following Riemann, we let $s$ be a complex variable and write

$$
s = \sigma + it
$$

where $\sigma$ and $t$ are real. Then $n^s = e^{s \log{n}} = e^{(\sigma+it) \log{n}} = n^\sigma e^{it \log{n}}$. This 
shows that $|n^s| = n^\sigma$ since $|e^{i \theta}| = 1$ for real $\theta$.

The set of points $s = \sigma + it$ such that $\sigma \gt a$ is called a *half-plane*. We will show that for each 
Dirichlet series there is a half-plane $\sigma \gt \sigma_c$ in which the series converges, and another half-plane 
$\sigma \gt \sigma_a$ in which it converges absolutely. We will also show that in the half-plane of convergence the 
series represents an analytic function of the complex variable $s$.

## 11.2 The half-plane of absolute convergence of a Dirichlet series

First we note that if $\sigma \ge a$ we have $|n^s| = n^\sigma \ge n^a$ hence

$$
\left| \frac{f(n)}{n^s} \right| \le \frac{|f(n)|}{n^a}
$$

Therefore, if a Dirichlet series $\sum{f(n) n^{-s}}$ converges absolutely for $s=a+ib$, then by the comparison test it 
also converges absolutely for all $s$ with $\sigma \ge a$. This observation implies the following theorem.

**Theorem 11.1** Suppose the series $\sum{|f(n) n^{-s}|}$ does not converge for all $s$ or diverge for all $s$. Then 
there exists a real number $\sigma_a$, called the abscissa of absolute convergence, such that the series 
$\sum{f(n) n^{-s}}$ converges absolutely if $\sigma \gt \sigma_a$ but does not converge absolutely if 
$\sigma \lt \sigma_a$.

PROOF. Let $D$ be the set of all real $\sigma$ such that $\sum{|f(n) n^{-s}|}$ diverges. $D$ is not empty because the 
series does not converge for all $s$, and $D$ is bounded above because the series does not diverge for all $s$. 
Therefore $D$ has a least upper bound which we call $\sigma_a$. If $\sigma \lt \sigma_a$ then $\sigma \in D$, otherwise 
$\sigma$ would be an upper bound for $D$ smaller than the least upper bound. If $\sigma \gt \sigma_a$ then 
$\sigma \not \in D$ since $\sigma_a$ is an upper bound for $D$. This proves the theorem. $\square$

*Note* If $\sum{|f(n) n^{-s}|}$ converges everywhere we define $\sigma_a = -\infty$. If the series 
$\sum{|f(n) n^{-s}|}$ converges nowhere we define $\sigma_a = +\infty$.

Example 1. Riemann zeta function. The Dirichlet series $\sum_{n=1}^\infty{n^{-s}}$ converges absolutely for $\sigma \gt 1$. 
When $s=1$ the series diverges, so $\sigma_a=1$. The sum of this series is denoted by $\zeta(s)$ and is called the 
Riemann zeta function.

Example 2. If $f$ is bounded, say $|f(n)| \le M$ for all $n \ge 1$, then $\sum{f(n) n^{-s}}$ converges absolutely for 
$\sigma \gt 1$, so $\sigma_a \le 1$. In particular if $\chi$ is a Dirichlet character the $L$-series 
$L(s,\chi) = \sum{\chi(n) n^{-s}}$ converges absolutely for $\sigma \gt 1$.

Example 3. The series $\sum{n^n n^{-s}}$ diverges for every $s$ so $\sigma_a = +\infty$.

Example 4. The series $\sum{n^{-n} n^{-s}}$ converges absolutely for every $s$ so $\sigma_a = -\infty$.

## 11.3 The function defined by a Dirichlet series

## 11.4 Multiplication of Dirichlet series

## 11.5 Euler products

## 11.6 The half-plane of convergence of a Dirichlet series

## 11.7 Analytic properties of Dirichlet series

## 11.8 Dirichlet series with nonnegative coefficients

## 11.9 Dirichlet series expressed as exponentials of Dirichlet series
