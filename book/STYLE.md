# Style guide

The book's visual and pedagogical conventions, shared with the companion
book *Notes on Machine Learning*, and those of the Essentials. All definitions are in
`preamble/style.tex`; chapters use only the environments listed here and
define no boxes of their own.

## Structure of a chapter

```latex
\begin{notechapter}
\chapter{Title}
\label{ch:slug}
\chaptersubtitle{One-line subtitle}

\begin{chapterintro}
  One paragraph of motivation from machine learning, then "You will learn"
  + itemize of goals.
  \prerequisites{chapters or topics the reader needs}
\end{chapterintro}

\section{...}   % explanation, definitions, results with proofs, examples

\begin{chaptersummary} itemize of the key results \end{chaptersummary}

\section*{Exercises}
\addcontentsline{toc}{section}{Exercises}
\begin{exercise} ... \hint{...} \end{exercise}
\end{notechapter}
```

Every exercise has a label `slug:exr:N` and ends with
`\solutionlink{slug:exr:N}`. Its solution goes in `backmatter/solutions.tex`,
in the section of its chapter, introduced by `\solution{slug:exr:N}` (which
links back to the statement).

Labels are prefixed with the chapter slug: `slug:sec:...`, `slug:thm:...`,
`slug:eq:...`, `slug:fig:...`. Cross-references use `\cref`.

## Structure of a chapter of the Essentials

One file per chapter of the book (and Appendix A) in `book/essentials/`,
opened by `\esschapter{chapter label}{title}{what to retain, in a few
sentences}`, in one column. The boxes (defined in
`preamble/essentials.tex`) take the stars and the label of the book result
they restate: `\begin{essthm}[stars]{Title}{label}`. `essdef`, `essthm`,
`essex`, `essproof` (the idea of a proof worth knowing) and
`essmethod[stars]{what it does}` (numbered `steps`) are followed by one
`esspitfall` and one `essexercises` box per chapter. `\bk{label}` cites a
result of the book, `\exr{label}` an exercise. Rules:

- Every box is readable on its own, in full sentences: it states its
  setting and all its hypotheses, also in a proof box. The book reference in
  the corner is a pointer, never a prerequisite.
- A box is not packed: one statement per box, one idea per paragraph, each
  step of a proof in a paragraph of its own, conditions as a list, the main
  formula displayed. A box is not cut by a page break.
- A definition box only defines; a result it needs is cited with `\bk`
  or given its own box.
- A proof box follows the book's proof, cut into `\emph{Step k.}` when
  it is longer.
- A pitfall gives the counterexample itself, taken from the book or its
  solutions; an exercise line says what the exercise shows.
- Stars: 3 core (at most about a quarter of the boxes), 2 working knowledge, 1 recognize, 0 reference. They are
  proposed from how often a result is cited later in the book, then
  checked against the share of standard textbooks of the same level,
  English and French, that treat it (`math-series/tools/standard_terms.py
  advanced_calculus`). The machine-learning results (backpropagation,
  natural gradient, KKT, projected gradient descent, Lie derivative) are
  absent from that corpus and keep the stars the book's use gives them.
- Nothing that is not in the book or its solutions.

## Environments

| Environment | Use | Look |
|---|---|---|
| `theorem`, `proposition`, `lemma`, `corollary` | results that are proved | blue left bar |
| `definition`, `assumption` | definitions | green left bar |
| `example` | worked examples with numbers | orange left bar |
| `example*` | unnumbered worked example or counterexample with a title, added without renumbering; cited by title and page | orange left bar |
| `remark` | side comments | unboxed |
| `intuition` | what a definition or a result says, in words | blue box titled "In words" |
| `keyidea` | the one thing to remember from a section | purple titled box |
| `pitfall` | common mistakes and misreadings | red titled box |
| `mlthread` | where the mathematics shows up in machine learning | teal titled box |
| `chapterintro`, `chaptersummary` | chapter frame | shaded / grey box |
| `exercise` (+ `\hint`, `\solutionlink{label}`) | exercises, numbered per chapter | plain |

Boxes take an optional title: `\begin{pitfall}[Zero counts]`.

## Notation

| Symbol | Macro | Meaning |
|---|---|---|
| $\mathcal A$, $\mathcal B$ | `\Aff`, `\Bff` | affine spaces (sets of points) |
| $V$, $W$ | | their directions (vector spaces of displacements) |
| $a, b, c, o$ | | points; $o$ is an origin |
| $u, v, w$ | | vectors |
| $a + v$, $b - a$ | | point plus vector; the vector from $a$ to $b$ |
| $x$, $\omega$, $\beta$, $\gamma$ | | coordinate arrays of $a$, $w$, $f(o)$, $g$ |
| $\vec f$ | `\lin{f}` | linear part of an affine map $f$ |
| $(3, 2)$ versus $\begin{bsmallmatrix}3\\2\end{bsmallmatrix}$ | | a tuple (vector or point of $\R^n$): round brackets and commas; a matrix: square brackets, no commas. A vector has a column, it is not one; a tuple is never transposed; a column of numbers appears only as $[v]$ or in a product of matrices |
| $[v]$, $[\phi]$, $[A]$ | | column of components of a vector, row of components of a covector, matrix of a map, in bases named in words |
| $P$ | | change of basis matrix, for a second basis $\tilde e$: $\tilde e_j = \sum_i P_{ij} e_i$, so $[v]_{\tilde e} = P^{-1}[v]_e$ and $[\phi]_{\tilde e} = [\phi]_e P$ |
| $V^*$, $e^*$ | | dual space, whose elements are covectors; dual basis $(e_1^*,\dots,e_n^*)$ of $e$ |
| $A^\top$ | `\dual{A}` | **dual operator** $W^*\to V^*$ (no inner product) |
| $A^*$ | `\adj{A}` | **adjoint** $W\to V$ (needs inner products) |
| $A^*\omega$, $F^*\omega$ | | **pull-back** of a form (Part V); the star applied to a form is never the adjoint |
| $\mathrm d f(a)$, $Df(a)$ | `\dd f(a)` | differential at $a$ (a covector if $f$ is scalar) |
| $\nabla f(a)$ | | gradient: the vector representing $\mathrm d f(a)$ for an inner product |
| $x_\star$, $a_\star$, $f_\star$ | `x_\star` | a distinguished point (minimizer, fixed point, zero) and a value attached to it; the star is always an index |
| $\|\cdot\|_*$ | `\norm\cdot_*` | dual norm |
| $R_V$ | | Riesz map $V\to V^*$ of an inner product |
| $(n_+, n_-)$, $n_0$ | | signature of a quadratic form: numbers of positive and of negative squares; number of zero squares |
| $L$, $m$ | | constants of smoothness and of strong convexity: $m\|h\|^2\le D^2f(a)(h,h)\le L\|h\|^2$; $L$ is also a loss as a function of the parameters |
| $\eta$, $\kappa(\eta)$ | | step size; Lipschitz constant of one gradient step. $\kappa < 1$ is the constant of a contraction |
| $\operatorname{cond}S$ | | condition number (never $\kappa$) |
| $H$, $\gamma$ | | Hessian matrix; column $[\mathrm d f(a)]^\top$ of the partial derivatives |
| $s(a)$, $N(a) = a + s(a)$ | | Newton step, Newton map |
| $N$, $n$ | | number of data or of layers; dimension of the space |
| $\lambda$, $\mu_j$ | | multipliers of equality and of inequality constraints; $\mu$, $\nu$ are otherwise measures ($\nu$ is a second norm in Chapter 4) |
| $M$, $G$ | | Gram matrix of the inner product: $M$ in Parts I and II, $G$ from Chapter 12 on, where $M$ is a manifold |
| $(\rho, \theta)$, $(r, \theta)$ | | polar coordinates: the first up to Chapter 12, the second from Chapter 13 on |
| $\varepsilon$, $\epsilon$ | `\varepsilon`, `\epsilon` | a small positive number; signs $\pm1$, errors of an iteration |
| $\mathcal L_\lambda$, $f_\star(s)$ | | Lagrangian at fixed multipliers; optimal value for the level $s$ of the constraint |
| $\Gamma$ | | antisymmetric matrices ($\Omega$ is an open set or a sample space) |
| $\rho_0$, $Q_x$ | | carrier of an exponential family; conditional law of $y$ given $x$ |
| $P_\star$, $p_\star$ | | law of the data and its density |
| $g_\sigma$ | | density of the centred Gaussian law with standard deviation $\sigma$ |
| $\operatorname{Alt}$ | | sum over the permutations with their signs, without the factor $1/k!$ |
| $\chi$, $\beta$, $b$ | | smooth step, smooth bump, sum of bumps (Chapters 20, 21, 24) |
| $\mathcal N$, $\mathcal E$ | | nodes and edges of a graph |
| $\varphi_t$ | | flow of a vector field (Chapter 26); $\varphi$ is otherwise a chart |

The transpose symbol is reserved for the dual operator and for the
transpose of a matrix; the upper star on an operator is reserved for the
adjoint. In an
orthonormal basis the two have the same matrix, and the text says so each
time it uses the fact. Many references write $A^*$ (or $A'$, $A^t$,
${}^t\!A$) for the dual operator: when a result is taken from another
source, it is restated in the book's notation, and Chapter 2 gives the
translation table.

## Writing

- Clarity before elegance: every step of a proof or computation is
  written out, including the ones a specialist would skip; a reader should
  never have to guess a detail. When a short, elegant argument and a
  longer, explicit one are both available, use the explicit one (the
  short one may follow, as a remark). Rigour is never traded for brevity
  or for readability: the explicit argument is a complete proof.
- The page is not packed: short paragraphs, one idea each; a new step, a new
  case or a new line of argument starts a new paragraph; a formula that
  carries the argument is displayed. The space between paragraphs is set in
  the preamble; no `\medskip` by hand. A longer page count is no reason to
  shorten a text.
- A prime denotes a derivative only; a second object gets another letter, an
  index or a tilde.
- Conventions on words and signs (positive, increasing, minimizer, $\log$,
  the index $\star$) are those of the paragraph "Words and signs" of the
  preface.
- A part of a result is cited with a tie: `\cref{slug:thm:name}~(2)`. The
  differential in an integral is upright, after a thin space: `\,\dd t`.
- "if and only if" is written out; "endpoint" is one word; spelling with
  -ize, British otherwise (neighbourhood, colour, centre).
- The parts of a statement are numbered (1), (2), (3), as they are cited.
- A proof separated from its theorem by an example or a figure says whose
  proof it is: `\begin{proof}[Proof of \cref{...}]`.
- Explain before formalizing: motivation, then definition, then result and
  proof, then a worked example with numbers.
- A definition only defines. When a definition relies on a fact (the
  defined object is a measure, a quantity does not depend on a choice),
  the fact is stated and proved separately.
- A result that is stated is proved; a result that is only quoted is
  attributed to a reference.
- After a definition or a proof, say in words what it means (`intuition`).
- Three distinctions are never blurred: points and vectors; differential
  and gradient; dual operator and adjoint.
- Two tests are applied to formulas and algorithms: the origin test
  (Chapter 1) and the basis test (Chapter 2).
- One notation, one meaning: a symbol is not reused for a second object
  in the same chapter (the constant of strong convexity is $m$, because
  $\mu$ is a multiplier or a measure).
- An unnumbered box, example or titled paragraph that later text cites
  gets a title and `\pagelabel{slug:box:name}` (`slug:exs:name` for an
  `example*`, `slug:par:name` for a `\paragraph`); it is cited as
  "``Title'' (p.~`\pageref{...}`)", never by its position ("the pitfall
  above", "the remark after Definition ...").
- Prose over bullet lists; lists only for genuinely parallel items.
- Figures are drawn in TikZ/pgfplots wherever a picture helps; data for
  plots are computed, not sketched by hand, when they are meant to be read
  quantitatively.
- A figure or table sits on the page of the text that uses it. A float
  is written right after the paragraph or box that cites it, as
  `\begin{figure}[ht]`, or `\begin{figure}[H]` (package `float`) when
  it must not move. `\Needspace{<n>\baselineskip}` (package
  `needspace`) before the citing paragraph, box or heading starts a new
  page when less than that height is left, so that text and figure stay
  together; `<n>` is the height of the text plus that of the figure. It
  goes between paragraphs, never inside a box. When the citing sentence
  is inside a long box or a list (a `pitfall`, an `example`, an item),
  where a float cannot go, the picture is set inside the box, right
  after that sentence, in a `keeptogether` environment (never split between
  two pages) or a `minipage`, with `\captionof{figure}{...}`;
  there the soft form `\needspace{...}` before the paragraph or item is
  only a hint to the box's own page breaking. Chapters define no
  placement macros of their own and use no raw `\penalty`/`\vskip`
  breaks. A later mention of a figure that may fall on another page
  gives the page: "(Fig. 8.3, p. 138)". After a change that moves text,
  the pages are checked again (figure and first citation on the same
  page, no page more than about a third empty except at the end of a
  chapter).
- LaTeX sources are wrapped at 80 columns.

## Notebooks

Each chapter has a companion notebook `notebooks/NN-slug.ipynb` (PyTorch,
CPU only, a few seconds to run) that checks the chapter's numerical claims
with assertions. Notebooks are committed with their outputs. The chapter
refers to its notebook with `\notebook{NN-slug.ipynb}`.
