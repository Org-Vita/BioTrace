# 🧠 BioTrace — Engenharia de Software

## 📋 Registro do levantamento inicial de requisitos

**Status:** questionário respondido; decisões iniciais registradas e ainda sujeitas a refinamento. Este documento é a referência de continuidade do levantamento, não um SRS final.

## 📑 Índice

1. [🧬 Contexto do projeto](#-contexto-do-projeto)
2. [📝 Respostas do questionário](#-respostas-do-questionário)
   - [2.1 Usuários e contas](#21-usuários-e-contas)
   - [2.2 Gerenciamento de exames](#22-gerenciamento-de-exames)
   - [2.3 Extração e processamento](#23-extração-e-processamento)
   - [2.4 Histórico e visualização](#24-histórico-e-visualização)
   - [2.5 Inteligência e análise de dados](#25-inteligência-e-análise-de-dados)
   - [2.6 Segurança e privacidade](#26-segurança-e-privacidade)
   - [2.7 Notificações e experiência](#27-notificações-e-experiência)
   - [2.8 Desenvolvimento e escopo](#28-desenvolvimento-e-escopo)
3. [✅ Síntese das decisões](#-síntese-das-decisões)
4. [❓ Pontos que precisam de esclarecimento](#-pontos-que-precisam-de-esclarecimento)
   - [4.1 Contas, perfis e compartilhamento](#41-contas-perfis-e-compartilhamento)
   - [4.2 Arquivos e armazenamento](#42-arquivos-e-armazenamento)
   - [4.3 Extração e conferência](#43-extração-e-conferência)
   - [4.4 Resultados e referências](#44-resultados-e-referências)
   - [4.5 Privacidade, pesquisa e segurança](#45-privacidade-pesquisa-e-segurança)
   - [4.6 Escopo da primeira versão](#46-escopo-da-primeira-versão)
5. [⚠️ Alertas de engenharia e recomendações](#️-alertas-de-engenharia-e-recomendações)
6. [🚀 Próximos passos de Engenharia de Software](#-próximos-passos-de-engenharia-de-software)
7. [🔄 Instruções para continuidade](#-instruções-para-continuidade)

---

<a id="contexto-do-projeto"></a>

## 🧬 1. Contexto do projeto

O BioTrace é uma plataforma web para organizar exames laboratoriais e acompanhar resultados ao longo do tempo. O primeiro domínio será o de exames de sangue, começando pelo **hemograma completo**. A prioridade inicial é construir um produto funcional para cadastro, importação e armazenamento de exames.

### Stack tecnológica inicial

| Camada | Tecnologia |
|---|---|
| Frontend | HTML, CSS e JavaScript |
| Backend | Python + FastAPI |
| Banco de dados | PostgreSQL |
| ORM | SQLAlchemy |
| Migrações | Alembic |

A stack é uma decisão inicial e poderá ser revista conforme a arquitetura evoluir.

### Princípios já estabelecidos

- A primeira plataforma será web; uma versão mobile poderá ser considerada futuramente.
- O foco inicial é a organização e o acompanhamento longitudinal dos exames.
- O processamento de documentos deverá permitir conferência e correção dos dados extraídos.
- O processamento será iniciado mediante solicitação do usuário.
- Notificações serão opcionais: só serão enviadas se o usuário optar por recebê-las.
- O sistema não deverá apresentar alertas ou resultados como diagnósticos médicos.
- Funcionalidades futuras não devem ser descritas como implementadas.
- Privacidade, segurança e autorização de acesso são requisitos de concepção.

<a id="respostas-do-questionario"></a>

## 📝 2. Respostas do questionário

As respostas abaixo registram as escolhas fornecidas durante o levantamento.

### 2.1 Usuários e contas

| Código | Pergunta | Resposta |
|---|---|---|
| 1.1 | Quem poderá utilizar o BioTrace? | **A — Qualquer pessoa.** |
| 1.2 | Uma conta poderá administrar vários perfis? | **B — Não, cada pessoa terá sua própria conta.** |
| 1.3 | Uma pessoa cujo perfil foi cadastrado por outra poderá ter sua própria conta e acessar esse perfil? | **C — Sim, dependendo da autorização do administrador do perfil.** |
| 1.4 | Como será feito o cadastro? | **C — E-mail e senha, e Google.** |
| 1.5 | Haverá diferentes níveis de permissão? | **B — Sim, com permissões personalizadas.** |

### 2.2 Gerenciamento de exames

| Código | Pergunta | Resposta |
|---|---|---|
| 2.1 | Quais formatos serão aceitos? | **C — PDF, imagens e outros documentos.** |
| 2.2 | O usuário poderá cadastrar exames manualmente? | **C — Sim, como alternativa à importação.** |
| 2.3 | O usuário poderá editar resultados extraídos? | **B — Sim, mantendo registro das alterações.** |
| 2.4 | O sistema deverá identificar exames duplicados? | **B — Apenas avisar sobre possíveis duplicatas.** |
| 2.5 | O usuário poderá excluir exames? | **B — Sim, com possibilidade de recuperação.** |

### 2.3 Extração e processamento

| Código | Pergunta | Resposta |
|---|---|---|
| 3.1 | Como serão extraídos os resultados? | **C — Combinação de extração convencional de texto e OCR.** |
| 3.2 | Quando ocorrerá o processamento? | **B — Somente quando o usuário solicitar.** |
| 3.3 | Será necessário conferir os resultados antes de incorporá-los ao histórico? | **C — Depende da confiança da extração.** |
| 3.4 | O sistema identificará o laboratório de origem? | **C — Somente se essa informação estiver no documento.** |
| 3.5 | O sistema reconhecerá diferentes formatos de laudos? | **B — Começar com poucos formatos e expandir.** |

### 2.4 Histórico e visualização

| Código | Pergunta | Resposta |
|---|---|---|
| 4.1 | Como os resultados serão apresentados? | **C — Tabelas e gráficos.** |
| 4.2 | Como será feita a comparação entre exames? | **B — O usuário escolherá os exames.** |
| 4.3 | Como serão apresentados os valores de referência? | **C — Referências do laboratório e referências padronizadas, deixando clara a origem.** |
| 4.4 | Quais filtros estarão disponíveis? | **D — Data, tipo de exame e biomarcador.** |
| 4.5 | Quais formatos de exportação serão oferecidos? | **C — PDF e CSV.** |

### 2.5 Inteligência e análise de dados

| Código | Pergunta | Resposta |
|---|---|---|
| 5.1 | O sistema identificará tendências? | **B — Em versões futuras.** |
| 5.2 | Haverá explicações sobre biomarcadores? | **B — Não inicialmente.** |
| 5.3 | O projeto pretende utilizar Machine Learning? | **A — Sim, como parte importante da evolução.** |
| 5.4 | Haverá alertas sobre resultados fora dos intervalos de referência? | **A — Sim.** |
| 5.5 | O sistema fará interpretações clínicas ou diagnósticos? | **B — Futuramente, com validação e supervisão profissional.** |

### 2.6 Segurança e privacidade

| Código | Pergunta | Resposta |
|---|---|---|
| 6.1 | Os documentos originais serão armazenados? | **C — Sim, com opção de exclusão.** |
| 6.2 | Os dados serão criptografados? | **A — Sim, em trânsito e em armazenamento.** |
| 6.3 | O usuário poderá solicitar exclusão da conta e dos dados? | **A — Sim, observadas as obrigações legais aplicáveis.** |
| 6.4 | Os dados poderão ser utilizados em pesquisas científicas? | **A — Sim, mediante consentimento e proteção adequada.** |
| 6.5 | A adequação à LGPD será feita desde o início? | **B — Em uma etapa posterior.** |

### 2.7 Notificações e experiência

| Código | Pergunta | Resposta |
|---|---|---|
| 7.1 | Quais notificações poderão existir? | **A e C — Lembretes para novos exames e avisos sobre resultados.** |
| 7.2 | Por quais canais? | **C — Dentro da plataforma e por e-mail.** |
| 7.3 | O painel poderá ser personalizado? | **B — Não inicialmente.** |
| 7.4 | Acessibilidade estará presente desde a primeira versão? | **B — Em versões futuras.** |

**Regra complementar confirmada:** notificações são opt-in; só serão enviadas se o usuário quiser recebê-las.

### 2.8 Desenvolvimento e escopo

| Código | Pergunta | Resposta |
|---|---|---|
| 8.1 | Qual será o objetivo da primeira versão funcional? | **A — Cadastro, importação e armazenamento de exames.** |
| 8.2 | Qual será o ambiente inicial? | **A — Desenvolvimento local.** |
| 8.3 | Como será organizado o desenvolvimento? | **A — Scrum.** |
| 8.4 | Quando serão escritos testes automatizados? | **B — Depois das primeiras funcionalidades.** |
| 8.5 | Qual é a prioridade principal? | **A — Construir um produto funcional.** |

<a id="sintese-das-decisoes"></a>

## ✅ 3. Síntese das decisões

1. O BioTrace poderá ser utilizado por qualquer pessoa.
2. Cada pessoa terá sua própria conta. O acesso de outra pessoa a um perfil dependerá de autorização.
3. O cadastro será realizado por e-mail e senha ou por Google.
4. Haverá níveis de permissão personalizados.
5. O usuário poderá importar documentos e também cadastrar exames manualmente.
6. Resultados extraídos poderão ser corrigidos, mantendo registro das alterações.
7. Possíveis duplicatas serão sinalizadas, sem exclusão automática.
8. O processamento será iniciado quando solicitado pelo usuário.
9. A extração combinará leitura convencional de texto e OCR, começando por poucos formatos de laudo.
10. A necessidade de conferência dependerá da confiança da extração; o critério ainda precisa ser definido.
11. O histórico oferecerá tabelas, gráficos, filtros e comparação entre exames escolhidos pelo usuário.
12. Valores de referência poderão vir do laboratório ou de referências padronizadas, sempre identificando sua origem.
13. A exportação deverá contemplar PDF e CSV.
14. Identificação de tendências e Machine Learning fazem parte da evolução planejada, não necessariamente da primeira versão.
15. Poderão existir alertas para resultados fora dos intervalos de referência.
16. Qualquer futura interpretação clínica exigirá validação e supervisão profissional. O sistema não deverá apresentar diagnósticos como conclusões próprias.
17. Os documentos originais serão armazenados, com opção de exclusão.
18. A exclusão de conta e dados deverá respeitar as obrigações legais.
19. O uso de dados em pesquisa dependerá de consentimento e proteção adequada.
20. Notificações poderão lembrar o usuário de novos exames e avisar sobre resultados, mas serão opcionais.
21. O desenvolvimento começará localmente, com Scrum como referência de organização.
22. A primeira versão funcional priorizará cadastro, importação e armazenamento de exames.

<a id="pontos-em-aberto"></a>

## ❓ 4. Pontos que precisam de esclarecimento

As questões abaixo ainda não estão suficientemente detalhadas para se tornarem requisitos implementáveis.

### 4.1 Contas, perfis e compartilhamento

- Como uma pessoa concede autorização para outra acessar seus exames?
- A autorização poderá ser revogada?
- Quais permissões poderão ser concedidas (visualizar, importar, editar, exportar ou excluir)?
- Como será feito o vínculo entre uma conta e um perfil compartilhado?
- Como ocorrerá a associação de uma conta própria a um perfil previamente cadastrado por outra pessoa?

### 4.2 Arquivos e armazenamento

- Quais tipos de arquivo serão aceitos na primeira versão?
- Qual será o limite de tamanho por arquivo?
- Por quanto tempo os documentos excluídos poderão ser recuperados?
- Onde os documentos serão armazenados quando o sistema sair do ambiente local?

### 4.3 Extração e conferência

- Como será calculada a confiança da extração?
- Qual será o limite de confiança para dispensar a conferência?
- Quais informações serão extraídas de cada resultado (nome, valor, unidade, referência, data e outros campos)?
- Como serão tratados documentos ilegíveis ou formatos ainda não reconhecidos?

### 4.4 Resultados e referências

- Como serão mantidas as unidades originais e as unidades padronizadas?
- Como será identificada a referência correta para cada resultado?
- Como evitar comparações inadequadas entre métodos, unidades ou referências diferentes?
- Os alertas serão apenas informativos ou terão algum nível de prioridade?

### 4.5 Privacidade, pesquisa e segurança

- Como será obtido e registrado o consentimento para pesquisa?
- Como os dados serão desidentificados ou anonimizados antes de qualquer uso científico?
- Quais dados serão criptografados e como as chaves serão gerenciadas?
- Quais registros de auditoria serão mantidos?
- Como serão tratados backup, recuperação e exclusão definitiva?

### 4.6 Escopo da primeira versão

A resposta 8.1 define cadastro, importação e armazenamento como objetivo da primeira versão. É necessário detalhar se a importação inicial já terá extração automática ou se o usuário cadastrará os resultados manualmente após enviar o documento.

<a id="alertas-de-engenharia"></a>

## ⚠️ 5. Alertas de engenharia e recomendações

### 5.1 LGPD desde a concepção

Embora a resposta 6.5 tenha indicado tratar a adequação à LGPD em uma etapa posterior, o BioTrace lidará com dados pessoais sensíveis referentes à saúde. Portanto, privacidade, finalidade, minimização de dados, controle de acesso, segurança e direitos dos titulares precisam orientar o projeto desde a concepção. A documentação jurídica e os procedimentos podem amadurecer por etapas, mas não é adequado deixar a proteção de dados para depois.

### 5.2 Alertas não são diagnósticos

Um resultado fora do intervalo de referência não representa, por si só, um diagnóstico. Os alertas devem comunicar informações com contexto, indicar a referência utilizada e evitar conclusões clínicas automáticas.

### 5.3 Referências laboratoriais exigem contexto

Valores de referência podem variar conforme laboratório, método, unidade e características relevantes da pessoa. O sistema deve preservar o valor e a unidade originais, além da referência informada no documento, evitando comparações que induzam a interpretações incorretas.

### 5.4 Pesquisa científica exige governança

O consentimento para pesquisa deve ser específico, informado e separado da utilização normal do produto. O acesso aos dados deve ser limitado e o processo de desidentificação precisa ser planejado antes de qualquer uso científico.

### 5.5 Extração precisa ser verificável

O sistema deve preservar a origem do dado extraído e registrar correções. A automação não deve transformar uma leitura incerta em informação confirmada sem uma regra explícita de validação.

<a id="proximos-passos"></a>

## 🚀 6. Próximos passos de Engenharia de Software

Ordem sugerida para continuar o trabalho:

1. **Contexto e fronteiras do sistema:** definir o que faz parte do BioTrace e o que ficará fora dele.
2. **Atores e permissões:** detalhar tipos de usuário, contas, perfis e compartilhamento.
3. **Requisitos funcionais:** transformar as decisões em requisitos identificados, claros e testáveis.
4. **Requisitos não funcionais:** especificar segurança, privacidade, desempenho, disponibilidade, acessibilidade e confiabilidade.
5. **Regras de negócio:** definir comportamentos e restrições do domínio.
6. **Casos de uso e fluxos:** documentar as interações principais.
7. **Modelagem de dados:** elaborar o modelo conceitual e o modelo entidade-relacionamento.
8. **Arquitetura:** detalhar frontend, API, backend, banco de dados e processamento de documentos.
9. **Backlog:** decompor o primeiro marco em tarefas pequenas e verificáveis.

**Este questionário não é um SRS final.** Ele registra as decisões iniciais e servirá de base para a especificação formal.

<a id="instrucoes-continuidade"></a>

## 🔄 7. Instruções para continuidade

Ao retomar o trabalho, considerar este arquivo como fonte de referência das decisões iniciais do BioTrace.

- Não perguntar novamente o que já está respondido, a menos que exista contradição ou necessidade de revisão.
- Diferenciar decisões confirmadas, hipóteses, recomendações e pontos em aberto.
- Não inventar funcionalidades nem apresentar itens futuros como implementados.
- Ao propor requisitos, torná-los claros, verificáveis e identificáveis (por exemplo, `RF-001`, `RNF-001` e `RN-001`).
- Construir a especificação com participação de Murilo e Caio, justificando decisões importantes.
- Atualizar este documento ou criar versões posteriores quando decisões forem alteradas.
- Manter o escopo inicial focado em cadastro, importação e armazenamento de exames, sem antecipar toda a visão futura do produto.
