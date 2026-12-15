<div align="center">

# BioTrace

### Ciência, Tecnologia e Inovação em Saúde

Uma maneira mais simples de organizar, acompanhar e compreender seus exames laboratoriais.

**Centralize. Organize. Acompanhe.**

<br>

![Status](https://img.shields.io/badge/status-em%20planejamento-0F766E?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-web-0F766E?style=flat-square)
![Primeiro exame](https://img.shields.io/badge/primeiro%20exame-hemograma%20completo-0F766E?style=flat-square)

<br>

[Sobre](#sobre-o-projeto) ·
[Funcionalidades](#funcionalidades-planejadas) ·
[Escopo inicial](#escopo-inicial) ·
[Privacidade](#privacidade-e-segurança) ·
[Evolução](#evolução-do-projeto) ·
[Equipe](#equipe) ·
[Documentação](#documentação)

</div>

> [!NOTE]
> **Em planejamento e estruturação.** As definições de propósito, escopo, funcionalidades e requisitos estão sendo organizadas para orientar o desenvolvimento. Ainda não existe uma versão funcional disponível.

---

## Sobre o projeto

O **BioTrace** é uma iniciativa independente de tecnologia em saúde que propõe uma plataforma digital para centralizar exames laboratoriais, organizar resultados e acompanhar sua evolução ao longo do tempo.

A proposta nasce de um problema cotidiano: exames realizados em diferentes períodos e laboratórios acabam distribuídos entre documentos, dispositivos e plataformas, dificultando a consulta ao histórico e a comparação dos resultados. O BioTrace busca tornar esse processo mais simples, reunindo as informações em um único ambiente e permitindo que cada pessoa acompanhe seu histórico com mais praticidade.

### O problema

Acompanhar resultados laboratoriais pode ser uma tarefa fragmentada:

- Exames ficam armazenados em diferentes arquivos e dispositivos.
- Consultar resultados antigos exige localizar documentos anteriores.
- Comparar indicadores entre diferentes coletas pode ser trabalhoso.
- Informações laboratoriais nem sempre são apresentadas de maneira integrada.

### A proposta

Uma aplicação web construída em torno de seis ideias:

| Princípio | O que significa |
|---|---|
| **Centralização** | Reunir exames laboratoriais em um único histórico. |
| **Organização** | Estruturar resultados e documentos por perfil. |
| **Acompanhamento** | Visualizar mudanças nos indicadores ao longo do tempo. |
| **Comparação** | Consultar resultados de diferentes coletas. |
| **Compreensão** | Facilitar o entendimento das informações laboratoriais. |
| **Compartilhamento** | Permitir o acesso autorizado a informações selecionadas. |

---

## Funcionalidades planejadas

| Recurso | Descrição |
|---|---|
| **Importação de exames** | Envio de documentos laboratoriais em PDF. |
| **Extração de resultados** | Identificação e organização dos dados presentes nos documentos. |
| **Histórico** | Centralização de exames por perfil. |
| **Gráficos** | Visualização da evolução dos indicadores. |
| **Comparação** | Consulta de resultados entre diferentes coletas. |
| **Diário de saúde** | Registro de sintomas, medicamentos e observações. |
| **Compartilhamento** | Acesso autorizado a exames e históricos selecionados. |

> As funcionalidades apresentadas representam o escopo planejado. A implementação ocorrerá progressivamente.

---

## Escopo inicial

O desenvolvimento começará pelos exames de sangue, tendo o **hemograma completo** como primeiro tipo de exame contemplado. A primeira versão será uma aplicação web, acessível por navegadores em computadores e dispositivos móveis.

### Fluxo de utilização previsto

```mermaid
flowchart LR
    A["Importação<br/>do exame em PDF"] --> B["Identificação do formato<br/>e extração dos resultados"]
    B --> C["Sinalização do que não foi<br/>reconhecido com segurança"]
    C --> D["Conferência e correção<br/>pelo usuário"]
    D --> E["Estruturação e<br/>armazenamento"]
    E --> F["Inclusão no histórico<br/>do perfil"]
```

O documento original também será mantido associado aos resultados extraídos.

---

## Privacidade e segurança

A proteção das informações é um princípio fundamental do BioTrace. Como a plataforma trabalha com dados pessoais sensíveis, privacidade e segurança devem orientar sua arquitetura e seu desenvolvimento desde o início.

Entre os princípios previstos:

- Controle de acesso por perfil.
- Permissões específicas para compartilhamento.
- Registro de acessos.
- Possibilidade de revogar compartilhamentos.
- Controles de exportação e exclusão de informações.
- Proteção dos documentos originais e dos resultados armazenados.

> [!IMPORTANT]
> **A confiança dos usuários e a proteção de suas informações não são negociáveis.**

---

## Evolução do projeto

O BioTrace será desenvolvido em etapas, priorizando a construção de uma aplicação útil e confiável.

| Horizonte | Direção |
|---|---|
| **Curto prazo** | Construção da aplicação, importação de exames e organização do histórico. |
| **Médio prazo** | Expansão dos tipos de exames e aprimoramento do acompanhamento. |
| **Longo prazo** | Exploração de recursos avançados de análise de dados e inteligência artificial, além de possíveis iniciativas de pesquisa. |

Novas tecnologias serão consideradas conforme a maturidade e as necessidades da aplicação.

---

## Equipe

O BioTrace é idealizado e desenvolvido por seus dois coidealizadores.

<div align="center">

<table>
  <tr>
    <td align="center" width="240">
      <a href="https://github.com/MuriStack">
        <img src="https://github.com/MuriStack.png?size=240" width="96" alt="Foto de perfil de Murilo no GitHub"><br>
        <strong>Murilo</strong>
      </a>
      <br>Coidealizador
    </td>
    <td align="center" width="240">
      <a href="https://github.com/CaioStack">
        <img src="https://github.com/CaioStack.png?size=240" width="96" alt="Foto de perfil de Caio no GitHub"><br>
        <strong>Caio</strong>
      </a>
      <br>Coidealizador
    </td>
  </tr>
</table>

</div>

---

## Documentação

A documentação complementar está organizada na pasta [`docs/`](docs/):

- [Visão geral do projeto](docs/PROJECT_OVERVIEW.md)

---

<div align="center">

**BioTrace** · Organizando informações para acompanhar a evolução da saúde.

</div>
