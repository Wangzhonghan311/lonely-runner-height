# An exponential height bound for the lonely runner conjecture

Zhonghan Wang · [ORCID](https://orcid.org/0009-0005-0318-3804) · Preprint v1.0.0 · 25 December 2026

[Paper](lonely-runner-height.pdf) · [LaTeX source](main.tex) · [Zenodo](https://doi.org/10.5281/zenodo.25623755) · [Hexagon v1](https://hexagonmath.org/2612.07685v1) · [Research page](https://wangzhonghan311.github.io/research/lonely-runner-height/)

## Result

For a set of k distinct positive integer speeds, we bound the largest speed divided by their greatest common divisor by exp(Ck) whenever the maximum simultaneous distance from the integers is at most 1/(k+1) and the lonely runner conjecture holds at all smaller counts. The same absolute constant works under two local hypotheses on proper sublists and rational planes through the speed vector. In particular the bound applies to every primitive counterexample at the first failing count and also covers equality. The proof first locates a strict majority of the speeds in a progression of bounded rank and subexponential side lengths after a common dilation. A second argument transfers a probability measure from the space of generators to the original orbit. Its period can be kept exponentially bounded even when the denominators of the individual forms have a much larger common multiple.

The constant C is absolute. The proof gives no practical numerical cutoff for enumeration. It leaves the lonely runner conjecture open and requires no numerical certificate.

## Building the paper

The single source file includes the bibliography. Run `tectonic main.tex` to produce `main.pdf`. The published PDF is named `lonely-runner-height.pdf`. Check the repository files with `sha256sum -c SHA256SUMS`. File checks verify integrity only.

## Author contribution and use of AI

Zhonghan Wang directed the research, set the objectives and verification criteria, and checked the entire argument and results. The author has read and understands the paper and takes responsibility for it. OpenAI Codex assisted with mathematical derivations, proof checks and literature verification, and drafted most of the text.

Gemini reviewed an earlier draft. A separate Gemini Neon session in Antigravity independently reviewed the revised mathematical manuscript.

## License

© 2026 Zhonghan Wang. The paper and LaTeX source are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
