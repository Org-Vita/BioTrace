# 📚 Documentação do BioTrace

Esta pasta reúne a documentação técnica e de planejamento do BioTrace. Seu objetivo é centralizar informações que ajudam a compreender o projeto, registrar decisões de Engenharia de Software e orientar seu desenvolvimento.

Os documentos daqui complementam o código-fonte: descrevem o contexto do sistema, os requisitos levantados, o planejamento e os modelos que serão elaborados ao longo do projeto.

## 📑 Índice

[🗂️ Estrutura](#estrutura-do-diretorio) ·
[📄 Arquivos e diretórios](#arquivos-e-diretorios) ·
[🧬 Visão geral](#project-overview) ·
[📊 Diagramas](#diagrams) ·
[📋 Requisitos](#requirements) ·
[🧬 Pesquisa](#pesquisa) ·
[🛠️ Manutenção](#orientacoes-de-manutencao)

---

<a id="estrutura-do-diretorio"></a>

## 🗂️ Estrutura do diretório

```text
docs/
├── README.md
├── PROJECT_OVERVIEW.md
├── diagrams/
│   └── 00_PROJECT_ROADMAP.md
├── research/
│   └── HEMOGRAMA_COMPLETO.md
└── requirements/
    └── Biotrace_Engenharia_de_Software.md
```

<a id="arquivos-e-diretorios"></a>

## 📄 Arquivos e diretórios

<a id="project-overview"></a>

### 🧬 `PROJECT_OVERVIEW.md`

Apresenta uma visão geral do BioTrace, reunindo informações sobre a proposta, os objetivos, o escopo, as funcionalidades planejadas e outros aspectos importantes para compreender o produto.

<a id="diagrams"></a>

### 📊 `diagrams/`

Diretório destinado aos diagramas e modelos visuais utilizados para representar o projeto e seus processos.

- **`00_PROJECT_ROADMAP.md`** — apresenta o roadmap do BioTrace, organizando as etapas previstas de desenvolvimento, suas atividades, entregáveis, dependências e critérios de avanço. O diagrama é escrito em Mermaid e pode ser visualizado diretamente no GitHub.

Novos diagramas de Engenharia de Software poderão ser adicionados aqui, como casos de uso, atividades, sequência, classes e componentes.

<a id="requirements"></a>

### 📋 `requirements/`

Diretório destinado aos documentos de levantamento, análise e especificação dos requisitos do BioTrace.

- **`Biotrace_Engenharia_de_Software.md`** — registra as respostas do questionário inicial, as decisões já estabelecidas, os pontos que ainda precisam ser esclarecidos e as recomendações de Engenharia de Software. É a base para a elaboração da especificação formal de requisitos (SRS), mas ainda não representa um SRS final.

<a id="pesquisa"></a>

### 🧬 `research/`

Diretório destinado aos materiais de estudo e pesquisa científica que fundamentam o BioTrace.

- **`HEMOGRAMA_COMPLETO.md`** — material de estudo sobre sangue, hematopoiese, componentes do hemograma, unidades, intervalos de referência, limitações laboratoriais e aplicação dos dados na plataforma.

<a id="orientacoes-de-manutencao"></a>

## 🛠️ Orientações de manutenção

- Mantenha os documentos organizados conforme seu assunto e finalidade.
- Ao registrar uma decisão, diferencie o que foi confirmado, o que é uma hipótese e o que ainda está em aberto.
- Atualize a documentação quando decisões relevantes do projeto forem alteradas.
- Não descreva funcionalidades planejadas como se já estivessem implementadas.
- Prefira nomes de arquivos claros e consistentes.
- Utilize títulos objetivos, emojis funcionais e índices com links internos para facilitar a navegação.
- Quando um documento crescer ou tratar de um assunto próprio, avalie se ele deve ser separado em um arquivo específico.

A documentação é construída e revisada em conjunto pelos colaboradores do BioTrace e deve acompanhar a evolução real do projeto.
