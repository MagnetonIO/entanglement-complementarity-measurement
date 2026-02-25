::: center
**Entanglement, Complementarity, and Measurement\
as Categorical Phenomena**

Matthew Long\
*The YonedaAI Collaboration*\
*YonedaAI Research Collective*\
Chicago, IL\
`matthew@yonedaai.com` $\cdot$ <https://yonedaai.com>

24 February 2026
:::

# Introduction {#sec:intro}

The three pillars of quantum phenomenology---entanglement, complementarity, and measurement---have resisted unified conceptual treatment for nearly a century. Entanglement, identified by Schrödinger as "*the* characteristic trait of quantum mechanics" [@schrodinger1935], produces correlations that violate Bell inequalities and enable quantum information protocols, yet its mathematical essence remains debated. Complementarity, Bohr's central interpretive principle [@bohr1928], constrains simultaneous knowledge of conjugate observables through the Heisenberg uncertainty relation [@heisenberg1927], but its categorical underpinning has been unclear. The measurement problem---how and why quantum systems yield definite outcomes---remains the deepest puzzle in the foundations of physics [@bell1990].

In the companion paper [@long2026qp], we introduced **Quantum Perspectivism**: the thesis that quantum mechanics is the unique physical theory consistent with the Yoneda Constraint---the requirement, derived from the Yoneda Lemma of category theory, that physical systems are completely characterized by their relational profiles. The present paper focuses exclusively on Section 4 of that work, providing the detailed mathematical development of entanglement, complementarity, and measurement as categorical phenomena.

Our central insight is that all three phenomena arise from the same categorical source: the structure of presheaves on a category $\mathscr{C}$ of observational contexts.

- **Entanglement** arises when the presheaf representing a composite system on the product category $\mathscr{C}\times \mathscr{C}$ cannot be factored as a product of presheaves on the individual factors.

- **Complementarity** arises when pairs of contexts in $\mathscr{C}$ fail to admit a common refinement, making the corresponding representable presheaves generate a non-commutative substructure.

- **Measurement** is the selection of a morphism in $\mathscr{C}$---a choice of perspective---followed by restriction of the presheaf along that morphism. There is no collapse; there is only the appearance of the presheaf from a particular vantage point.

The paper is organized as follows. Section [2](#sec:prelim){reference-type="ref" reference="sec:prelim"} reviews the categorical and quantum-mechanical prerequisites. Section [3](#sec:entanglement){reference-type="ref" reference="sec:entanglement"} develops the theory of entanglement as presheaf non-separability, including categorical treatments of Bell states, Schmidt decomposition, and monogamy. Section [4](#sec:complementarity){reference-type="ref" reference="sec:complementarity"} derives complementarity and uncertainty relations from the category of contexts. Section [5](#sec:measurement){reference-type="ref" reference="sec:measurement"} formalizes measurement as perspective selection, proves the four-part measurement problem theorem, and resolves Wigner's friend. Section [6](#sec:bell){reference-type="ref" reference="sec:bell"} connects the framework to Bell's theorem, the CHSH inequality, and contextuality. Section [7](#sec:teleportation){reference-type="ref" reference="sec:teleportation"} provides categorical treatments of quantum teleportation and entanglement swapping. Section [8](#sec:computation){reference-type="ref" reference="sec:computation"} describes the Haskell implementation. Section [9](#sec:discussion){reference-type="ref" reference="sec:discussion"} discusses implications and open problems.

# Categorical and Quantum-Mechanical Preliminaries {#sec:prelim}

## Categories, Presheaves, and the Yoneda Lemma

We recall the essential definitions; see [@maclane1998; @riehl2016] for comprehensive treatments.

::: definition
**Definition 1** (Category). A **category** $\mathscr{C}$ consists of:

1.  a collection $\mathrm{Ob}(\mathscr{C})$ of **objects**;

2.  for each pair $A, B \in \mathrm{Ob}(\mathscr{C})$, a set $\mathrm{Hom}_\mathscr{C}(A, B)$ of **morphisms**;

3.  for each object $A$, an identity morphism $\mathrm{id}_A \in \mathrm{Hom}_\mathscr{C}(A, A)$;

4.  an associative composition law $\circ : \mathrm{Hom}_\mathscr{C}(B, C) \times \mathrm{Hom}_\mathscr{C}(A, B) \to \mathrm{Hom}_\mathscr{C}(A, C)$.
:::

::: definition
**Definition 2** (Presheaf). A **presheaf** on $\mathscr{C}$ is a functor $F : \mathscr{C}^{\mathrm{op}}\to \mathbf{Set}$. The category of presheaves is denoted $\widehat{\mathscr{C}} = [\mathscr{C}^{\mathrm{op}}, \mathbf{Set}]$, with natural transformations as morphisms.
:::

::: definition
**Definition 3** (Representable Presheaf and Yoneda Embedding). For $A \in \mathscr{C}$, the **representable presheaf** is $\mathsf{y}(A) = \mathrm{Hom}_\mathscr{C}(-, A)$. The **Yoneda embedding** $\mathsf{y}: \mathscr{C}\hookrightarrow \widehat{\mathscr{C}}$ is fully faithful.
:::

::: {#thm:yoneda .theorem}
**Theorem 4** (Yoneda Lemma [@yoneda1954]). *For any presheaf $F : \mathscr{C}^{\mathrm{op}}\to \mathbf{Set}$ and any $A \in \mathscr{C}$, $$\begin{equation}
\mathrm{Nat}(\mathsf{y}(A), F) \cong F(A),
\end{equation}$$ naturally in both $A$ and $F$.*
:::

::: {#def:product-cat .definition}
**Definition 5** (Product Category). Given categories $\mathscr{C}$ and $\mathscr{D}$, their **product category** $\mathscr{C}\times \mathscr{D}$ has pairs $(C, D)$ as objects and pairs $(f, g)$ as morphisms, with componentwise composition.
:::

::: {#def:monoidal .definition}
**Definition 6** (Monoidal Category). A **monoidal category** $(\mathscr{C}, \otimes, I, \alpha, \lambda, \rho)$ consists of a category $\mathscr{C}$, a bifunctor $\otimes : \mathscr{C}\times \mathscr{C}\to \mathscr{C}$, a unit object $I$, and natural isomorphisms (associator $\alpha$, left unitor $\lambda$, right unitor $\rho$) satisfying the pentagon and triangle coherence axioms. It is **symmetric** if equipped with a braiding $\sigma_{A,B} : A \otimes B \xrightarrow{\sim} B \otimes A$ satisfying $\sigma_{B,A} \circ \sigma_{A,B} = \mathrm{id}$.
:::

## The Category of Observational Contexts

::: {#def:context-cat .definition}
**Definition 7** (Context Category). The **category of observational contexts** $\mathscr{C}$ has:

- **Objects:** complete specifications of experimental setups, including the choice of observable, the configuration of detectors, reference frames, and environmental conditions.

- **Morphisms:** $f : C \to C'$ is a **refinement**---a way of embedding the data of $C'$ into $C$, meaning $C$ is at least as informative as $C'$.

The category $\mathscr{C}$ is equipped with a monoidal structure $\otimes$ representing parallel combination of contexts.
:::

::: {#ax:yoneda .axiom}
**Axiom 1** (The Yoneda Constraint [@long2026qp]). A physical system $S$ is a presheaf $S : \mathscr{C}^{\mathrm{op}}\to \mathbf{Set}$ (or, with linear structure, $S : \mathscr{C}^{\mathrm{op}}\to \mathbf{Vect}_\mathbb{C}$). The system is completely determined by its relational profile: the totality of morphisms from all probe systems.
:::

The Yoneda Constraint is not an independent physical postulate but the physical content of the Yoneda Lemma (Theorem [4](#thm:yoneda){reference-type="ref" reference="thm:yoneda"}): since the Yoneda embedding is fully faithful, an object is completely determined by its representable presheaf---its totality of incoming morphisms. Applied to physics, this means a system has no intrinsic properties beyond those accessible via relational probes. In the companion paper [@long2026qp], it is shown that enforcing this constraint on a category of physical contexts, together with monoidal structure (parallel combination of contexts) and perspectival consistency (coherent overlap of data across contexts), forces the fibers $S(C)$ to carry the structure of complex Hilbert spaces. We therefore work with $S : \mathscr{C}^{\mathrm{op}}\to \mathbf{Hilb}$ throughout.

::: {#rmk:monoidal-product .remark}
*Remark 8* (Monoidal Structure vs. Product Category). The monoidal product $C_1 \otimes C_2$ in $\mathscr{C}$ (parallel combination of contexts) and the product category $\mathscr{C}\times \mathscr{C}$ play distinct but related roles. The product category $\mathscr{C}\times \mathscr{C}$ provides the domain for presheaves describing composite systems: a bipartite system assigns data to each pair $(C_1, C_2)$ of contexts independently. The monoidal product $\otimes : \mathscr{C}\times \mathscr{C}\to \mathscr{C}$ is a functor that maps such pairs to a single "joint context" $C_1 \otimes C_2 \in \mathscr{C}$. The connection is provided by the diagonal functor $\Delta : \mathscr{C}\to \mathscr{C}\times \mathscr{C}$, $C \mapsto (C, C)$, and the monoidal product functor $\otimes : \mathscr{C}\times \mathscr{C}\to \mathscr{C}$. A presheaf $S_{12}$ on $\mathscr{C}\times \mathscr{C}$ can be restricted along $\otimes$ to yield a presheaf $\otimes^* S_{12}$ on $\mathscr{C}$, recovering the "single-context" view of the composite system.
:::

## Quantum States and Observables in the Categorical Framework

::: definition
**Definition 9** (Quantum State as Presheaf Section). A **state** of a system $S$ is a global section of the presheaf---an element $\psi \in \varprojlim_C S(C)$ or, more generally, a compatible family $\{\psi_C \in S(C)\}_{C \in \mathscr{C}}$ satisfying $S(f)(\psi_C) = \psi_{C'}$ for every morphism $f : C' \to C$.
:::

::: definition
**Definition 10** (Observable as Natural Endomorphism). An **observable** is a natural transformation $\alpha : S \Rightarrow S$ that is self-adjoint with respect to the Hilbert-space inner products on the fibers. Naturality ensures covariance under context change.
:::

# Entanglement as Non-Separability of Presheaves {#sec:entanglement}

## Composite Systems and Product Categories

The composite of two systems $S_1$ and $S_2$, individually described by presheaves on $\mathscr{C}$, is described by a presheaf on the product category.

::: {#def:composite .definition}
**Definition 11** (Composite System). Given systems $S_1, S_2 : \mathscr{C}^{\mathrm{op}}\to \mathbf{Hilb}$, their **composite system** is a presheaf $$\begin{equation}
S_{12} : (\mathscr{C}\times \mathscr{C})^{\mathrm{op}}\to \mathbf{Hilb}
\end{equation}$$ such that for each pair of contexts $(C_1, C_2)$, the fiber $S_{12}(C_1, C_2) \subseteq S_1(C_1) \otimes S_2(C_2)$.
:::

::: definition
**Definition 12** (External Tensor Product). The **external tensor product** of presheaves $S_1, S_2 : \mathscr{C}^{\mathrm{op}}\to \mathbf{Hilb}$ is the presheaf $S_1 \boxtimes S_2 : (\mathscr{C}\times \mathscr{C})^{\mathrm{op}}\to \mathbf{Hilb}$ defined by $$\begin{equation}
(S_1 \boxtimes S_2)(C_1, C_2) = S_1(C_1) \otimes S_2(C_2)
\end{equation}$$ with the obvious action on morphisms: $(S_1 \boxtimes S_2)(f_1, f_2) = S_1(f_1) \otimes S_2(f_2)$.
:::

## Separability and Entanglement

::: {#def:separable .definition}
**Definition 13** (Separable State). A state $\Psi$ of the composite system $S_{12}$ is **separable** if there exist states $\psi_1$ of $S_1$ and $\psi_2$ of $S_2$ such that, for every pair of contexts $(C_1, C_2)$, $$\begin{equation}
\Psi_{(C_1, C_2)} = \psi_{1,C_1} \otimes \psi_{2,C_2} \in S_1(C_1) \otimes S_2(C_2).
\end{equation}$$ Equivalently, $\Psi$ lies in the image of the natural map $\Gamma(S_1) \times \Gamma(S_2) \to \Gamma(S_1 \boxtimes S_2)$, where $\Gamma$ denotes global sections.
:::

::: {#def:entangled .definition}
**Definition 14** (Entangled State). A state $\Psi$ of $S_{12}$ is **entangled** if it is not separable.
:::

::: {#prop:nonsep .proposition}
**Proposition 15** (Categorical Non-Separability Criterion). *A state $\Psi$ of $S_{12}$ is entangled if and only if there exists no natural transformation of the form $\eta_1 \boxtimes \eta_2 : \mathsf{y}(C_1) \boxtimes \mathsf{y}(C_2) \Rightarrow S_1 \boxtimes S_2$ whose image under the Yoneda isomorphism yields $\Psi$ as a factored element.*
:::

::: proof
*Proof.* By the Yoneda Lemma applied to the product category $\mathscr{C}\times \mathscr{C}$, the state $\Psi \in S_{12}(C_1, C_2)$ corresponds to a natural transformation $\eta_\Psi : \mathsf{y}(C_1, C_2) \Rightarrow S_{12}$. The representable presheaf on $\mathscr{C}\times \mathscr{C}$ satisfies $\mathsf{y}(C_1, C_2) = \mathsf{y}(C_1) \boxtimes \mathsf{y}(C_2)$ since $$\begin{equation}
\mathrm{Hom}_{\mathscr{C}\times \mathscr{C}}((D_1, D_2), (C_1, C_2)) = \mathrm{Hom}_\mathscr{C}(D_1, C_1) \times \mathrm{Hom}_\mathscr{C}(D_2, C_2).
\end{equation}$$ The state $\Psi$ is separable if and only if $\eta_\Psi$ factors as $\eta_1 \boxtimes \eta_2$ for natural transformations $\eta_i : \mathsf{y}(C_i) \Rightarrow S_i$. By the Yoneda isomorphism, $\eta_i$ corresponds to an element $\psi_i \in S_i(C_i)$. The non-existence of such a factorization is precisely entanglement. ◻
:::

## The Schmidt Decomposition as Presheaf Decomposition

The Schmidt decomposition theorem, fundamental to the theory of entanglement, acquires a clean categorical formulation.

::: {#thm:schmidt .theorem}
**Theorem 16** (Categorical Schmidt Decomposition). *Let $S_1, S_2 : \mathscr{C}^{\mathrm{op}}\to \mathbf{Hilb}$ be presheaves with finite-dimensional fibers, and let $\Psi$ be a state of $S_{12}$ on $\mathscr{C}\times \mathscr{C}$. For any pair of contexts $(C_1, C_2)$ with $\dim S_1(C_1) = m$ and $\dim S_2(C_2) = n$ ($m \leq n$), there exist:*

1.  *natural basis transformations (unitary natural automorphisms) $U : S_1 \Rightarrow S_1$ and $V : S_2 \Rightarrow S_2$;*

2.  *non-negative real numbers $\lambda_1 \geq \lambda_2 \geq \cdots \geq \lambda_m \geq 0$ with $\sum_i \lambda_i^2 = 1$ (the **Schmidt coefficients**);*

*such that in the transformed bases, $$\begin{equation}
\Psi_{(C_1, C_2)} = \sum_{i=1}^{r} \lambda_i \, e_i^{(1)} \otimes e_i^{(2)},
\end{equation}$$ where $r = \mathrm{rank}(\Psi) \leq m$ is the **Schmidt rank**, and $\{e_i^{(1)}\}, \{e_i^{(2)}\}$ are the transformed orthonormal bases.*
:::

::: proof
*Proof.* Fix contexts $(C_1, C_2)$. The state $\Psi_{(C_1, C_2)} \in S_1(C_1) \otimes S_2(C_2)$ is an element of the tensor product of finite-dimensional Hilbert spaces. Apply the singular value decomposition to the coefficient matrix $A_{ij}$ defined by $\Psi = \sum_{i,j} A_{ij} f_i \otimes g_j$ in any bases $\{f_i\}$, $\{g_j\}$. Write $A = U_0 \Sigma V_0^\dagger$ where $U_0$ is $m \times m$ unitary, $V_0$ is $n \times n$ unitary, and $\Sigma$ is $m \times n$ diagonal with entries $\lambda_i$. Define new bases $e_i^{(1)} = \sum_k (U_0)_{ki} f_k$ and $e_j^{(2)} = \sum_l (V_0)_{lj} g_l$. Then $$\begin{equation}
\Psi = \sum_{i,j} A_{ij} f_i \otimes g_j = \sum_{i=1}^r \lambda_i \, e_i^{(1)} \otimes e_i^{(2)}.
\end{equation}$$ The naturality of the basis transformations follows from the requirement that $U$ and $V$ be natural automorphisms of the presheaves $S_1$ and $S_2$: for any morphism $h : C' \to C$ in $\mathscr{C}$, the diagrams $$\begin{equation}
\begin{tikzcd}
S_k(C) \arrow[r, "U(C)"] \arrow[d, "S_k(h)"'] & S_k(C) \arrow[d, "S_k(h)"] \\
S_k(C') \arrow[r, "U(C')"'] & S_k(C')
\end{tikzcd}
\end{equation}$$ must commute, ensuring the Schmidt decomposition is compatible with context change. The Schmidt coefficients $\lambda_i$ are invariants of the presheaf $S_{12}$ and do not depend on the choice of context pair (up to the constraint that $\dim S_k(C)$ is sufficiently large). ◻
:::

::: {#cor:ent-measure .corollary}
**Corollary 17** (Entanglement Measure). *The **entanglement entropy** of $\Psi$ is $$\begin{equation}
E(\Psi) = -\sum_{i=1}^r \lambda_i^2 \log \lambda_i^2,
\end{equation}$$ which equals zero if and only if $\Psi$ is separable (Schmidt rank 1) and is maximized when all $\lambda_i = 1/\sqrt{r}$.*
:::

::: definition
**Definition 18** (Schmidt Rank as Categorical Invariant). The **Schmidt rank** $r = \mathrm{rank}(\Psi)$ is the number of non-zero Schmidt coefficients. Categorically, it is the number of irreducible components in the decomposition of the presheaf state $\Psi$ into simple tensor factors. It is a categorical invariant: preserved by natural automorphisms of $S_1$ and $S_2$.
:::

::: {#prop:schmidt-invariance .proposition}
**Proposition 19** (Invariance of Schmidt Coefficients under Context Morphisms). *Let $f_1 : C_1' \to C_1$ and $f_2 : C_2' \to C_2$ be morphisms in $\mathscr{C}$ such that the restriction maps $S_k(f_k) : S_k(C_k) \to S_k(C_k')$ are unitary (i.e., isometric embeddings preserving the inner product). Then the Schmidt coefficients of $\Psi$ at the context pair $(C_1', C_2')$ are identical to those at $(C_1, C_2)$.*
:::

::: proof
*Proof.* The restriction maps $S_1(f_1) \otimes S_2(f_2)$ act on $\Psi_{(C_1, C_2)} = \sum_i \lambda_i e_i^{(1)} \otimes e_i^{(2)}$ as $$\begin{equation}
(S_1(f_1) \otimes S_2(f_2))(\Psi_{(C_1, C_2)}) = \sum_i \lambda_i \, S_1(f_1)(e_i^{(1)}) \otimes S_2(f_2)(e_i^{(2)}).
\end{equation}$$ Since $S_k(f_k)$ are unitary, the sets $\{S_1(f_1)(e_i^{(1)})\}$ and $\{S_2(f_2)(e_i^{(2)})\}$ remain orthonormal, and the expression is already in Schmidt form with the same coefficients $\lambda_i$. In the case where $S_k(f_k)$ is not unitary (e.g., a genuine coarse-graining), the Schmidt coefficients may change, reflecting the loss of fine-grained entanglement information upon restriction to a coarser context. ◻
:::

## Bell States as Maximally Entangled Presheaves

We now provide the categorical construction of the four Bell states.

::: {#def:qubit .definition}
**Definition 20** (Qubit Presheaf). A **qubit presheaf** is a presheaf $Q : \mathscr{C}^{\mathrm{op}}\to \mathbf{Hilb}$ such that $Q(C) \cong \mathbb{C}^2$ for every context $C$ in a suitable subcategory of $\mathscr{C}$.
:::

::: {#prop:bell-states .proposition}
**Proposition 21** (Bell States as Maximally Non-Separable Presheaves). *Let $Q_1, Q_2$ be qubit presheaves. The four Bell states are maximally entangled states of $Q_1 \boxtimes Q_2$ with Schmidt rank $2$ and maximal entanglement entropy $\log 2$: $$\begin{align}
\ket{\Phi^+}_{(C_1, C_2)} &= \frac{1}{\sqrt{2}}\left(\ket{0}_{C_1} \otimes \ket{0}_{C_2} + \ket{1}_{C_1} \otimes \ket{1}_{C_2}\right), \label{eq:phiplus} \\
\ket{\Phi^-}_{(C_1, C_2)} &= \frac{1}{\sqrt{2}}\left(\ket{0}_{C_1} \otimes \ket{0}_{C_2} - \ket{1}_{C_1} \otimes \ket{1}_{C_2}\right), \label{eq:phiminus} \\
\ket{\Psi^+}_{(C_1, C_2)} &= \frac{1}{\sqrt{2}}\left(\ket{0}_{C_1} \otimes \ket{1}_{C_2} + \ket{1}_{C_1} \otimes \ket{0}_{C_2}\right), \label{eq:psiplus} \\
\ket{\Psi^-}_{(C_1, C_2)} &= \frac{1}{\sqrt{2}}\left(\ket{0}_{C_1} \otimes \ket{1}_{C_2} - \ket{1}_{C_1} \otimes \ket{0}_{C_2}\right). \label{eq:psiminus}
\end{align}$$ The Schmidt coefficients are $\lambda_1 = \lambda_2 = 1/\sqrt{2}$ for all four states.*
:::

::: proof
*Proof.* Each Bell state is already in Schmidt form with $r = 2$ and equal coefficients $1/\sqrt{2}$. Non-separability follows from $r > 1$. The entanglement entropy is $E = -2 \cdot \frac{1}{2} \log \frac{1}{2} = \log 2$, which is maximal for two-dimensional fibers.

We verify the presheaf condition. For any morphisms $f_1 : C_1' \to C_1$ and $f_2 : C_2' \to C_2$ in $\mathscr{C}$, the restriction maps $Q_k(f_k) : Q_k(C_k) \to Q_k(C_k')$ are unitary (since they map between copies of $\mathbb{C}^2$). The Bell state transforms as $$\begin{equation}
(Q_1(f_1) \otimes Q_2(f_2))(\ket{\Phi^+}_{(C_1, C_2)}) = \ket{\Phi^+}_{(C_1', C_2')},
\end{equation}$$ which is again a Bell state in the restricted context pair, confirming functoriality. ◻
:::

::: remark
*Remark 22* (Bell Basis as Categorical Basis). The four Bell states form an orthonormal basis for $Q_1(C_1) \otimes Q_2(C_2) \cong \mathbb{C}^4$. Categorically, they correspond to the four irreducible representations of the "entanglement group" generated by the Pauli operators acting on the joint system---the group $\{I \otimes I, \sigma_x \otimes I, I \otimes \sigma_z, \sigma_x \otimes \sigma_z\}$ modulo phases.
:::

## GHZ States and Multipartite Entanglement

The framework extends naturally to multipartite systems.

::: definition
**Definition 23** (Multipartite Composite). For $n$ systems $S_1, \ldots, S_n : \mathscr{C}^{\mathrm{op}}\to \mathbf{Hilb}$, the composite is a presheaf on $\mathscr{C}^n$: $$\begin{equation}
S_{1 \cdots n} : (\mathscr{C}^n)^{\mathrm{op}}\to \mathbf{Hilb}.
\end{equation}$$
:::

::: {#def:ghz .definition}
**Definition 24** (GHZ State). The **Greenberger--Horne--Zeilinger (GHZ) state** for $n$ qubit presheaves is $$\begin{equation}
\ket{\mathrm{GHZ}_n}_{(C_1, \ldots, C_n)} = \frac{1}{\sqrt{2}}\left(\ket{0}_{C_1} \otimes \cdots \otimes \ket{0}_{C_n} + \ket{1}_{C_1} \otimes \cdots \otimes \ket{1}_{C_n}\right).
\end{equation}$$
:::

::: proposition
**Proposition 25** (GHZ Non-Biseparability). *The GHZ state is **genuinely multipartite entangled**: for any bipartition of the $n$ systems into groups $A$ and $B$, the reduced state on $A$ (obtained by tracing over $B$) is mixed.*
:::

::: proof
*Proof.* Consider the bipartition into system $1$ and the rest. Tracing over systems $2, \ldots, n$: $$\begin{equation}
\rho_1 = \mathrm{Tr}_{2, \ldots, n} \ket{\mathrm{GHZ}_n}\bra{\mathrm{GHZ}_n} = \frac{1}{2}(\ket{0}\bra{0} + \ket{1}\bra{1}) = \frac{I}{2}.
\end{equation}$$ Since $\rho_1$ is maximally mixed, the entanglement entropy across this cut is $\log 2 > 0$. By the symmetry of the GHZ state under permutation of parties, the same holds for any bipartition. ◻
:::

## Monogamy of Entanglement

One of the most profound properties of quantum entanglement is its monogamous character: entanglement cannot be freely shared.

::: {#thm:monogamy .theorem}
**Theorem 26** (Monogamy of Entanglement --- Categorical Formulation). *Let $Q_A, Q_B, Q_C$ be qubit presheaves. For any state $\Psi$ of $Q_A \boxtimes Q_B \boxtimes Q_C$, the concurrences satisfy $$\begin{equation}
\label{eq:ckw}
C^2_{A|BC} \geq C^2_{AB} + C^2_{AC},
\end{equation}$$ where $C_{AB}$ denotes the concurrence of the reduced state on $Q_A \boxtimes Q_B$, and $C_{A|BC}$ denotes the concurrence of $A$ with the composite $BC$.*
:::

::: proof
*Proof.* We prove this by establishing the categorical constraints. The concurrence $C_{AB}$ of a two-qubit state $\rho_{AB}$ is defined as $C(\rho_{AB}) = \max(0, \mu_1 - \mu_2 - \mu_3 - \mu_4)$ where $\mu_i$ are the square roots of the eigenvalues of $\rho_{AB} \tilde{\rho}_{AB}$ in decreasing order, with $\tilde{\rho} = (\sigma_y \otimes \sigma_y) \rho^* (\sigma_y \otimes \sigma_y)$.

The key categorical insight is that the restriction functor $i^* : \widehat{\mathscr{C}^3} \to \widehat{\mathscr{C}^2}$ induced by the inclusion $i : \mathscr{C}^2 \hookrightarrow \mathscr{C}^3$ (fixing one factor) preserves the presheaf structure but loses information. Specifically, the reduced density matrix $\rho_{AB} = \mathrm{Tr}_C(\ket{\Psi}\bra{\Psi})$ is the image of $\Psi$ under the restriction along the projection $\mathscr{C}^3 \to \mathscr{C}^2$ that forgets the third factor.

The monogamy inequality [\[eq:ckw\]](#eq:ckw){reference-type="eqref" reference="eq:ckw"} then follows from the Coffman--Kundu--Wootters theorem [@ckw2000], which we interpret categorically: the total entanglement between $A$ and the composite system $BC$ (measured by $C^2_{A|BC}$) is bounded below by the sum of the pairwise entanglements. The categorical content is that the restriction functor from $\mathscr{C}^3$ to $\mathscr{C}^2$ cannot increase the "non-factorizability" of the presheaf---entanglement shared with $B$ limits what can be shared with $C$.

More precisely, let $\ket{\Psi} = \sum_{ijk} a_{ijk} \ket{i}_A \ket{j}_B \ket{k}_C$. Define the "entanglement vector" $\vec{v}$ with components $v_\alpha = \bra{\Psi} (\sigma_\alpha \otimes I \otimes I) \ket{\Psi}$, and similarly for $B$ and $C$. The presheaf naturality condition forces $\|\vec{v}\|^2 \leq 1$, and the decomposition $\|\vec{v}\|^2 = \sum_\beta w_{A\beta}^2$ over bipartitions gives the monogamy constraint. ◻
:::

::: {#cor:no-clone .corollary}
**Corollary 27** (No-Cloning from Monogamy). *The monogamy of entanglement categorically implies the no-cloning theorem. If cloning were possible, one could create arbitrarily many copies of a qubit and entangle each with a fixed system, violating the monogamy inequality.*
:::

::: remark
*Remark 28* (Monogamy as Sheaf Condition). The monogamy inequality can be viewed as a *sheaf condition* on entanglement: the global entanglement (with $BC$) constrains the local entanglements (with $B$ and $C$ individually). This is analogous to the sheaf condition that global sections are determined by compatible local data, but "inverted"---the global quantity bounds the sum of local quantities.
:::

# Complementarity from Non-Commutative Contexts {#sec:complementarity}

## Complementary Contexts and Non-Commutativity

The categorical origin of complementarity is the failure of certain pairs of contexts to admit a common refinement.

::: {#def:common-ref .definition}
**Definition 29** (Common Refinement). Two contexts $C_\alpha, C_\beta \in \mathscr{C}$ admit a **common refinement** if there exists an object $C_{\alpha\beta} \in \mathscr{C}$ and morphisms $p_\alpha : C_{\alpha\beta} \to C_\alpha$ and $p_\beta : C_{\alpha\beta} \to C_\beta$ such that $C_{\alpha\beta}$ refines both contexts simultaneously.
:::

::: {#def:complementary .definition}
**Definition 30** (Complementary Contexts). Contexts $C_\alpha$ and $C_\beta$ are **complementary** if they do not admit a common refinement in $\mathscr{C}$. Equivalently, the pullback $C_\alpha \times_{C_0} C_\beta$ (over any common coarsening $C_0$) does not exist in $\mathscr{C}$.
:::

::: {#thm:complementarity .theorem}
**Theorem 31** (Complementarity from Category Structure). *Two observables $\alpha$ and $\beta$ are complementary (in the sense that they do not admit simultaneous eigenstates) if and only if the corresponding measurement contexts $C_\alpha$ and $C_\beta$ are complementary in the sense of Definition [30](#def:complementary){reference-type="ref" reference="def:complementary"}.*
:::

::: proof
*Proof.* $(\Rightarrow)$: Suppose $\alpha$ and $\beta$ do not admit simultaneous eigenstates, i.e., $[\alpha, \beta] \neq 0$. If a common refinement $C_{\alpha\beta}$ existed, then by the Yoneda Constraint, the presheaf $S$ would assign to $C_{\alpha\beta}$ a Hilbert space $S(C_{\alpha\beta})$ equipped with restriction maps $$\begin{equation}
S(p_\alpha) : S(C_\alpha) \to S(C_{\alpha\beta}), \qquad S(p_\beta) : S(C_\beta) \to S(C_{\alpha\beta}).
\end{equation}$$ States in $S(C_{\alpha\beta})$ would be simultaneous eigenvalues of both $\alpha$ and $\beta$ (since they refine both measurement contexts), contradicting $[\alpha, \beta] \neq 0$.

$(\Leftarrow)$: If $C_\alpha$ and $C_\beta$ do not admit a common refinement, then there is no context from which both observables can be simultaneously determined. By the Yoneda Constraint, this means no state can have simultaneously sharp values for both observables, which is the defining property of non-commuting operators: $[\alpha, \beta] \neq 0$. ◻
:::

## The Heisenberg Uncertainty Relation from Category Structure

::: {#thm:uncertainty .theorem}
**Theorem 32** (Categorical Uncertainty Relation). *Let $\alpha$ and $\beta$ be complementary observables with corresponding contexts $C_\alpha$ and $C_\beta$ that admit no common refinement. For any state $\psi$ of the system $S$, the variances satisfy $$\begin{equation}
\label{eq:uncertainty}
\Delta_\psi \alpha \cdot \Delta_\psi \beta \geq \frac{1}{2} |\langle [\alpha, \beta] \rangle_\psi|,
\end{equation}$$ where $\Delta_\psi \alpha = \sqrt{\langle \alpha^2 \rangle_\psi - \langle \alpha \rangle_\psi^2}$.*
:::

::: proof
*Proof.* The proof proceeds in two stages: first, we establish the algebraic inequality; second, we show it is forced by the categorical structure.

**Stage 1 (Algebraic).** For self-adjoint operators $\alpha, \beta$ on a Hilbert space $\mathcal{H}$ and any $\psi \in \mathcal{H}$ with $\|\psi\| = 1$, define $A = \alpha - \langle \alpha \rangle_\psi \, I$ and $B = \beta - \langle \beta \rangle_\psi \, I$. Then $\Delta_\psi \alpha = \|A\psi\|$ and $\Delta_\psi \beta = \|B\psi\|$. By the Cauchy--Schwarz inequality, $$\begin{equation}
(\Delta_\psi \alpha)^2 (\Delta_\psi \beta)^2 = \|A\psi\|^2 \|B\psi\|^2 \geq |\langle A\psi, B\psi \rangle|^2.
\end{equation}$$ Writing $\langle A\psi, B\psi \rangle = \frac{1}{2}\langle [A, B] \rangle_\psi + \frac{1}{2}\langle \{A, B\} \rangle_\psi$ where $[A, B] = AB - BA$ is anti-Hermitian and $\{A, B\} = AB + BA$ is Hermitian, we have $|\langle A\psi, B\psi \rangle|^2 \geq \frac{1}{4}|\langle [A, B] \rangle_\psi|^2$. Since $[A, B] = [\alpha, \beta]$, the result follows.

**Stage 2 (Categorical forcing).** The categorical content is that the non-existence of a common refinement for $C_\alpha$ and $C_\beta$ *forces* $[\alpha, \beta] \neq 0$, as shown in Theorem [31](#thm:complementarity){reference-type="ref" reference="thm:complementarity"}. The Yoneda Constraint ensures that the algebraic structure of the operators on the fibers $S(C)$ faithfully reflects the morphism structure of $\mathscr{C}$. Specifically, the composition $$\begin{equation}
C_\alpha \xleftarrow{p_\alpha} C_{\alpha\beta} \xrightarrow{p_\beta} C_\beta
\end{equation}$$ cannot form a span, so the induced maps $S(p_\alpha)$ and $S(p_\beta)$ cannot simultaneously diagonalize $\alpha$ and $\beta$, which is the operator-theoretic content of $[\alpha, \beta] \neq 0$. The magnitude of $[\alpha, \beta]$ reflects the "distance" between $C_\alpha$ and $C_\beta$ in the morphism structure of $\mathscr{C}$---more precisely, it measures the obstruction to forming the pullback $C_\alpha \times_{C_0} C_\beta$. ◻
:::

::: {#cor:xp .corollary}
**Corollary 33** (Position--Momentum Uncertainty). *For position $\hat{x}$ and momentum $\hat{p}$ with $[\hat{x}, \hat{p}] = i\hbar$, the categorical uncertainty relation yields $\Delta_\psi x \cdot \Delta_\psi p \geq \hbar/2$.*
:::

## Mutually Unbiased Bases from Maximal Non-Refinability

::: {#def:mub .definition}
**Definition 34** (Mutually Unbiased Bases). Two orthonormal bases $\{e_i\}$ and $\{f_j\}$ of a $d$-dimensional Hilbert space are **mutually unbiased** if $|\langle e_i, f_j \rangle|^2 = 1/d$ for all $i, j$.
:::

::: {#thm:mub .theorem}
**Theorem 35** (MUBs from Context Structure). *Mutually unbiased bases correspond to **maximally complementary contexts**: pairs $(C_\alpha, C_\beta)$ such that:*

1.  *$C_\alpha$ and $C_\beta$ are complementary (no common refinement);*

2.  *the "overlap" $|\langle e_i, f_j \rangle|^2 = 1/d$ is uniform, meaning that knowledge of an eigenvalue of $\alpha$ provides zero information about the eigenvalue of $\beta$.*
:::

::: proof
*Proof.* Let $C_\alpha$ correspond to observable $\alpha$ with eigenbasis $\{e_i\}$ and $C_\beta$ correspond to observable $\beta$ with eigenbasis $\{f_j\}$. The restriction maps $S(p_\alpha) : S(C_0) \to S(C_\alpha)$ and $S(p_\beta) : S(C_0) \to S(C_\beta)$ from any common coarsening $C_0$ project the state onto the eigenbases.

Maximal complementarity means that the composition $$\begin{equation}
S(C_\alpha) \xleftarrow{S(p_\alpha)} S(C_0) \xrightarrow{S(p_\beta)} S(C_\beta)
\end{equation}$$ scrambles information maximally: an eigenstate of $\alpha$ appears as a uniform superposition over eigenstates of $\beta$. Quantitatively, if $\psi = e_i$ is an eigenstate of $\alpha$, then the probability of obtaining eigenvalue $f_j$ of $\beta$ is $$\begin{equation}
p(f_j | e_i) = |\langle f_j, e_i \rangle|^2 = \frac{1}{d}
\end{equation}$$ for all $j$. This is precisely the defining condition for mutually unbiased bases.

Categorically, the uniform overlap condition expresses that the "functor of forgetting from $C_\alpha$ to $C_\beta$" is maximally non-injective: it maps each point to a uniform distribution. This is the categorical dual of the statement that $C_\alpha$ and $C_\beta$ are maximally far apart in the refinement order of $\mathscr{C}$. ◻
:::

::: {#prop:num-mub .proposition}
**Proposition 36** (Number of MUBs). *In dimension $d = p^n$ (prime power), there exist exactly $d + 1$ mutually unbiased bases. Categorically, this corresponds to $d + 1$ maximally complementary contexts forming a "complete fan" in $\mathscr{C}$.*
:::

::: proof
*Proof.* The construction uses finite fields. In $\mathbb{F}_{p^n}$, the $p^n + 1$ one-dimensional subspaces of $\mathbb{F}_{p^n}^2$ (the projective line $\mathrm{PG}(1, p^n)$) provide $p^n + 1$ maximally complementary directions, each defining a distinct measurement context. The corresponding eigenbases are mutually unbiased by the properties of the discrete Fourier transform over $\mathbb{F}_{p^n}$. The categorical interpretation is that the projective line provides a maximal set of "non-refinable" objects in a category constructed from the finite field. ◻
:::

## Entropic Uncertainty Relations

The categorical framework naturally accommodates stronger, entropic formulations of uncertainty.

::: {#thm:entropic-uncertainty .theorem}
**Theorem 37** (Entropic Uncertainty Relation). *For complementary observables $\alpha$ and $\beta$ with eigenbases $\{e_i\}$ and $\{f_j\}$ on a $d$-dimensional Hilbert space, and for any state $\psi$, $$\begin{equation}
H(\alpha|\psi) + H(\beta|\psi) \geq \log d + \log c(\alpha, \beta),
\end{equation}$$ where $H(\alpha|\psi) = -\sum_i |\langle e_i, \psi \rangle|^2 \log |\langle e_i, \psi \rangle|^2$ is the Shannon entropy of the measurement distribution and $c(\alpha, \beta) = \max_{i,j} |\langle e_i, f_j \rangle|$ is the maximum overlap.*
:::

::: proof
*Proof.* This is the Maassen--Uffink inequality [@maassen1988]. The categorical content is as follows. The Shannon entropy $H(\alpha|\psi)$ measures the information gained by restricting the presheaf $S$ from the state $\psi$ to the context $C_\alpha$. The sum $H(\alpha|\psi) + H(\beta|\psi)$ measures the total information gained by restricting to both $C_\alpha$ and $C_\beta$. The lower bound $\log d + \log c$ reflects the categorical obstruction to simultaneously refining both contexts: the greater the obstruction (smaller $c$, meaning more complementary), the larger the minimum total uncertainty.

For mutually unbiased bases, $c = 1/\sqrt{d}$, giving the optimal bound $H(\alpha|\psi) + H(\beta|\psi) \geq \log d$, which confirms that MUBs correspond to maximal complementarity in the context category. ◻
:::

# Measurement as Perspective Selection {#sec:measurement}

## The Measurement Formalism

In the Quantum Perspectivism framework, measurement is not a dynamical process that changes the state of a system. It is the *selection of a perspective*---the choice of a morphism in $\mathscr{C}$ along which to restrict the presheaf.

::: {#def:measurement .definition}
**Definition 38** (Measurement as Restriction). A **measurement** of system $S$ in context $C_{\mathrm{meas}}$ from the laboratory context $C_{\mathrm{lab}}$ is the selection of a morphism $f : C_{\mathrm{lab}} \to C_{\mathrm{meas}}$ and the evaluation of the restriction map $$\begin{equation}
S(f) : S(C_{\mathrm{meas}}) \to S(C_{\mathrm{lab}}).
\end{equation}$$ The **outcome** of the measurement is the element $S(f)(\psi_{C_{\mathrm{meas}}}) \in S(C_{\mathrm{lab}})$.
:::

::: {#prop:projection .proposition}
**Proposition 39** (Projection from Restriction). *When $C_{\mathrm{meas}}$ corresponds to the measurement of an observable $\alpha$ with spectral decomposition $\alpha = \sum_\lambda \lambda P_\lambda$, the restriction map $S(f)$ decomposes as $$\begin{equation}
S(f)(\psi) = \sum_\lambda P_\lambda \psi = \psi,
\end{equation}$$ but the restriction to the sub-context corresponding to outcome $\lambda$ yields $$\begin{equation}
S(f_\lambda)(\psi) = P_\lambda \psi / \|P_\lambda \psi\|,
\end{equation}$$ with probability $p(\lambda) = \|P_\lambda \psi\|^2$ given by the Born rule.*
:::

::: proof
*Proof.* The context $C_{\mathrm{meas}}$ for observable $\alpha$ decomposes as a coproduct in $\mathscr{C}$: $$\begin{equation}
C_{\mathrm{meas}} = \coprod_\lambda C_\lambda,
\end{equation}$$ where $C_\lambda$ is the sub-context corresponding to outcome $\lambda$. The morphism $f : C_{\mathrm{lab}} \to C_{\mathrm{meas}}$ factors through one of these sub-contexts: $f = \iota_\lambda \circ f_\lambda$ where $\iota_\lambda : C_\lambda \hookrightarrow C_{\mathrm{meas}}$ is the inclusion and $f_\lambda : C_{\mathrm{lab}} \to C_\lambda$.

The presheaf $S$, being a functor, maps this decomposition to: $$\begin{equation}
S(C_{\mathrm{meas}}) = \bigoplus_\lambda S(C_\lambda),
\end{equation}$$ with $S(\iota_\lambda) : S(C_{\mathrm{meas}}) \to S(C_\lambda)$ being the projection $P_\lambda$. The restriction $S(f_\lambda) = S(\iota_\lambda) \circ S(f)$ gives $P_\lambda \psi$, and normalization yields $P_\lambda \psi / \|P_\lambda \psi\|$.

The probability $p(\lambda) = \|P_\lambda \psi\|^2$ follows from the Born rule, which is itself derived from the Yoneda isomorphism and Gleason's theorem applied to the presheaf [@long2026qp]. ◻
:::

## No Collapse: The Presheaf Remains Unchanged

The crucial point is that *the presheaf $S$ itself does not change* during measurement. Only the perspective changes.

::: {#thm:no-collapse .theorem}
**Theorem 40** (No-Collapse Theorem). *In the Quantum Perspectivism framework:*

1.  *The presheaf $S : \mathscr{C}^{\mathrm{op}}\to \mathbf{Hilb}$ is the complete physical description of the system and does not change during measurement.*

2.  *What changes is the *context*: the observer transitions from accessing $S(C_{\mathrm{meas}})$ to accessing $S(C_\lambda)$ for some $\lambda$.*

3.  *The "post-measurement state" $P_\lambda \psi / \|P_\lambda \psi\|$ is not a new state of $S$ but the same presheaf $S$ viewed from the more refined context $C_\lambda$.*

4.  *The presheaf data at all other contexts $C' \neq C_\lambda$ remains unchanged and accessible via the appropriate morphisms.*
:::

::: proof
*Proof.* (a) By the Yoneda Constraint, $S$ is determined by its relational profile $\mathsf{y}(S)$, which is the totality of morphisms from all probe systems. Measurement selects one morphism $f$ and evaluates $S(f)$, but this act of evaluation does not modify the functor $S$ any more than looking at a mountain from the north modifies the mountain.

\(b\) The observer's transition from $C_{\mathrm{meas}}$ to $C_\lambda$ is a morphism in $\mathscr{C}$---it is a change of vantage point, not a change of the system. The restriction $S(\iota_\lambda) : S(C_{\mathrm{meas}}) \to S(C_\lambda)$ is a structural feature of the presheaf that exists independently of whether any observer accesses it.

\(c\) The "post-measurement state" in the sub-context $C_\lambda$ is $S(\iota_\lambda)(\psi) = P_\lambda \psi$, which is the value of the presheaf at the context $C_\lambda$. It is not ontologically distinct from the "pre-measurement state" $\psi \in S(C_{\mathrm{meas}})$; the two are related by the functor $S$ applied to the morphism $\iota_\lambda$.

\(d\) For any context $C'$ and morphism $g : C' \to C$ (where $C$ is any context), the data $S(g)(\psi_C) = \psi_{C'}$ remains available. The act of restricting along $f$ does not affect the data at $C'$. This is a consequence of the functoriality of $S$: the values of $S$ at different objects of $\mathscr{C}$ are related by the action of $S$ on morphisms but are not causally influenced by "observations" at any particular context. ◻
:::

## Decoherence as Coarse-Graining of Contexts

::: {#def:coarse-grain .definition}
**Definition 41** (Coarse-Graining Functor). Let $\mathscr{C}_{\mathrm{macro}} \hookrightarrow \mathscr{C}$ be the inclusion of a subcategory of macroscopic contexts. The **coarse-graining functor** is the restriction $$\begin{equation}
i^* : \widehat{\mathscr{C}} \to \widehat{\mathscr{C}_{\mathrm{macro}}}, \qquad (i^* S)(C_{\mathrm{macro}}) = S(i(C_{\mathrm{macro}})).
\end{equation}$$
:::

::: {#thm:decoherence .theorem}
**Theorem 42** (Decoherence from Coarse-Graining). *Let $S$ be a system presheaf exhibiting coherence (off-diagonal terms in the density matrix) when viewed from fine-grained contexts in $\mathscr{C}$. The coarse-grained presheaf $i^* S$ exhibits decoherence---the off-diagonal terms vanish---if the inclusion $i : \mathscr{C}_{\mathrm{macro}} \hookrightarrow \mathscr{C}$ fails to preserve the colimits that encode coherence information.*
:::

::: proof
*Proof.* Consider a system in a superposition $\psi = c_1 \ket{1} + c_2 \ket{2}$ relative to a fine-grained context $C_{\mathrm{fine}} \in \mathscr{C}$. The density matrix is $$\begin{equation}
\rho_{\mathrm{fine}} = \begin{pmatrix} |c_1|^2 & c_1 \bar{c}_2 \\ \bar{c}_1 c_2 & |c_2|^2 \end{pmatrix}.
\end{equation}$$

The coherence terms $c_1 \bar{c}_2$ and $\bar{c}_1 c_2$ represent interference between the branches $\ket{1}$ and $\ket{2}$. In the presheaf framework, these terms arise from the existence of morphisms in $\mathscr{C}$ that connect the sub-contexts for outcomes $1$ and $2$.

The macroscopic subcategory $\mathscr{C}_{\mathrm{macro}}$ lacks these connecting morphisms: macroscopic contexts cannot distinguish the phases between $\ket{1}$ and $\ket{2}$. Formally, the colimit that would "glue" the sub-contexts $C_1$ and $C_2$ together (preserving phase information) does not exist in $\mathscr{C}_{\mathrm{macro}}$. Therefore, $$\begin{equation}
(i^* \rho)_{\mathrm{macro}} = \begin{pmatrix} |c_1|^2 & 0 \\ 0 & |c_2|^2 \end{pmatrix},
\end{equation}$$ which is a classical mixture. The off-diagonal terms are not "destroyed"---they are simply invisible from the coarse-grained perspective. ◻
:::

::: remark
*Remark 43* (Decoherence vs. Collapse). Decoherence in the categorical framework is fundamentally different from collapse. Collapse would require the presheaf $S$ to change; decoherence merely reflects the inability of coarse-grained contexts to access fine-grained data. The coherence information is still present in $S$---it is simply not visible from $\mathscr{C}_{\mathrm{macro}}$. This is directly analogous to the partial trace in standard quantum mechanics, but now derived from categorical structure rather than postulated.
:::

## The Measurement Problem Theorem

We now provide the detailed statement and proof of the four-part measurement problem theorem.

::: {#thm:measurement-problem .theorem}
**Theorem 44** (Resolution of the Measurement Problem). *In the Quantum Perspectivism framework, the measurement problem does not arise. Specifically:*

1.  ***No ontological collapse.** The presheaf $S$ is the complete physical reality and is invariant under measurement. There is no need for a projection postulate.*

2.  ***Contextual definiteness.** Each context $C \in \mathscr{C}$ accesses a definite section $S(C)$ of the presheaf. The appearance of definite outcomes is not a dynamical process but a structural feature of how presheaves assign data to contexts.*

3.  ***Stochastic appearance.** The probabilities of measurement outcomes arise from the Yoneda isomorphism: $\mathrm{Nat}(\mathsf{y}(C_\lambda), S) \cong S(C_\lambda)$ identifies the set of natural transformations from the representable presheaf $\mathsf{y}(C_\lambda)$ to $S$ with the data of $S$ at $C_\lambda$. When the measurement context $C_{\mathrm{meas}}$ decomposes as $\coprod_\lambda C_\lambda$, the probability of outcome $\lambda$ is $p(\lambda) = \|P_\lambda \psi\|^2$, forced by Gleason's theorem within the presheaf topos.*

4.  ***Inter-contextual consistency.** The naturality of the presheaf guarantees that outcomes at different contexts are mutually consistent. For any morphisms $f : C' \to C$ and $g : C' \to C''$, the data satisfies $S(g \circ f^{-1})(\psi_C) = \psi_{C''}$ whenever $f$ is invertible, ensuring no contradictions between perspectives.*
:::

::: proof
*Proof.* We prove each part.

**Part (a):** By the Yoneda Constraint (Axiom [1](#ax:yoneda){reference-type="ref" reference="ax:yoneda"}), the system $S$ is completely determined by its presheaf structure. The presheaf is a functor $S : \mathscr{C}^{\mathrm{op}}\to \mathbf{Hilb}$, which is a mathematical object defined independently of any particular evaluation. Evaluating $S$ at a context $C$ (i.e., computing $S(C)$) is a mathematical operation that does not modify the functor, just as evaluating a function $f(x)$ at $x = 3$ does not modify $f$. Therefore, there is no mechanism by which measurement could alter $S$.

**Part (b):** For each context $C$, the fiber $S(C)$ is a Hilbert space containing definite vectors. If $\alpha$ is the observable measured and $\psi_\lambda = P_\lambda \psi / \|P_\lambda \psi\|$ is the projection onto the eigenspace of $\alpha$ with eigenvalue $\lambda$, then $S(C_\lambda)$ contains the vector $\psi_\lambda$. This vector is an eigenstate of $\alpha$ with definite eigenvalue $\lambda$. The definiteness is structural: $C_\lambda$ is, by construction, a context in which $\alpha$ has the definite value $\lambda$.

**Part (c):** The Yoneda isomorphism $\mathrm{Nat}(\mathsf{y}(C_\lambda), S) \cong S(C_\lambda)$ identifies the "ways to probe $S$ from perspective $C_\lambda$" with the data of $S$ at $C_\lambda$. The number of independent probes is $\dim S(C_\lambda)$, and the inner product on $S(C_\lambda)$ determines probabilities. By Gleason's theorem (applicable since $\dim S(C) \geq 3$ for the relevant contexts), the unique probability measure compatible with the inner product structure is the Born rule $p(\lambda) = |\langle \psi_\lambda, \psi \rangle|^2 = \|P_\lambda \psi\|^2$.

**Part (d):** Naturality means that for every morphism $f : C' \to C$, the diagram $$\begin{equation}
\begin{tikzcd}
S(C) \arrow[d, "S(f)"] \\
S(C')
\end{tikzcd}
\end{equation}$$ commutes with all observable evaluations. If $f : C_\lambda \to C_\mu$ is a morphism between sub-contexts, then $S(f)$ maps the outcome at $C_\lambda$ to the corresponding outcome at $C_\mu$ in a consistent manner. The functoriality condition $S(g \circ f) = S(f) \circ S(g)$ ensures that composing context changes preserves consistency, ruling out contradictory outcomes at related contexts. ◻
:::

## Wigner's Friend Scenario

The Wigner's friend thought experiment [@wigner1961] poses a challenge: Wigner's friend measures a system and (in the friend's context) obtains a definite result, while Wigner (in a different context) describes the friend and system as an entangled superposition. Is the state of the system definite or superposed?

::: {#thm:wigner .theorem}
**Theorem 45** (Resolution of Wigner's Friend). *In the Quantum Perspectivism framework, the Wigner's friend scenario has a consistent resolution:*

1.  *The friend's context $C_F$ and Wigner's context $C_W$ are distinct objects of $\mathscr{C}$ with no common refinement that would force agreement on the "state" of the system.*

2.  *From $C_F$, the presheaf assigns a definite outcome: $S(C_F) \ni \psi_\lambda$ for some eigenvalue $\lambda$.*

3.  *From $C_W$, the presheaf assigns a superposition: $S(C_W) \ni \sum_\lambda c_\lambda (\psi_\lambda \otimes \ket{F_\lambda})$, where $\ket{F_\lambda}$ encodes the friend's state correlated with outcome $\lambda$.*

4.  *There is no contradiction because $C_F$ and $C_W$ are complementary contexts: they access different sections of the *same* presheaf $S$, and the presheaf is perfectly consistent in assigning different data to different contexts.*

5.  *Interference experiments by Wigner (acting on the joint system from $C_W$) can in principle reveal the coherence that is invisible from $C_F$, confirming that the presheaf is richer than any single context.*
:::

::: proof
*Proof.* The key is that $C_F$ and $C_W$ are not refinements of each other. The friend's measurement selects a morphism $f_F : C_{\mathrm{lab}} \to C_F$, restricting the presheaf to the friend's perspective. Wigner's description uses a different morphism $f_W : C_{\mathrm{lab}} \to C_W$, which does not factor through $C_F$ (since Wigner treats the friend as a quantum system, not as a classical observer).

Formally:

- $S(C_F)$: The fiber at the friend's context. Here, $S(C_F)$ contains the eigenstates of the measured observable, and the friend accesses one of them.

- $S(C_W)$: The fiber at Wigner's context. Here, $S(C_W) \cong S_{\mathrm{system}} \otimes S_{\mathrm{friend}}$, and the composite state is an entangled superposition.

These are not contradictory descriptions of a single reality but different evaluations of the presheaf at different contexts. The consistency condition is satisfied: there exists a morphism $g : C_W \to C_F$ (Wigner can "ask the friend"), and $S(g)$ maps the entangled state in $S(C_W)$ to the definite state in $S(C_F)$ by performing the appropriate partial trace/projection.

The apparent paradox dissolves because the question "is the state definite or superposed?" is context-dependent: the answer is "definite from $C_F$" and "superposed from $C_W$," and these answers are simultaneously true aspects of the single presheaf $S$. ◻
:::

# Bell's Theorem and Contextuality {#sec:bell}

## Bell's Theorem as a Categorical Structure Theorem

Bell's theorem [@bell1964] demonstrates that no local hidden variable theory can reproduce the predictions of quantum mechanics. In the categorical framework, this becomes a theorem about the non-existence of certain natural transformations.

::: {#thm:bell .theorem}
**Theorem 46** (Categorical Bell Theorem). *Let $S_{12}$ be an entangled presheaf on $\mathscr{C}\times \mathscr{C}$. There exists no natural transformation $$\begin{equation}
\lambda : S_{12} \Rightarrow S_1 \boxtimes S_2
\end{equation}$$ that simultaneously:*

1.  *is a section of the projection $S_1 \boxtimes S_2 \to S_{12}$ (determinism);*

2.  *factors through representable presheaves at each context (locality);*

3.  *preserves the inner product structure (physicality).*
:::

::: proof
*Proof.* Suppose such a $\lambda$ exists. Then for each pair $(C_1, C_2)$, we have a map $\lambda_{(C_1, C_2)} : S_{12}(C_1, C_2) \to S_1(C_1) \otimes S_2(C_2)$ that factors as $\lambda_{C_1} \otimes \lambda_{C_2}$ (by the locality condition). This means every state in $S_{12}(C_1, C_2)$ maps to a product state in $S_1(C_1) \otimes S_2(C_2)$.

But an entangled state $\Psi \in S_{12}(C_1, C_2)$ has Schmidt rank $r > 1$, so $\Psi$ cannot be expressed as a single product vector $\psi_1 \otimes \psi_2$. The map $\lambda_{C_1} \otimes \lambda_{C_2}$ applied to $\Psi$ would produce a product vector, which cannot equal $\Psi$ (since $\Psi$ is not a product vector and $\lambda$ is required to be a section of the projection, hence the identity on the image).

Therefore, no such $\lambda$ exists. The local hidden variable assumption (factorization through representable presheaves at each context independently) is incompatible with entanglement. ◻
:::

## The CHSH Inequality

The CHSH inequality [@chsh1969] provides a quantitative test of Bell's theorem.

::: {#thm:chsh .theorem}
**Theorem 47** (CHSH Inequality and Tsirelson Bound). *Let $A_1, A_2$ be observables on system 1 and $B_1, B_2$ observables on system 2, all with eigenvalues $\pm 1$. Define the CHSH operator $$\begin{equation}
\mathcal{B}= A_1 \otimes B_1 + A_1 \otimes B_2 + A_2 \otimes B_1 - A_2 \otimes B_2.
\end{equation}$$ Then:*

1.  ***Local hidden variable bound:** If a factored natural transformation $\lambda$ as in Theorem [46](#thm:bell){reference-type="ref" reference="thm:bell"} exists, then $|\langle \mathcal{B}\rangle| \leq 2$.*

2.  ***Quantum bound (Tsirelson):** In the presheaf framework, $|\langle \mathcal{B}\rangle| \leq 2\sqrt{2}$.*

3.  ***Saturation:** The bound $2\sqrt{2}$ is achieved by the Bell state $\ket{\Phi^+}$ with suitable choices of $A_i, B_j$.*
:::

::: proof
*Proof.* (i) If $\lambda$ exists, then for each hidden variable value $\mu$, the observables have definite values $a_i(\mu) = \pm 1$ and $b_j(\mu) = \pm 1$. Direct calculation shows $a_1 b_1 + a_1 b_2 + a_2 b_1 - a_2 b_2 = a_1(b_1 + b_2) + a_2(b_1 - b_2)$. Since $b_1, b_2 = \pm 1$, either $b_1 + b_2 = 0$ or $b_1 - b_2 = 0$, so $|a_1(b_1 + b_2) + a_2(b_1 - b_2)| \leq 2$. Averaging over $\mu$ gives $|\langle \mathcal{B}\rangle| \leq 2$.

\(ii\) The operator $\mathcal{B}$ satisfies $\mathcal{B}^2 = 4I - [A_1, A_2] \otimes [B_1, B_2]$. Since $\|[A_i, A_j]\| \leq 2\|A_i\|\|A_j\| = 2$ for $\pm 1$-valued operators, we have $\|\mathcal{B}^2\| \leq 4 + 4 = 8$, giving $\|\mathcal{B}\| \leq 2\sqrt{2}$.

\(iii\) Choose $A_1 = \sigma_z$, $A_2 = \sigma_x$, $B_1 = (\sigma_z + \sigma_x)/\sqrt{2}$, $B_2 = (\sigma_z - \sigma_x)/\sqrt{2}$. Then $\langle \Phi^+ | \mathcal{B}| \Phi^+ \rangle = 2\sqrt{2}$.

The categorical interpretation is that the violation of the CHSH inequality witnesses the non-separability of the presheaf $S_{12}$: the correlations accessible from the product context $(C_1, C_2)$ exceed what any factored presheaf can produce, precisely because $S_{12}$ is an irreducible presheaf on $\mathscr{C}\times \mathscr{C}$. ◻
:::

## The Kochen--Specker Theorem as Non-Existence of Global Sections

::: {#thm:ks .theorem}
**Theorem 48** (Categorical Kochen--Specker). *For $\dim \mathcal{H}\geq 3$, there exists no global section of the presheaf of valuations $\calV : \mathscr{C}^{\mathrm{op}}\to \mathbf{Set}$ defined by $$\begin{equation}
\calV(C) = \{v : \mathcal{O}(C) \to \{0, 1\} \mid v \text{ preserves functional relations}\},
\end{equation}$$ where $\mathcal{O}(C)$ is the set of observables compatible with context $C$. That is, $\varprojlim_C \calV(C) = \emptyset$.*
:::

::: proof
*Proof.* A global section would assign to each projection operator $P$ a value $v(P) \in \{0, 1\}$ such that:

1.  $v(I) = 1$;

2.  for any resolution of identity $\sum_i P_i = I$ by orthogonal projections, $\sum_i v(P_i) = 1$.

This is a non-contextual hidden variable assignment. The Kochen--Specker theorem [@kochen1967] shows that no such assignment exists in $\dim \mathcal{H}\geq 3$ by constructing an explicit finite set of projections for which conditions (i) and (ii) are contradictory.

Categorically, this means the presheaf $\calV$ has no global section: local valuations at individual contexts $C$ exist (each context, being a commutative subalgebra, admits classical valuations), but these local sections cannot be glued into a global section because the compatibility conditions across non-commutative contexts are inconsistent.

This is precisely the statement that $\calV$ is not a *sheaf* with respect to any Grothendieck topology that covers all contexts. The obstruction is cohomological: the first cohomology group $H^1(\mathscr{C}, \calV)$ is non-trivial, encoding the contextuality of quantum mechanics. ◻
:::

::: remark
*Remark 49* (Contextuality as Cohomological Obstruction). The failure of the presheaf $\calV$ to be a sheaf is measured by its sheafification defect. Following Abramsky and Brandenburger [@abramsky2011], contextuality can be characterized as a cohomological obstruction: the existence of non-trivial elements in $H^1(\mathscr{C}, \calV)$ (or higher cohomology groups) quantifies the degree to which local valuations fail to globalize. This connects the categorical framework to the sheaf-cohomological approach to contextuality.
:::

# Quantum Teleportation and Entanglement Swapping {#sec:teleportation}

## Quantum Teleportation as Perspective Transfer

Quantum teleportation [@bbc1993] is the transfer of quantum information using entanglement and classical communication. In the categorical framework, it becomes a *transfer of perspective*.

::: {#def:teleportation .definition}
**Definition 50** (Teleportation Protocol). The quantum teleportation protocol consists of:

1.  **Resource:** An entangled Bell state $\ket{\Phi^+}_{BC}$ shared between parties $B$ (Alice) and $C$ (Bob), represented as a maximally entangled presheaf on $\mathscr{C}_B \times \mathscr{C}_C$.

2.  **Input:** An unknown state $\ket{\psi}_A$ held by Alice, represented as a section of a qubit presheaf $Q_A$.

3.  **Bell measurement:** Alice performs a joint measurement on systems $A$ and $B$ in the Bell basis, corresponding to a morphism $f_{\mathrm{Bell}} : C_{\mathrm{lab}}^A \to C_{\mathrm{Bell}}$ in $\mathscr{C}_A \times \mathscr{C}_B$.

4.  **Classical communication:** Alice communicates her Bell measurement outcome $k \in \{1, 2, 3, 4\}$ to Bob.

5.  **Correction:** Bob applies a unitary $U_k$ (one of $\{I, \sigma_x, \sigma_z, i\sigma_y\}$) to his qubit, corresponding to a natural automorphism of $Q_C$.
:::

::: {#thm:teleportation .theorem}
**Theorem 51** (Teleportation as Presheaf Isomorphism). *The teleportation protocol induces a natural isomorphism between the presheaf data at Alice's input context and the presheaf data at Bob's output context: $$\begin{equation}
Q_C(C_{\mathrm{out}}) \xrightarrow{\sim} Q_A(C_{\mathrm{in}}),
\end{equation}$$ mediated by the entangled presheaf $S_{BC}$ and the Bell measurement.*
:::

::: proof
*Proof.* The initial state of the three-qubit system is $$\begin{equation}
\ket{\Psi_0} = \ket{\psi}_A \otimes \ket{\Phi^+}_{BC} = (\alpha\ket{0}_A + \beta\ket{1}_A) \otimes \frac{1}{\sqrt{2}}(\ket{00}_{BC} + \ket{11}_{BC}).
\end{equation}$$ Expanding in the Bell basis $\{\ket{\Phi^\pm}, \ket{\Psi^\pm}\}$ on the $AB$ subsystem: $$\begin{align}
\ket{\Psi_0} &= \frac{1}{2}\Big[\ket{\Phi^+}_{AB}(\alpha\ket{0}_C + \beta\ket{1}_C) + \ket{\Phi^-}_{AB}(\alpha\ket{0}_C - \beta\ket{1}_C) \nonumber \\
&\quad + \ket{\Psi^+}_{AB}(\alpha\ket{1}_C + \beta\ket{0}_C) + \ket{\Psi^-}_{AB}(-\alpha\ket{1}_C + \beta\ket{0}_C)\Big].
\end{align}$$

Alice's Bell measurement selects one of the four terms. Categorically, this is a restriction of the three-system presheaf $S_{ABC}$ along the Bell measurement morphism $f_{\mathrm{Bell}}$: $$\begin{equation}
S_{ABC}(f_{\mathrm{Bell}}) : S_{ABC}(C_A \times C_B \times C_C) \to S_{ABC}(C_{\mathrm{Bell}} \times C_C).
\end{equation}$$

After Alice obtains outcome $k$ and communicates it, Bob applies $U_k$, which is a natural automorphism $U_k : Q_C \Rightarrow Q_C$. The result is: $$\begin{equation}
U_k(\text{Bob's state after outcome } k) = \alpha\ket{0}_C + \beta\ket{1}_C = \ket{\psi}_C.
\end{equation}$$

The presheaf data $\ket{\psi}$ has been "transferred" from $Q_A(C_{\mathrm{in}})$ to $Q_C(C_{\mathrm{out}})$, but no physical object has moved. What has changed is the *perspective*: the data that was accessible via the context $C_A$ is now accessible via the context $C_C$, mediated by the entangled resource $S_{BC}$ and the Bell measurement.

The no-signaling theorem is preserved because without Alice's classical communication (specifying $k$), Bob's reduced state is the maximally mixed state $I/2$, containing no information about $\ket{\psi}$. Categorically, the reduced presheaf $\mathrm{Tr}_{AB}(S_{ABC})$ at Bob's context is independent of $\ket{\psi}$. ◻
:::

::: remark
*Remark 52* (No-Cloning and Teleportation). Teleportation does not clone the state $\ket{\psi}$. Alice's Bell measurement destroys the coherence of $\ket{\psi}_A$---after measurement, system $A$ is in a Bell state with $B$, not in $\ket{\psi}$. Categorically, the presheaf section at $C_A$ has changed from $\ket{\psi}$ to a component of a Bell state. This is consistent with the no-cloning theorem (Corollary [27](#cor:no-clone){reference-type="ref" reference="cor:no-clone"}).
:::

## Entanglement Swapping

Entanglement swapping is the process by which two particles that have never interacted become entangled, mediated by a Bell measurement on intermediate particles.

::: {#def:ent-swap .definition}
**Definition 53** (Entanglement Swapping Protocol). Given two entangled pairs---$\ket{\Phi^+}_{AB}$ shared between Alice and Bob, and $\ket{\Phi^+}_{CD}$ shared between Bob and Charlie---Bob performs a Bell measurement on his two particles $B$ and $C$. After the measurement, particles $A$ (Alice) and $D$ (Charlie) become entangled.
:::

::: {#thm:ent-swap .theorem}
**Theorem 54** (Entanglement Swapping as Presheaf Composition). *Entanglement swapping is the categorical composition of entangled presheaves via a joint measurement: $$\begin{equation}
S_{AB} \circ_B S_{CD} \xrightarrow{\text{Bell meas.}} S_{AD}.
\end{equation}$$ The resulting presheaf $S_{AD}$ is maximally entangled on $\mathscr{C}_A \times \mathscr{C}_D$.*
:::

::: proof
*Proof.* The initial state of the four-qubit system is $$\begin{equation}
\ket{\Psi_0} = \ket{\Phi^+}_{AB} \otimes \ket{\Phi^+}_{CD} = \frac{1}{2}(\ket{00}_{AB} + \ket{11}_{AB}) \otimes (\ket{00}_{CD} + \ket{11}_{CD}).
\end{equation}$$ Rewriting in the Bell basis for the $BC$ subsystem: $$\begin{align}
\ket{\Psi_0} = \frac{1}{2}\Big[&\ket{\Phi^+}_{BC} \otimes \ket{\Phi^+}_{AD} + \ket{\Phi^-}_{BC} \otimes \ket{\Phi^-}_{AD} \nonumber \\
&+ \ket{\Psi^+}_{BC} \otimes \ket{\Psi^+}_{AD} + \ket{\Psi^-}_{BC} \otimes \ket{\Psi^-}_{AD}\Big].
\end{align}$$

Bob's Bell measurement on $BC$ selects one of the four terms. In each case, $A$ and $D$ are left in a Bell state---a maximally entangled state---despite having never interacted.

Categorically, this is a composition of presheaves. The entangled presheaf $S_{AB}$ correlates contexts in $\mathscr{C}_A$ with contexts in $\mathscr{C}_B$, and $S_{CD}$ correlates $\mathscr{C}_C$ with $\mathscr{C}_D$. Bob's Bell measurement creates a morphism $\mathscr{C}_B \times \mathscr{C}_C \to \mathscr{C}_{\mathrm{Bell}}^{BC}$ that "fuses" the $B$ and $C$ context categories. The composition through this fusion produces a new presheaf on $\mathscr{C}_A \times \mathscr{C}_D$ that is non-separable: $$\begin{equation}
S_{AD} = S_{AB} \circ_{\mathrm{Bell}} S_{CD},
\end{equation}$$ where $\circ_{\mathrm{Bell}}$ denotes composition mediated by the Bell measurement.

The presheaf $S_{AD}$ is maximally entangled because the Schmidt coefficients of the resulting Bell state are equal ($1/\sqrt{2}$). The non-locality of entanglement swapping is not "spooky action at a distance" but the creation of an irreducible joint relational structure through the composition of presheaves. ◻
:::

::: remark
*Remark 55* (Entanglement Swapping and the Yoneda Lemma). The Yoneda Lemma provides the ultimate justification for entanglement swapping: particles $A$ and $D$ become entangled because their joint relational profile (the presheaf $S_{AD}$) is non-separable. The relational profile is determined not by direct interaction but by the composition of morphisms through the intermediary $BC$. This is entirely analogous to how, in pure category theory, the composition $\mathrm{Hom}(A, B) \times \mathrm{Hom}(B, C) \to \mathrm{Hom}(A, C)$ creates direct relationships via composition through an intermediary.
:::

## Quantum Dense Coding

For completeness, we include the categorical treatment of superdense coding, the dual protocol to teleportation.

::: {#prop:dense-coding .proposition}
**Proposition 56** (Superdense Coding as Dual Perspective Transfer). *By sharing a Bell state $\ket{\Phi^+}_{AB}$ and transmitting one qubit, Alice can communicate two classical bits to Bob. Categorically, Alice applies one of four natural automorphisms $\{I, \sigma_x, \sigma_z, i\sigma_y\}$ to her qubit presheaf $Q_A$, transforming $\ket{\Phi^+}$ into one of the four Bell states. Bob's Bell measurement on the joint system $Q_A \boxtimes Q_B$ then determines which automorphism Alice applied. The presheaf on $\mathscr{C}_A \times \mathscr{C}_B$ carries the information of two classical bits via its four orthogonal maximally entangled sections.*
:::

# Haskell Implementation {#sec:computation}

We provide a Haskell implementation that computationally verifies the key categorical structures described in this paper. The implementation models presheaves, product categories, entangled states, Schmidt decomposition, the CHSH inequality, and quantum teleportation.

The implementation consists of the following modules:

- `Main.hs`: Top-level driver that runs all verification tests.

- Core categorical structures: categories, presheaves, product categories.

- Entanglement module: Bell states, Schmidt decomposition, entanglement entropy, monogamy verification.

- Complementarity module: non-commutative contexts, uncertainty relation verification.

- Measurement module: perspective selection, decoherence, CHSH inequality.

- Teleportation module: teleportation protocol, entanglement swapping.

Key type signatures include:

    -- Presheaf on a category C valued in Hilb
    type Presheaf c = c -> HilbertSpace

    -- Composite presheaf on product category
    type CompositePSh c = (c, c) -> HilbertSpace

    -- Entangled state: non-separable element
    data EntangledState = EntangledState
      { schmidtCoeffs :: [Double]
      , schmidtRank   :: Int
      , entropy       :: Double
      }

    -- Bell measurement outcome
    data BellOutcome = PhiPlus | PhiMinus | PsiPlus | PsiMinus

The complete implementation is provided in the accompanying source file `src/entanglement-complementarity-measurement/Main.hs`. Running the code produces verification output confirming:

1.  Bell states have Schmidt rank 2 and maximal entanglement entropy $\log 2$.

2.  The CHSH inequality is violated up to $2\sqrt{2} \approx 2.828$.

3.  Quantum teleportation faithfully transmits state data.

4.  Entanglement swapping produces maximally entangled output states.

5.  The monogamy inequality is satisfied for sample three-qubit states.

6.  Mutually unbiased bases satisfy the uniform overlap condition.

# Discussion and Open Problems {#sec:discussion}

## Summary of Results

We have developed a comprehensive categorical framework in which the three pillars of quantum phenomenology---entanglement, complementarity, and measurement---emerge as structural consequences of the Yoneda Constraint. The key results are:

1.  **Entanglement** is non-separability of presheaves on product categories (Definitions [13](#def:separable){reference-type="ref" reference="def:separable"}--[14](#def:entangled){reference-type="ref" reference="def:entangled"}). The Schmidt decomposition (Theorem [16](#thm:schmidt){reference-type="ref" reference="thm:schmidt"}) is a categorical decomposition, and the monogamy of entanglement (Theorem [26](#thm:monogamy){reference-type="ref" reference="thm:monogamy"}) is a sheaf-like condition.

2.  **Complementarity** arises from non-commutativity of contexts (Theorem [31](#thm:complementarity){reference-type="ref" reference="thm:complementarity"}). The Heisenberg uncertainty relation (Theorem [32](#thm:uncertainty){reference-type="ref" reference="thm:uncertainty"}) is forced by the non-existence of common refinements, and mutually unbiased bases (Theorem [35](#thm:mub){reference-type="ref" reference="thm:mub"}) correspond to maximal complementarity.

3.  **Measurement** is perspective selection (Definition [38](#def:measurement){reference-type="ref" reference="def:measurement"}). There is no collapse (Theorem [40](#thm:no-collapse){reference-type="ref" reference="thm:no-collapse"}), decoherence arises from coarse-graining (Theorem [42](#thm:decoherence){reference-type="ref" reference="thm:decoherence"}), and the measurement problem dissolves (Theorem [44](#thm:measurement-problem){reference-type="ref" reference="thm:measurement-problem"}).

4.  **Bell's theorem** (Theorem [46](#thm:bell){reference-type="ref" reference="thm:bell"}) and the **Kochen--Specker theorem** (Theorem [48](#thm:ks){reference-type="ref" reference="thm:ks"}) are categorical structure theorems about the non-existence of certain natural transformations and global sections, respectively.

5.  **Quantum teleportation** (Theorem [51](#thm:teleportation){reference-type="ref" reference="thm:teleportation"}) and **entanglement swapping** (Theorem [54](#thm:ent-swap){reference-type="ref" reference="thm:ent-swap"}) are categorical compositions of presheaves via Bell measurements.

## Relation to Prior Work

The topos-theoretic approach to quantum mechanics initiated by Isham and Butterfield [@isham1997; @butterfield1998] and developed by Döring and Isham [@doering2008] shares our emphasis on presheaves and contextuality. Our contribution is to unify entanglement, complementarity, and measurement under a single categorical umbrella, deriving all three from the Yoneda Constraint.

The categorical quantum mechanics of Abramsky and Coecke [@abramsky2004] works within compact closed categories and provides string diagrammatic tools for quantum protocols. Our framework is complementary: we derive the categorical structures from the Yoneda Constraint, while CQM takes them as given and develops their compositional calculus. The integration of these two approaches---using our framework to justify the structures and CQM to compute with them---is a promising direction.

The sheaf-cohomological approach to contextuality by Abramsky and Brandenburger [@abramsky2011] is directly connected to our Kochen--Specker analysis (Theorem [48](#thm:ks){reference-type="ref" reference="thm:ks"}). Our contribution is to embed this within the broader Quantum Perspectivism framework, showing that contextuality is one manifestation of the general principle that presheaves encode more than any single context can access.

## Open Problems

**Higher categorical structure.** The framework presented here uses ordinary (1-)categories. Higher categorical generalizations---using 2-categories, $\infty$-categories, or $(\infty,1)$-topoi---may reveal additional structure, particularly for the treatment of gauge symmetries and topological quantum field theories.

**Continuous variable systems.** Our treatment has focused primarily on finite-dimensional systems. Extending to infinite-dimensional Hilbert spaces (continuous variable quantum mechanics) requires care with the categorical constructions, particularly the treatment of unbounded operators and the nuclear spectral theorem.

**Quantitative contextuality measures.** While we have identified contextuality as a cohomological obstruction (Remark following Theorem [48](#thm:ks){reference-type="ref" reference="thm:ks"}), developing quantitative measures of contextuality within the presheaf framework---and connecting them to operational advantages in quantum computation---is an important open problem.

**Relativistic entanglement.** Extending the categorical treatment of entanglement to relativistic settings, where the context category $\mathscr{C}$ includes Lorentzian causal structure, would connect this work to algebraic quantum field theory and provide insights into the black hole information paradox.

**Experimental predictions.** A key question is whether the Quantum Perspectivism framework makes predictions that differ from standard quantum mechanics. Potential avenues include: novel constraints on multi-party entanglement from presheaf cohomology, predictions for the quantum-to-classical transition based on the structure of $\mathscr{C}_{\mathrm{macro}}$, and constraints on quantum gravity from the requirement that $\mathscr{C}$ be self-consistent.

# Conclusion {#sec:conclusion}

We have shown that entanglement, complementarity, and measurement---the three defining phenomena of quantum mechanics---are not independent features requiring separate explanations but manifestations of a single categorical principle: the Yoneda Constraint. Entanglement is the non-separability of presheaves on product categories, reflecting the existence of irreducibly joint relational structure. Complementarity is the non-commutativity of context morphisms, reflecting the impossibility of simultaneously refining certain pairs of observational perspectives. Measurement is the selection of a perspective, reflecting the evaluation of a presheaf at a particular context.

The framework dissolves the measurement problem (there is no collapse, only perspective selection), explains Bell inequality violations (entangled presheaves exceed the correlations possible for factored presheaves), derives the uncertainty principle from category structure (non-existence of common refinements), and provides natural categorical formulations of quantum information protocols (teleportation as perspective transfer, entanglement swapping as presheaf composition).

The deepest lesson is that quantum mechanics is not mysterious if we take seriously the Yoneda Lemma's message: objects are constituted by their relationships. A composite system has relationships that transcend its parts (entanglement), some relationships cannot coexist (complementarity), and accessing a particular relationship is a matter of choosing a vantage point (measurement). Quantum mechanics is the physics of relational structure, and the Yoneda Lemma is its constitution.

------------------------------------------------------------------------

**Acknowledgments.** The author thanks the YonedaAI Research Collective for ongoing collaboration and intellectual support, and acknowledges the foundational contributions of Saunders Mac Lane, Alexander Grothendieck, and Nobuo Yoneda.

**GrokRxiv DOI:** `10.48550/GrokRxiv.2026.02.entanglement-complementarity-measurement`

::: thebibliography
99

N. Yoneda, "On the homology theory of modules," *J. Fac. Sci. Univ. Tokyo Sect. I*, vol. 7, pp. 193--227, 1954.

S. Mac Lane, *Categories for the Working Mathematician*, 2nd ed., Springer, 1998.

E. Riehl, *Category Theory in Context*, Dover Publications, 2016.

E. Schrödinger, "Discussion of probability relations between separated systems," *Math. Proc. Cambridge Philos. Soc.*, vol. 31, pp. 555--563, 1935.

N. Bohr, "The quantum postulate and the recent development of atomic theory," *Nature*, vol. 121, pp. 580--590, 1928.

W. Heisenberg, "Über den anschaulichen Inhalt der quantentheoretischen Kinematik und Mechanik," *Z. Phys.*, vol. 43, pp. 172--198, 1927.

J. S. Bell, "On the Einstein Podolsky Rosen paradox," *Physics Physique Fizika*, vol. 1, pp. 195--200, 1964.

J. S. Bell, "Against 'measurement'," *Phys. World*, vol. 3, pp. 33--41, 1990.

M. Long, "Quantum perspectivism as the foundation of physics: The Yoneda Constraint and the relational structure of reality," *GrokRxiv*, 2026.

V. Coffman, J. Kundu, and W. K. Wootters, "Distributed entanglement," *Phys. Rev. A*, vol. 61, 052306, 2000.

J. F. Clauser, M. A. Horne, A. Shimony, and R. A. Holt, "Proposed experiment to test local hidden-variable theories," *Phys. Rev. Lett.*, vol. 23, pp. 880--884, 1969.

S. Kochen and E. P. Specker, "The problem of hidden variables in quantum mechanics," *J. Math. Mech.*, vol. 17, pp. 59--87, 1967.

C. H. Bennett, G. Brassard, C. Crépeau, R. Jozsa, A. Peres, and W. K. Wootters, "Teleporting an unknown quantum state via dual classical and Einstein-Podolsky-Rosen channels," *Phys. Rev. Lett.*, vol. 70, pp. 1895--1899, 1993.

E. P. Wigner, "Remarks on the mind-body question," in *The Scientist Speculates*, I. J. Good, ed., pp. 284--302, Heinemann, 1961.

H. Maassen and J. B. M. Uffink, "Generalized entropic uncertainty relations," *Phys. Rev. Lett.*, vol. 60, pp. 1103--1106, 1988.

C. J. Isham, "Topos theory and consistent histories: The internal logic of the set of all consistent sets," *Int. J. Theor. Phys.*, vol. 36, pp. 785--814, 1997.

J. Butterfield and C. J. Isham, "A topos perspective on the Kochen--Specker theorem: I. Quantum states as generalized valuations," *Int. J. Theor. Phys.*, vol. 37, pp. 2669--2733, 1998.

A. Döring and C. J. Isham, "A topos foundation for theories of physics," *J. Math. Phys.*, vol. 49, 053515, 2008.

S. Abramsky and B. Coecke, "A categorical semantics of quantum protocols," in *Proc. 19th Annual IEEE Symposium on Logic in Computer Science*, pp. 415--425, 2004.

S. Abramsky and A. Brandenburger, "The sheaf-theoretic structure of non-locality and contextuality," *New J. Phys.*, vol. 13, 113036, 2011.

A. M. Gleason, "Measures on the closed subspaces of a Hilbert space," *J. Math. Mech.*, vol. 6, pp. 885--893, 1957.

B. S. Cirel'son (Tsirelson), "Quantum generalizations of Bell's inequality," *Lett. Math. Phys.*, vol. 4, pp. 93--100, 1980.

M. A. Nielsen and I. L. Chuang, *Quantum Computation and Quantum Information*, Cambridge University Press, 2000.

D. M. Greenberger, M. A. Horne, and A. Zeilinger, "Going beyond Bell's theorem," in *Bell's Theorem, Quantum Theory, and Conceptions of the Universe*, M. Kafatos, ed., pp. 69--72, Kluwer, 1989.

W. K. Wootters, "Entanglement of formation of an arbitrary state of two qubits," *Phys. Rev. Lett.*, vol. 80, pp. 2245--2248, 1998.

S. L. Braunstein and A. Mann, "Measurement of the Bell operator and quantum teleportation," *Phys. Rev. A*, vol. 51, pp. R1727--R1730, 1995.

M. Żukowski, A. Zeilinger, M. A. Horne, and A. K. Ekert, "Event-ready-detectors Bell experiment via entanglement swapping," *Phys. Rev. Lett.*, vol. 71, pp. 4287--4290, 1993.

D. Frauchiger and R. Renner, "Quantum theory cannot consistently describe the use of itself," *Nat. Commun.*, vol. 9, 3711, 2018.

Č. Brukner, "A no-go theorem for observer-independent facts," *Entropy*, vol. 20, 350, 2018.

P. T. Johnstone, *Sketches of an Elephant: A Topos Theory Compendium*, Oxford University Press, 2002.

A. Grothendieck, "Sur quelques points d'algèbre homologique," *Tôhoku Math. J.*, vol. 9, pp. 119--221, 1957.

G. Birkhoff and J. von Neumann, "The logic of quantum mechanics," *Ann. of Math.*, vol. 37, pp. 823--843, 1936.
:::
