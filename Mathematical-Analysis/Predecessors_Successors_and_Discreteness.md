# Predecessors, Successors, and Discreteness

## Every natural number other than 1 has a predecessor

$$
\bigl((n\in\mathbb N)\wedge(n\ne1)\bigr)\implies(n-1\in\mathbb N)
$$

**Proof.** Consider the set

$$
E:=\bigl\{m\in\mathbb R\mid m=n-1\text{ for some }n\in\mathbb N,\ n\ne1\bigr\}
$$

**Base step: $1\in E$.** Since $1\in\mathbb N$ and $\mathbb N$ is closed under successors, $2:=(1+1)\in\mathbb N$. Hence $1=2-1\in E$.

**Inductive step: $(m\in E)\implies(m+1\in E)$.** If $m\in E$, then $m=n-1$ for some $n\in\mathbb N$ with $n\ne1$. Then

$$
m+1=(n+1)-1
$$

and since $n+1\in\mathbb N$, one has $m+1\in E$.

By induction, $E=\mathbb N$. Thus every natural number other than $1$ is of the form $n-1$ for some natural $n$, i.e. every natural number other than $1$ has a natural predecessor.

## The least natural number larger than n is n+1

$$
\min\{x\in\mathbb N\mid n < x\}=n+1
$$

**Proof.** Let

$$
E:=\bigl\{n\in\mathbb N\mid\min\{x\in\mathbb N\mid n < x\}=n+1\bigr\}
$$

**Base step: $1\in E$.** Show $\min\{x\in\mathbb N\mid1 < x\}=2$. Define

$$
M:=\bigl\{x\in\mathbb N\mid(x=1)\vee(2\leq x)\bigr\}
$$

By definition $1\in M$. If $x\in M$, then either $x=1$, in which case $x+1=2\in M$, or $2\leq x$, in which case $2\leq x+1$, and again $(x+1)\in M$. By induction $M=\mathbb N$, so every $x\in\mathbb N$ with $x\ne1$ satisfies $2\leq x$. Hence $\min\{x\in\mathbb N\mid1 < x\}=2$, so $1\in E$.

**Inductive step: $(n\in E)\implies(n+1\in E)$.** Assume $n\in E$, i.e. 
$$\min\{y\in\mathbb N\mid n < y\}=n+1$$
If $x\in\mathbb N$ and $n+1 < x$, then the predecessor claim gives $x-1\in\mathbb N$, and $n+1 < x$ gives $n < x-1$. Since the least natural number above $n$ is $n+1$, one has $x-1\geq n+1$, hence $x\geq n+2$. Therefore every $x\in\mathbb N$ with $n+1 < x$ satisfies $x\geq n+2$, and since $n+2\in\mathbb N$,

$$
\min\{x\in\mathbb N\mid n+1 < x\}=n+2
$$

so $n+1\in E$. By induction, $E=\mathbb N$, and the claim holds for every $n\in\mathbb N$.

## Discreteness of the natural order

As immediate corollaries:

- $\bigl((m\in\mathbb N)\wedge(n\in\mathbb N)\wedge(n < m)\bigr)\implies(n+1\leq m)$
- there is no natural number $x$ with $n < x < n+1$, so $n+1$ is the **immediate successor** of $n$
- for $n\ne1$, there is no natural number $x$ with $n-1 < x < n$, so $n-1$ is the **immediate predecessor** of $n$

These statements express that the order on $\mathbb N$ is **discrete**, even though $\mathbb N$ lies inside the continuous real line.
