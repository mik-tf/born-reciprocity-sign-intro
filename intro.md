---
title: 'Does the sign of Born''s reciprocity constant matter? `\\[1.2ex]\large\itshape`{=latex} An introduction to The sign of Born''s reciprocity constant and the Howe dual of the Lorentz group'
description: "An introduction, no equations needed, to a paper that reads Born's reciprocity constant as the determinant of one matrix and sorts the symmetry algebra by the sign of that determinant. This version is a correction: what is new is tied to named searches, the zero case is known as a limit, a standard fact is no longer presented as new, and the energy rule leaves out two cases; no result changes."
author: "Michaël Perreault"
date: "2026-12-04"
format: "article"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "Does the sign of Born's reciprocity constant matter?"
---

DOI of this text: [doi:10.5281/zenodo.24619303](https://doi.org/10.5281/zenodo.24619303)

This is an introductory text to the research paper *The sign of Born's reciprocity constant and the Howe dual of the Lorentz group* [Per26], by the same author. The paper has the proofs. This note has the idea. No equations are needed to follow it. It makes no claim the paper does not make, and it says which claims are derived, which are only computed, and which are known from earlier work.

One caution comes first. **The mathematics here is classical.** Every tool is classical, and most are decades old. What we offer as new, judged by our searches of arXiv and INSPIRE to 28 November 2026 (the paper gives their number and start dates), is a narrow thing: placing Born's constant as the determinant of one matrix in a known dual pair, which is also the norm of Born's unit in the complex, dual or split-complex numbers, and sorting the symmetry algebra by the sign of that determinant, plus a short list of consequences. Kisil has the link between those three number systems and the three kinds of $2\times2$ matrix [Kis13], though not Born's constant. Even the matrix is not wholly new: two-time physics (Bars and co-workers) already uses a Born-type matrix of this kind [BDA98], and Low's symmetry group of Born's reciprocity is the overlap of the symplectic and orthogonal groups of phase space, with Born's invariant as its central circle [Low97, Low06]. The three kinds of energy described below are not new: Born's operator turns out to be the generator studied by de Alfaro, Fubini and Furlan in 1976 [DFF76], and their results carry over. A damped oscillator gives an example of all three signs. Bateman's pair of damped and amplified oscillators has an operator of Born's form inside it, with a constant in the place of $1/b^2$, and the sign of that constant separates its underdamped, critical and overdamped regimes. Beau found that split without Born's constant [Bea26], and Blasone and Jizba had already separated the damping from the oscillation in the underdamped case [BJ04]. Some of those consequences hold only inside stated assumptions, and the text says where.

# Correction (v1.0.2) {#correction}

Version 1.0.1 judged what is new by what we knew and had read. This version names the searches instead (arXiv and INSPIRE, to 28 November 2026), and limits to those searches the sentences that spoke of everyone who has worked with $b$. Version 1.0.1 also said that no paper asks what happens when $1/b^2$ is zero. That was wrong: zero appears in earlier work as a limit, with $b$ sent to infinity, and this version says so. It also follows the paper's version 1.0.2. The lack of a lowest state that looks the same to every moving observer, in the four-dimensional model, is no longer presented as new: it is a case of a standard fact. The statement about the textbook positive-energy rule now says that it leaves out two special cases, which the paper names. The Use of AI line now covers December as well. No result of the paper changes, and nothing else in the text changed.

# Three constants, and a fourth

Physics runs on a few constants. The speed of light $c$ is the top speed. Planck's constant $\hbar$ is the smallest quantum of action. Newton's constant $G$ sets the strength of gravity. In 1938 Max Born proposed adding a fourth, a constant $b$ that caps a **force**, or, in a different guise, an **acceleration** [Bor38]. Just as nothing travels faster than $c$, nothing would be pushed harder than $b$.

Born had a reason from symmetry. In quantum theory, position and momentum play almost the same part. Swap them, $x \to p$ and $p \to -x$, and the equations hardly change. Born asked that the swap be an exact symmetry of the laws. That is **reciprocity**. The swap cannot be written without a scale, because a position and a momentum have different units, and the constant $b$ is that scale.

# A silent choice

Do the swap twice. You get back to where you started, with the signs reversed. That is like multiplying a number by $i$ twice, which gives $-1$. With the constant $b$ in place, doing the swap twice multiplies by $-1/b^2$.

Every treatment of $b$ that our searches found takes $1/b^2$ to be **positive**. This is natural, since $b$ is a real number and the square of a real number is positive. But it is a choice. None of those papers asks what happens if the number $1/b^2$ is negative, and where zero appears in them, it is only as a limit, with $b$ sent to infinity. The question of the paper is simple. Does the sign of $1/b^2$ matter?

# The knob

The picture to hold is one we know from school. Take the formula

$$x^2 - k\,t^2.$$

The letter $k$ is a knob. At one setting, the points where the formula equals one form a **circle**. At the middle setting, they form **two parallel lines**. At the third setting, they form a **hyperbola**. These are the three number planes, complex, dual and split-complex, and they are the geometries of rotation, of Galileo, and of Einstein [Yag79, Kis13]. Klein described this family in 1871 [Kle71], and Yaglom wrote the standard book on it [Yag79]. A beginner text, *Spacetime from the least mathematics*, tells that story step by step.

The claim of the paper is that the sign of $1/b^2$ is **another knob of the same kind**. Born's swap is a small rotation-like move, and its double is $-1/b^2$ times the identity. When $1/b^2$ is positive, the move behaves like a rotation, like the circle. When it is zero, it behaves like the sliding of Galileo. When it is negative, it behaves like a boost, like the hyperbola. So the three signs of $1/b^2$ are the circle, the parabola-like middle case and the hyperbola, in a new place, and the same three classes de Alfaro, Fubini and Furlan found for conformal time generators [DFF76]. The three planes themselves are not new, and a Born-type element of this kind is already in two-time physics [BDA98]. What is new is reading Born's constant as the determinant of this element, sorting the symmetry algebra by its sign, and a few further results.

# One matrix

Here is the central fact of the paper, and it is **derived**, with a computer check.

Born's swap can be written as a $2$ by $2$ matrix with four entries and one parameter: $1/b^2$. Call the parameter $\kappa$. The paper reads Born's unit as this matrix. The determinant of the matrix is $\kappa$, and that number alone fixes its type: a **rotation type** for $\kappa > 0$, a **sliding type** for $\kappa = 0$, a **boost type** for $\kappa < 0$. Mathematicians call the three types elliptic, parabolic and hyperbolic, the same words as for the circle, the parabola and the hyperbola.

This small matrix lives in a well-known structure called a **dual pair**, discovered by Roger Howe. Picture two groups that sit side by side, each one the complete set of things that commute with the other. One of them is the group of Lorentz transformations, the symmetries of spacetime. The other is the group of $2$ by $2$ matrices of determinant one, where Born's swap lives. The consequence is that the whole **menu** of worlds, which earlier work had built piece by piece (for a nonzero $\kappa$ the two nondegenerate types are classical pairs of subalgebras, listed by Berger [Ber57]), is read from the type of this single matrix.

The menu has nine entries. There are three settings for the sign of $\kappa$ and three for the signature of the space itself, which is like Euclid's, like Einstein's, or a degenerate one in between. Each world has a symmetry algebra with sixteen pieces. The matrix reading is proved for the six worlds in which the space is not degenerate, and the paper puts the three degenerate ones in an appendix, because there the statement fails: the algebra is a smaller limit algebra, and no longer everything that commutes with the matrix. The three signs of $\kappa$ give three families.

- **Positive.** The symmetries are the unitary groups, the groups of quantum theory itself.
- **Zero.** The symmetries are a limit of the other two, in which $b$ is sent to infinity. This is the ordinary world, with no cap on force.
- **Negative.** The symmetries are the groups of all invertible real matrices.

![One formula, three knob settings, and the matching three types of Born's matrix. The circle goes with positive $\kappa$, two lines with zero, the hyperbola with negative.](figures/born_fig1_knob.png){width=85%}

One surprise comes out of the computation, and the paper marks it as a remark. At negative $\kappa$ the difference between a Euclidean space and an Einstein space disappears. Both give the same group of invertible matrices. The paper proves it, and the result is very likely known to experts.

# Where the sign shows up

If the sign were only a matter of taste, the question would be dull. It is not, in two places.

**Clocks and forces.** A body that is pushed by a steady force $F$ would see its clock tick at a different rate, by the factor $\sqrt{1-\kappa F^2}$. This is **computed** from a known formula with the sign left free. For positive $\kappa$ the clock slows, and the force cannot pass $b$. For zero $\kappa$ nothing happens. For negative $\kappa$ the clock speeds up, and no cap on the force appears. If $b$ is the maximum force that general relativity suggests, $c^4/4G$, the effect is at most about $10^{-30}$ for the most energetic cosmic rays seen, and far smaller in the lab. No measurement can tell the signs apart today. Whether Born's $b$ and the general-relativity bound are the same object is not settled by this work.

**The lowest energy.** Born's own energy-like operator mixes position and momentum squared, and its type is the type of the matrix. The paper looks at it on one family of states: those that are Lorentz-covariant and have a lowest weight. **That choice is an assumption, not something derived**, and nothing in the dynamics forces it. On those states, for positive $\kappa$ the operator behaves like a harmonic oscillator, with separate levels and a lowest one. For zero $\kappa$ its energies fill the half line from zero, with no lowest level that can be reached. For negative $\kappa$ the energies run over the whole line, upward and downward, and there is no floor. This is the answer to the question in the title, inside that assumption: only the positive setting, the usual one, gives a lowest energy. These three behaviours are known: they are the three classes of the generators of de Alfaro, Fubini and Furlan [DFF76], and the paper shows that Born's operator is one of them. The paper gives its own proofs of them, from classical results on the $2$ by $2$ matrices, and some of the facts it rests on are quoted and not re-proved.

# What is not there

The paper also proves doors closed.

- In one explicit model, the four-dimensional Fock model of the paper, no lowest state exists that looks the same to every moving observer. The only candidate does not have finite total probability. This is not a new result: it is a case of the standard fact that no state with finite total probability is unchanged by a boost, which the paper proves in a few lines and labels as standard.
- The usual textbook rule that energy must be positive does not see the sign of $\kappa$. With no quantum scale at all, and apart from two special cases the paper names, it picks out the zero setting and is blind to the difference between the other two.
- The extra terms that one might add to the commutation rules of position with position do not appear, with one exception: a two-dimensional space at $\kappa = 0$. The paper proves this, and the exception shows that the argument is sharp.

# What was checked and how

The central fact, that Born's symmetry algebra is exactly everything that commutes with the matrix, is proved by hand in the paper and was also checked by computer, in all signs, for spaces of one to four dimensions. The clock rates were computed by computer algebra. The statements about the lowest energy were proved by hand, and the explicit four-dimensional model was checked by computer algebra on every operator identity of low degree. The proofs that use the theory of infinite-dimensional representations are not checked by a computer.

# What this note does not do

It does not prove anything. It does not say that nature has $\kappa > 0$, or that a maximum force exists. It makes no prediction that anyone can test. Close earlier works did the pieces: the symmetry group of Born's reciprocity [Low97, Low06], a Born-type matrix in the same dual pair, in two-time physics [BDA98, Pav09], the three signs of a related unit [HS99, OS02], the three kinds of energy, as generators of conformal quantum mechanics [DFF76, Arz20], the positive-norm construction with a fixed sign [GJML07], and the theory of lowest-energy representations [Nee09]. The nearest is the work of Freidel, Leigh and Minic [FLM15], whose geometry already holds all three types side by side for one value of the scale. In our searches of arXiv and INSPIRE (the paper gives their number and start dates), we found none that states Born's constant as the determinant of that matrix, sorts the algebra by its sign, or lets Born's constant take either sign (Low keeps $b$ real and lets only $b\to\infty$). We claim a placement, an elementary lemma, not a classification. A referee in those fields could fairly say that all statements are known or immediate, and that the paper connects two literatures and adds a physical reading. We agree.

# Where to go next

- The paper itself [Per26], with the proofs and the scripts.
- Born's proposal [Bor38] and the symmetry group built from it [Low06].
- The three planes, in the book of Yaglom [Yag79].

# Use of AI {-}

Claude (Anthropic) was used in November and December 2026, under the author's direction, for drafting, figures and checks.

# Read the research paper {-}

```{=latex}
\raggedright
```

The full paper, with the proofs, is *The sign of Born's reciprocity constant and the Howe dual of the Lorentz group*, by Michaël Perreault.

DOI: [doi:10.5281/zenodo.24618048](https://doi.org/10.5281/zenodo.24618048)

# References {-}

[Arz20] M. Arzano, *Conformal quantum mechanics of causal diamonds*, J. High Energy Phys. 05 (2020) 072, [doi:10.1007/JHEP05(2020)072](https://doi.org/10.1007/JHEP05%282020%29072), [arXiv:2002.01836](https://arxiv.org/abs/2002.01836).

[BDA98] I. Bars, C. Deliduman and O. Andreev, *Gauged duality, conformal symmetry, and spacetime with two times*, Phys. Rev. D 58 (1998) 066004, [doi:10.1103/PhysRevD.58.066004](https://doi.org/10.1103/PhysRevD.58.066004), [arXiv:hep-th/9803188](https://arxiv.org/abs/hep-th/9803188).

[Bea26] M. Beau, *Split-quaternionic structure and canonical quantization of the Bateman dual oscillator*, preprint (2026), [arXiv:2607.16516](https://arxiv.org/abs/2607.16516).

[Ber57] M. Berger, *Les espaces symétriques noncompacts*, Ann. Sci. École Norm. Sup. (3) 74 (1957) 85-177, [doi:10.24033/asens.1054](https://doi.org/10.24033/asens.1054).

[BJ04] M. Blasone and P. Jizba, *Bateman's dual system revisited: quantization, geometric phase and relation with the ground-state energy of the linear harmonic oscillator*, Ann. Physics 312 (2004) 354-397, [doi:10.1016/j.aop.2004.01.008](https://doi.org/10.1016/j.aop.2004.01.008), [arXiv:quant-ph/0102128](https://arxiv.org/abs/quant-ph/0102128).

[Bor38] M. Born, *A suggestion for unifying quantum theory and relativity*, Proc. R. Soc. Lond. A 165 (1938) 291-303, [doi:10.1098/rspa.1938.0060](https://doi.org/10.1098/rspa.1938.0060).

[DFF76] V. de Alfaro, S. Fubini and G. Furlan, *Conformal invariance in quantum mechanics*, Nuovo Cimento A 34 (1976) 569-612, [doi:10.1007/BF02785666](https://doi.org/10.1007/BF02785666).

[FLM15] L. Freidel, R. G. Leigh and D. Minic, *Metastring theory and modular space-time*, 2015, [arXiv:1502.08005](https://arxiv.org/abs/1502.08005).

[GJML07] J. Govaerts, P. D. Jarvis, S. O. Morgan and S. G. Low, *World-line quantisation of a reciprocally invariant system*, 2007, [arXiv:0706.3736](https://arxiv.org/abs/0706.3736).


[HS99] F. J. Herranz and M. Santander, *The families of orthogonal, unitary and quaternionic unitary Cayley-Klein algebras and their central extensions*, 1999, [arXiv:math-ph/9907021](https://arxiv.org/abs/math-ph/9907021).

[Kis13] V. V. Kisil, *Induced representations and hypercomplex numbers*, Adv. Appl. Clifford Algebras 23 (2013) 417-440, [doi:10.1007/s00006-012-0373-1](https://doi.org/10.1007/s00006-012-0373-1), [arXiv:0909.4464](https://arxiv.org/abs/0909.4464).

[Kle71] F. Klein, *Ueber die sogenannte Nicht-Euklidische Geometrie*, Math. Ann. 4 (1871) 573, [doi:10.1007/BF02100583](https://doi.org/10.1007/BF02100583).

[Low97] S. G. Low, *Canonically relativistic quantum mechanics: representations of the unitary semidirect Heisenberg group, $U(1,3)\otimes_sH(1,3)$*, J. Math. Phys. 38 (1997) 2197, [doi:10.1063/1.531968](https://doi.org/10.1063/1.531968), [arXiv:physics/9703008](https://arxiv.org/abs/physics/9703008).

[Low06] S. G. Low, *Reciprocal relativity of noninertial frames and the quaplectic group*, Found. Phys. 36 (2006) 1036, [arXiv:math-ph/0506031](https://arxiv.org/abs/math-ph/0506031).

[Nee09] K.-H. Neeb, *Semibounded representations and invariant cones in infinite dimensional Lie algebras*, 2009, [arXiv:0911.4412](https://arxiv.org/abs/0911.4412).

[OS02] R. Ortega and M. Santander, *Trigonometry of 'complex Hermitian' type homogeneous symmetric spaces*, J. Phys. A 35 (2002) 7877, [arXiv:math-ph/0112030](https://arxiv.org/abs/math-ph/0112030).

[Pav09] M. Pavšič, *Beyond the relativistic point particle: a reciprocally invariant system and its generalisation*, Phys. Lett. B 680 (2009) 526, [doi:10.1016/j.physletb.2009.09.020](https://doi.org/10.1016/j.physletb.2009.09.020), [arXiv:0907.2773](https://arxiv.org/abs/0907.2773).

[Per26] M. Perreault, *The sign of Born's reciprocity constant and the Howe dual of the Lorentz group*, 2026, Zenodo. [doi:10.5281/zenodo.24618048](https://doi.org/10.5281/zenodo.24618048).

[Yag79] I. M. Yaglom, *A Simple Non-Euclidean Geometry and Its Physical Basis*, Springer, 1979, [doi:10.1007/978-1-4612-6135-3](https://doi.org/10.1007/978-1-4612-6135-3).

```{=latex}
\par\ifdim\dimexpr\pagegoal-\pagetotal\relax<15\baselineskip\ifdim\pagetotal>0pt\newpage\fi\fi
```
