<p align="center"><a href="README.md">🇧🇷 Português</a> · <b>🇺🇸 English</b> · <a href="README.es.md">🇪🇸 Español</a></p>

# Topic 6: NP-Complete Problems and Approximations

[![CI Unit Tests](https://github.com/KairoHenrique/Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos/actions/workflows/tests.yml/badge.svg)](https://github.com/KairoHenrique/Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos/actions)
[![Unit Tests](https://img.shields.io/badge/Testes-101%20passando-success.svg)](https://github.com/KairoHenrique/Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos/actions)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Academic repository containing the theoretical, formal, analytical, and experimental development of **Topic 6: NP-Complete Problems and Approximation Algorithms**, based on Chapters 34 and 35 of *Introduction to Algorithms* (Cormen et al.).

- **Institution:** Federal Center for Technological Education of Minas Gerais (CEFET-MG)  
- **Department:** Department of Computing and Mechanics (DECOM-DV)  
- **Course:** Advanced Algorithm Design and Analysis Strategies  
- **Professor:** Prof. Dr. Michel Pires da Silva  
- **Authors:** Kairo Henrique Ferreira Martins, Igor Moreira Lopes, Jade Giulia Januaria de Souza, Heitor Henrique Zonho, and Maria Eduarda Alves Barbosa  

---

## Overview and Theoretical Motivation

The core objective of this work is to investigate the limits of efficient computability and the practical strategies for dealing with the computational intractability inherent to NP-Complete and NP-Hard problems.

### 1. The Motivating Problem: The Wall of Combinatorial Explosion
> *"Why can no supercomputer in the world find the optimal delivery route for just 100 cities?"*

In the Traveling Salesperson Problem (TSP), the number of possible routes is given by:
$$\frac{(n-1)!}{2} \implies \text{For } n = 100: \quad \frac{99!}{2} \approx 4.66 \times 10^{155} \text{ routes.}$$

For a sense of scale: there are approximately $10^{80}$ atoms in the entire observable universe. If every atom were a supercomputer computing 1 billion routes per second since the Big Bang ($13.8$ billion years), it would not have checked even a microscopic fraction of that number of routes.

### 2. The Fundamental Asymmetry of NP and Polynomial Verifiers
While *finding* an optimal solution to an NP-Hard problem requires sweeping an exponential or factorial search space, *verifying* the validity of a proposed solution (certificate/witness) can be done deterministically and ultra-fast in polynomial time. This project implements and demonstrates that asymmetry in practice: validating a certificate takes microseconds, whereas finding one can take eons.

### 3. The Real-World Connection: Drug Screening (*Molecular Docking*)
Intractability is not a mere mathematical abstraction: in medicine and the pharmaceutical industry, simulating the optimal geometric conformation in which a drug (ligand) binds to a receptor protein (*Molecular Docking*) involves multiple continuous torsion angles. For a molecule with just 10 rotatable bonds discretized into $30^\circ$ steps, the conformational space reaches:
$$12^{10} \approx 6.19 \times 10^{10} \text{ conformations!}$$
This makes exact algorithms infeasible within clinically viable timeframes, requiring approximation algorithms with mathematical guarantees and stochastic metaheuristics (*Simulated Annealing*).

---

## Implemented Modules and Algorithms

### 1. Exact Algorithms
* **Vertex Cover:**
  * *Enumerative Brute Force:* Tests subsets in increasing order of cardinality — $\mathcal{O}(2^n \cdot |E|)$ time, $\mathcal{O}(n)$ space.
  * *Branch-and-Bound with Pruning:* Branches on an uncovered edge while discarding unpromising branches — $\mathcal{O}(2^k \cdot |E|)$, where $k \le n$ is the size of the optimal cover.
* **Traveling Salesperson Problem (TSP):**
  * *Permutational Brute Force:* Enumerates all possible Hamiltonian cycles — $\Theta((n-1)! \cdot n)$ time, $\mathcal{O}(n)$ space.
  * *Held-Karp (Dynamic Programming with Bitmask):* Solves recursively via memoization of subsets of visited cities — $\Theta(n^2 2^n)$ time, $\Theta(n 2^n)$ auxiliary space.

### 2. Polynomial Certificate Verifiers (NP)
* **Vertex Cover Verifier:** Takes graph $G$, bound $k$, and set $C \subseteq V$. Checks whether $|C| \le k$ and whether every edge $(u, v) \in E$ has $u \in C \lor v \in C$ in strictly linear time $\mathcal{O}(|V| + |E|)$.
* **TSP Verifier:** Takes distance matrix $D$, bound $L$, and cycle $P$. Checks whether $P$ is a valid permutation and whether $\sum D \le L$ in $\mathcal{O}(n)$ time.

### 3. Approximation Algorithms (Cormen Chapter 35)
* **APPROX-VERTEX-COVER (Ch. 35.1):** Polynomial 2-approximation in linear time $\mathcal{O}(|V| + |E|)$ based on constructing a maximal matching of edges.
* **APPROX-TSP-TOUR (Ch. 35.2):** 2-approximation for metric TSP with the triangle inequality in $\Theta(V^2)$ time, combining a Minimum Spanning Tree (Prim's Algorithm) and a preorder traversal with direct shortcuts.
* **GREEDY-SET-COVER (Ch. 35.3):** Greedy heuristic for set cover with a harmonic theoretical guarantee $H(d) = \sum_{i=1}^d \frac{1}{i} \le \ln(d) + 1$, where $d = \max |S|$.

### 4. Metaheuristics and Docking Case Study
* **Simulated Annealing:** Stochastic optimizer with geometric cooling ($T_{k+1} = \alpha T_k$) and the Metropolis acceptance criterion to explore rugged energy landscapes and escape local optima.

---

## Consolidated Complexity Table

| Module / Algorithm | Paradigm | Time (Worst Case) | Time (Best/Average) | Auxiliary Space | Guarantee / Note |
|---|---|---|---|---|---|
| **Vertex Cover (Brute Force)** | Subset Enumeration | $\mathcal{O}(2^n \cdot \|E\|)$ | $\Omega(\|E\|)$ | $\mathcal{O}(n)$ | Exact optimal solution; infeasible for $n > 25$ |
| **Vertex Cover (Branch-and-Bound)** | Backtracking with Pruning | $\mathcal{O}(2^k \cdot \|E\|)$ | $\mathcal{O}(\|E\|)$ | $\mathcal{O}(n)$ | $k \le n$ is the optimal cover size |
| **TSP (Brute Force)** | Route Permutation | $\Theta((n-1)! \cdot n)$ | $\Theta((n-1)! \cdot n)$ | $\mathcal{O}(n)$ | Infeasible for $n > 10$ |
| **TSP (Held-Karp)** | Dynamic Programming | $\Theta(n^2 2^n)$ | $\Theta(n^2 2^n)$ | $\Theta(n 2^n)$ | Feasible up to $n \approx 20$; RAM barrier for $n > 25$ |
| **Vertex Cover Verifier** | Polynomial Certificate | $\mathcal{O}(\|V\| + \|E\|)$ | $\mathcal{O}(\|V\| + \|E\|)$ | $\mathcal{O}(\|V\|)$ | Linear deterministic verification in NP |
| **TSP Verifier** | Polynomial Certificate | $\mathcal{O}(n)$ | $\mathcal{O}(n)$ | $\mathcal{O}(n)$ | Linear deterministic verification in NP |
| **APPROX-VERTEX-COVER** | Maximal Matching | $\mathcal{O}(\|V\| + \|E\|)$ | $\mathcal{O}(\|V\| + \|E\|)$ | $\mathcal{O}(\|V\|)$ | Proven 2-approximation ($\rho = 2$) |
| **APPROX-TSP-TOUR** | Prim (MST) + Preorder | $\Theta(V^2)$ | $\Theta(V^2)$ | $\Theta(V)$ | 2-approximation on Metric TSP ($\rho = 2$) |
| **GREEDY-SET-COVER** | Greedy Heuristic | $\mathcal{O}(\|X\| \cdot \|\mathcal{F}\| \cdot \min)$ | $\mathcal{O}(\|X\| \cdot \|\mathcal{F}\|)$ | $\mathcal{O}(\|X\|)$ | Harmonic $H(d)$-approximation |
| **Simulated Annealing** | Stochastic Metaheuristic | $\mathcal{O}(N \cdot m)$ | $\mathcal{O}(N \cdot m)$ | $\mathcal{O}(m)$ | $N$ iterations, $m$ rotational degrees of freedom |

---

## The Exponential Wall: Theory vs. Empirical Results

### 1. Theoretical Projection (1 GHz Processor = $10^9$ operations per second)

| $n$ | TSP Brute Force: $(n-1)!/2$ | Held-Karp: $n^2 2^n$ | Vertex Cover: $2^n$ |
|:---:|:---:|:---:|:---:|
| **5** | $0.01\ \mu\text{s}$ | $0.8\ \mu\text{s}$ | $0.03\ \mu\text{s}$ |
| **10** | $181.4\ \mu\text{s}$ | $102.4\ \mu\text{s}$ | $1.0\ \mu\text{s}$ |
| **15** | **$43.6\ \text{s}$** | $7.4\ \text{ms}$ | $32.8\ \mu\text{s}$ |
| **20** | **$1.9\ \text{years}$** | $419.4\ \text{ms}$ | $1.0\ \text{ms}$ |
| **25** | **$9.8\ \text{million years}$** | **$21.0\ \text{s}$** | $33.6\ \text{ms}$ |
| **50** | $9.6 \times 10^{36}\ \text{billion years}$ | **$89.3\ \text{years}$** | **$13.0\ \text{days}$** |
| **100** | $\gg 10^{130}\ \text{billion years}$ | $4.0 \times 10^8\ \text{billion years}$ | $4.0 \times 10^4\ \text{billion years}$ |

*(Estimated age of the observable Universe: $\approx 13.8$ billion years).*

### 2. Actual Results Measured in the Project
* **TSP ($n = 10$ cities):** Held-Karp solves in **$5.41\ \text{ms}$**, while Brute Force takes **$886.89\ \text{ms}$** (**Held-Karp is 163× faster**).
* **TSP ($n = 11$ cities):** Brute Force freezes the terminal (> 10 s); Held-Karp solves in **$9.18\ \text{ms}$**.
* **Polynomial Verifiers:** The optimal 12-city route was successfully verified in just **$26.3\ \mu\text{s}$**.
* **Empirical Approximation Ratios:**
  * *Vertex Cover:* Average ratio between **1.42 and 1.70** (always below the theoretical bound of 2.0).
  * *Euclidean TSP:* Average ratio between **1.08 and 1.20** (actual cost only 8% to 20% above the optimum).
  * *Set Cover:* Average ratio between **1.00 and 1.06** (nearly identical to the optimal solution, well below the $H(d) \approx 2.75$ bound).

---

## File Structure

```text
.
├── .github/
│   └── workflows/
│       └── tests.yml                      # Continuous Integration (CI) workflow
├── src/
│   ├── exact/
│   │   ├── vertex_cover.py                # Vertex Cover: Brute Force and Branch-and-Bound
│   │   └── tsp.py                         # TSP: Brute Force and Held-Karp Dynamic Programming
│   ├── approximation/
│   │   ├── vertex_cover.py                # APPROX-VERTEX-COVER (polynomial 2-approximation)
│   │   ├── tsp.py                         # APPROX-TSP-TOUR (metric 2-approximation via Prim)
│   │   └── set_cover.py                   # GREEDY-SET-COVER (harmonic H(d)-approximation)
│   ├── metaheuristics/
│   │   └── simulated_annealing.py         # Simulated Annealing applied to Molecular Docking
│   ├── verification/
│   │   └── verifier.py                    # Polynomial Certificate Verifiers (O(|V|+|E|) and O(n))
│   └── generators/
│       └── instances.py                   # Deterministic-seed generators (reproducibility)
├── tests/
│   ├── test_generators.py                 # Reproducibility and triangle inequality tests
│   ├── test_vertex_cover.py               # Vertex Cover tests on classic graphs
│   ├── test_tsp.py                        # Brute Force vs. Held-Karp equivalence tests
│   ├── test_verifier.py                   # Validation of valid and invalid certificates
│   ├── test_approx_vertex_cover.py        # Validation of the factor-2 approximation
│   ├── test_approx_tsp.py                 # Validation of Prim, preorder, and factor 2 in TSP
│   ├── test_greedy_set_cover.py           # Validation of full coverage and factor H(d)
│   └── test_simulated_annealing.py        # Molecular conformation and convergence tests
├── benchmarks/
│   ├── benchmark_exact.py                 # Progressive measurement of exact algorithms
│   ├── demo_combinatorial_explosion.py   # Live demonstration script for the seminar
│   ├── plot_combinatorial_explosion.py    # Combinatorial explosion chart generation
│   ├── benchmark_approximation.py         # Empirical ratio vs. theoretical factor evaluation
│   ├── benchmark_simulated_annealing.py   # Annealing performance and energy curves
│   ├── tune_simulated_annealing.py        # Systematic hyperparameter tuning
│   ├── analyze_simulated_annealing_tuning.py # Statistical analysis of experiments
│   ├── results/                           # Raw data in CSV format
│   └── plots/                             # High-resolution plots
├── relatorio/
│   ├── artigo.tex                         # Scientific paper in LaTeX (IEEEtran standard)
│   ├── referencias.bib                    # BibTeX bibliography database
│   └── artigo.pdf                         # Compiled PDF of the technical-scientific paper
├── docs/
│   ├── pratica.pdf                        # Assignment specification
│   ├── estudo_de_caso_docking.md          # Detailed Molecular Docking modeling
│   └── ajuste_parametros_simulated_annealing.md # Annealing parameter tuning protocol
├── pyproject.toml                         # Python tool configuration (pytest)
├── requirements.txt                       # Project dependencies
└── README.md
```

---

## Installation and Execution

### 1. Clone the Repository
```bash
git clone https://github.com/KairoHenrique/Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos.git
cd Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos
```

### 2. Set Up the Virtual Environment
- **Windows (PowerShell):**
  ```powershell
  python -m venv venv
  .\venv\Scripts\Activate.ps1
  ```
- **Linux / macOS:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  ```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## Automated Tests (101 Tests)

Code integrity and mathematical correctness of the algorithms are validated by **101 unit tests**:

```bash
pytest -v
```

---

## Running Experiments and Demonstrations

### 1. Live Interactive Demonstration (Seminar)
Terminal demonstration comparing the real execution time of Held-Karp against Brute Force and running the polynomial verifiers:
```bash
python benchmarks/demo_combinatorial_explosion.py
```

### 2. Exact Algorithms and Combinatorial Explosion Benchmarks
```bash
python benchmarks/benchmark_exact.py
python benchmarks/plot_combinatorial_explosion.py
```
*Generates the plots `benchmarks/plots/benchmark_tsp.png`, `benchmarks/plots/benchmark_vertex_cover.png`, and `benchmarks/plots/explosao_combinatoria_demonstracao.png`.*

### 3. Approximation Algorithm Benchmarks
```bash
python benchmarks/benchmark_approximation.py
```
*Generates the comparison chart `benchmarks/plots/approximation_ratio.png` and tables in `benchmarks/results/`.*

### 4. Metaheuristic Benchmarks (Molecular Docking)
```bash
python benchmarks/benchmark_simulated_annealing.py
python benchmarks/tune_simulated_annealing.py
```
*Generates energy convergence plots and runtime distributions in `benchmarks/plots/`.*

---

## Technical-Scientific Paper (LaTeX IEEEtran)

The technical-scientific report is configured in the IEEE standard (`IEEEtran`), available in [`relatorio/`](relatorio/):

```bash
cd relatorio
pdflatex artigo.tex
bibtex artigo
pdflatex artigo.tex
pdflatex artigo.tex
```
