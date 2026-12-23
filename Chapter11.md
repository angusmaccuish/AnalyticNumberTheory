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

Assume that $\sum{ f(n) n^{-s}}$ converges absolutely for $\sigma \gt \sigma_a$ and let $F(s)$ denote the sum function 

$$
F(s) = \sum\limits_{n=1}^\infty{ \frac{f(n)}{n^s} } \text{ for } \sigma \gt \sigma_a \qquad (4)
$$

This section derives some properties of $F(s)$. First we prove the following lemma.

**Lemma 1** If $N \ge 1$ and $\sigma \ge c \gt \sigma_a$ we have

$$
\left| \sum\limits_{n=N}^\infty{ f(n) n^{-s}} \right| \le N^{-(\sigma-c)}  \sum\limits_{n=N}^\infty{ f(n) n^{-c}}
$$

PROOF. We have

$$
\begin{align*}
\left| \sum\limits_{n=N}^\infty{ f(n) n^{-s}} \right| & \le \sum\limits_{n=N}^\infty{ |f(n)| n^{-\sigma}}
                                                        =   \sum\limits_{n=N}^\infty{ |f(n)| n^{-c} n^{-(\sigma-c)}} \\
                                                      & \le N^{-(\sigma-c)} \sum\limits_{n=N}^\infty{ |f(n)| n^{-c}}
\end{align*}
$$

$\square$

The next theorem describes the behaviour of $F(s)$ as $\sigma \to +\infty$.

**Theorem 11.2** If $F(s)$ is given by (4), then

$$
\lim_{\sigma \to +\infty} F(\sigma + it) = f(1)
$$

uniformly for $-\infty \lt t \lt +\infty$.

PROOF. Since $F(s) = f(1) + \sum\limits_{n=2}^\infty{ f(n) n^{-s} }$ we need only prove that the second term tends to 
$0$ as $\sigma \to +\infty$. Choose $c \gt \sigma_a$. Then for $\sigma \ge c$ the lemma implies

$$
\left| \sum\limits_{n=2}^\infty{ \frac{f(n)}{n^s} } \right| 
    \le 2^{-(\sigma-c)} \sum\limits_{n=2}^\infty{ |f(n)| n^{-c}}
        = \frac{A}{2^\sigma}
$$

where $A$ is independent of $\sigma$ and $t$. Since $A/2^\sigma \to 0$ as $\sigma \to +\infty$ this proves the theorem.

EXAMPLES $\zeta(\sigma + it) \to 1$ and $L(\sigma + it, \chi) \to 1$ as $\sigma \to +\infty$.

We prove next that all the coefficients are uniquely determined by the sum function.

**Theorem 11.3** Uniqueness theorem. Given two Dirichlet series

$$
F(s) = \sum\limits_{n=1}^\infty{ \frac{f(n)}{n^s}} \text{ and } G(s) = \sum\limits_{n=1}^\infty{ \frac{g(n)}{n^s}} 
$$

both absolutely converge for $\sigma \gt \sigma_a$. If $F(s)=G(s)$ for each $s$ in an infinite sequence $\{s_k\}$ 
such that $\sigma_k \to +\infty$ as $k \to \infty$, then $f(n)=g(n)$ for every $n$.

PROOF. Let $h(n)=f(n)-g(n)$ and let $H(s)=F(s)-G(s)$. Then $H(s_k)=0$ for each $k$. To prove that $h(n)=0$ for all $n$ 
we assume that $h(n) \ne 0$ for some $n$ and obtain a contradiction.

Let $N$ be the smallest integer for which $h(n) \ne 0$. Then

$$
H(s) = \sum\limits_{n=N}^\infty{ \frac{h(n)}{n^s} } = \frac{h(N)}{N^s} + \sum\limits_{n=N+1}^\infty{ \frac{h(n)}{n^s} }
$$

Hence

$$
h(N) = N^s H(s) - N^s \sum\limits_{n=N+1}^\infty{ \frac{h(n)}{n^s} }
$$

Putting $s=s_k$ we have $H(s_k)=0$ hence

$$
h(N) = -N^{s_k} \sum\limits_{n=N+1}^\infty{ \frac{h(n)}{n^{s_k}} }
$$

Choose $k$ so that $\sigma_k \gt c$ where $c \gt \sigma_a$. Then Lemma 1 implies

$$
|h(N)| \le N^{\sigma_k}(N+1)^{-(\sigma_k-c)} \sum\limits_{n=N+1}^\infty{ |h(n)| n^{-c} } 
       =   \left( \frac{N}{N+1} \right)^{\sigma_k} A
$$

where $A$ is independent of $k$. Letting $k \to \infty$ we find $(N/(N+1))^{\sigma_k} \to 0$ so $h(N)=0$, a 
contradiction.

The uniqueness theorem implies the existence of a half-plane in which a Dirichlet series does not vanish (unless, of 
course, the series vanishes identically). 

**Theorem 11.4** Let $F(s)=\sum{ f(n) n^{-s} }$ and assume that $F(s) \ne 0$ for some $s$ with $\sigma \gt \sigma_a$. 
Then there is a half-plane $\sigma \gt c \ge \sigma_a$ in which $F(s)$ is never zero.

PROOF. Assume no such half-plane exists. Then for every $k = 1,2, \ldots$ there is a point $s_k$ with $\sigma_k \gt k$ 
such that $F(s_k)=0$. Since $\sigma_k \to +\infty$ as $k \to \infty$ the uniqueness theorem shows that $f(n)=0$ for all 
$n$, contradicting the hypothesis that $F(s) \ne 0$ for some $s$. $\square$

## 11.4 Multiplication of Dirichlet series

The next theorem relates products of Dirichlet series with the Dirichlet convolution of their coefficients.

**Theorem 11.5** Given two functions $F(s)$ and $G(s)$ represented by Dirichlet series,

$$
F(s) = \sum\limits_{n=1}^\infty{ \frac{f(n)}{n^s} } \text{ for } \sigma \gt a,
$$

and

$$
G(s) = \sum\limits_{n=1}^\infty{ \frac{g(n)}{n^s} } \text{ for } \sigma \gt b
$$

Then in the half-plane where both series converge absolutely we have

$$
F(s)G(s) = \sum\limits_{n=1}^\infty{ \frac{h(n)}{n^s} } \qquad (5)
$$

where $h=f*g$, the Dirichlet convolution of $f$ and $g$:

$$
h(n) = \sum\limits_{d|n}{ f(d) g\left(\frac{n}{d}\right) }
$$

Conversely, if $F(s)G(s) = \sum{ \alpha(n) n^{-s} }$ for all $s$ in a sequence $\{s_k\}$ with $\sigma_k \to +\infty$ as 
$k \to \infty$ then $\alpha = f*g$

PROOF. For any $s$ for which both series converge absolutely we have

$$
F(s)G(s) = \sum\limits_{n=1}^\infty{ f(n) n^{-s} } \sum\limits_{m=1}^\infty{ g(m) m^{-s} }
         = \sum\limits_{n=1}^\infty{ \sum\limits_{m=1}^\infty{ f(n)g(m) (mn)^{-s} } }
$$

Because of absolute convergence we can multiply these series together and rearrange the terms in any way we please 
without altering the sum. Collect together those terms for which $mn$ is constant, say $mn=k$. The possible values of 
$k$ are $1, 2, \ldots$, hence

$$
F(s)G(s) = \sum\limits_{k=1}^\infty{ \left( \sum\limits_{mn=k} { f(n)g(m) } \right) k^{-s} }
         = \sum\limits_{k=1}^\infty{ h(k) k^{-s} }
$$

where $h(k) = \sum_{mn=k}{ f(n)g(m) } = (f*g)(k)$. This proves the first assertion, and the second follows from the 
uniqueness theorem. $\square$

EXAMPLE 1 Both series $\sum{ n^{-s} }$ and $\sum{ \mu(n) n^{-s} }$ converge absolutely for $\sigma \gt 1$. Taking 
$f(n)=1$ and $g(n)=\mu(n)$ in (5) we find $h(n)=[1/n]$, so 

$$
\zeta(s) \sum\limits_{n=1}^\infty{ \frac{\mu(n)}{n^s} } = 1 \text{ if } \sigma \gt 1
$$

In particular, this shows that $\zeta(s) \ne 0$ for $\sigma \gt 1$ and that 

$$
\sum\limits_{n=1}^\infty{ \frac{\mu(n)}{n^s} } = \frac{1}{\zeta(s)} \text{ if } \sigma \gt 1
$$

EXAMPLE 2 More generally, assume $f(1) \ne 0$ and let $g=f^{-1}$, the Dirichlet inverse of $f$. Then in any half-plane 
where both series $F(s)=\sum{ f(n) n^{-s} }$ and $G(s)=\sum{ g(n) n^{-s} }$ converge absolutely we have $F(s) \ne 0$ 
and $G(s) = 1/F(s)$.

EXAMPLE 3 Assume $F(s) = \sum{ f(n) n^{-s} }$ converges absolutely for $\sigma \gt \sigma_a$. If $f$ is completely 
multiplicative and we have $f^{-1}(n) = \mu(n)f(n)$. Since $|f^{-1}(n)| \le |f(n)|$ the series 
$\sum{ \mu(n) f(n) n^{-s} }$ also converges absolutely for $\sigma \gt \sigma_a$ and we have

$$
\sum\limits_{n=1}^\infty{ \frac{\mu(n)f(n)}{n^s} } = \frac{1}{F(s)} \text{ if } \sigma \gt \sigma_a
$$

In particular for every Dirichlet character $\chi$ we have

$$
\sum\limits_{n=1}^\infty{ \frac{\mu(n)\chi(n)}{n^s} } = \frac{1}{L(s,\chi)} \text{ if } \sigma \gt 1
$$

EXAMPLE 4 Take $f(n)=1$ and $g(n)=\varphi(n)$, Euler's totient. Since $\varphi(n) \le n$ the series 
$\sum{ \varphi(n) n^{-s} }$ converges absolutely for $\sigma \gt 2$. Also $h(n) = \sum_{d|n}{ \varphi(d) } = n$ so (5) 
gives us

$$
\zeta(s) \sum\limits_{n=1}^\infty{ \frac{\varphi(n)}{n^s} } = \sum\limits_{n=1}^\infty{ \frac{n}{n^s} } 
                                                            = \zeta(s-1) \text{ if } \sigma \gt 2
$$

Therefore

$$
\sum\limits_{n=1}^\infty{ \frac{\varphi(n)}{n^s} } = \frac{\zeta(s-1)}{\zeta(s)} \text{ if } \sigma \gt 2
$$

EXAMPLE 5 Take $f(n)=1$ and $g(n)=n^\alpha$. Then $h(n) = \sum_{d|n}{ d^\alpha } = \sigma_\alpha(n)$, and (5) gives us 

$$
\zeta(s) \zeta(s-\alpha) = \sum\limits_{n=1}^\infty{ \frac{\sigma_\alpha(n)}{n^s} } 
                          \text{ if } \sigma \gt \max\{1,1+\Re(\alpha)\}
$$

EXAMPLE 6 Take $f(n)=1$ and $g(n)=\lambda(n)$, Liouville's function. Then

$$
h(n) = \sum\limits_{d|n}{ \lambda(d) } = 
    \begin{cases}
        1 & \text{ if } n=m^2 \text{ for some } m \\
        0 & \text{ otherwise }
    \end{cases}
$$

so (5) gives us

$$
\zeta(s) \sum\limits_{n=1}^\infty{ \frac{\lambda(n)}{n^s} } 
    = \sum\limits_{\substack{n=1 \\ n = \text{square}}}^\infty{ \frac{1}{n^s} }
    = \sum\limits_{m=1}^\infty{ \frac{1}{m^{2s}} }
    = \zeta(2s)
$$

Hence

$$
\sum\limits_{n=1}^\infty{ \frac{\lambda(n)}{n^s} } = \frac{\zeta(2s)}{\zeta(s)} \text{ if } \sigma \gt 1
$$

## 11.5 Euler products

The next theorem, discovered by Euler in 1737, is sometimes called the analytic version of the fundamental theorem of 
arithmetic.

**Theorem 11.6** Let $f$ be a multiplicative arithmetical function such that the series $\sum{ f(n) }$ is absolutely 
convergent. Then the sum of the series can be expressed as an absolutely convergent infinite product,

$$
\sum\limits_{n=1}^\infty{ f(n) } = \prod_p{ \{ 1 + f(p) + f(p^2) + \cdots \} } \qquad (6)
$$

extended over all the primes. If $f$ is completely multiplicative, the product simplifies and we have

$$
\sum\limits_{n=1}^\infty{ f(n) } = \prod_p{ \frac{1}{1-f(p)} } \qquad (7)
$$

*Note.* In each case the product is called the *Euler product* of the series.

PROOF. Consider the finite product

$$
P(x) = \prod_{p \le x}{ \{ 1 + f(p) + f(p^2) + \cdots \} }
$$

extended over all the primes $p \le x$. Since this is the product of a finite number of absolutely convergent series we 
can multiply the series and rearrange the terms in any fashion without altering the sum. A typical term is of the form 

$$
f(p_1^{a_1}) f(p_2^{a_2}) \cdots f(p_r^{a_r}) = f(p_1^{a_1} p_2^{a_2} \cdots p_r^{a_r})
$$

since $f$ is multiplicative. By the fundamental theorem of arithmetic we can write 

$$
P(x) = \sum\limits_{n \in A}{ f(n) }
$$

where $A$ consists of those $n$ having all their prime factors $\le x$. Therefore

$$
\sum\limits_{n=1}^\infty{ f(n) } - P(x) = \sum\limits_{n \in B}{ f(n) }
$$

where $B$ is the set of $n$ having at least one prime factor $\gt x$. Therefore 

$$
\left| \sum\limits_{n=1}^\infty{ f(n) } - P(x) \right| \le \sum\limits_{n \in B}{ |f(n)| }
                                                       \le \sum\limits_{n \gt x}{ |f(n)| }
$$

As $x \to \infty$ the last sum of the right $\to 0$ since $\sum{ |f(n)| }$ is convergent. Hence 
$P(x) \to \sum{ f(n) }$ as $x \to \infty$.

Now an infinite product of the form $\prod{ (1+a_n) }$ converges absolutely whenever the corresponding series 
$\sum{ a_n }$ converges absolutely. In this case we have

$$
\sum\limits_{p \le x}{ |f(p) + f(p^2) + \cdots| } \le \sum\limits_{p \le x}{ |f(p)| + |f(p^2)| + \cdots| }
                                                  \le \sum\limits_{n=2}^\infty{ |f(n)| }
$$

Since all the partial sums are bounded, the series of positive terms

$$
\sum\limits_p{ |f(p) + f(p^2) + \cdots| }
$$

converges, and this implies absolute convergence of the product in (6).

Finally, when $f$ is completely multiplicative we have $f(p^n) = f(p)^n$ and each series on the right of (6) is a 
convergent geometric series with sum $(1-f(p))^{-1}$. $\square$

Applying Theorem 11.6 to absolutely convergent Dirichlet series we immediately obtain:

**Theorem 11.7** Assume $\sum{ f(n) n^{-s} }$ converges absolutely for $\sigma \gt \sigma_a$. If $f$ is multiplicative 
we have

$$
\sum\limits_{n=1}^\infty{ \frac{f(n)}{n^s} } = 
    \prod_p{ \left\{ 1 + \frac{f(p)}{p^s} + \frac{f(p^2)}{p^{2s}} + \cdots \right\} } \text{ if } \sigma \gt \sigma_a
    \qquad (8)
$$

and if $f$ is completely multiplicative we have

$$
\sum\limits_{n=1}^\infty{ \frac{f(n)}{n^s} } = \prod_p{ \frac{1}{1 - f(p) p^{-s}} } \text{ if } \sigma \gt \sigma_a
$$

It should be noted that the general term of the product in (8) is the Bell series $f_p(x)$ for the function $f$ with 
$x=p^{-s}$. (See Section 2.16)

EXAMPLES Taking $f(n)=1, \mu(n), \varphi(n), \sigma_\alpha(n), \lambda(n)$ and $\chi(n)$, respectively, we 
obtain the following Euler products

$$
\begin{align*}
\zeta(s)                    &= \sum\limits_{n=1}^\infty{ \frac{1}{n^s} } 
                             = \prod_p{ \frac{1}{1-p^{-s}} } 
                               \text{ if } \sigma \gt 1 \\
\frac{1}{\zeta(s)}          &= \sum\limits_{n=1}^\infty{ \frac{\mu(n)}{n^s} } 
                             = \prod_p{ (1-p^{-s}) } 
                               \text{ if } \sigma \gt 1 \\
\frac{\zeta(s-1)}{\zeta(s)} &= \sum\limits_{n=1}^\infty{ \frac{\varphi(n)}{n^s} } 
                             = \prod_p{ \frac{1-p^{-s}}{1-p^{1-s}} } 
                               \text{ if } \sigma \gt 2 \\
\zeta(s)\zeta(s-\alpha) = \sum\limits_{n=1}^\infty{ \frac{\sigma_\alpha(n)}{n^s} } 
                            &= \prod_p{ \frac{1}{(1-p^{-s})(1-p^{\alpha-s})} } 
                               \text{ if } \sigma \gt \max{\{1, 1+\Re(\alpha)\}} \\
\frac{\zeta(2s)}{\zeta(s)}  &= \sum\limits_{n=1}^\infty{ \frac{\lambda(n)}{n^s} }
                             = \prod_p{ \frac{1}{1+p^{-s}} }
                               \text{ if } \sigma \gt 1 \\
L(s,\chi)                   &= \sum\limits_{n=1}^\infty{ \frac{\chi(n)}{n^s} }
                             = \prod_p{ \frac{1}{1 - \chi(p) p^{-s}} }
                               \text{ if } \sigma \gt 1
\end{align*}
$$

*Note.* If $\chi=\chi_1$, the principal character mod $k$, then $\chi_1(p)=0$ if $p|k$ and $\chi_1(p)=1$ if 
$p \nmid k$, so the Euler product for $L(s,\chi_1)$ becomes

$$
L(s,\chi_1) = \prod_{p \nmid k}{ \frac{1}{1-p^{-s}} } 
            = \prod_p{ \frac{1}{1-p^{-s}} } \cdot \prod_{p|k}{ (1-p^{-s}) }
            = \zeta(s) \prod_{p|k} { (1-p^{-s}) }
$$

Thus the $L$-function $L(s,\chi_1)$ is equal to the zeta function $\zeta(s)$ multiplied by a finite number of factors.

## 11.6 The half-plane of convergence of a Dirichlet series

To prove the existence of a half-plane of convergence we use the following lemma.

**Lemma 2** Let $s_0 = \sigma_0 + it_0$ and assume that the Dirichlet series $\sum{ f(n) n^{-s_0} }$ has bounded 
partial sums, say

$$
\left| \sum\limits_{n \le x}{ f(n) n^{-s_0} } \right| \le M
$$

for all $x \ge 1$. Then for each $s$ with $\sigma \gt \sigma_0$ we have

$$
\left| \sum\limits_{a \lt n \le b}{ f(n) n^{-s} } \right| 
    \le 2Ma^{\sigma_0-\sigma} \left( 1 + \frac{|s-s_0|}{\sigma-\sigma_0} \right) \qquad (9)
$$

PROOF. Let $a(n)=f(n)n^{-s_0}$ and let $A(x)=\sum_{n \le x}{ a(n) }$. Then $f(n)n^{-s}=a(n)n^{s_0-s}$ so we can apply 
Theorem 4.2 (with $f(x)=x^{s_0-s}$) to obtain

$$
\sum\limits_{a \lt n \le b}{ f(n) n^{-s} } = A(b)b^{s_0-s} - A(a)a^{s_0-s} + (s-s_0) \int_a^b{ A(t)t^{s_0-s-1} dt}
$$

Since $|A(x)| \le M$ this gives us

$$
\begin{align*}
\left| \sum\limits_{a \lt n \le b}{ f(n) n^{-s} } \right| 
    & \le M b^{\sigma_0-\sigma} + M a^{\sigma_0-\sigma} + |s-s_0| M \int_a^b{ t^{\sigma_0-\sigma-1} dt } \\
    & \le 2 M a^{\sigma_0-\sigma} 
            + |s-s_0| M \left| \frac{b^{\sigma_0-\sigma}-a^{\sigma_0-\sigma}}{\sigma_0-\sigma} \right| \\
    & \le 2 M a^{\sigma_0-\sigma} \left( 1 + \frac{|s-s_0|}{\sigma_0-\sigma} \right) \qquad \square
\end{align*}
$$

EXAMPLES If the partial sums $\sum_{n \le x}{ f(n) }$ are bounded, Lemma 2 implies that $\sum{ f(n) n^{-s} }$ converges 
for $\sigma \gt 0$. In fact, if we take $s_0 = \sigma_0 = 0$ in (9) we obtain, for $\sigma \gt 0$,

$$
\left| \sum\limits_{a \lt n \le b}{ f(n) n^{-s} } \right| \le K a^{-\sigma}
$$

where $K$ is independent of $a$. Letting $a \to +\infty$ we find that $\sum{ f(n) n^{-s} }$ converges if $\sigma \gt 0$. 
In particular, this shows that the Dirichlet series

$$
\sum\limits_{n=1}^\infty{ \frac{(-1)^n}{n^s} }
$$

converges for $\sigma \gt 0$ since $|\sum_{n \le x}{ (-1)^n }| \le 1$. Similarly, if $\chi$ is any non-principal 
Dirichlet character mod $k$ we have $|\sum_{n \le x}{ \chi(n) }| \le \varphi(k)$ so 

$$
\sum\limits_{n=1}^\infty{ \frac{\chi(n)}{n^s} }
$$

converges for $\sigma \gt 0$. The same type of reasoning gives the following theorem.

**Theorem 11.8** If the series $\sum{ f(n) n^{-s} }$ converges for $s=\sigma_0 + it_0$ then it also converges for all 
$s$ with $\sigma \gt \sigma_0$. If it diverges for $s=\sigma_0 + it_0$ then it diverges for all $s$ with 
$\sigma \lt \sigma_0$.

PROOF. The second statement follows from the first. To prove the first statement, choose any $s$ with 
$\sigma \gt \sigma_0$. Lemma 2 shows that

$$
\left| \sum\limits_{a \lt n \le b}{ f(n) n^{-s} } \right| \le K a^{\sigma_0-\sigma}
$$

where $K$ is independent of $a$. Since $a^{\sigma_0-\sigma} \to 0$ as $a \to +\infty$, the Cauchy condition shows that 
$\sum{ f(n) n^{-s} }$ converges.

**Theorem 11.9** If the series $\sum{ f(n) n^{-s} }$ does not converge everywhere or diverge everywhere, then there 
exists a real number $\sigma_c$, called the abscissa of convergence, such that the series converges for all $s$ in the 
half-plane $\sigma \gt \sigma_c$ and diverges for all $s$ in the half-plane $\sigma \lt \sigma_c$.

PROOF. We argue as in the proof of Theorem 11.1, taking $\sigma_c$ to be the least upper bound of all $\sigma$ for 
which $\sum{ f(n) n^{-s} }$ diverges.

*Note.* If the series converges everywhere we define $\sigma_c = -\infty$, and if it converges nowhere we define 
$\sigma_c = +\infty$.

Since absolute converge implies convergence, we always have $\sigma_a \ge \sigma_c$. If $\sigma_a \gt \sigma_c$ there 
is an infinite strip $\sigma_c \lt \sigma \lt \sigma_a$ in which the series converges conditionally (see Figure 11.1.) 
The next theorem shows that the width of this strip does not exceed $1$. 

![Figure 11.1](images/11.1.png)

**Theorem 11.10** For any Dirichlet series with $\sigma_c$ finite we have

$$
0 \le \sigma_a-\sigma_c \le 1
$$

PROOF. It suffices to show that if $\sum{ f(n) n^{-s_0} }$ converges for some $s_0$ then it converges absolutely for 
all $s$ with $\sigma \gt \sigma_0+1$. Let $A$ be an upper bound for the numbers $|f(n) n^{-s_0}|$. Then

$$
\left| \frac{f(n)}{n^s} \right| = \left| \frac{f(n)}{n^{s_0}} \right| \left| \frac{1}{n^{s-s_0}} \right| 
                                \le \frac{A}{n^{\sigma-\sigma_0}}
$$

so $\sum{ |f(n) n^{-s}| }$ converges by comparison with $\sum{ n^{\sigma_0-\sigma} }$. $\square$

EXAMPLE. The series

$$
\sum\limits_{n=1}^\infty{ \frac{(-1)^n}{n^s} }
$$

converges if $\sigma \gt 0$, but the convergence is absolute only if $\sigma \gt 1$. Therefore in this example 
$\sigma_c = 0$ and $\sigma_a = 1$.

Convergence properties of Dirichlet series can be compared with those of power series. Every power series has a disk of 
convergence, whereas every Dirichlet series has a half-plane of convergence. For power series the interior of the disk 
of convergence is also the domain of absolute convergence. For Dirichlet series the domain of absolute convergence may 
be a proper subset of the domain of convergence. A power series represents an analytic function inside its disk of 
convergence. We show next that a Dirichlet series represents an analytic function inside its half-plane of convergence.

## 11.7 Analytic properties of Dirichlet series

Analytic properties of Dirichlet series will be deduced from the following general theorem of complex function theory 
which we state as a lemma.

**Lemma 3** Let $\{f_n\}$ be a sequence of functions analytic on an open subset $S$ of the complex plane, and assume 
that $\{f_n\}$ converges uniformly on every compact subset of $S$ to a limit function $f$. Then $f$ is analytic on $S$ 
and the sequence of derivatives $\{f'_n\}$ converges uniformly on every compact subset of $S$ to the derivative $f'$.

PROOF. Since $f_n$ is analytic on $S$ we have Cauchy's integral formula

$$
f_n(a) = \frac{1}{2 \pi i} \int_{\partial{D}}{ \frac{f_n(z)}{z-a} dz }
$$

where $D$ is any compact disk in $S$, $\partial{D}$ is its positively oriented boundary, and $a$ is any interior point 
of $D$. Because of uniform convergence we can pass to the limit under the integral sign and obtain

$$
f(a) = \frac{1}{2 \pi i} \int_{\partial{D}}{ \frac{f(z)}{z-a} dz }
$$

which implies that $f$ is analytic inside $D$. For the derivatives we have 

$$
f'_n(a) = \frac{1}{2 \pi i} \int_{\partial{D}}{ \frac{f_n(z)}{(z-a)^2} dz }
\qquad \text{and} \qquad
f'(a) = \frac{1}{2 \pi i} \int_{\partial{D}}{ \frac{f(z)}{(z-a)^2} dz }
$$

from which it follows easily that $f'_n(a) \to f'(a)$ uniformly on every compact subset of $S$ as $n \to \infty$. 
$\square$

To apply the lemma to Dirichlet series we show first that we have uniform convergence on compact subsets of the 
half-plane of convergence.

**Theorem 11.11** A Dirichlet series $\sum{ f(n) n^{-s} }$ converges uniformly on every compact subset lying interior 
to the half-plane of convergence $\sigma \gt \sigma_c$.

PROOF. It suffices to show that $\sum{ f(n) n^{-s} }$ converges uniformly on every compact rectangle 
$R = [\alpha, \beta] \times [c, d]$ with $\alpha \gt \sigma_c$. To do this we use the estimate obtained in Lemma 2, 

$$
\left| \sum\limits_{a \lt n \le b}{ f(n) n^{-s} } \right| 
    \le 2 M a^{\sigma_0-\sigma} \left( 1 + \frac{|s-s_0|}{\sigma-\sigma_0} \right) \qquad (10)
$$

where $s_0 = \sigma_0 + it_0$ is any point in the half-plane $\sigma \gt \sigma_c$ and $s$ is any point with 
$\sigma \gt \sigma_0$. We choose $s_0 = \sigma_0$ where $\sigma_c \lt \sigma_0 \lt \alpha$. (See Figure 11.2.)

![Figure 11.2](images/11.2.png)

Then if $s \in R$ we have $\sigma - \sigma_0 \ge \alpha - \sigma_0$ and $|s-s_0| \lt C$ where $C$ is a constant 
depending on $s_0$ and $R$ but not on $s$. Then (10) implies

$$
\left| \sum\limits_{a \lt n \le b}{ f(n) n^{-s} } \right| 
    \le 2 M a^{\sigma_0-\alpha} \left( 1 + \frac{C}{\alpha-\sigma_0} \right) = B a^{\sigma_0 - \alpha}
$$

where $B$ is independent of $s$. Since $a^{\sigma_0 - \alpha} \to 0$ as $a \to +\infty$ the Cauchy condition for 
uniform convergence is satisfied. $\square$

**Theorem 11.12** The sum function $F(s) = \sum{ f(n) n^{-s} }$ of a Dirichlet series is analytic in its half-plane of 
convergence $\sigma \gt \sigma_c$, and its derivative $F'(s)$ is represented in this half-plane by the Dirichlet series 

$$
F'(s) = - \sum\limits_{n=1}^\infty{ \frac{f(n) \log{n}}{n^s} } \qquad (11)
$$

obtained by differentiating term by term.

PROOF. We apply Theorem 11.11 and Lemma 3 to the sequence of partial sums. $\square$

*Notes.* The derived series in (11) has the same abscissa of convergence and the same abscissa of absolute convergence 
as the series for $F(s)$. 

Applying Theorem 11.12 repeatedly we find that the k-th derivative is given by 

$$
F^{(k)}(s) = (-1)^k \sum\limits_{n=1}^\infty{ \frac{f(n)(\log{n})^k}{n^s} } \text{ for } \sigma \gt \sigma_c
$$

EXAMPLES For $\sigma \gt 1$ we have

$$
\zeta'(s) = -\sum\limits_{n=1}^\infty{ \frac{\log{n}}{n^s} } \qquad (12)
$$

and

$$
-\frac{\zeta'(s)}{\zeta(s)} = \sum\limits_{n=1}^\infty{ \frac{\Lambda(n)}{n^s} } \qquad (13)
$$

Equation (12) follows by differentiating the series for the zeta function term by term, and (13) is obtained by 
multiplying the two Dirichlet series $\sum{ \Lambda(n) n^{-s} }$ and $\sum{ n^{-s} }$ and using the identity 
$\sum_{d|n}{ \Lambda(n) } = \log{n}$.

## 11.8 Dirichlet series with nonnegative coefficients

Some functions which are defined by Dirichlet series in their half-plane of convergence $\sigma \gt \sigma_c$ can be 
continued analytically beyond the line $\sigma = \sigma_c$. For example, in the next chapter we will show that the 
Riemann zeta function $\zeta(s)$ can be continued analytically beyond the line $\sigma=1$ to a function which is 
analytic for all $s$ except for a simple pole at $s=1$. Similarly, if $\chi$ is a non-principal Dirichlet character, 
the $L$-function $L(s,\chi)$ can be continued an analytically beyond the line $\sigma = 1$ to an entire function 
(analytic for all $s$). The singularity for the zeta function is explained by the following theorem of Landau which 
deals with Dirichlet series having nonnegative coefficients.

**Theorem 11.13** Let $F(s)$ be represented in the half-plane $\sigma \gt c$ by the Dirichlet series

$$
F(s) = \sum\limits_{n=1}^\infty{ \frac{f(n)}{n^s} } \qquad (14)
$$

where $c$ is finite, and assume that $f(n) \ge 0$ for all $n \ge n_0$. If $F(s)$ is analytic in some disk about the 
point $s=c$, then the Dirichlet series converges in the half-plane $\sigma \gt c - \epsilon$ for some $\epsilon \gt 0$. 
Consequently, if the Dirichlet series has a finite abscissa of convergence $\sigma_c$, then $F(s)$ has a singularity 
on the real axis at the point $s = \sigma_c$.

PROOF. Let $a=1+c$. Since $F$ is analytic at $a$ it can be represented by an absolutely convergent power series 
expansion about $a$,

$$
F(s) = \sum\limits_{k=0}^\infty{ \frac{F^{(k)}(a)}{k!} (s-a)^k } \qquad (15)
$$

and the radius of convergence of this power series exceeds $1$ since $F$ is analytic at $c$. (See Figure 11.3.) By
Theorem 11.12 the derivatives $F^{(k)}(a)$ can be determined by repeated differentiation of (14). This gives us

$$
F^{(k)}(a) = (-1)^k \sum\limits_{n=1}^\infty{ f(n) (\log{n})^k n^{-a} }
$$

so (15) can be rewritten as

$$
F(s) = \sum\limits_{k=0}^\infty{ \sum\limits_{n=1}^\infty{ \frac{(a-s)^k}{k!} f(n) (\log{n})^k n^{-a} } } \qquad (16)
$$

Since the radius of convergence exceeds $1$, this formula is valid for some real $s=c-\epsilon$ where $\epsilon \gt 0$
(see Figure 11.3.) Then $a-s=1+\epsilon$ for this $s$ and the double series in (16) has nonnegative terms for 
$n \gt n_0$. Therefore we can interchange the order of summation to obtain

$$
F(c-\epsilon) 
    = \sum\limits_{n=1}^\infty{ \frac{f(n)}{n^a} \sum\limits_{k=0}^\infty{ \frac{\{(1+\epsilon) \log{n}\}^k}{k!} } }
    = \sum\limits_{n=1}^\infty{ \frac{f(n)}{n^a} e^{(1+\epsilon) \log{n}} }
    = \sum\limits_{n=1}^\infty{ \frac{f(n)}{n^{c-\epsilon}} }
$$

In other words, the Dirichlet series $\sum{ f(n) n^{-s} }$ converges for $s=c-\epsilon$, hence it also converges in the 
half-plane $\sigma \gt c-\epsilon$. $\square$

![Figure 11.3](images/11.3.png)

## 11.9 Dirichlet series expressed as exponentials of Dirichlet series

A Dirichlet series $F(s) = \sum{ f(n) n^{-s} }$ which does not vanish identically has a half-plane in which it never 
vanishes. The next theorem shows that in this half-plane $F(s)$ is the exponential of another Dirichlet series if 
$f(1) \ne 0$.

**Theorem 11.14** Let $F(s) = \sum{ f(n) n^{-s} }$ be absolutely convergent for $\sigma \gt \sigma_a$ and assume that 
$f(1) \ne 0$. If $F(s) \ne 0$ for $\sigma \gt \sigma_0 \ge \sigma_a$, then for $\sigma \gt \sigma_0$ we have 

$$
F(s) = e^{G(s)}
$$

with

$$
G(s) = \log{f(1)} + \sum\limits_{n=2}^\infty{ \frac{(f' * f^{-1})(n)}{\log{n}} n^{-s} }
$$

where $f^{-1}$ is the Dirichlet inverse of $f$ and $f'(n) = f(n) \log{n}$

*Note.* For complex $z \ne 0$, $\log{z}$ denotes that branch of the logarithm which is real when $z \gt 0$.

PROOF. Since $F(s) \ne 0$ we can write $F(s) = e^{G(s)}$ for some function $G(s)$ which is analytic for 
$\sigma \gt \sigma_0$. Differentiation gives us

$$
F'(s) = e^{G(s)} G'(s) = F(s) G(s)
$$

so $G'(s) = F'(s)/F(s)$. But

$$
F'(s) = -\sum\limits_{n=1}^\infty{ \frac{f(n) \log{n}}{n^s} } = -\sum\limits_{n=1}^\infty{ \frac{f'(n)}{n^s} }
\qquad \text{and} \qquad \frac{1}{F(s)} = \sum\limits_{n=1}^\infty{ \frac{f^{-1}(n)}{n^s} }
$$

hence

$$
G'(s) = F'(s) \cdot \frac{1}{F(s)} = -\sum\limits_{n=2}^\infty{ \frac{(f' * f^{-1})(n)}{n^s} }
$$

Integration gives

$$
G(s) = C + \sum\limits_{n=2}^\infty{ \frac{(f' * f^{-1})(n)}{\log{n}} n^{-s} }
$$

where $C$ is a constant. Letting $\sigma \to +\infty$ we find $\lim_{\sigma \to \infty}{ G(\sigma + it) } = C$, hence 

$$
f(1) = \lim_{\sigma \to \infty}{ F(\sigma + it) } = e^C
$$

so $C=\log{f(1)}$. This completes the proof. The proof also shows that the series for $G(s)$ converges absolutely if 
$\sigma \gt \sigma_0$. $\square$

EXAMPLE 1 When $f(n)=1$ we have $f'(n)=\log{n}$ and $f^{-1}(n)=\mu(n)$ so 

$$
(f' * f^{-1})(n) = \sum\limits_{d|n}{ \log{d} \: \mu\left(\frac{n}{d}\right) } = \Lambda(n)
$$

Therefore if $\sigma \gt 1$ we have

$$
\zeta(s) = e^{G(s)} \qquad (17)
$$

where

$$
G(s) = \sum\limits_{n=2}^\infty{ \frac{\Lambda(n)}{\log{n}} n^{-s} }
$$

EXAMPLE 2 A similar argument shows that if $f$ is completely multiplicative and $F(s) = \sum{ f(n) n^{-s} }$ then in 
the half-plane of absolute convergence $\sigma \gt \sigma_a$ we have

$$
F(s) = e^{G(s)}
$$

where

$$
G(s) = \sum\limits_{n=2}^\infty{ \frac{f(n) \Lambda(n)}{\log{n}} n^{-s} }
$$

since $(f' * f^{-1})(n) = \sum_{d|n}{ f(d) \log{d} \: \mu(n/d) f(n/d) } = f(n) \Lambda(n)$

The formulas in the foregoing examples can also be deduced with the help of Euler products. For example, for the 
Riemann zeta function we have

$$
\zeta(s) = \prod_p{ \frac{1}{1-p^{-s}} }
$$

Keep $s$ real, $s \gt 1$, so that $\zeta(s)$ is positive. Taking logarithms and using the power series 
$-\log{(1-x)} = \sum{ x^m/m }$ we find

$$
\log{\zeta(s)} = -\sum\limits_p{ \log{(1-p^{-s})} }
               = \sum\limits_p{ \sum\limits_{m=1}^\infty{ \frac{p^{-ms}}{m} } }
               = \sum\limits_{n=1}^\infty{ \Lambda_1(n) n^{-s} }
$$

where

$$
\Lambda_1(n) = \begin{cases}
                 \frac{1}{m} & \text{ if } n=p^m \text{ for some prime } p \\
                 0           & \text{ otherwise }
               \end{cases}
$$

But if $n=p^m$ then $\log{n} = m \log{p} = m \Lambda(n)$ so $1/m = \Lambda(n)/\log{n}$. Therefore 

$$
\log{\zeta(s)} = \sum\limits_{n=2}^\infty{ \frac{\Lambda(n)}{\log{n}} n^{-s} }
$$

which implies (17) for real $s \gt 1$. But each member of (17) is analytic in the half-plane $\sigma \gt 1$ so, by 
analytic continuation, (17) also holds for $\sigma \gt 1$.
