# Function  
---
## Basic constructions

<center>
    <img src="../Pictures/Basis_of_Function.png", width:"50vw", height:"auto">
</center>

- $f:X\rightarrow Y$: function
- $x$: argument, independent variable
- $y\,\,s.t.y=f(x)$: value, dependent variable
- $X$: domain 
- $Y$: codomain
- $f(X)\,\,s.t.f(X)\subset Y$: range 

## Restriction and Extension

<center>
    <img src="../Pictures/Restriction_Extension.png", width:"50vw", height:"auto">
</center>

- $f|_{C}:C\rightarrow Y$: restriction of function $f$ to $C$. (same rule as $f$)
- $f:X\rightarrow Y$: extension or continuition of function $f|_{C}$ to $X$
- $C\,\,s.t. C\subset X$: subset of the domain of $f$, domain of $f|_{C}$ (also **a domain of departure for** $f|_{C}$)
- $f|_{C}(C)\,\,s.t.f|_{C}(C)\subset f(X)$: subset of the range of $f$, range of $f|_{C}$ (also **a domain of arrival for** $f|_{C}$)

## Domain of Departure and that of Arrival

<center>
    <img src="../Pictures/Departure_Arrival.png", width:"50vw", height:"auto">
</center>

- $f:X\rightarrow Y$: Mapping
- $D\,\,s.t.X\subset D$: domain of departure for $f$
- $E\,\,s.t.(f(X)\subset E)\wedge(E\subset Y)$: domain of arrival for $f$

## Image, Preimage and Fiber

<center>
    <img src="../Pictures/Image_Preimage.png", width:"50vw", height:"auto">
</center>

- $f:X\rightarrow Y$: mapping
- $f^{-1}$: relation that produce preimage based on mapping $f$ (**Not a mapping!**)
- $A\,\,s.t.A\subset X$: set of the mapping for image (**need to be the subset of the domain of** $f$)
- $B\,\,s.t.B\subset Y$: set of the mapping for preimage (**needn't to be the subset of the range of** $f$)
- $f(A)\,\,s.t.f(A)\subset Y$: image of $A$ (**need to be the subset of the domain of** $f$)
- $f^{-1}(B)\,\,s.t.f^{-1}(B)\subset X$: preimage of $B$ (**need to be the subset of the domain of** $f$) 

## Fiber

<center>
    <img src="../Pictures/Fiber.png", width:"50vw", height:"auto">
</center>

- $f:X\rightarrow Y$: mapping
- $f^{-1}$: relation that produce preimage based on mapping $f$ (**Not a mapping!**)
- $f^{-1}(y_{1})=f^{-1}(\{y_{1}\})=\{x\in X|f(x)=y_{1}\}=\{x_{1},x_{2}\}$: the fiber over $y_{1}\in Y$ (**full preimage**)

## Inverse Mapping

<center>
    <img src="../Pictures/Inverse.png", width:"50vw", height:"auto">
</center>

- $f: $: bijective mapping
- $f^{-1}$: inverse of $f$ (**Be a mapping!**)
- Note: Inverse exists when mapping is bijective and: $ \forall y\in Y \exists! x\in X(f^{-1}(y)=x) $
