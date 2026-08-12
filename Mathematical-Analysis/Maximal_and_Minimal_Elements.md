# Uniqueness of Maximal and Minimal Elements

For a linearly ordered set $X\subseteq\mathbb R$, suppose that $a$ and $b$ are both maximal elements in the sense of Zorich's Definition 4. Since $a$ is maximal and $b\in X$, one has $b\leq a$. Since $b$ is maximal and $a\in X$, one has $a\leq b$. Hence

$$
\bigl((a\leq b)\wedge(b\leq a)\bigr)\implies(a=b)
$$

by the antisymmetry clause of order Axiom $1_{\leq}$. Thus the maximal element, if it exists, is unique.

The proof for a minimal element is identical. If $a$ and $b$ are both minimal, then $a\leq b$ and $b\leq a$, so antisymmetry gives $a=b$.

Boundedness is not used in either uniqueness proof. It also does not guarantee existence. For example, $[0,1)$ is bounded and has the minimal element $0$, but it has no maximal element.

**If the set is linearly ordered, the maximal element if exists is unique!**

---
# Maximal (Recip: Minimal) Elements for Partially Ordered Set

In a general partially ordered set, **maximal** need not mean **greatest**, and several maximal elements may exist. 
Zorich can use "largest or maximal" together here because the order on $\mathbb R$ is linear.

For example, **order** the power set $\mathcal P(\{1,2\})$ **by inclusion** and consider

$$
X=\bigl\{\{1\},\{2\}\bigr\}
$$

The set $X$ is bounded above in the ambient partially ordered set because

$$
\{1\}\subseteq\{1,2\}
\quad\text{and}\quad
\{2\}\subseteq\{1,2\}
$$

Both $\{1\}$ and $\{2\}$ are maximal elements of $X$. Neither is contained in the other, so neither can be enlarged to another element of $X$. Yet neither is the greatest element of $X$, because a greatest element would have to contain the other element. Thus a bounded subset of a partially ordered set can have several maximal elements. 

> Here the upper bound $\{1,2\}$ belongs to the **ambient poset** (*partially ordered set for 'poset', and embedding for 'ambient'*) but not to $X$. If an upper bound belonged to $X$, it would be a greatest element of $X$ and hence its unique maximal element.

Attention: majorant, supreme **need not** to belong to $X$, and supreme is the **smallest majorant**
