# Closure under Addition and Multiplication

The sum and product of natural numbers are natural numbers:

$$
\bigl((m\in\mathbb N)\wedge(n\in\mathbb N)\bigr)\implies(m+n\in\mathbb N)
$$

$$
\bigl((m\in\mathbb N)\wedge(n\in\mathbb N)\bigr)\implies(mn\in\mathbb N)
$$

## Closure under addition

Fix $m\in\mathbb N$ and define

$$
E_{+}:=\bigl\{n\in\mathbb N\mid m+n\in\mathbb N\bigr\}
$$

**Base step: $1\in E_{+}$.** Since $m\in\mathbb N$ and $\mathbb N$ is closed under the successor operation, $m+1\in\mathbb N$. Hence $1\in E_{+}$.

**Inductive step: $(n\in E_{+})\implies(n+1\in E_{+})$.** If $n\in E_{+}$, then $m+n\in\mathbb N$ by the definition of $E_{+}$. Applying the successor operation again,

$$
m+(n+1)=(m+n)+1\in\mathbb N
$$

so $n+1\in E_{+}$.

By the principle of mathematical induction, $E_{+}=\mathbb N$. Hence $m+n\in\mathbb N$ for every $n\in\mathbb N$, and since $m\in\mathbb N$ was arbitrary, **addition does not leave** $\mathbb N$.

## Closure under multiplication

Fix $m\in\mathbb N$ and define

$$
E_{\cdot}:=\bigl\{n\in\mathbb N\mid mn\in\mathbb N\bigr\}
$$

**Base step: $1\in E_{\cdot}$.** The identity $m\cdot1=m$ and $m\in\mathbb N$ give $1\in E_{\cdot}$.

**Inductive step: $(n\in E_{\cdot})\implies(n+1\in E_{\cdot})$.** If $n\in E_{\cdot}$, then $mn\in\mathbb N$. By closure under addition, applied to the two natural numbers $mn$ and $m$,

$$
m(n+1)=mn+m\in\mathbb N
$$

so $n+1\in E_{\cdot}$.

By induction, $E_{\cdot}=\mathbb N$, so $mn\in\mathbb N$ for every $n\in\mathbb N$. Hence **multiplication does not leave** $\mathbb N$.

## The common skeleton

Both proofs follow the same induction pattern:
1. Define the set $E$ of good exponents $n$.
2. Verify the base case $1\in E$.
3. Verify the successor step $(n\in E)\implies(n+1\in E)$.
4. Conclude $E=\mathbb N$ by the principle of mathematical induction.
