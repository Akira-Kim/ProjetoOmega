
# Simulador de Bilhares Simpléticos

### Scientific Computing · Mathematical Modeling · Software Engineering

[![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![PySide6](https://img.shields.io/badge/GUI-PySide6-41CD52?logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-11557C?logo=python&logoColor=white)](https://matplotlib.org/)
[![Scientific Computing](https://img.shields.io/badge/Domain-Scientific%20Computing-purple)](#)
[![Research](https://img.shields.io/badge/Academic%20Context-Undergraduate%20Research-success)](#validação-acadêmica)

**Português | English**

---

# Português

## Sobre o projeto

O **Simulador de Bilhares Simpléticos** é um projeto de computação científica dedicado à simulação e visualização interativa de sistemas dinâmicos envolvendo bilhares elásticos e simpléticos.

O objetivo é representar computacionalmente o comportamento das trajetórias de partículas em diferentes geometrias, permitindo observar colisões, órbitas e propriedades dinâmicas tanto no espaço de configuração quanto no espaço de fase.

O projeto surgiu de uma experiência acadêmica na Universidade Federal de São João del-Rei (UFSJ) e evoluiu ao longo de aproximadamente **dois anos de desenvolvimento**, sendo um período inicial na universidade e outro de continuidade independente.

Seu desenvolvimento envolveu experimentação matemática, modelagem computacional, decisões arquiteturais, investigação de erros e sucessivas reformulações da implementação.

O trabalho também passou por validação e reconhecimento em contexto de iniciação científica (IC), reforçando sua relevância acadêmica e computacional.

## Contexto e trajetória de desenvolvimento

Este projeto representa uma etapa importante da minha formação em engenharia de software e computação científica.

Durante aproximadamente dois anos, trabalhei na transformação de conceitos matemáticos em uma aplicação computacional capaz de representar e visualizar fenômenos dinâmicos.

O processo foi marcado por experimentação, erros de implementação, revisão de decisões arquiteturais e amadurecimento técnico.

Na época, já utilizava inteligência artificial para auxiliar na construção inicial de partes do código. Entretanto, a depuração, a investigação matemática e a correção das implementações eram realizadas predominantemente de forma manual.

Foi nesse projeto que desenvolvi uma postura mais crítica em relação ao uso de IA:

- Compreender o código antes de aceitar uma implementação.
- Investigar a origem dos erros em vez de apenas solicitar correções automáticas.
- Identificar quando uma solução aparentemente funcional possuía falhas conceituais.
- Reconhecer limitações de arquitetura e reformular estruturas inadequadas.
- Desenvolver autonomia para resolver problemas sem depender da IA para todo o processo.

Essa experiência ocorreu antes da popularização do chamado *vibe coding* e contribuiu diretamente para minha atual metodologia de desenvolvimento assistido por IA.

## Fundamentação matemática e computacional

O projeto trabalha com duas modalidades de bilhares:

**Bilhares elásticos:** simulam o movimento de partículas em uma região delimitada por uma fronteira, utilizando a reflexão clássica nas colisões.

**Bilhares simpléticos:** utilizam uma regra de reflexão distinta da reflexão clássica, permitindo estudar outra dinâmica de trajetórias e suas propriedades geométricas.

A implementação exige traduzir essas regras matemáticas em operações computacionais consistentes, considerando geometria das fronteiras, pontos de colisão, estados das partículas e evolução das trajetórias.

O objetivo não é apenas desenhar movimentos na tela, mas construir uma representação computacional das regras que governam o sistema.

## Arquitetura de software

Uma das principais evoluções do projeto foi a separação entre o núcleo matemático e a camada de visualização.

A arquitetura atual organiza as responsabilidades em módulos independentes:

| Módulo | Responsabilidade |
|---|---|
| `core/` | Núcleo físico, estados, colisões e integração |
| `curvas/` | Definição das geometrias e fronteiras |
| `viz/` | Visualização do espaço de configuração e espaço de fase |
| `ui/` | Interface gráfica e controles |
| `tests/` | Testes das implementações físicas |

**Princípio arquitetural:**

A física não depende da interface gráfica.

Essa separação permite evoluir o mecanismo matemático sem precisar reconstruir a aplicação visual a cada alteração.

Também permite adicionar novas geometrias sem acoplar suas implementações diretamente à interface.

## Funcionalidades implementadas

- Simulação de bilhares elásticos e simpléticos.
- Suporte a diferentes geometrias.
- Círculo.
- Elipse.
- Estádio de Bunimovich.
- Polígonos regulares.
- Visualização interativa das trajetórias.
- Representação do espaço de configuração.
- Visualização do espaço de fase.
- Mapa de calor das colisões.
- Animação em tempo real.
- Execução passo a passo.
- Reinicialização das simulações.
- Testes básicos do núcleo físico.
- Interface gráfica utilizando PySide6.
- Gráficos integrados com Matplotlib.

O simulador também possui um mecanismo de fallback para determinadas fronteiras em que a modalidade simplética não é aplicável à implementação atual.

## Engenharia e desafios técnicos

O desenvolvimento exigiu trabalhar simultaneamente com problemas de natureza matemática, computacional e arquitetural.

### 1. Modelagem matemática

Transformar as regras de reflexão em operações computacionais, considerando a geometria da fronteira e a evolução do estado da partícula.

### 2. Geometria computacional

Implementar diferentes tipos de fronteiras e operações necessárias para determinar trajetórias e colisões.

### 3. Arquitetura modular

Separar o núcleo físico, os modelos geométricos e a visualização, reduzindo dependências entre componentes.

### 4. Depuração e investigação

Identificar inconsistências matemáticas e computacionais, investigar suas causas e corrigir comportamentos inesperados.

### 5. Visualização científica

Representar não apenas as trajetórias, mas também informações do espaço de fase, permitindo observar padrões dinâmicos.

### 6. Testabilidade

Desenvolver testes para verificar o comportamento do núcleo físico sem depender da abertura da interface gráfica.

## Metodologia de desenvolvimento

O projeto passou por diferentes fases da minha relação com ferramentas de inteligência artificial.

Na fase inicial, a IA já era utilizada como apoio para geração de estruturas e construção de partes do código. Entretanto, a depuração, a investigação matemática e a correção das implementações eram realizadas predominantemente de forma manual.

Essa experiência foi fundamental para desenvolver autonomia técnica.

Atualmente, minha metodologia se baseia em **Human-Directed Engineering with AI-Assisted Implementation**.

Minha atuação concentra-se em:

- Definição da arquitetura e organização dos componentes.
- Interpretação dos requisitos matemáticos e computacionais.
- Decisões de implementação.
- Investigação de erros e depuração.
- Avaliação da consistência matemática das soluções.
- Integração entre módulos.
- Testes e validação.
- Refatoração e evolução estrutural.

A inteligência artificial é utilizada como ferramenta de produtividade e construção de código, não como substituta da compreensão matemática ou da responsabilidade técnica.

## Evolução do projeto

O desenvolvimento ocorreu em duas grandes etapas:

**Etapa acadêmica — UFSJ**

- Concepção inicial do projeto.
- Estudos e experimentação matemática.
- Primeiras implementações computacionais.
- Investigação de problemas de modelagem e funcionamento.

**Etapa independente — desenvolvimento e reformulação**

- Continuidade do trabalho após a etapa universitária inicial.
- Revisão das decisões de implementação.
- Evolução da arquitetura modular.
- Separação entre física e interface.
- Ampliação das geometrias disponíveis.
- Desenvolvimento de visualizações científicas.
- Organização de testes e aprimoramento estrutural.

O projeto passou por diferentes ciclos de implementação e revisão, acumulando experiência prática em engenharia de software e computação científica.

## Validação acadêmica

O trabalho teve origem em uma experiência acadêmica na UFSJ e posteriormente passou por validação e reconhecimento como projeto de iniciação científica.

Essa trajetória conecta o desenvolvimento de software à investigação matemática e à aplicação computacional de conceitos científicos.

Mais do que uma demonstração visual, o projeto representa uma experiência de desenvolvimento orientada por fundamentos matemáticos e experimentação computacional.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Implementação e modelagem computacional |
| PySide6 | Interface gráfica |
| Matplotlib | Visualização científica |
| NumPy | Operações numéricas, quando aplicável |
| Git e GitHub | Versionamento e histórico de desenvolvimento |
| Pytest / testes Python | Verificação do núcleo computacional |

## Como executar

### Pré-requisitos

- Python 3.11 ou superior.
- Git.
- Pip (gerenciador de pacotes Python).

### 1. Clonar o repositório

```bash
git clone https://github.com/Akira-Kim/ProjetoOmega.git
cd ProjetoOmega/SimuladorBilharesSimpleticos
```

### 2. Criar um ambiente virtual

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Instalar as dependências

```bash
pip install -r requirements.txt
```

### 4. Executar o simulador

```bash
python main.py
```

> **Observação:** execute os comandos a partir do diretório `SimuladorBilharesSimpleticos`. Os nomes `requirements.txt` e `main.py` devem corresponder aos arquivos existentes na versão atual do projeto.

## Roadmap

- [x] Separação entre física e interface.
- [x] Implementação de diferentes geometrias.
- [x] Colisões elásticas e simpléticas.
- [x] Visualização do espaço de configuração.
- [x] Visualização do espaço de fase.
- [x] Interface gráfica com PySide6.
- [x] Animação e controles de simulação.
- [x] Testes básicos da física.
- [ ] Implementação de polígonos livres.
- [ ] Desenho de fronteiras diretamente na interface.
- [ ] Suporte a fronteiras paramétricas.
- [ ] Exportação de trajetórias e colisões.
- [ ] Refinamento das visualizações científicas.

## Autor

Desenvolvido por **Akira Kim**.

Projeto de desenvolvimento independente com origem acadêmica, envolvendo computação científica, matemática aplicada, engenharia de software e visualização de sistemas dinâmicos.

- GitHub: https://github.com/Akira-Kim
- Repositório: https://github.com/Akira-Kim/ProjetoOmega/tree/main/SimuladorBilharesSimpleticos

---

# English

## About the project

**Simulador de Bilhares Simpléticos (Symplectic Billiards Simulator)** is a scientific computing project focused on the interactive simulation and visualization of elastic and symplectic billiard systems.

The application computationally represents particle trajectories across different geometries, enabling the observation of collisions, orbits, and dynamical behavior in both configuration space and phase space.

Originating from an academic experience at the Federal University of São João del-Rei (UFSJ), the project evolved through approximately **two years of development**, including an initial university phase and a subsequent independent development phase.

It involved mathematical experimentation, computational modeling, architectural decisions, debugging, and successive implementation improvements.

The work was also validated and recognized in an undergraduate research context.

## Development background

This project represents an important stage in my development as a software engineer and scientific computing practitioner.

Throughout approximately two years, I worked on translating mathematical concepts into a computational application capable of representing and visualizing dynamical systems.

AI tools were already being used to assist with initial code generation. However, debugging and problem investigation were primarily performed manually, requiring an understanding of both the implementation and its mathematical foundations.

This experience taught me to:

- Understand implementations instead of blindly accepting generated code.
- Investigate root causes rather than relying on automatic corrections.
- Identify conceptual errors behind apparently functional solutions.
- Recognize architectural limitations and redesign inadequate structures.
- Develop technical autonomy when working with AI-assisted tools.

This experience predates the widespread popularization of vibe coding and strongly influenced my current development methodology.

## Mathematical and computational foundations

The simulator supports two types of billiards:

- **Elastic billiards:** particle motion with classical reflection rules.
- **Symplectic billiards:** particle motion governed by a different geometric reflection rule.

The implementation translates these mathematical principles into computational operations involving boundary geometry, collision points, particle states, and trajectory evolution.

## Software architecture

The current implementation follows a modular architecture:

| Module | Responsibility |
|---|---|
| `core/` | Physical simulation, states, collisions, and integration |
| `curvas/` | Geometric boundaries |
| `viz/` | Configuration-space and phase-space visualization |
| `ui/` | Graphical interface and controls |
| `tests/` | Physical simulation tests |

A central architectural principle is that **the physics engine does not depend on the graphical interface**.

This separation allows mathematical components to evolve independently from visualization and interface components.

## Implemented features

- Elastic and symplectic billiard simulations.
- Circle, ellipse, Bunimovich stadium, and regular polygon geometries.
- Interactive trajectory visualization.
- Configuration-space representation.
- Phase-space visualization.
- Collision heatmaps.
- Real-time animation.
- Step-by-step simulation.
- Simulation reset controls.
- Basic physics tests.
- PySide6 graphical interface.
- Matplotlib integration.

## Engineering challenges

The project involved several interconnected technical disciplines:

- Mathematical modeling and computational translation.
- Computational geometry and collision detection.
- Modular software architecture.
- Debugging and numerical investigation.
- Scientific visualization.
- Independent testing of the physical simulation engine.

## Development methodology

The project evolved through different stages of my use of artificial intelligence in software development.

Initially, AI assisted with code generation and implementation, while debugging, mathematical investigation, and corrections were primarily performed manually.

This experience established the foundations of my current methodology: **Human-Directed Engineering with AI-Assisted Implementation**.

My responsibilities include architectural decisions, mathematical interpretation, debugging, integration, validation, and continuous improvement.

AI accelerates implementation, but technical understanding and engineering responsibility remain human-directed.

## Project evolution

The project developed through two major stages:

**Academic phase — UFSJ**

- Initial conception.
- Mathematical study and experimentation.
- Early computational implementations.
- Investigation of modeling and implementation problems.

**Independent development phase**

- Continued development after the initial academic phase.
- Review of implementation decisions.
- Modular architecture improvements.
- Separation of physics and interface.
- Additional geometric boundaries.
- Scientific visualization.
- Testing and structural refinement.

## Academic validation

The project originated from an academic experience at UFSJ and subsequently received validation and recognition in an undergraduate research context.

It connects software engineering with mathematical investigation and scientific computing.

## Technology stack

- Python
- PySide6
- Matplotlib
- NumPy, where applicable
- Git and GitHub
- Python testing tools

## Running the project

### Requirements

- Python 3.11 or newer.
- Git.
- Pip (Python package manager).

### 1. Clone the repository

```bash
git clone https://github.com/Akira-Kim/ProjetoOmega.git
cd ProjetoOmega/SimuladorBilharesSimpleticos
```

### 2. Create a virtual environment

**Windows:**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the simulator

```bash
python main.py
```

> **Note:** Run the commands from the `SimuladorBilharesSimpleticos` directory. The filenames `requirements.txt` and `main.py` must match the files available in the current project version.

## Roadmap

- [x] Modular physics architecture.
- [x] Multiple geometric boundaries.
- [x] Elastic and symplectic collisions.
- [x] Configuration-space visualization.
- [x] Phase-space visualization.
- [x] PySide6 interface.
- [x] Animation and simulation controls.
- [x] Basic physics tests.
- [ ] Free polygon boundaries.
- [ ] Interactive boundary drawing.
- [ ] Parametric boundaries.
- [ ] Trajectory and collision export.
- [ ] Scientific visualization refinements.

## Author

Developed by **Akira Kim**.

An independently developed scientific computing project with academic origins, combining applied mathematics, software engineering, and dynamical systems visualization.

- GitHub: https://github.com/Akira-Kim
- Repository: https://github.com/Akira-Kim/ProjetoOmega/tree/main/SimuladorBilharesSimpleticos

---

*Mathematical modeling, engineering experimentation, and human-directed development.*
