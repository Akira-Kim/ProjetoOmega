# Gerenciador de Turmas

### Real-World Educational Software · System Architecture · AI-Assisted Development

[![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Flet](https://img.shields.io/badge/Flet-Desktop-5C6BC0)](https://flet.dev/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)](https://sqlite.org/)
[![AI Assisted](https://img.shields.io/badge/Development-AI%20Assisted-purple)](#metodologia-de-desenvolvimento)
[![Classroom Tested](https://img.shields.io/badge/Real--World%20Use-6%20Months-success)](#validação-em-ambiente-real)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue)](LICENSE)

**Português | English**

---

# Português

## Sobre o projeto

O **Gerenciador de Turmas** é um sistema desktop desenvolvido para auxiliar professores no planejamento de aulas, gerenciamento de turmas, acompanhamento individual de alunos e documentação das atividades pedagógicas.

O projeto nasceu de necessidades reais da rotina de sala de aula e evoluiu para uma aplicação funcional, com regras de negócio próprias, persistência local de dados e diferentes módulos integrados.

Diferentemente de um protótipo ou projeto experimental, o sistema está em utilização real há aproximadamente **6 meses**, sendo utilizado no acompanhamento de atividades e na organização de aulas.

O desenvolvimento é conduzido por arquitetura e decisões técnicas próprias, com utilização de inteligência artificial para geração e construção do código.

## Validação em ambiente real

<badge color="success">Validado em uso real</badge>

Um dos principais diferenciais do projeto é seu ciclo de desenvolvimento baseado na experiência prática.

O sistema é utilizado na rotina de ensino, permitindo identificar problemas e necessidades que não seriam necessariamente percebidos durante um desenvolvimento exclusivamente teórico.

Esse processo envolve:

- Identificação de necessidades reais durante as aulas.
- Transformação de problemas operacionais em requisitos de software.
- Implementação de novas funcionalidades.
- Investigação e correção de erros.
- Testes de comportamento e consistência dos dados.
- Atualizações progressivas e controle de versões.
- Refinamento da experiência de utilização.

O resultado é um software que evolui a partir de situações concretas de uso, e não apenas de funcionalidades planejadas.

## Arquitetura e organização

A aplicação utiliza uma arquitetura modular, separando interface, regras de negócio, persistência de dados e utilitários.

**Principais componentes:**

| Componente | Responsabilidade |
|---|---|
| `main.py` | Inicialização e configuração da aplicação |
| `views/` | Interfaces e módulos de interação |
| `models.py` | Regras de negócio e operações do sistema |
| `database.py` | Persistência e acesso ao SQLite |
| `utils/` | Serviços auxiliares e funcionalidades compartilhadas |

A separação dessas responsabilidades facilita a manutenção, a identificação de problemas e a evolução independente dos módulos.

## Funcionalidades

### 1. Planejamento e calendário

- Visualização semanal e mensal.
- Cadastro de turmas com dias de aula e períodos definidos.
- Geração automática de aulas.
- Identificação de feriados oficiais e eventos cadastrados.
- Gerenciamento de recessos, reposições e monitorias.
- Remarcação inteligente de aulas, respeitando conflitos de datas.
- Criação de aulas extras.
- Exclusão e restauração de aulas específicas.

### 2. Gerenciamento de aulas

- Controle de situação: planejada, estudada ou dada.
- Registro de conteúdos, links e observações.
- Relatórios individuais de aulas.
- Indicadores visuais de acompanhamento.

### 3. Acompanhamento de alunos

- Cadastro, edição e desativação de alunos.
- Registro individual de notas e coins.
- Análise de desempenho por aula.
- Ficha individual com histórico.
- Acompanhamento de médias e recompensas.

### 4. Relatórios

- Histórico de relatórios de aulas e alunos.
- Filtros por tipo e turma.
- Edição e exclusão de registros.
- Geração de relatórios a partir de modelos externos.
- Integração opcional com inteligência artificial.

### 5. Persistência e segurança dos dados

- Banco de dados SQLite local.
- Estrutura relacional para organização dos registros.
- Backups com identificação de data e horário.
- Preservação de dados durante atualizações estruturais compatíveis.
- Separação entre código-fonte e dados pessoais de utilização.

## Regras de negócio e desafios técnicos

Uma parte importante do desenvolvimento está na implementação de regras que precisam funcionar corretamente em situações reais.

Alguns exemplos:

**Geração e regeneração de aulas:** o sistema precisa considerar dias da semana, feriados, recessos, aulas já realizadas, aulas extras e datas excluídas, evitando recriações indevidas.

**Remarcação inteligente:** quando uma aula é transferida para uma data ocupada pela mesma turma, o sistema reorganiza as aulas seguintes, preservando a sequência.

**Integridade dos registros:** alterações e exclusões precisam considerar os dados associados, como notas, análises individuais e relatórios.

**Evolução do banco de dados:** novas funcionalidades podem exigir alterações estruturais, que precisam ser introduzidas sem comprometer os dados existentes.

Esses desafios tornam o projeto mais do que uma interface de cadastro: trata-se de um sistema com dependências entre módulos, persistência de informações e regras de negócio interligadas.

## Metodologia de desenvolvimento

O projeto utiliza uma abordagem de **Human-Directed Engineering with AI-Assisted Implementation**.

A inteligência artificial é utilizada como ferramenta principal para a construção e geração inicial do código. A condução técnica, entretanto, permanece sob minha responsabilidade.

Minhas principais atribuições no desenvolvimento são:

- **Arquitetura:** definição da estrutura, separação de responsabilidades e organização dos módulos.
- **Engenharia de requisitos:** identificação de problemas reais e definição das funcionalidades necessárias.
- **Decisões técnicas:** seleção de abordagens e avaliação de alternativas de implementação.
- **Debugging:** investigação de erros, análise de comportamentos inesperados e correções.
- **Integração:** acompanhamento das dependências e comunicação entre componentes.
- **Versionamento:** gerenciamento das alterações, branches, commits e versões do sistema.
- **Validação:** avaliação do funcionamento das implementações e testes no contexto de utilização.
- **Evolução contínua:** planejamento e priorização das melhorias.

A IA acelera a produção do código, mas a arquitetura, a direção técnica, a análise dos problemas e a responsabilidade pelas decisões são humanas.

## Versionamento e evolução

O desenvolvimento é organizado por etapas, com versões identificadas e alterações incrementais.

| Versão | Evolução |
|---|---|
| v1.0 | Fundação do sistema, calendário, gerenciamento de turmas, alunos e relatórios. |
| v1.05 | Aulas extras, exclusão de aulas específicas e restauração de datas excluídas. |
| v1.1 | Planejamento de melhorias estruturais e novas funcionalidades pedagógicas. |
| v1.2 | Planejamento de adaptação para dispositivos móveis e distribuição desktop. |

O versionamento permite acompanhar a evolução do produto, identificar alterações e manter uma referência para cada etapa do desenvolvimento.

As atualizações também exigem atenção à compatibilidade com o banco de dados e à preservação das informações já registradas.

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python 3.11+ | Linguagem principal e regras de negócio |
| Flet | Interface gráfica desktop |
| SQLite | Persistência local |
| Git e GitHub | Versionamento e histórico |
| Python Dateutil | Manipulação de datas |
| Holidays | Calendário de feriados |
| Pillow | Processamento de imagens |
| Python-docx | Leitura de modelos Word |
| Gemini API | Integração opcional para relatórios |

## Roadmap

- [x] Estrutura inicial da aplicação.
- [x] Calendário semanal e mensal.
- [x] Gerenciamento de turmas e alunos.
- [x] Registro e acompanhamento de aulas.
- [x] Relatórios de aulas e alunos.
- [x] Persistência local com SQLite.
- [x] Sistema de backup.
- [x] Criação de aulas extras.
- [x] Exclusão e restauração de aulas específicas.
- [ ] Evolução dos recursos de avaliação.
- [ ] Melhorias na gestão de alunos.
- [ ] Refinamento estrutural e documentação.
- [ ] Adaptação da interface para dispositivos móveis.
- [ ] Distribuição como aplicativo Android e executável desktop.

## Próximos passos

O projeto tem como objetivo evoluir para o **MelhorProfessor**, mantendo sua proposta de ferramenta pessoal para professores, com funcionamento offline e possibilidade de utilização em diferentes dispositivos.

A intenção é preservar a arquitetura e as regras de negócio já desenvolvidas, adaptando a interface e o armazenamento para novos ambientes.

## Autor

Desenvolvido por **Akira Kim**, professor de Programação e Robótica, técnico em Informática pelo CEFET e estudante em formação na área de Engenharia de Software.

Projeto desenvolvido de forma independente, com foco em engenharia de software, resolução de problemas reais e desenvolvimento assistido por inteligência artificial.

- GitHub: https://github.com/Akira-Kim
- Repositório: https://github.com/Akira-Kim/ProjetoOmega/tree/main/GerenciadorDeTurmas

## Licença

Distribuído sob a licença Apache License 2.0. Consulte o arquivo [LICENSE](LICENSE).

---

# English

## About the project

**Gerenciador de Turmas (Classroom Manager)** is a desktop application designed to support teachers in lesson planning, classroom management, individual student tracking, and educational documentation.

The project originated from real classroom needs and evolved into a functional application with dedicated business rules, local data persistence, and interconnected modules.

Unlike a prototype or experimental project, the software has been used in a real teaching environment for approximately **six months**, supporting actual classroom activities and daily organization.

Development follows a human-directed engineering approach, using artificial intelligence for code generation and implementation.

## Real-world validation

One of the project's main differentiators is its practical development and validation cycle.

The application is used in an actual teaching environment, allowing real operational needs and problems to guide its evolution.

This involves:

- Identifying practical classroom requirements.
- Translating operational problems into software requirements.
- Implementing new features.
- Debugging and resolving issues.
- Validating functionality and data consistency.
- Managing incremental updates and version control.
- Continuously refining the application.

## Architecture

The application follows a modular structure, separating interface components, business logic, data persistence, and utilities.

| Component | Responsibility |
|---|---|
| `main.py` | Application initialization |
| `views/` | User interface modules |
| `models.py` | Business logic and operations |
| `database.py` | SQLite persistence |
| `utils/` | Shared utilities and services |

## Core features

- Weekly and monthly lesson calendar.
- Classroom and schedule management.
- Automatic lesson generation.
- Holiday and event management.
- Intelligent lesson rescheduling.
- Extra lessons and lesson restoration.
- Individual student records and performance tracking.
- Lesson notes, observations, and reports.
- Report generation using external templates.
- Optional AI-assisted reporting.
- Local SQLite persistence and database backups.

## Engineering challenges

The project involves interconnected business rules and data dependencies.

Key technical challenges include:

- Maintaining calendar consistency during lesson generation and regeneration.
- Handling date conflicts and rescheduling.
- Preserving existing lesson records during structural updates.
- Managing relationships between students, lessons, grades, and reports.
- Maintaining data integrity across application updates.

## Development methodology

The project follows a **Human-Directed Engineering with AI-Assisted Implementation** approach.

AI is the primary tool for initial code generation and implementation. Technical direction and project ownership remain human responsibilities.

My work focuses on:

- Software architecture and modular organization.
- Requirements engineering.
- Technical decisions.
- Debugging and problem analysis.
- Component integration.
- Git-based version control.
- Real-world validation.
- Continuous improvement.

AI accelerates code production, while architecture, technical reasoning, and responsibility for engineering decisions remain under my direction.

## Version history

| Version | Milestone |
|---|---|
| v1.0 | Initial system foundation and core modules. |
| v1.05 | Extra lessons, specific lesson deletion, and restoration. |
| v1.1 | Planned structural and educational improvements. |
| v1.2 | Planned mobile adaptation and desktop distribution. |

## Technology stack

- Python 3.11+
- Flet
- SQLite
- Git and GitHub
- Python Dateutil
- Holidays
- Pillow
- Python-docx
- Gemini API (optional)

## Future direction

The long-term goal is to evolve the application into **MelhorProfessor**, preserving its offline-first approach and core business logic while expanding support to mobile devices and desktop distribution.

## Author

Developed independently by **Akira Kim**, Programming and Robotics Instructor, with a technical background in Information Technology.

GitHub: https://github.com/Akira-Kim

## License

Apache License 2.0. See [LICENSE](LICENSE).

---

*Built around real classroom needs, engineered through human-directed decisions, and accelerated by AI-assisted implementation.*