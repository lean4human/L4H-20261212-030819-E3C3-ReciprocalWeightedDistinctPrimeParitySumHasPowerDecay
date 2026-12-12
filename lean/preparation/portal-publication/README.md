# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Sun’s conjecture on the decay of the reciprocal-weighted distinct-prime-factor parity sum

## Original statement

    Define
    $$
    V_1(x)=\sum_{1\le n\le x}\frac{(-1)^{\omega(n)}}{n}.
    $$
    
    Sun conjectures that for every real $\epsilon>0$,
    $$
    V_1(x)=O_{\epsilon}\!\left(x^{\epsilon-\frac12}\right)\qquad(x\to+\infty).
    $$
    
    Equivalently, for each such $\epsilon$, there are constants $C_{\epsilon}>0$ and $X_{\epsilon}\ge 2$ such that
    $$
    \lvert V_1(x)\rvert\le C_{\epsilon}x^{\epsilon-\frac12}\qquad\text{for all }x\ge X_{\epsilon}.
    $$

## Source or original work

    Zhi-Wei Sun, On a pair of zeta functions, thirteenth arXiv version dated 20 October 2016, page six, the distinct-prime-factor estimate in the first clause of Conjecture One dot One.

## Definitions and assumptions

    The cutoff $x\ge 2$ and the parameter $\epsilon>0$ are real. The sum runs over all positive integers $n\le x$. The function $\omega(n)$ counts the distinct prime divisors of $n$, with $\omega(1)=0$.
