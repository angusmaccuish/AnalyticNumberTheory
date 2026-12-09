# 11. Dirichlet Series and Euler Products

## 11.1 Introduction

In 1737 Euler proved Euclid's theorem on the existence of infinitely many primes by showing that the series 
$\sum{p^{-1}}$, extended over all primes, diverges. He deduced this from the fact that the zeta function $\zeta(s)$, 
given by

$$
\zeta(s) = \sum\limits_{n=1}^{\infty} \frac{1}{n^s} \qquad (1)
$$

for real $s \gt 1$, tends to $\infty$ as $s \to 1$. In 1837 Dirichlet proved his celebrated theorem on primes in 
arithmetical progressions by studying the series

$$
L(s,\chi) = \sum\limits_{n=1}^{\infty} \frac{\chi(n)}{n^s} \qquad (2)
$$

where $\chi$ is a Dirichlet character and $s \gt 1$.

The series in (1) and (2) are examples of series of the form

$$
\sum\limits_{n=1}^{\infty} \frac{f(n)}{n^s} \qquad (3)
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

## 11.3 The function defined by a Dirichlet series

## 11.4 Multiplication of Dirichlet series

## 11.5 Euler products

## 11.6 The half-plane of convergence of a Dirichlet series

## 11.7 Analytic properties of Dirichlet series

## 11.8 Dirichlet series with nonnegative coefficients

## 11.9 Dirichlet series expressed as exponentials of Dirichlet series
