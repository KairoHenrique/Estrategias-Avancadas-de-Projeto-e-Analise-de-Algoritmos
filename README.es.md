<p align="center"><a href="README.md">🇧🇷 Português</a> · <a href="README.en.md">🇺🇸 English</a> · <b>🇪🇸 Español</b></p>

# Tema 6: Problemas NP-Completos y Aproximaciones

[![CI Pruebas Unitarias](https://github.com/KairoHenrique/Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos/actions/workflows/tests.yml/badge.svg)](https://github.com/KairoHenrique/Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos/actions)
[![Pruebas Unitarias](https://img.shields.io/badge/Testes-101%20passando-success.svg)](https://github.com/KairoHenrique/Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos/actions)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue.svg)](https://www.python.org/)
[![Licencia: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Repositorio académico que contiene el desarrollo teórico, formal, analítico y experimental del **Tema 6: Problemas NP-Completos y Algoritmos de Aproximación**, fundamentado en los Capítulos 34 y 35 del libro *Introducción a los Algoritmos* (Cormen et al.).

- **Institución:** Centro Federal de Educação Tecnológica de Minas Gerais (CEFET-MG)  
- **Departamento:** Departamento de Computación y Mecánica (DECOM-DV)  
- **Asignatura:** Estrategias Avanzadas de Diseño y Análisis de Algoritmos  
- **Profesor:** Prof. Dr. Michel Pires da Silva  
- **Autores:** Kairo Henrique Ferreira Martins, Igor Moreira Lopes, Jade Giulia Januaria de Souza, Heitor Henrique Zonho y Maria Eduarda Alves Barbosa  

---

## Visión General y Motivación Teórica

El núcleo de este trabajo es investigar los límites de la computabilidad eficiente y las estrategias prácticas para lidiar con la intratabilidad computacional inherente a los problemas NP-Completos y NP-Difíciles.

### 1. El Problema Motivador: La Pared de la Explosión Combinatoria
> *"¿Por qué ningún supercomputador del mundo logra encontrar la ruta de entrega óptima para apenas 100 ciudades?"*

En el Problema del Viajante (TSP), el número de rutas posibles viene dado por:
$$\frac{(n-1)!}{2} \implies \text{Para } n = 100: \quad \frac{99!}{2} \approx 4{,}66 \times 10^{155} \text{ rutas.}$$

Para tener una idea de escala: existen aproximadamente $10^{80}$ átomos en todo el universo observable. Si cada átomo fuera un supercomputador calculando mil millones de rutas por segundo desde el Big Bang ($13{,}8$ mil millones de años), no habría verificado ni siquiera una fracción microscópica de esa cantidad de rutas.

### 2. La Asimetría Fundamental de NP y los Verificadores Polinomiales
Mientras que *encontrar* una solución óptima para un problema NP-Difícil exige recorrer un espacio de búsqueda exponencial o factorial, *verificar* la validez de una solución propuesta (certificado/testigo) puede hacerse de forma determinista y ultrarrápida en tiempo polinomial. El proyecto implementa y demuestra esa asimetría en la práctica: validar un certificado toma microsegundos, mientras que hallarlo puede tomar eras.

### 3. La Conexión con el Mundo Real: Cribado de Fármacos (*Molecular Docking*)
La intratabilidad no es una abstracción matemática: en la medicina y en la industria farmacéutica, simular la conformación geométrica óptima en la que un fármaco (ligando) se acopla a una proteína receptora (*Molecular Docking*) involucra múltiples ángulos continuos de torsión. Para una molécula con apenas 10 enlaces rotables discretizados en pasos de $30^\circ$, el espacio conformacional alcanza:
$$12^{10} \approx 6{,}19 \times 10^{10} \text{ ¡conformaciones!}$$
Esto hace inviables los algoritmos exactos en tiempo clínico hábil, exigiendo algoritmos de aproximación con garantías matemáticas y metaheurísticas estocásticas (*Simulated Annealing*).

---

## Módulos y Algoritmos Implementados

### 1. Algoritmos Exactos
* **Vertex Cover (Cobertura de Vértices):**
  * *Fuerza Bruta Enumerativa:* Prueba subconjuntos en orden de cardinalidad creciente — $\mathcal{O}(2^n \cdot |E|)$ tiempo, $\mathcal{O}(n)$ espacio.
  * *Branch-and-Bound con Poda:* Ramificación por arista no cubierta con descarte de ramas no prometedoras — $\mathcal{O}(2^k \cdot |E|)$, donde $k \le n$ es el tamaño de la cobertura óptima.
* **Traveling Salesperson Problem (TSP):**
  * *Fuerza Bruta Permutacional:* Enumera todos los ciclos hamiltonianos posibles — $\Theta((n-1)! \cdot n)$ tiempo, $\mathcal{O}(n)$ espacio.
  * *Held-Karp (Programación Dinámica con Bitmask):* Resuelve recursivamente mediante memoización de subconjuntos de ciudades visitadas — $\Theta(n^2 2^n)$ tiempo, $\Theta(n 2^n)$ espacio auxiliar.

### 2. Verificadores Polinomiales de Certificados (NP)
* **Verificador de Vertex Cover:** Recibe un grafo $G$, cota $k$ y conjunto $C \subseteq V$. Comprueba si $|C| \le k$ y si toda arista $(u, v) \in E$ posee $u \in C \lor v \in C$ en tiempo estrictamente lineal $\mathcal{O}(|V| + |E|)$.
* **Verificador de TSP:** Recibe matriz de distancias $D$, cota $L$ y ciclo $P$. Comprueba si $P$ es una permutación válida y si $\sum D \le L$ en tiempo $\mathcal{O}(n)$.

### 3. Algoritmos de Aproximación (Capítulo 35 de Cormen)
* **APPROX-VERTEX-COVER (Cap. 35.1):** 2-aproximación polinomial en tiempo lineal $\mathcal{O}(|V| + |E|)$ basada en la construcción de un emparejamiento maximal de aristas.
* **APPROX-TSP-TOUR (Cap. 35.2):** 2-aproximación para TSP métrico con desigualdad triangular en tiempo $\Theta(V^2)$, combinando Árbol de Expansión Mínima (Algoritmo de Prim) y recorrido en preorden con atajos directos.
* **GREEDY-SET-COVER (Cap. 35.3):** Heurística voraz para cobertura de conjuntos con garantía teórica armónica $H(d) = \sum_{i=1}^d \frac{1}{i} \le \ln(d) + 1$, donde $d = \max |S|$.

### 4. Metaheurísticas y Caso de Estudio de Docking
* **Simulated Annealing (Recocido Simulado):** Optimizador estocástico con enfriamiento geométrico ($T_{k+1} = \alpha T_k$) y criterio de aceptación de Metrópolis para explorar superficies energéticas accidentadas y escapar de óptimos locales.

---

## Tabla Consolidada de Complejidades

| Módulo / Algoritmo | Paradigma | Tiempo (Peor Caso) | Tiempo (Mejor/Promedio) | Espacio Auxiliar | Garantía / Observación |
|---|---|---|---|---|---|
| **Vertex Cover (Fuerza Bruta)** | Enumeración de Subconjuntos | $\mathcal{O}(2^n \cdot \|E\|)$ | $\Omega(\|E\|)$ | $\mathcal{O}(n)$ | Solución óptima exacta; inviable para $n > 25$ |
| **Vertex Cover (Branch-and-Bound)** | Backtracking con Poda | $\mathcal{O}(2^k \cdot \|E\|)$ | $\mathcal{O}(\|E\|)$ | $\mathcal{O}(n)$ | $k \le n$ es la cobertura óptima |
| **TSP (Fuerza Bruta)** | Permutación de Rutas | $\Theta((n-1)! \cdot n)$ | $\Theta((n-1)! \cdot n)$ | $\mathcal{O}(n)$ | Inviable para $n > 10$ |
| **TSP (Held-Karp)** | Programación Dinámica | $\Theta(n^2 2^n)$ | $\Theta(n^2 2^n)$ | $\Theta(n 2^n)$ | Viable hasta $n \approx 20$; barrera de RAM para $n > 25$ |
| **Verificador Vertex Cover** | Certificado Polinomial | $\mathcal{O}(\|V\| + \|E\|)$ | $\mathcal{O}(\|V\| + \|E\|)$ | $\mathcal{O}(\|V\|)$ | Verificación determinista lineal en NP |
| **Verificador TSP** | Certificado Polinomial | $\mathcal{O}(n)$ | $\mathcal{O}(n)$ | $\mathcal{O}(n)$ | Verificación determinista lineal en NP |
| **APPROX-VERTEX-COVER** | Emparejamiento Maximal | $\mathcal{O}(\|V\| + \|E\|)$ | $\mathcal{O}(\|V\| + \|E\|)$ | $\mathcal{O}(\|V\|)$ | 2-aproximación demostrada ($\rho = 2$) |
| **APPROX-TSP-TOUR** | Prim (MST) + Preorden | $\Theta(V^2)$ | $\Theta(V^2)$ | $\Theta(V)$ | 2-aproximación en TSP Métrico ($\rho = 2$) |
| **GREEDY-SET-COVER** | Heurística Voraz | $\mathcal{O}(\|X\| \cdot \|\mathcal{F}\| \cdot \min)$ | $\mathcal{O}(\|X\| \cdot \|\mathcal{F}\|)$ | $\mathcal{O}(\|X\|)$ | $H(d)$-aproximación armónica |
| **Simulated Annealing** | Metaheurística Estocástica | $\mathcal{O}(N \cdot m)$ | $\mathcal{O}(N \cdot m)$ | $\mathcal{O}(m)$ | $N$ iteraciones, $m$ grados de libertad rotacionales |

---

## La Pared Exponencial: Teoría vs. Resultados Empíricos

### 1. Proyección Teórica (Procesador a 1 GHz = $10^9$ operaciones por segundo)

| $n$ | Fuerza Bruta TSP: $(n-1)!/2$ | Held-Karp: $n^2 2^n$ | Vertex Cover: $2^n$ |
|:---:|:---:|:---:|:---:|
| **5** | $0{,}01\ \mu\text{s}$ | $0{,}8\ \mu\text{s}$ | $0{,}03\ \mu\text{s}$ |
| **10** | $181{,}4\ \mu\text{s}$ | $102{,}4\ \mu\text{s}$ | $1{,}0\ \mu\text{s}$ |
| **15** | **$43{,}6\ \text{s}$** | $7{,}4\ \text{ms}$ | $32{,}8\ \mu\text{s}$ |
| **20** | **$1{,}9\ \text{años}$** | $419{,}4\ \text{ms}$ | $1{,}0\ \text{ms}$ |
| **25** | **$9{,}8\ \text{millones de años}$** | **$21{,}0\ \text{s}$** | $33{,}6\ \text{ms}$ |
| **50** | $9{,}6 \times 10^{36}\ \text{mil millones de años}$ | **$89{,}3\ \text{años}$** | **$13{,}0\ \text{días}$** |
| **100** | $\gg 10^{130}\ \text{mil millones de años}$ | $4{,}0 \times 10^8\ \text{mil millones de años}$ | $4{,}0 \times 10^4\ \text{mil millones de años}$ |

*(Edad estimada del Universo observable: $\approx 13{,}8$ mil millones de años).*

### 2. Resultados Reales Medidos en el Proyecto
* **TSP ($n = 10$ ciudades):** Held-Karp resuelve en **$5{,}41\ \text{ms}$**, mientras que Fuerza Bruta tarda **$886{,}89\ \text{ms}$** (**Held-Karp es 163× más rápido**).
* **TSP ($n = 11$ ciudades):** Fuerza Bruta congela la terminal (> 10 s); Held-Karp resuelve en **$9{,}18\ \text{ms}$**.
* **Verificadores Polinomiales:** La ruta óptima de 12 ciudades fue verificada con éxito en apenas **$26{,}3\ \mu\text{s}$**.
* **Razones de Aproximación Empíricas:**
  * *Vertex Cover:* Razón promedio entre **1,42 y 1,70** (siempre por debajo de la cota teórica 2,0).
  * *TSP Euclidiano:* Razón promedio entre **1,08 y 1,20** (costo real apenas entre un 8% y un 20% por encima del óptimo).
  * *Set Cover:* Razón promedio entre **1,00 y 1,06** (casi idéntico a la solución óptima, muy por debajo de la cota $H(d) \approx 2{,}75$).

---

## Estructura de Archivos

```text
.
├── .github/
│   └── workflows/
│       └── tests.yml                      # Flujo de trabajo de Integración Continua (CI)
├── src/
│   ├── exact/
│   │   ├── vertex_cover.py                # Vertex Cover: Fuerza Bruta y Branch-and-Bound
│   │   └── tsp.py                         # TSP: Fuerza Bruta y Programación Dinámica de Held-Karp
│   ├── approximation/
│   │   ├── vertex_cover.py                # APPROX-VERTEX-COVER (2-aproximación polinomial)
│   │   ├── tsp.py                         # APPROX-TSP-TOUR (2-aproximación métrica vía Prim)
│   │   └── set_cover.py                   # GREEDY-SET-COVER (H(d)-aproximación armónica)
│   ├── metaheuristics/
│   │   └── simulated_annealing.py         # Simulated Annealing aplicado al Molecular Docking
│   ├── verification/
│   │   └── verifier.py                    # Verificadores de Certificado Polinomial (O(|V|+|E|) y O(n))
│   └── generators/
│       └── instances.py                   # Generadores con semilla determinista (reproducibilidad)
├── tests/
│   ├── test_generators.py                 # Pruebas de reproducibilidad y desigualdad triangular
│   ├── test_vertex_cover.py               # Pruebas de Vertex Cover en grafos clásicos
│   ├── test_tsp.py                        # Pruebas de equivalencia Fuerza Bruta vs Held-Karp
│   ├── test_verifier.py                   # Validación de certificados válidos e inválidos
│   ├── test_approx_vertex_cover.py        # Validación del factor 2 de aproximación
│   ├── test_approx_tsp.py                 # Validación de Prim, preorden y factor 2 en TSP
│   ├── test_greedy_set_cover.py           # Validación de la cobertura completa y factor H(d)
│   └── test_simulated_annealing.py        # Pruebas de conformaciones moleculares y convergencia
├── benchmarks/
│   ├── benchmark_exact.py                 # Medición progresiva de los algoritmos exactos
│   ├── demo_combinatorial_explosion.py   # Script de demostración en vivo para el seminario
│   ├── plot_combinatorial_explosion.py    # Generación de gráficos de explosión combinatoria
│   ├── benchmark_approximation.py         # Evaluación de razón empírica vs factor teórico
│   ├── benchmark_simulated_annealing.py   # Rendimiento y curvas de energía del Annealing
│   ├── tune_simulated_annealing.py        # Ajuste sistemático de hiperparámetros
│   ├── analyze_simulated_annealing_tuning.py # Análisis estadístico de los experimentos
│   ├── results/                           # Datos sin procesar en formato CSV
│   └── plots/                             # Gráficos en alta resolución
├── relatorio/
│   ├── artigo.tex                         # Artículo científico en LaTeX con estándar IEEEtran
│   ├── referencias.bib                    # Base bibliográfica BibTeX
│   └── artigo.pdf                         # PDF compilado del artículo técnico-científico
├── docs/
│   ├── pratica.pdf                        # Enunciado del trabajo práctico
│   ├── estudo_de_caso_docking.md          # Modelado detallado del Molecular Docking
│   └── ajuste_parametros_simulated_annealing.md # Protocolo de ajuste del Annealing
├── pyproject.toml                         # Configuraciones de herramientas Python (pytest)
├── requirements.txt                       # Dependencias del proyecto
└── README.md
```

---

## Instalación y Ejecución

### 1. Clonar el Repositorio
```bash
git clone https://github.com/KairoHenrique/Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos.git
cd Estrategias-Avancadas-de-Projeto-e-Analise-de-Algoritmos
```

### 2. Configurar el Entorno Virtual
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

### 3. Instalar Dependencias
```bash
pip install -r requirements.txt
```

---

## Pruebas Automatizadas (101 Pruebas)

La integridad del código y la corrección matemática de los algoritmos están validadas por **101 pruebas unitarias**:

```bash
pytest -v
```

---

## Ejecución de los Experimentos y Demostraciones

### 1. Demostración Interactiva en Vivo (Seminario)
Demostración en terminal comparando el tiempo real de Held-Karp frente a Fuerza Bruta y ejecutando los verificadores polinomiales:
```bash
python benchmarks/demo_combinatorial_explosion.py
```

### 2. Benchmarks de Algoritmos Exactos y Explosión Combinatoria
```bash
python benchmarks/benchmark_exact.py
python benchmarks/plot_combinatorial_explosion.py
```
*Genera los gráficos `benchmarks/plots/benchmark_tsp.png`, `benchmarks/plots/benchmark_vertex_cover.png` y `benchmarks/plots/explosao_combinatoria_demonstracao.png`.*

### 3. Benchmarks de Algoritmos de Aproximación
```bash
python benchmarks/benchmark_approximation.py
```
*Genera el gráfico comparativo `benchmarks/plots/approximation_ratio.png` y tablas en `benchmarks/results/`.*

### 4. Benchmarks de Metaheurísticas (Molecular Docking)
```bash
python benchmarks/benchmark_simulated_annealing.py
python benchmarks/tune_simulated_annealing.py
```
*Genera gráficos de convergencia de energía y distribución de tiempos en `benchmarks/plots/`.*

---

## Artículo Técnico-Científico (LaTeX IEEEtran)

El informe técnico-científico está configurado en el estándar IEEE (`IEEEtran`), disponible en [`relatorio/`](relatorio/):

```bash
cd relatorio
pdflatex artigo.tex
bibtex artigo
pdflatex artigo.tex
pdflatex artigo.tex
```
