\<div align="center">

# BioTrace

### Ciência, Tecnologia e Inovação em Saúde

Uma maneira mais simples de organizar, acompanhar e compreender seus exames laboratoriais.

\<br>

**Centralize. Organize. Acompanhe.**

\</div>

---

## Sobre o projeto

O **BioTrace** é uma iniciativa independente de tecnologia em saúde que propõe uma plataforma digital para centralizar exames laboratoriais, organizar resultados e acompanhar sua evolução ao longo do tempo.

A proposta nasce de um problema cotidiano: exames realizados em diferentes períodos e laboratórios acabam distribuídos entre documentos, dispositivos e plataformas, dificultando a consulta ao histórico e a comparação dos resultados.

O BioTrace busca tornar esse processo mais simples, reunindo informações em um único ambiente e permitindo que cada pessoa acompanhe seu histórico com mais praticidade.

## O problema que queremos resolver

Acompanhar resultados laboratoriais pode ser uma tarefa fragmentada.

- Exames ficam armazenados em diferentes arquivos e dispositivos.
- Consultar resultados antigos exige localizar documentos anteriores.
- Comparar indicadores entre diferentes coletas pode ser trabalhoso.
- Informações laboratoriais nem sempre são apresentadas de maneira integrada.

O BioTrace propõe uma solução para centralizar essas informações e facilitar seu acompanhamento.

## O que estamos desenvolvendo

A proposta é construir uma aplicação web que permita:

- **Centralização:** reunir exames laboratoriais em um único histórico.
- **Organização:** estruturar resultados e documentos por perfil.
- **Acompanhamento:** visualizar mudanças nos indicadores ao longo do tempo.
- **Comparação:** consultar resultados de diferentes coletas.
- **Compreensão:** facilitar o entendimento das informações laboratoriais.
- **Compartilhamento:** permitir o acesso autorizado a informações selecionadas.

## Escopo inicial

O desenvolvimento começará pelos exames de sangue, tendo o **hemograma completo** como primeiro tipo de exame contemplado.

A primeira versão será uma aplicação web, acessível por navegadores em computadores e dispositivos móveis.

### Fluxo de utilização previsto

1. O usuário importa um exame em PDF.
2. O sistema identifica o formato do documento e realiza a extração dos resultados.
3. Informações que não puderem ser reconhecidas com segurança são sinalizadas.
4. O usuário confere e corrige os campos necessários.
5. Os resultados são estruturados e armazenados.
6. O exame passa a integrar o histórico do perfil correspondente.

O documento original também será mantido associado aos resultados extraídos.

## Funcionalidades planejadas

| Recurso                | Descrição                                                       |
| ---------------------- | --------------------------------------------------------------- |
| Importação de exames   | Envio de documentos laboratoriais em PDF.                       |
| Extração de resultados | Identificação e organização dos dados presentes nos documentos. |
| Histórico              | Centralização de exames por perfil.                             |
| Gráficos               | Visualização da evolução dos indicadores.                       |
| Comparação             | Consulta de resultados entre diferentes coletas.                |
| Diário de saúde        | Registro de sintomas, medicamentos e observações.               |
| Compartilhamento       | Acesso autorizado a exames e históricos selecionados.           |

> As funcionalidades apresentadas representam o escopo planejado. A implementação ocorrerá progressivamente.

## Privacidade e segurança

A proteção das informações é um princípio fundamental do BioTrace.

Como a plataforma trabalha com dados pessoais sensíveis, privacidade e segurança devem orientar sua arquitetura e seu desenvolvimento desde o início.

Entre os princípios previstos estão:

- Controle de acesso por perfil.
- Permissões específicas para compartilhamento.
- Registro de acessos.
- Possibilidade de revogar compartilhamentos.
- Controles de exportação e exclusão de informações.
- Proteção dos documentos originais e dos resultados armazenados.

**A confiança dos usuários e a proteção de suas informações não são negociáveis.**

## Evolução do projeto

O BioTrace será desenvolvido em etapas, priorizando a construção de uma aplicação útil e confiável.

| Horizonte   | Direção                                                                                                                    |
| ----------- | -------------------------------------------------------------------------------------------------------------------------- |
| Curto prazo | Construção da aplicação, importação de exames e organização do histórico.                                                  |
| Médio prazo | Expansão dos tipos de exames e aprimoramento do acompanhamento.                                                            |
| Longo prazo | Exploração de recursos avançados de análise de dados e inteligência artificial, além de possíveis iniciativas de pesquisa. |

Novas tecnologias serão consideradas conforme a maturidade e as necessidades da aplicação.

## Equipe

O BioTrace é idealizado e desenvolvido por seus dois coidealizadores:

\<div align="center">

\<table>   \<tr>     \<td align="center" width="50%">       \<a href="[https://github.com/MuriStack](https://github.com/MuriStack)">         \<img src="[https://github.com/MuriStack.png?size=240](https://github.com/MuriStack.png?size=240)" width="120" alt="Foto de perfil de Murilo no GitHub">         \<br>         \<strong>Murilo Belizário\</strong>       \</a>       \<br>       Coidealizador     \</td>     \<td align="center" width="50%">       \<a href="[https://github.com/CaioStack](https://github.com/CaioStack)">         \<img src="[https://github.com/CaioStack.png?size=240](https://github.com/CaioStack.png?size=240)" width="120" alt="Foto de perfil de Caio no GitHub">         \<br>         \<strong>Caio\</strong>       \</a>       \<br>       Coidealizador     \</td>   \</tr> \</table>

\</div>

## Estado do projeto

**Em planejamento e estruturação.**

As definições iniciais de propósito, escopo, funcionalidades e requisitos estão sendo organizadas para orientar o desenvolvimento.

Ainda não existe uma versão funcional disponível.

## Documentação

A documentação complementar do projeto está organizada na pasta [`docs/`](docs/).

- [Visão geral do projeto](docs/PROJECT_OVERVIEW.md)

---

\<div align="center">

**BioTrace**

Ciência, Tecnologia e Inovação em Saúde.

*Organizando informações para acompanhar a evolução da saúde.*

\</div>
