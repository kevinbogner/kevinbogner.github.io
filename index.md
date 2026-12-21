---
layout: homepage
---

<img class="photo" src="/assets/img/avatar.jpeg" width="496" height="508" alt="">

# Kevin Bogner

PhD student at [COSIC](https://www.esat.kuleuven.be/cosic/), KU Leuven<br>
Supervised by Bart Preneel and Dave Singelée<br>
kevin.bogner (at) kuleuven.be

[Google Scholar](https://scholar.google.com/citations?user=TJJCukcAAAAJ&hl=en) ·
[GitHub](https://github.com/kevinbogner) ·
[LinkedIn](https://www.linkedin.com/in/kevinbogner/) ·
[X](https://x.com/kevin_bogner)
{: .profiles}

## Research

I work on quantum and information-theoretic cryptography. I study how much communication, randomness and entanglement these three tasks need.

<div class="cds" markdown="1">

**Conditional disclosure of secrets (CDS).** Alice and Bob share random bits. Each sends one message to a referee who knows their inputs *x* and *y*. If the inputs satisfy a rule *f*, such as <span class="nowrap">*x* = *y*</span>, the referee learns Alice’s secret. Otherwise, the messages reveal nothing about the secret.

<img class="figure" src="/assets/img/cds.svg" width="264" height="170" alt="Alice and Bob share random bits. The referee knows both inputs and uses the two messages to recover the secret when f(x, y) = 1.">

</div>

**Quantum CDS.** Alice and Bob can share entanglement and send quantum messages. The secret can be a bit or a qubit.

***f*-routing.** Alice and Bob exchange messages simultaneously. The rule *f* decides which of them must recover Alice’s qubit. This task models attacks on quantum position verification.

## Selected papers

### Square-root lower bounds for classical and quantum conditional disclosure of secrets and *f*-routing

We prove robust polynomial lower bounds on the shared randomness and entanglement. Before, the best robust bounds were logarithmic.

<span class="topics">Dec 2026 <span class="tag">CDS</span> <span class="tag">quantum CDS</span> <span class="tag">*f*-routing</span></span>
<span>[Hexagon](https://hexagonmath.org/2612.02818) ·
[Lean](https://github.com/kevinbogner/sqrt-CDS) ·
[Prove2Me](https://prove2.me/missions/Square-root_lower_bounds_for_classical_and_quantum_conditional_disclosure_of_secrets_and_%24f%24-routing)</span>
{: .paper-links}

### Perfect classical conditional disclosure of secrets with polynomial communication and shared randomness

We give a protocol with polynomial cost for every function *f*. Before, the best upper bound was quasi-polynomial.

<span class="topics">Dec 2026 <span class="tag">CDS</span></span>
<span>[Hexagon](https://hexagonmath.org/2612.01087) ·
[Lean](https://github.com/kevinbogner/polynomial-CDS) ·
[Prove2Me](https://prove2.me/theorems/662ede07-bc6b-5b10-ba8b-d4e8d9fb9474)</span>
{: .paper-links}

### Linear entanglement suffices for *f*-routing

For every function *f* on *n*-bit inputs, <span class="nowrap">2*n* + 2</span> shared EPR pairs are enough to route the qubit. Before, the best upper bound was subexponential. Our total cost is higher, because Alice sends an exponentially long message.

<span class="topics">Nov 2026 <span class="tag">*f*-routing</span></span>
<span>[arXiv](https://arxiv.org/abs/2611.30947) ·
[Lean](https://github.com/kevinbogner/linear-routing-lean)</span>
{: .paper-links}

### Robust logarithmic entanglement lower bound for *f*-routing

For some functions *f*, the shared entanglement must grow with *n*, even if we allow small errors. Before, such bounds only held if Alice or Bob made no errors.

<span class="topics">Aug 2026 <span class="tag">*f*-routing</span></span>
<span>[arXiv](https://arxiv.org/abs/2608.05775) ·
[Lean](https://github.com/kevinbogner/f-routing-lean)</span>
{: .paper-links}

## Teaching and service

- Teaching assistant, [Discrete Mathematics and Algorithms](https://onderwijsaanbod.kuleuven.be/syllabi/v/e/H0R05A), KU Leuven, 2026
- Artifact evaluation committee, [NDSS 2026](https://secartifacts.github.io/ndss2026/organizers) and [NDSS 2027](https://secartifacts.github.io/ndss2027/organizers)
- Subreviewer, [Eurocrypt 2027](https://eurocrypt.iacr.org/2027/)
