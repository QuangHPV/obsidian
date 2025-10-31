# Resources
Exercise
- [Chapter 1 to 6:](https://www.stat.rice.edu/~kabagg/Stat310/index.html?utm_source=chatgpt.com)
- Chapter 7: [UC Berkerley](https://www.stat.berkeley.edu/~rice/200B/?utm_source=chatgpt.com)
- Chapter 8: [UC Berkerley](https://www.stat.berkeley.edu/~rice/200B/?utm_source=chatgpt.com), [Assignment 1-4](https://ocw.mit.edu/courses/18-443-statistics-for-applications-spring-2015/pages/assignments/) 
- Chapter 9: [UC Berkerley](https://www.stat.berkeley.edu/~rice/200B/?utm_source=chatgpt.com), [Assignment 6](https://ocw.mit.edu/courses/18-443-statistics-for-applications-spring-2015/pages/assignments/) 
- Chapter 10: [Assignment 7, 8](https://ocw.mit.edu/courses/18-443-statistics-for-applications-spring-2015/pages/assignments/)
- Chapter 11: [UC Berkerley](https://www.stat.berkeley.edu/~rice/200B/?utm_source=chatgpt.com)
- Chapter 12: [Assignment 10](https://ocw.mit.edu/courses/18-443-statistics-for-applications-spring-2015/pages/assignments/)
- Chapter 13: [Assignment 10](https://ocw.mit.edu/courses/18-443-statistics-for-applications-spring-2015/pages/assignments/)
- Chapter 14: [Assignment 9](https://ocw.mit.edu/courses/18-443-statistics-for-applications-spring-2015/pages/assignments/) [UC Berkerley](https://www.stat.berkeley.edu/~rice/200B/?utm_source=chatgpt.com)
# Chapter 1: Probability
## Sample space and Probability Measures
**Experiments** are situations in which outcomes occur randomly
**Sample space** corresponding to an experiment is the set of all possible outcome from that experiment
- Notation: The sample space is denoted by $\Omega$, and element of $\Omega$ is denoted $\omega$

**Example:** A commuter passes through a sequence of 3 intersections with traffic lights. At each light, either she stop $s$ or continues $c$. The sample space is 
$$\Omega=\{ ccc,ccs,css,csc,sss,ssc,scs,scc \}$$

An **event** is a subset of the sample space $\Omega$. An event **occurs** if one of its outcome is true. For example, the event that commuter stops at the first light is
$$A=\{ sss,ssc,scs,scc \}$$
**Set theory algebra** carries over directly into probability theory
- **Union** of 2 event A and B is the event C that either A occurs or B occurs$$C=A\cup B$$For example, if B is the event the commuter stop at the third light $$C=\{ ssc,scc,ccs,scs,css,sss \}$$
- **Intersection** of 2 event A and B is the event that both A and B occurs$$C=A\cap B$$For example $$C=\{ sss,scs \}$$
- **Complement** of an event $A^c$ is the event that A does not occur, which include all element in the sample space that are not in A. Thus $$A^c=\{ ccc,ccs,csc,css \}$$
- **Empty set** is a set with no element → an event with no outcome. If 2 event has no outcome in common (for example if C is the event the commuter passes all 3 street light) $$C=\{ ccc \}\implies A\cap C=\varnothing$$In such case, 2 events are said to be **disjoints**
Laws of set theory
- Commutative laws 
$$\begin{align}
A\cup B=B\cup A \\
A\cap B=B\cap A
\end{align}$$
- Associative laws
$$\begin{align}
(A\cup B)\cup C=A\cup(B\cup C) \\
(A\cap B)\cap C=A\cap(B\cap C)
\end{align}$$
- Distributive laws
$$\begin{align}
(A\cup B)\cap C=(A\cap C)\cup(B\cap C) \\
(A\cap B)\cup C=(A\cup C)\cap(B\cup C)
\end{align}$$
![[Drawing 2025-06-09 15.16.04.excalidraw|center]]


A **Probability Measure** on $\Omega$ is a function P from subsets of $\Omega$ to the real numbers that satisfies the following **axioms**
- $P(\Omega)=1$
- If $A\subset \Omega$, then $P(A) \geq 0$
- If $A_{1}$ and $A_{2}$ are disjoint, then $$P(A_{1}\cup A_{2})=P(A_{1})+P(A_{2})$$More generally, if $A_{1},A_{2},\dots,A_{n},\dots$ are mutually disjoint, then $$P\left(\bigcup_{i=1}^\infty A_{i}\right)=\sum_{i=1}^\infty P(A_{i})$$
**Properties of probability**: Direct consequences of the axioms of probability
- Property A: $P(A^c)=1-P(A)$
Proof: Since A and $A^c$ are disjoint and $A\cup A^C=\Omega$, from third and first axiom, we have 
$$P(A)+P(A^c)=1$$
- Property B: $P(\varnothing)=0$. This follows from property A since $\varnothing=\Omega^c$
- Property C: If $A\subset B$, then $P(A)\leq P(B)$. 
Proof: B can be expressed as union of 2 disjoint set
$$B=A\cup(B\cap A^c)$$
Then from the third axiom
$$P(B)=P(A)+P(B\cap A^c)$$
Thus, from the second axiom
$$P(A)=P(B)-P(B\cap A^c)\leq P(B)$$
- Property D (Addition Law): $P(A\cup B)=P(A)+P(B)-P(A\cap B)$
Proof: Decompose $A\cup B$ into 3 disjoint subsets
$$\begin{align}
C=A\cap B^c \\
D=A\cap B \\
E=A^C\cap B
\end{align}$$
Then from the third axiom, we have
$$P(A\cup B)=P(C)+P(D)+P(E)$$
Also, $A=C\cup D$ and C and D are disjoint, so $P(A)=P(C)+P(D)$. Similarly, $P(B)=P(D)+P(E)$. Putting it together, we have
$$\begin{align}
P(A)+P(B)&=P(C)+P(D)+P(D)+P(E) \\
&=P(C)+P(D)+P(E)+P(D) \\
&=P(A\cup B)+P(A\cap B)
\end{align}$$
or $P(A\cup B)=P(A)+P(B)-P(A\cup B)$
## Counting

 
 Conditional Probability, Independence

# Chapter 2: Random Variables
Discrete Random Variables, Continuous Random Variables, Function of a Random Variable

# Chapter 3: Joint Distribution
# Chapter 4: Expected Value
Expected value, Variance and Standard deviation, Covariance and correlation, Moment generating function
# Chapter 5: Limit Theorems