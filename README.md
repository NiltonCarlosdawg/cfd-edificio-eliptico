# cavity — OpenFOAM 11 Lid-Driven Cavity (Compressível, Turbulento)

> 🇵🇹 [Português](#português) · 🇬🇧 [English](#english)

---

<a name="português"></a>
# 🇵🇹 Português

Benchmark 2-D de cavidade com tampa deslizante (lid-driven cavity), resolvido com OpenFOAM 11 usando o solver compressível (`foamRun/fluid`) e o modelo de turbulência RANS **k-ω SST**.

---

## Visão geral do caso

| Parâmetro | Valor |
|---|---|
| Geometria | 0.1 m × 0.1 m × 0.01 m (2-D, 1 célula de espessura) |
| Malha | 20 × 20 × 1 (400 células) |
| Solver | `foamRun` — `fluid` |
| Modelo de turbulência | k-ω SST (RAS) |
| Velocidade da tampa | 1 m/s em x |
| Viscosidade cinemática ν | 0.01 m²/s |
| Número de Reynolds | Re ≈ 10 |
| Tempo inicial | 0 s |
| Tempo final | 1 s |
| Passo de tempo Δt | 0.01 s |
| Intervalo de escrita | 0.1 s |

---

## Estrutura de directórios

```
cavity/
├── 0/                        # Condições iniciais
│   ├── U                     # Velocidade  [m/s]
│   ├── p                     # Pressão  [m²/s²]
│   ├── T                     # Temperatura [K]
│   ├── k                     # Energia cinética turbulenta [m²/s²]
│   ├── epsilon               # Dissipação turbulenta [m²/s³]
│   ├── omega                 # Taxa de dissipação específica [1/s]
│   ├── nut                   # Viscosidade turbulenta [m²/s]
│   └── alphat                # Difusividade térmica turbulenta [kg/m·s]
├── 0.1/ … 1/                 # Resultados por instante (escritos a cada 0.1 s)
├── constant/
│   ├── polyMesh/
│   │   └── boundary          # Definição das fronteiras da malha
│   ├── physicalProperties    # ν = 0.01 m²/s
│   ├── momentumTransport     # k-ω SST RAS
│   └── thermophysicalTransport  # Difusividade turbulenta, Prt = 0.85
└── system/
    ├── blockMeshDict         # Malha estruturada 20×20
    ├── controlDict           # Controlo da simulação e I/O
    ├── fvSchemes             # Esquemas de discretização
    ├── fvSolution            # Solvers lineares e configurações PISO
    └── fvConstraints         # Limitador de pressão (0.8e5 – 1.2e5 Pa)
```

---

## Condições de fronteira

### Velocidade `U`

| Patch | Tipo | Valor |
|---|---|---|
| `movingWall` (topo) | `fixedValue` | (1 0 0) m/s |
| `fixedWalls` (lados + base) | `fixedValue` | (0 0 0) m/s |
| `frontAndBack` | `empty` | — |

### Pressão `p`

Todas as paredes: `zeroGradient`. Célula de referência 0 fixada a 0 dentro do PISO.

### Turbulência — campo interno inicial

| Campo | Valor |
|---|---|
| k | 0.00325 m²/s² |
| epsilon | 0.000765 m²/s³ |
| omega | 2.6 s⁻¹ |
| nut | 0 (calculado pela wall function) |

Wall functions utilizadas: `kqRWallFunction`, `epsilonWallFunction`, `omegaWallFunction`, `nutkWallFunction`.

---

## Configuração numérica

### Esquemas (`fvSchemes`)

| Termo | Esquema |
|---|---|
| Derivada temporal | Euler (implícito de 1ª ordem) |
| Gradiente | Gauss linear |
| Divergência (U, h, k, ω) | Gauss limitedLinear 1 |
| Laplaciano | Gauss linear orthogonal |
| Interpolação | linear |
| Distância à parede | meshWave |

### Solvers e PISO (`fvSolution`)

| Variável | Solver | Pré-condicionador | Tolerância |
|---|---|---|---|
| p | PCG | DIC | 1e-6 (relTol 0.05 / 0 final) |
| U | PBiCGStab | DILU | 1e-5 |

PISO: 2 correctores, 0 correctores não-ortogonais.

---

## Correr o caso

```bash
# 1. Gerar malha
blockMesh -case cavity

# 2. Correr o solver
foamRun -case cavity

# 3. Pós-processamento no ParaView
paraFoam -case cavity
```

Ou directamente dentro da pasta do caso:

```bash
blockMesh && foamRun
```

Tempo de execução esperado num CPU moderno: **< 30 segundos**.

---

## Resultados

Os directórios de tempo `0.1` a `1` são escritos em formato **binário** (`writeFormat binary`) com 10 algarismos significativos. Cada directório contém os campos completos de U, p, T, k, ε, ω, nut e alphat.

Para extrair um resumo dos resíduos:

```bash
foamLog cavity/log.foamRun   # se o log foi capturado
```

---

## Notas

- O caso usa uma formulação **compressível** mesmo a Re baixo; a pressão é inicializada a 100 000 Pa (1 atm) e limitada entre 0.8×10⁵ e 1.2×10⁵ Pa via `fvConstraints/limitPressure`.
- A temperatura é inicializada uniformemente a **300 K** com paredes de gradiente nulo (adiabáticas).
- A malha é grosseira (20×20) — suficiente para benchmark, mas insuficiente para turbulência resolvida na parede. Wall functions são aplicadas em todos os patches sólidos.
- `adjustTimeStep` está desactivado; o número de Courant é monitorizado (`maxCo 0.3`) mas não controla o passo de tempo.

---

## Referências

- Documentação OpenFOAM 11: <https://openfoam.org/version/11>
- Ghia, U., Ghia, K. N., & Shin, C. T. (1982). *High-Re solutions for incompressible flow using the Navier-Stokes equations and a multigrid method.* Journal of Computational Physics, 48(3), 387–411.
- Menter, F. R. (1994). *Two-equation eddy-viscosity turbulence models for engineering applications.* AIAA Journal, 32(8), 1598–1605.

---
---

<a name="english"></a>
# 🇬🇧 English

# cavity — OpenFOAM 11 Lid-Driven Cavity (Compressible, Turbulent)

A 2-D lid-driven cavity benchmark solved with OpenFOAM 11 using a compressible flow solver (`foamRun/fluid`) and the **k-ω SST** RANS turbulence model.

---

## Case overview

| Parameter | Value |
|---|---|
| Geometry | 0.1 m × 0.1 m × 0.01 m (2-D, 1 cell deep) |
| Mesh | 20 × 20 × 1 (400 cells) |
| Solver | `foamRun` — `fluid` |
| Turbulence model | k-ω SST (RAS) |
| Lid velocity | 1 m/s in x |
| Kinematic viscosity ν | 0.01 m²/s |
| Reynolds number | Re ≈ 10 |
| Start time | 0 s |
| End time | 1 s |
| Time step Δt | 0.01 s |
| Write interval | 0.1 s |

---

## Directory structure

```
cavity/
├── 0/                        # Initial conditions
│   ├── U                     # Velocity  [m/s]
│   ├── p                     # Pressure  [m²/s²]
│   ├── T                     # Temperature [K]
│   ├── k                     # Turbulent kinetic energy [m²/s²]
│   ├── epsilon               # Turbulent dissipation [m²/s³]
│   ├── omega                 # Specific dissipation rate [1/s]
│   ├── nut                   # Turbulent viscosity [m²/s]
│   └── alphat                # Turbulent thermal diffusivity [kg/m·s]
├── 0.1/ … 1/                 # Time-step results (written every 0.1 s)
├── constant/
│   ├── polyMesh/
│   │   └── boundary          # Mesh boundary definitions
│   ├── physicalProperties    # ν = 0.01 m²/s
│   ├── momentumTransport     # k-ω SST RAS
│   └── thermophysicalTransport  # Eddy diffusivity, Prt = 0.85
└── system/
    ├── blockMeshDict         # 20×20 structured mesh
    ├── controlDict           # Run control & I/O
    ├── fvSchemes             # Discretisation schemes
    ├── fvSolution            # Linear solvers & PISO settings
    └── fvConstraints         # Pressure limiter (0.8e5 – 1.2e5 Pa)
```

---

## Boundary conditions

### Velocity `U`

| Patch | Type | Value |
|---|---|---|
| `movingWall` (top) | `fixedValue` | (1 0 0) m/s |
| `fixedWalls` (sides + bottom) | `fixedValue` | (0 0 0) m/s |
| `frontAndBack` | `empty` | — |

### Pressure `p`

All walls: `zeroGradient`. Reference cell 0 set to 0 inside PISO.

### Turbulence — initial internal field

| Field | Value |
|---|---|
| k | 0.00325 m²/s² |
| epsilon | 0.000765 m²/s³ |
| omega | 2.6 s⁻¹ |
| nut | 0 (computed by wall function) |

Wall functions used: `kqRWallFunction`, `epsilonWallFunction`, `omegaWallFunction`, `nutkWallFunction`.

---

## Numerical setup

### Schemes (`fvSchemes`)

| Term | Scheme |
|---|---|
| Time derivative | Euler (1st-order implicit) |
| Gradient | Gauss linear |
| Divergence (U, h, k, ω) | Gauss limitedLinear 1 |
| Laplacian | Gauss linear orthogonal |
| Interpolation | linear |
| Wall distance | meshWave |

### Solvers & PISO (`fvSolution`)

| Variable | Solver | Preconditioner | Tolerance |
|---|---|---|---|
| p | PCG | DIC | 1e-6 (relTol 0.05 / 0 final) |
| U | PBiCGStab | DILU | 1e-5 |

PISO: 2 correctors, 0 non-orthogonal correctors.

---

## Running the case

```bash
# 1. Generate mesh
blockMesh -case cavity

# 2. Run solver
foamRun -case cavity

# 3. Post-process in ParaView
paraFoam -case cavity
```

Alternatively, from inside the case directory:

```bash
blockMesh && foamRun
```

Expected wall-clock time on a modern CPU: **< 30 seconds**.

---

## Results

Time directories `0.1` through `1` are written in **binary** format (`writeFormat binary`) with 10 significant digits. Each directory contains the full field data for U, p, T, k, ε, ω, nut, and alphat.

To reconstruct a summary of residuals:

```bash
foamLog cavity/log.foamRun   # if log was captured
```

---

## Notes

- The case uses a **compressible** formulation even at low Re; pressure is initialised at 100 000 Pa (1 atm) and bounded between 0.8×10⁵ and 1.2×10⁵ Pa via `fvConstraints/limitPressure`.
- Temperature is initialised uniformly at **300 K** with zero-gradient walls (adiabatic).
- The mesh is coarse (20×20) — sufficient for a benchmark but not for wall-resolved turbulence. Wall functions are applied on all solid patches.
- `adjustTimeStep` is disabled; Courant number is monitored (`maxCo 0.3`) but does not drive the step.

---

## References

- OpenFOAM 11 documentation: <https://openfoam.org/version/11>
- Ghia, U., Ghia, K. N., & Shin, C. T. (1982). *High-Re solutions for incompressible flow using the Navier-Stokes equations and a multigrid method.* Journal of Computational Physics, 48(3), 387–411.
- Menter, F. R. (1994). *Two-equation eddy-viscosity turbulence models for engineering applications.* AIAA Journal, 32(8), 1598–1605.
