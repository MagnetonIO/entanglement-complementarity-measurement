# Entanglement, Complementarity, and Measurement as Categorical Phenomena

**[quant-ph]** | GrokRxiv:2026.02 | Peer Reviewed

Part of the **Quantum Perspectivism** paper series by the [YonedaAI Research Collective](https://yonedaai.com).

## Abstract

This paper provides a categorical account of three central phenomena in quantum mechanics — entanglement, complementarity, and measurement — within the framework of Quantum Perspectivism. Entanglement is characterized as the non-separability of presheaves on product categories: a composite system is entangled precisely when its relational profile over joint contexts cannot be decomposed into independent profiles over the constituent subsystems. Complementarity arises naturally from the non-commutativity of context morphisms, reflecting the fact that certain pairs of observational perspectives cannot be jointly instantiated. Most significantly, measurement is reconceptualized as perspective selection rather than wave-function collapse. On this account, a measurement does not cause an abrupt, discontinuous change in the physical state; rather, it restricts the relational profile of a system to a particular context, yielding a definite outcome without invoking any additional dynamical postulate beyond the Yoneda Constraint.

## Repository Structure

```
papers/          # LaTeX source + compiled PDF
reviews/         # Gemini peer review
sources/         # Source section from parent paper
src/entanglement-complementarity-measurement/  # Haskell formalization
images/          # Cover image
posts/           # Social media post
docs/            # GitHub Pages landing
```

## Building

### Paper
```bash
cd papers && pdflatex -interaction=nonstopmode entanglement-complementarity-measurement.tex && pdflatex -interaction=nonstopmode entanglement-complementarity-measurement.tex
```

### Haskell Code
```bash
cd src/entanglement-complementarity-measurement && ghc -o main Main.hs && ./main
```

## Series

This paper is part of **Series 2 — Quantum Perspectivism**, expanding each section of *Quantum Perspectivism as the Foundation of Physics: The Yoneda Constraint and the Relational Structure of Reality* into a standalone research paper.

- Section 4: Entanglement, Complementarity, and Measurement
- Parent project: [MagnetonIO/yoneda-ai](https://github.com/MagnetonIO/yoneda-ai)
- Full site: [yonedaai.com](https://yonedaai.com)

## Author

**Matthew Long**
The YonedaAI Collaboration · YonedaAI Research Collective
Chicago, IL
matthew@yonedaai.com · [yonedaai.com](https://yonedaai.com)

## License

All rights reserved. For academic use and citation, please contact the author.
