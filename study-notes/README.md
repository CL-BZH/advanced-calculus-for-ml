# Study notes

Companion notes written while reading the book. They go over a point more
slowly than the book does, often starting from a question that came up on
a first reading. They are not part of the book: the CI build ignores this
directory, and if a note and the book disagree, the book is the reference.

Each note is a self-contained LaTeX file, committed with its PDF so it can
be read on GitHub. To rebuild a note:

```sh
cd study-notes
pdflatex extended-borel-sigma-algebra.tex
pdflatex extended-borel-sigma-algebra.tex
```

| Note | Goes with | Topic |
|---|---|---|
| [Extended Borel σ-algebra](extended-borel-sigma-algebra.pdf) ([source](extended-borel-sigma-algebra.tex)) | Ch. 16, theorem on limits of measurable functions; Appendix B, preimages and images | The σ-algebra on [−∞, ∞]: why it is one, which set carries the σ-algebra (final vs. initial), and why the rays (a, ∞] generate it |
