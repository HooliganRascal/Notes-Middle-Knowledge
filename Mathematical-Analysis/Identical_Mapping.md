# Identical Mapping
---

## Lemma: 
> if $g\circ f = e_{X}$, then
>    - $f$ must be injective
>    - $g$ must be surjective

Proof:

Let the mappings be $f: X\rightarrow Y$ and $g:Y\rightarrow X$. 

On the one hand: 
$$X = e_{X}(X) = (g\circ f)(X) = g(f(X))$$ 
While we know that: 
$$f(X)\subset Y$$
Thus 
$$X = g(f(X)) \subset g(Y)$$ 
On the other hand: 
$$g(Y)\subset X$$ 
It tells us: 
$$g(Y) = X$$ 
Thus the mapping $g:Y\rightarrow X$ is surjective. And the uniqueness of mapping $f:X\rightarrow Y$ matches: 
$$
(x_{1}\neq x_{2}) \iff \bigl(e_{X}(x_{1}) \neq e_{X}(x_{2})\bigr) 
\iff 
\bigl(g\circ f(x_{1})\neq g\circ f(x_{2})\bigr) 
\iff 
\bigl(g(f(x_{1}))\neq g(f(x_{2}))\bigr)
$$ 
By the definition of a mapping, each input has a unique output: 
$$\forall y\in Y\,\,\exists ! x\in X \,\,s.t.\,\, g(y)=x$$ 
Hence, for any $y_{1},y_{2}\in Y$ (This relation is **functional**), 
$$\bigl(y_{1}=y_{2}\bigr) \implies \bigl(g(y_{1})=g(y_{2})\bigr)$$ 
Taking the contrapositive gives 
$$\bigl(g(y_{1})\neq g(y_{2})\bigr) \implies \bigl(y_{1}\neq y_{2}\big)$$
Similarly: 
$$\bigl(f(x_{1})\neq f(x_{2})\bigr) \implies \bigl(x_{1}\neq x_{2}\big)$$
Therefore, 
$$\bigl(g(f(x_{1}))\neq g(f(x_{2}))\bigr) \implies \bigl(f(x_{1})\neq f(x_{2})\bigr)$$
and consequently 
$$\bigl(x_{1}\neq x_{2}\bigr) \implies \bigl(f(x_{1})\neq f(x_{2})\bigr)$$
Take the contrapositive: 
$$\bigl(f(x_{1})= f(x_{2})\bigr)\implies \bigl(x_{1}= x_{2}\bigr)$$
Thus the mapping $f:X\rightarrow Y$ is injective. Let's check if the lemma is strong enough, take: 
$$
e_{X}:\mathbb R^{+}\rightarrow \mathbb R^{+},\qquad 
f: \mathbb R^{+}\rightarrow \mathbb R,
\qquad g: \mathbb R\rightarrow \mathbb R^{+}
$$
And the mappings: 
$$f(x)=\sqrt{x},\qquad\,g(y)=y$$
Thus 
$$g\circ f(x) = (\sqrt{x})^2 = e_{X}(x) = x$$
<center>
    <img src = "../Pictures/Identity.png" width = "700vw" height = "auto">
</center>

Indicating that the mapping $f$ doesn't have to be surjective and $g$ doesn't have to be injective. 

Thus, the **domain of arrival** of $f$ which is $\mathbb R$ contains the negative real numbers that are **not mapped** from $\mathbb R^{+}$

On the other hand, the **domain of departure** of $g$ which is $\mathbb R$ contains some negative real numbers as well that don't map to $\mathbb R^{+}$ but the **domain** of $g$ did map the **whole area** of $\mathbb R^{+}$ which **should be mapped** from negative part of $\mathbb R$ but didn't.

## Proposition: 

> Mapping $f: X\rightarrow Y$ and $g: Y\rightarrow X$ are mutualy inverse exactly when:
> $$g\circ f = e_{X}, \qquad f\circ g = e_{Y}$$

Proof:
On the one hand, by the Lemma shown above: 
$$
(g\circ f=e_{X})\implies
\bigl(g \text{\, is surjective} \wedge f \text{\, is injective}\bigr)
$$
On the other hand: 
$$
(f\circ g=e_{Y})
\implies
\bigl(f \text{\, is surjective} \wedge g \text{\, is injective}\bigr)
$$ 
Thus we have: 
$$(f \text{\, is bijective}) \wedge (g \text{\, is bijective})$$
Which means the inverses for each of $f$ and $g$ exist. Moreover, by the definition of identity mappings: 
$$
\forall x\in X, y\in Y\,\,\bigl(f(x)=y\bigr)
\implies 
\bigl(g(f(x))=g(y)\bigr) 
\implies 
\bigl(x=g(y)\bigr)
$$
Conversely,
$$
\forall y\in Y, x\in X\,\,\bigl(g(y)=x\bigr)
\implies 
\bigl(f(g(y))=f(x)\bigr) 
\implies 
\bigl(y=f(x)\bigr)
$$  
Therefore, 
$$
\bigl(f(x)=y\bigr) \iff \bigl(g(y)=x\bigr)
$$ 
So $f$ and $g$ are mutually inverse.
