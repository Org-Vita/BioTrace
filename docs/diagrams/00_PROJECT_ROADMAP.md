# 🗺️ BioTrace — Diagrama de Etapas do Projeto

> **Tipo:** Roadmap de desenvolvimento  
> **Status:** planejamento inicial  
> **Escopo:** evolução do projeto, da especificação até a expansão da plataforma  
> **Observação:** as etapas representam uma proposta de organização. A ordem e o escopo poderão ser ajustados conforme as decisões de Murilo e Caio.

Este roadmap apresenta a visão macro do desenvolvimento do BioTrace. Ele não substitui os requisitos, os diagramas UML ou o backlog: sua função é mostrar as fases, suas dependências e os resultados esperados.

## 📑 Índice

1. [👁️ Visão geral](#️-visão-geral)
2. [🧱 Etapas e entregáveis](#-etapas-e-entregáveis)
   - [Etapa 0 — Levantamento e especificação](#etapa-0--levantamento-e-especificação)
   - [Etapa 1 — Modelagem e arquitetura](#etapa-1--modelagem-e-arquitetura)
   - [Etapa 2 — Fundação técnica](#etapa-2--fundação-técnica)
   - [Etapa 3 — MVP: contas e gerenciamento de exames](#etapa-3--mvp-contas-e-gerenciamento-de-exames)
   - [Etapa 4 — Processamento de documentos](#etapa-4--processamento-de-documentos)
   - [Etapa 5 — Histórico e visualização](#etapa-5--histórico-e-visualização)
   - [Etapa 6 — Validação e aprimoramento](#etapa-6--validação-e-aprimoramento)
   - [Etapa 7 — Expansão gradual](#etapa-7--expansão-gradual)
3. [🔗 Dependências e decisões importantes](#-dependências-e-decisões-importantes)
4. [🧩 Relação com os demais diagramas](#-relação-com-os-demais-diagramas)
5. [🧭 Princípios para acompanhar o roadmap](#-princípios-para-acompanhar-o-roadmap)

---

<a id="visao-geral"></a>

## 👁️ 1. Visão geral

```mermaid
flowchart TD
    A["Etapa 0<br/>Levantamento e especificação"] --> B["Etapa 1<br/>Modelagem e arquitetura"]
    B --> C["Etapa 2<br/>Fundação técnica"]
    C --> D["Etapa 3<br/>MVP: contas e exames"]
    D --> E{"Escopo de extração automática<br/>definido e validado?"}
    E -->|Sim| F["Etapa 4<br/>Processamento de documentos"]
    E -->|Ainda não| G["Consolidar importação,<br/>armazenamento e cadastro manual"]
    G --> F
    F --> H["Etapa 5<br/>Histórico e visualização"]
    H --> I["Etapa 6<br/>Validação e aprimoramento"]
    I --> J["Etapa 7<br/>Expansão gradual"]
```

<a id="etapas-e-entregaveis"></a>

## 🧱 2. Etapas e entregáveis

### 📝 Etapa 0 — Levantamento e especificação

**Objetivo:** transformar a ideia do BioTrace em uma definição de produto compreensível, verificável e compartilhada pelos responsáveis.

Atividades:
- Consolidar as respostas do questionário de Engenharia de Software.
- Definir fronteiras do sistema, atores e permissões.
- Identificar requisitos funcionais, não funcionais e regras de negócio.
- Resolver os pontos em aberto que afetam o escopo inicial.
- Registrar riscos, restrições e decisões.

Entregáveis:
- Documento de requisitos (SRS) evoluído e validado.
- Lista de requisitos identificados e rastreáveis.
- Glossário inicial do domínio.
- Registro de decisões e questões pendentes.

**Critério para avançar:** escopo do primeiro incremento compreendido e requisitos prioritários suficientemente claros para orientar a modelagem.

### 🏛️ Etapa 1 — Modelagem e arquitetura

**Objetivo:** representar o funcionamento esperado e definir uma arquitetura inicial coerente com os requisitos.

Atividades:
- Elaborar diagrama de casos de uso.
- Elaborar diagramas de atividades dos fluxos prioritários.
- Elaborar diagramas de sequência para interações importantes.
- Modelar entidades e relacionamentos do domínio.
- Definir componentes e responsabilidades da aplicação.
- Avaliar requisitos de segurança, privacidade e proteção de dados desde a concepção.

Entregáveis:
- Diagramas UML revisados.
- Modelo conceitual de dados.
- Visão inicial da arquitetura.
- Decisões técnicas registradas.

**Critério para avançar:** os fluxos principais, os dados tratados e as responsabilidades dos componentes estão compreendidos e revisados.

### ⚙️ Etapa 2 — Fundação técnica

**Objetivo:** preparar a estrutura mínima para desenvolver e executar a aplicação localmente.

Atividades:
- Organizar a estrutura do repositório e do projeto.
- Preparar o frontend e a API.
- Configurar a conexão com PostgreSQL.
- Integrar SQLAlchemy e Alembic.
- Definir configurações de ambiente e tratamento de segredos.
- Estabelecer convenções de código, versionamento e revisão.
- Preparar uma estratégia inicial de testes.

Entregáveis:
- Aplicação com estrutura inicial executável localmente.
- API e banco de dados conectados.
- Migrações iniciais funcionando.
- Instruções de execução e desenvolvimento.

**Critério para avançar:** ambiente local reproduzível e comunicação básica entre aplicação, API e banco de dados funcionando.

### 🚀 Etapa 3 — MVP: contas e gerenciamento de exames

**Objetivo:** entregar o primeiro núcleo funcional do BioTrace, priorizando o cadastro, a importação e o armazenamento de exames.

Atividades:
- Implementar cadastro e autenticação conforme o escopo aprovado.
- Definir a associação entre conta, pessoa e histórico.
- Implementar autorização e controle de acesso essenciais.
- Permitir cadastro manual de exames.
- Permitir envio dos documentos aceitos no primeiro escopo.
- Armazenar o documento original e seus metadados.
- Implementar consulta e gerenciamento básico dos exames.
- Definir o comportamento de exclusão e recuperação.

Entregáveis:
- Fluxo inicial de conta e acesso.
- Cadastro manual de exames.
- Importação e armazenamento de documentos.
- Consulta básica dos exames cadastrados.

**Critério para avançar:** o usuário consegue acessar sua conta, cadastrar exames, importar documentos e consultar os registros, respeitando as regras de acesso definidas.

> **Limite importante:** o questionário definiu cadastro, importação e armazenamento como objetivo da primeira versão, mas ainda não confirmou se a extração automática fará parte desse primeiro incremento. Essa decisão deve ser tomada antes de tratar a extração como requisito do MVP.

### 📄 Etapa 4 — Processamento de documentos

**Objetivo:** transformar documentos importados em resultados estruturados, com rastreabilidade e possibilidade de conferência.

Atividades:
- Definir os formatos de laudo inicialmente suportados.
- Implementar extração convencional de texto e OCR conforme necessário.
- Identificar os campos relevantes do hemograma completo.
- Registrar a origem dos dados extraídos.
- Definir como será avaliada a confiança da extração.
- Solicitar conferência humana quando a confiança não atender aos critérios definidos.
- Permitir correções e manter o histórico de alterações.
- Tratar documentos ilegíveis ou não reconhecidos.

Entregáveis:
- Pipeline de processamento para os formatos priorizados.
- Resultados estruturados associados ao documento original.
- Fluxo de conferência e correção.
- Registro de proveniência e alterações.

**Critério para avançar:** os resultados processados podem ser conferidos, corrigidos e rastreados até o documento de origem.

### 📈 Etapa 5 — Histórico e visualização

**Objetivo:** tornar os dados cadastrados úteis para consulta e acompanhamento ao longo do tempo.

Atividades:
- Organizar resultados por pessoa, exame e data.
- Exibir resultados em tabelas.
- Construir gráficos para indicadores selecionados.
- Permitir comparação entre exames escolhidos pelo usuário.
- Preservar e apresentar unidades e intervalos de referência com sua origem.
- Implementar filtros prioritários.
- Avaliar exportação em PDF e CSV conforme a priorização do produto.

Entregáveis:
- Histórico consultável.
- Tabelas e gráficos.
- Comparação entre coletas.
- Filtros e exportações priorizados.

**Critério para avançar:** o usuário consegue localizar e comparar resultados sem perder o contexto de unidade, data e referência laboratorial.

### 🧪 Etapa 6 — Validação e aprimoramento

**Objetivo:** avaliar a qualidade do produto e corrigir problemas identificados antes de ampliar seu alcance.

Atividades:
- Realizar testes funcionais e de integração.
- Avaliar a qualidade da extração nos documentos suportados.
- Revisar controles de acesso e proteção de dados.
- Avaliar usabilidade com um grupo piloto.
- Corrigir falhas e melhorar fluxos prioritários.
- Documentar limitações conhecidas.

Entregáveis:
- Registro de testes e problemas encontrados.
- Correções priorizadas.
- Avaliação do piloto.
- Decisão fundamentada sobre a próxima expansão.

**Critério para avançar:** os fluxos essenciais apresentam qualidade suficiente para a próxima etapa, com limitações conhecidas e documentadas.

### 🌱 Etapa 7 — Expansão gradual

**Objetivo:** ampliar as capacidades do BioTrace com base em evidências de uso, requisitos validados e capacidade da equipe.

Possibilidades a avaliar:
- Suporte a outros tipos de exames.
- Melhorias de acessibilidade e experiência.
- Compartilhamento autorizado com outras pessoas e profissionais.
- Notificações opcionais.
- Identificação de tendências no histórico.
- Recursos de análise de dados e Machine Learning.
- Aplicações educativas, sempre respeitando os limites clínicos e regulatórios.
- Aplicações móveis e integrações externas.

Essas possibilidades não representam compromissos de implementação imediata. Cada uma deverá passar por avaliação de valor, viabilidade, riscos e requisitos.

<a id="dependencias-e-decisoes"></a>

## 🔗 3. Dependências e decisões importantes

| Decisão ou dependência | Por que importa | Situação |
|---|---|---|
| Regras de conta, perfil e compartilhamento | Afetam autenticação, autorização e modelo de dados. | A detalhar |
| Escopo de arquivos do primeiro incremento | Define validação, armazenamento e limites de upload. | A definir |
| Extração automática no MVP | Altera o escopo e os critérios de conclusão da primeira versão. | Em aberto |
| Campos do hemograma | Orientam o modelo de dados e o processamento. | A especificar |
| Critério de confiança da extração | Define quando solicitar conferência humana. | A definir |
| Unidades e intervalos de referência | Evitam comparações incorretas entre resultados. | A especificar |
| Política de retenção e exclusão | Afeta armazenamento, recuperação, backups e privacidade. | A definir |
| Consentimento para pesquisa | Necessário antes de qualquer uso científico de dados pessoais. | Futuro; exige governança |

<a id="relacao-com-diagramas"></a>

## 🧩 4. Relação com os demais diagramas

Este roadmap oferece a visão macro. Os demais diagramas detalharão partes específicas:

| Artefato | Pergunta que responde |
|---|---|
| Diagrama de casos de uso | Quem interage com o BioTrace e com quais funcionalidades? |
| Diagrama de atividades | Quais etapas compõem cada processo? |
| Diagrama de sequência | Como os componentes colaboram durante uma interação? |
| Diagrama de classes | Quais entidades e relações estruturam o domínio? |
| Diagrama de componentes | Como as partes da aplicação são organizadas? |

<a id="principios-roadmap"></a>

## 🧭 5. Princípios para acompanhar o roadmap

- **Evolução incremental:** entregar partes utilizáveis e aprender com cada etapa.
- **Rastreabilidade:** relacionar funcionalidades implementadas aos requisitos correspondentes.
- **Segurança desde a concepção:** não adiar decisões essenciais de privacidade e proteção de dados.
- **Escopo explícito:** distinguir o que está confirmado, o que está em desenvolvimento e o que é apenas possibilidade futura.
- **Validação conjunta:** revisar decisões e entregáveis com Murilo e Caio.
- **Adaptação responsável:** reorganizar etapas quando evidências ou decisões justificarem a mudança.

---

<div align="center">

**BioTrace** · Diagrama de Etapas do Projeto

</div>
