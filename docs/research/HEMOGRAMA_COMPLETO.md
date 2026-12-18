# 🩸 Hemograma completo: fundamentos, componentes e aplicação no BioTrace

## 📑 Índice

[🧭 Como usar este material](#-como-usar-este-material) ·
[🩸 1. O sangue](#-1-o-sangue) ·
[🌱 2. Hematopoiese](#-2-hematopoiese) ·
[🧪 3. O hemograma](#-3-o-hemograma) ·
[🔴 4. Série vermelha](#-4-série-vermelha) ·
[⚪ 5. Série branca](#-5-série-branca) ·
[🟣 6. Plaquetas](#-6-plaquetas) ·
[🔬 7. Esfregaço e microscopia](#-7-esfregaço-sanguíneo-e-microscopia) ·
[📏 8. Unidades e referências](#-8-unidades-e-intervalos-de-referência) ·
[⚠️ 9. Limitações e interferências](#-9-limitações-e-interferências) ·
[🧠 10. Leitura integrada](#-10-como-pensar-sobre-um-hemograma) ·
[💻 11. Aplicação no BioTrace](#-11-aplicação-no-biotrace) ·
[📖 12. Glossário](#-12-glossário) ·
[📚 Referências](#-referências-e-leituras)

---

## 🧭 Como usar este material

Este documento foi elaborado como material de estudo aprofundado e como referência de domínio para o BioTrace. Ele começa pela biologia do sangue, avança para os componentes do hemograma e termina com questões de qualidade de dados e estruturação computacional.

A sequência importa: compreender o que está sendo medido ajuda a evitar que um sistema trate nomes, números, unidades e intervalos de referência como se fossem apenas texto.

**Objetivos de aprendizagem**

Ao estudar este material, espera-se que você consiga:

- explicar a composição geral do sangue e a função dos seus principais elementos;
- descrever, em nível introdutório, como as células sanguíneas são produzidas;
- reconhecer os principais parâmetros das séries vermelha, branca e plaquetária;
- distinguir contagem, concentração, proporção, índice calculado e observação morfológica;
- compreender por que unidades e intervalos de referência precisam preservar o contexto do laboratório;
- identificar limitações de um hemograma e situações em que são necessários exames complementares;
- traduzir um laudo em dados estruturados sem perder a informação original.

> **Limite de uso:** este é um material educacional e de engenharia. Não substitui formação em saúde, avaliação profissional, protocolos laboratoriais ou orientação clínica. Um resultado isolado não estabelece, por si só, um diagnóstico.

---

## 🩸 1. O sangue

O sangue é um tecido conjuntivo especializado que circula pelo sistema cardiovascular. Ele participa do transporte de gases, nutrientes, hormônios e resíduos metabólicos; contribui para a defesa do organismo; e participa da manutenção da temperatura, do equilíbrio ácido-base e da hemostasia — conjunto de mecanismos que limita perdas sanguíneas após uma lesão vascular.

De forma didática, o sangue pode ser dividido em duas grandes partes: **plasma** e **elementos figurados**.

### 1.1 Plasma

O plasma é a porção líquida do sangue. É composto principalmente por água e contém proteínas, eletrólitos, nutrientes, hormônios, gases dissolvidos e produtos do metabolismo.

Entre suas proteínas estão:

- **Albumina:** contribui para a pressão oncótica do plasma e transporta diversas substâncias.
- **Globulinas:** grupo heterogêneo que inclui proteínas de transporte e imunoglobulinas.
- **Fibrinogênio:** participa da coagulação, sendo convertido em fibrina durante a formação do coágulo.

O plasma não deve ser confundido com o soro. O soro é obtido após a coagulação e, por isso, não contém fibrinogênio funcional na mesma condição em que ele está presente no plasma.

### 1.2 Elementos figurados

Os elementos figurados são as células e fragmentos celulares presentes no sangue:

- **Hemácias ou eritrócitos:** células especializadas no transporte de oxigênio e parte do dióxido de carbono.
- **Leucócitos:** conjunto de células envolvidas em diferentes mecanismos de defesa.
- **Plaquetas ou trombócitos:** fragmentos celulares que participam da hemostasia.

O hemograma avalia principalmente a quantidade e características mensuráveis desses elementos. Ele não mede toda a composição química do plasma e não equivale a um painel bioquímico completo.

### 1.3 Por que o sangue é importante para o hemograma?

O hemograma transforma aspectos do sangue em medidas laboratoriais. Ele informa, por exemplo, quantas hemácias foram contadas em determinado volume, qual a concentração de hemoglobina, qual o volume médio das hemácias e quantos leucócitos e plaquetas foram identificados.

Essas medidas são diferentes entre si. Uma contagem celular não é a mesma coisa que uma concentração de proteína, e uma porcentagem não é a mesma coisa que uma contagem absoluta.

---

## 🌱 2. Hematopoiese

**Hematopoiese** é o processo de produção, diferenciação e maturação das células sanguíneas. Em seres humanos, durante a vida após o nascimento, a medula óssea é o principal local de produção das células do sangue.

### 2.1 Células-tronco hematopoéticas

A produção começa com células-tronco hematopoéticas, capazes de se autorrenovar e originar diferentes linhagens celulares. Por meio de sinais biológicos e etapas sucessivas de diferenciação, surgem células precursoras que amadurecem até formar os elementos encontrados no sangue periférico.

Em uma visão simplificada, a diferenciação dá origem a duas grandes linhas:

- **Linhagem mieloide:** origina, entre outras células, hemácias, megacariócitos (que liberam plaquetas), granulócitos e monócitos.
- **Linhagem linfoide:** origina linfócitos B, linfócitos T e células natural killer (NK).

Essa divisão é uma simplificação didática de uma rede de desenvolvimento mais complexa.

### 2.2 Eritropoiese

A **eritropoiese** é a produção de hemácias. Durante a maturação, os precursores passam por mudanças de tamanho, conteúdo celular e núcleo. A hemácia madura perde o núcleo e assume formato bicôncavo, característica que favorece sua flexibilidade e suas trocas gasosas.

A eritropoietina, hormônio produzido principalmente pelos rins, é um dos reguladores importantes desse processo. A disponibilidade de ferro, vitamina B12, folato e outros fatores também é relevante para a produção adequada de hemácias.

### 2.3 Leucopoiese

A **leucopoiese** corresponde à formação dos leucócitos. Cada tipo celular passa por uma trajetória de desenvolvimento própria. Neutrófilos, eosinófilos e basófilos pertencem ao grupo dos granulócitos; monócitos e linfócitos pertencem a outros grupos de leucócitos.

A presença de células imaturas no sangue periférico pode ter significado laboratorial e precisa ser interpretada no contexto apropriado. A nomenclatura e a capacidade de identificação variam conforme o método e o equipamento.

### 2.4 Trombopoiese

A **trombopoiese** é a produção de plaquetas. Na medula óssea, megacariócitos desenvolvem prolongamentos citoplasmáticos dos quais são liberadas plaquetas para a circulação. A trombopoietina é um dos principais reguladores desse processo.

### 2.5 Renovação e remoção

As células sanguíneas têm tempos de vida diferentes. Por isso, a produção precisa ser contínua. Células envelhecidas ou danificadas são removidas principalmente por órgãos e sistemas especializados, incluindo o baço e o fígado.

**Conexão com o BioTrace:** o hemograma é uma fotografia quantitativa de uma amostra em determinado momento. Ele não mostra diretamente toda a atividade da medula óssea nem explica sozinho por que uma contagem mudou.

---

## 🧪 3. O hemograma

O **hemograma completo** é um exame laboratorial que avalia quantitativa e, conforme o método e o laudo, qualitativamente as células do sangue. Em geral, reúne parâmetros da série vermelha, da série branca e das plaquetas. Alguns laudos incluem diferencial leucocitário automatizado e observações adicionais.

O conteúdo exato varia entre laboratórios, equipamentos, protocolos e solicitações médicas. Portanto, não existe uma única lista universal de campos que apareça em todos os laudos.

### 3.1 O que costuma compor o exame?

| Grupo | Exemplos de parâmetros |
|---|---|
| Série vermelha | Hemácias, hemoglobina, hematócrito, VCM, HCM, CHCM e RDW |
| Série branca | Leucócitos totais e diferencial leucocitário |
| Plaquetas | Contagem de plaquetas e, quando reportados, índices plaquetários |
| Observações | Comentários morfológicos, alertas instrumentais e revisão microscópica, quando aplicável |

### 3.2 Amostra e processamento

O hemograma costuma ser realizado a partir de sangue total coletado em tubo com anticoagulante apropriado, frequentemente EDTA. A amostra é homogeneizada e processada por um analisador hematológico. Dependendo do resultado, dos alertas do equipamento e dos protocolos do laboratório, pode ser necessária revisão de lâmina ou investigação adicional.

O equipamento pode combinar princípios como impedância elétrica, métodos ópticos, citometria de fluxo e técnicas fotométricas. A tecnologia utilizada depende do fabricante e do modelo. Não se deve presumir que todos os equipamentos medem cada parâmetro da mesma maneira.

### 3.3 Medido, calculado e observado

Um aspecto essencial para entender o laudo é distinguir a origem do resultado:

- **Medido:** obtido diretamente por um método analítico do equipamento.
- **Calculado:** derivado matematicamente de outros parâmetros.
- **Diferencial percentual:** representa a proporção de um tipo de leucócito entre os leucócitos contados.
- **Diferencial absoluto:** representa a quantidade estimada daquele tipo celular por volume.
- **Observação morfológica:** descrição baseada na avaliação de características celulares, automatizada ou microscópica conforme o contexto.

Essa distinção será importante para o modelo de dados do BioTrace.

---

## 🔴 4. Série vermelha

A série vermelha, também chamada de eritrograma, reúne medidas relacionadas às hemácias e à hemoglobina.

### 4.1 Hemácias (RBC)

A contagem de hemácias informa quantas células vermelhas existem em determinado volume de sangue. Pode aparecer como RBC, eritrócitos ou hemácias.

A contagem precisa ser interpretada junto a outros parâmetros. Um número de hemácias, isoladamente, não descreve a quantidade total de hemoglobina nem o volume ocupado por essas células.

**Unidades comuns:** milhões por microlitro (milhões/µL) ou (10^{12}/L).

### 4.2 Hemoglobina (Hb)

A hemoglobina é uma proteína presente nas hemácias. Sua estrutura contém grupos heme com ferro, permitindo a ligação reversível ao oxigênio. A hemoglobina é fundamental para o transporte de oxigênio dos pulmões aos tecidos.

A concentração de hemoglobina representa a quantidade dessa proteína em determinado volume de sangue.

**Unidades comuns:** g/dL ou g/L.

A concentração de hemoglobina é um parâmetro central na avaliação de anemia, mas seus limites dependem de características como idade, sexo, gestação, altitude e diretrizes adotadas. A Organização Mundial da Saúde publicou recomendações específicas em 2024, reforçando que a definição deve considerar a população e o contexto.

### 4.3 Hematócrito (Hct)

O hematócrito representa a fração do volume de sangue ocupada pelas hemácias. Geralmente é apresentado em porcentagem ou como fração decimal.

Ele não é a contagem de hemácias: duas amostras podem ter contagens celulares diferentes e hematócritos semelhantes, dependendo do volume das células.

### 4.4 Volume corpuscular médio (VCM / MCV)

O VCM representa o volume médio das hemácias e ajuda a descrever seu tamanho médio.

**Unidade comum:** femtolitro (fL).

Em contextos didáticos, as hemácias podem ser classificadas como microcíticas, normocíticas ou macrocíticas em relação ao intervalo de referência aplicável. Essas categorias descrevem o tamanho médio e não identificam, por si só, a causa de uma alteração.

### 4.5 Hemoglobina corpuscular média (HCM / MCH)

A HCM representa a quantidade média de hemoglobina por hemácia.

**Unidade comum:** picograma (pg).

Ela é diferente da concentração de hemoglobina: uma medida expressa quantidade média por célula; a outra expressa concentração em relação ao volume celular.

### 4.6 Concentração de hemoglobina corpuscular média (CHCM / MCHC)

A CHCM representa a concentração média de hemoglobina dentro do volume das hemácias.

**Unidades comuns:** g/dL ou g/L, conforme o sistema do laboratório.

HCM e CHCM não são sinônimos. Essa diferença deve ser preservada ao extrair e padronizar laudos.

### 4.7 Amplitude de distribuição dos eritrócitos (RDW)

O RDW descreve a variação de tamanho entre as hemácias, ou seja, o grau de heterogeneidade volumétrica. Pode ser reportado em formatos como RDW-CV (%) ou RDW-SD (fL), conforme o equipamento.

É importante não confundir RDW-CV e RDW-SD: são medidas relacionadas, mas não idênticas, e suas unidades diferem.

### 4.8 Fórmulas dos índices hematimétricos

Alguns índices são calculados a partir de outros parâmetros. As fórmulas abaixo são apresentadas para compreensão conceitual; o BioTrace deve preservar o valor efetivamente reportado pelo laboratório e não substituir silenciosamente um resultado por um recálculo próprio.

Considerando as unidades convencionais:

- **VCM (fL)** = hematócrito (%) × 10 ÷ hemácias (milhões/µL)
- **HCM (pg)** = hemoglobina (g/dL) × 10 ÷ hemácias (milhões/µL)
- **CHCM (g/dL)** = hemoglobina (g/dL) × 100 ÷ hematócrito (%)

As fórmulas dependem das unidades de entrada. Aplicá-las a números sem verificar as unidades pode produzir resultados incorretos.

---

## ⚪ 5. Série branca

A série branca, ou leucograma, avalia os leucócitos. Essas células participam da defesa do organismo, mas não atuam todas da mesma forma.

### 5.1 Leucócitos totais

A contagem total informa o número de leucócitos por volume de sangue. Ela reúne diferentes tipos celulares e não revela, sozinha, como essa população está distribuída.

**Unidades comuns:** células/µL, células/mm³ ou (10^9/L).

### 5.2 Diferencial leucocitário

O diferencial descreve a distribuição dos principais tipos de leucócitos. Pode ser apresentado em porcentagens, contagens absolutas ou ambas.

#### Neutrófilos

São granulócitos importantes na resposta imune inata. Participam da defesa contra microrganismos e podem migrar para tecidos onde há sinais de inflamação. Alguns laudos distinguem neutrófilos segmentados e bastonetes; outros apresentam categorias ou alertas diferentes.

#### Linfócitos

Incluem diferentes populações celulares, entre elas linfócitos B, linfócitos T e células NK. Participam do reconhecimento de antígenos, da produção de anticorpos e de respostas imunes celulares.

Um hemograma convencional não identifica necessariamente subtipos de linfócitos. Essa caracterização pode exigir exames específicos.

#### Monócitos

São células que circulam no sangue e podem se diferenciar em macrófagos ou células relacionadas nos tecidos. Participam da fagocitose, da apresentação de antígenos e da regulação de respostas inflamatórias.

#### Eosinófilos

São granulócitos envolvidos em respostas imunes, incluindo mecanismos relacionados a parasitas e processos alérgicos. Sua contagem deve ser interpretada com contexto clínico e laboratorial.

#### Basófilos

São granulócitos menos numerosos no sangue periférico. Participam de processos inflamatórios e de respostas de hipersensibilidade, liberando mediadores químicos.

### 5.3 Percentual e valor absoluto

O percentual de um tipo de leucócito indica sua participação relativa no total. O valor absoluto estima a quantidade daquele tipo celular por volume de sangue.

Uma fórmula didática é:

**Contagem absoluta = leucócitos totais × percentual ÷ 100**

Exemplo puramente matemático: se o total fosse 8.000 células/µL e uma população correspondesse a 25%, a contagem absoluta seria 2.000 células/µL.

O exemplo não representa um intervalo de referência nem uma interpretação clínica. Ele demonstra por que o percentual e o valor absoluto não devem ser tratados como o mesmo campo.

### 5.4 Células imaturas e alertas

Alguns laudos podem registrar células imaturas, formas jovens ou alertas emitidos pelo equipamento. A nomenclatura e a capacidade de identificação variam. Um alerta instrumental não é necessariamente um diagnóstico nem deve ser convertido automaticamente em uma afirmação clínica.

Quando houver revisão microscópica, o laudo pode apresentar uma descrição complementar. O sistema deve preservar o texto original e a origem dessa observação.

---

## 🟣 6. Plaquetas

As plaquetas são fragmentos celulares derivados dos megacariócitos da medula óssea. Participam da hemostasia primária: aderem a regiões lesionadas, são ativadas e interagem entre si para formar um tampão plaquetário inicial. Também interagem com proteínas e mecanismos da coagulação.

### 6.1 Contagem de plaquetas (PLT)

A contagem informa o número de plaquetas por volume de sangue.

**Unidades comuns:** plaquetas/µL ou (10^9/L).

A contagem é uma medida quantitativa. Ela não descreve completamente a função plaquetária.

### 6.2 Volume plaquetário médio (VPM / MPV)

Quando reportado, o VPM representa o volume médio das plaquetas.

**Unidade comum:** femtolitro (fL).

A disponibilidade e a confiabilidade desse índice podem variar conforme o equipamento e as condições pré-analíticas. Não se deve pressupor que todo laudo contenha VPM.

### 6.3 Outros índices plaquetários

Alguns analisadores reportam parâmetros adicionais, como distribuição do volume plaquetário ou fração de plaquetas imaturas. A nomenclatura, a metodologia e a disponibilidade variam entre plataformas.

### 6.4 Agregados plaquetários

A agregação de plaquetas na amostra pode interferir na contagem automatizada e produzir resultados artificialmente baixos ou sinalizações do equipamento. Quando houver suspeita de interferência, o laboratório pode seguir procedimentos específicos de verificação.

**Aplicação no BioTrace:** registrar alertas e comentários do laudo é importante. O sistema não deve interpretar automaticamente uma contagem como verdadeira quando o próprio documento indica possível interferência.

---

## 🔬 7. Esfregaço sanguíneo e microscopia

O esfregaço de sangue periférico é uma preparação em que uma pequena quantidade de sangue é espalhada em uma lâmina, corada e examinada ao microscópio.

Ele permite observar aspectos que uma contagem numérica não descreve integralmente, como:

- tamanho, forma e coloração das hemácias;
- variações morfológicas entre células;
- características dos leucócitos;
- presença de determinadas células imaturas;
- agrupamentos ou alterações plaquetárias.

A avaliação morfológica depende de preparação, coloração, qualidade da lâmina e experiência de quem realiza a análise. Nem todo hemograma inclui uma revisão microscópica. Ela pode ser solicitada ou realizada conforme critérios laboratoriais e alertas do equipamento.

Para o BioTrace, observações morfológicas devem ser armazenadas como resultados ou comentários com origem explícita, sem serem reduzidas a um número ou confundidas com a contagem automatizada.

---

## 📏 8. Unidades e intervalos de referência

### 8.1 O que é um intervalo de referência?

Um intervalo de referência é uma faixa estabelecida a partir de uma população de referência e de procedimentos estatísticos e laboratoriais definidos. Ele ajuda a contextualizar um resultado, mas não representa uma fronteira absoluta entre saúde e doença.

Um resultado fora do intervalo não confirma, sozinho, uma doença. Da mesma forma, um resultado dentro do intervalo não garante ausência de condições clínicas.

### 8.2 Por que os intervalos variam?

Os intervalos podem variar conforme:

- idade;
- sexo e características fisiológicas relevantes;
- gestação;
- população de referência;
- altitude e condições ambientais, quando pertinentes;
- método analítico e equipamento;
- critérios e validação do laboratório.

A Organização Mundial da Saúde publicou em 2024 diretrizes atualizadas sobre pontos de corte de hemoglobina para avaliação de anemia em indivíduos e populações. Essas diretrizes não autorizam aplicar um único valor indistintamente a todas as pessoas e situações.

### 8.3 Intervalo de referência não é meta universal

O BioTrace deve preservar o intervalo apresentado no laudo original. Se no futuro houver uma camada de referência padronizada, ela deverá ser identificada separadamente, com fonte, população, versão e critérios.

Não se deve substituir a faixa original por outra sem informar a mudança. Também não se deve comparar diretamente resultados de métodos diferentes sem avaliar se são comparáveis.

### 8.4 Unidades

Alguns exemplos de unidades encontradas em hemogramas:

| Parâmetro | Unidades que podem aparecer |
|---|---|
| Hemácias | milhões/µL; (10^{12}/L) |
| Hemoglobina | g/dL; g/L |
| Hematócrito | %; L/L |
| VCM | fL |
| HCM | pg |
| CHCM | g/dL; g/L |
| Leucócitos | células/µL; células/mm³; (10^9/L) |
| Diferencial | % e contagem absoluta por volume |
| Plaquetas | células/µL; (10^9/L) |
| VPM | fL |

Conversões de unidade só devem ser feitas quando a dimensão e a equivalência forem conhecidas. A unidade original precisa continuar armazenada, mesmo que exista uma representação padronizada.

### 8.5 Sinalizações do laboratório

Laudos podem usar marcações como alto, baixo, H, L, setas, asteriscos ou cores. O significado visual precisa ser interpretado conforme a legenda e o contexto do próprio documento.

O BioTrace deve registrar separadamente:
1. o valor extraído;
2. a unidade;
3. o intervalo de referência;
4. a sinalização original;
5. a origem da informação;
6. eventual valor padronizado calculado pelo sistema.

---

## ⚠️ 9. Limitações e interferências

Um resultado laboratorial depende de mais do que o equipamento. A qualidade do processo pode ser compreendida em três etapas.

### 9.1 Fase pré-analítica

Envolve tudo o que ocorre antes da análise, como identificação da pessoa, coleta, tipo de tubo, volume, homogeneização, transporte, armazenamento e tempo até o processamento.

Problemas nessa fase podem alterar a qualidade da amostra ou interferir em medidas específicas.

### 9.2 Fase analítica

É a etapa de medição pelo método laboratorial. Equipamentos, reagentes, calibração, controles de qualidade e características da amostra influenciam o resultado.

Diferentes analisadores podem usar tecnologias e algoritmos distintos. Por isso, o mesmo nome de parâmetro não garante que todo detalhe metodológico seja idêntico entre laboratórios.

### 9.3 Fase pós-analítica

Inclui validação, revisão, liberação, formatação e comunicação do resultado. Transcrição, formatação de PDF, OCR e extração automática introduzem riscos adicionais quando os dados são transferidos para sistemas digitais.

### 9.4 Limitações de interpretação

O hemograma é um exame amplo, mas não responde a todas as perguntas clínicas. Ele não mede diretamente todas as funções celulares, não identifica sozinho a causa de alterações e pode precisar ser complementado por histórico, exame físico, outros exames laboratoriais ou avaliação especializada.

Um resultado pode variar ao longo do tempo. A comparação longitudinal precisa considerar mudanças fisiológicas, condições de coleta, laboratório, método e unidades.

### 9.5 Limitações de OCR e extração

Em documentos digitais, erros podem ocorrer por:

- baixa resolução ou imagem inclinada;
- tabelas com colunas próximas;
- separadores decimais diferentes;
- símbolos ou unidades pouco legíveis;
- cabeçalhos repetidos;
- resultados e referências em linhas desalinhadas;
- marcações visuais que não são capturadas como texto;
- PDFs compostos por imagens em vez de texto selecionável.

Por isso, extração automática não deve ser tratada como verdade incontestável. É necessário permitir conferência, registrar a origem e manter o documento original conforme a política de retenção do projeto.

---

## 🧠 10. Como pensar sobre um hemograma

A leitura de um hemograma exige visão integrada. Não é adequado olhar um número isolado e concluir uma condição.

Uma sequência educacional para compreender a organização do laudo é:

1. identificar o tipo de exame, a data, o laboratório e a amostra;
2. reconhecer quais parâmetros estão presentes;
3. distinguir resultados medidos, calculados, percentuais e absolutos;
4. conferir unidade e intervalo de referência de cada parâmetro;
5. observar sinalizações e comentários do laboratório;
6. considerar se houve revisão microscópica ou alertas instrumentais;
7. lembrar que a interpretação depende do contexto clínico e de avaliação profissional.

### 10.1 Padrões descritivos

Termos como microcitose, macrocitose, anisocitose, leucocitose, leucopenia, trombocitose e trombocitopenia descrevem padrões de medidas ou características laboratoriais. Eles não devem ser tratados automaticamente como diagnósticos ou como explicações causais.

O estudo desses termos pode ajudar a compreender a linguagem dos laudos, mas sua aplicação clínica exige conhecimento especializado e contexto.

### 10.2 Comparação entre exames

Ao comparar dois hemogramas, é necessário verificar:

- se os parâmetros têm o mesmo significado;
- se as unidades são iguais ou convertíveis;
- se os métodos e laboratórios são conhecidos;
- se os intervalos de referência mudaram;
- se a população e as condições relevantes são comparáveis;
- se o valor foi corrigido ou retificado posteriormente.

Uma diferença numérica pode refletir mudança biológica, diferença metodológica, variação pré-analítica ou erro de extração. O sistema deve apresentar a comparação sem inventar uma explicação.

---

## 💻 11. Aplicação no BioTrace

O objetivo desta seção é transformar o conhecimento hematológico em requisitos de qualidade de dados. Ela não define ainda o esquema definitivo do banco de dados; serve como base para a modelagem.

### 11.1 O laudo como fonte primária

O PDF ou imagem original é a fonte documental. Os dados extraídos devem manter vínculo com o documento, com a página ou região de origem quando possível e com a etapa de processamento que os produziu.

Uma correção feita pelo usuário não deve apagar silenciosamente o valor originalmente extraído. O sistema precisa distinguir o conteúdo original, o resultado da extração e a versão corrigida.

### 11.2 Estrutura conceitual de um resultado

Um resultado laboratorial pode precisar dos seguintes campos:

| Campo conceitual | Finalidade |
|---|---|
| Nome original | Preservar o nome exatamente como aparece no laudo |
| Nome padronizado | Associar o campo a um conceito interno, quando houver correspondência segura |
| Valor original | Guardar o texto ou número extraído |
| Valor numérico | Guardar o número interpretado, sem descartar o original |
| Unidade original | Preservar a unidade reportada |
| Unidade normalizada | Registrar conversão, se aplicável |
| Intervalo inferior/superior | Guardar os limites apresentados |
| Texto de referência | Preservar referências não estruturadas |
| Sinalização | Registrar alto, baixo, alerta ou símbolo original |
| Data do exame | Data associada à coleta ou realização, conforme o laudo |
| Laboratório | Identificar apenas quando constar no documento |
| Método/equipamento | Registrar quando essa informação estiver disponível |
| Origem | Documento, página, trecho ou região de onde veio o dado |
| Confiança | Guardar a confiança do processo de extração, se o método fornecer uma medida válida |
| Estado de revisão | Indicar se está pendente, conferido ou corrigido |

Nem todo documento terá todos esses campos. Ausência de informação deve ser representada como ausência, não preenchida com suposições.

### 11.3 Catálogo de parâmetros

O BioTrace pode manter um catálogo conceitual para reconhecer sinônimos e abreviações. Exemplos:

| Nome encontrado | Conceito possível |
|---|---|
| Hemácias; Eritrócitos; RBC | Contagem de hemácias |
| Hemoglobina; Hb; HGB | Concentração de hemoglobina |
| Hematócrito; Hct; HCT | Hematócrito |
| VCM; MCV | Volume corpuscular médio |
| HCM; MCH | Hemoglobina corpuscular média |
| CHCM; MCHC | Concentração de hemoglobina corpuscular média |
| RDW | Distribuição do tamanho das hemácias |
| Leucócitos; WBC | Contagem total de leucócitos |
| Plaquetas; PLT | Contagem de plaquetas |

A correspondência não deve depender apenas de uma palavra isolada. É necessário considerar unidade, posição no documento, grupo, contexto e validação. Siglas podem variar entre equipamentos e países.

### 11.4 Extração com revisão

Um fluxo conceitual seguro pode ser:

1. usuário envia o documento;
2. sistema preserva o arquivo original;
3. sistema identifica se há texto selecionável ou se será necessário OCR;
4. processo extrai candidatos a parâmetros, valores, unidades e referências;
5. regras de validação verificam consistência estrutural;
6. sistema apresenta os campos para conferência conforme critérios de confiança;
7. usuário revisa ou corrige quando necessário;
8. sistema registra a versão confirmada e mantém histórico de alterações.

A confiança do OCR não é sinônimo de certeza clínica. Uma extração pode reconhecer perfeitamente um texto que já estava incorreto no documento ou associar um número ao campo errado.

### 11.5 Padronização sem perda

A padronização deve facilitar a comparação, mas nunca destruir a informação de origem. O princípio recomendado é armazenar lado a lado:

- valor, unidade, nome e referência originais;
- conceito padronizado, quando identificado;
- conversão realizada e regra utilizada;
- fonte e versão da regra;
- estado de revisão.

Se a conversão não for segura, o sistema deve preservar o dado original e não forçar uma equivalência.

### 11.6 Histórico longitudinal

Para acompanhar resultados ao longo do tempo, cada observação precisa estar associada ao exame e à data correta. A visualização deve permitir que a pessoa veja de qual laboratório veio o resultado e qual intervalo foi apresentado naquele laudo.

Gráficos não devem sugerir continuidade quando os parâmetros não são comparáveis. Diferenças de unidade, método ou referência precisam ser visíveis.

### 11.7 Alertas e responsabilidade

Uma sinalização de resultado fora do intervalo de referência deve ser apresentada como informação do laudo, e não como diagnóstico. O sistema deve evitar frases que afirmem doença, causa ou urgência sem base validada.

Qualquer funcionalidade futura de interpretação clínica exigirá evidências, validação apropriada, supervisão profissional e análise das exigências legais e regulatórias aplicáveis.

### 11.8 Privacidade e pesquisa

Dados de saúde são dados pessoais sensíveis. O desenvolvimento do BioTrace deve considerar privacidade, segurança, controle de acesso, minimização de dados, transparência e base legal desde a concepção.

Para testes de software, priorizar documentos sintéticos ou exemplos cujo uso esteja autorizado. O uso de dados reais em pesquisa exige avaliação ética, governança e fundamento legal apropriados; não basta retirar o nome de um PDF para garantir anonimização.

---

## 📖 12. Glossário

| Termo | Definição resumida |
|---|---|
| Analisador hematológico | Equipamento que realiza medições relacionadas às células sanguíneas |
| Anticoagulante | Substância que impede ou reduz a coagulação da amostra |
| Eritrócito / hemácia | Célula responsável pelo transporte de gases, especialmente oxigênio |
| Eritrograma | Conjunto de parâmetros da série vermelha |
| Esfregaço | Preparação de sangue em lâmina para avaliação microscópica |
| Femtolitro (fL) | Unidade de volume equivalente a (10^{-15}) litro |
| Hematócrito | Fração do volume sanguíneo ocupada pelas hemácias |
| Hematopoiese | Processo de formação das células sanguíneas |
| Hemoglobina | Proteína transportadora de oxigênio presente nas hemácias |
| Hemostasia | Conjunto de mecanismos que limita a perda de sangue |
| Leucócito | Célula sanguínea relacionada à defesa do organismo |
| Leucograma | Conjunto de parâmetros da série branca |
| Medula óssea | Tecido onde ocorre a produção das células sanguíneas |
| Morfologia | Estudo da forma e das características estruturais das células |
| Plaqueta | Fragmento celular que participa da hemostasia |
| Plasma | Porção líquida do sangue |
| RDW | Medida da variação do tamanho das hemácias |
| Reticulócito | Hemácia jovem que ainda conserva restos de RNA |
| VCM | Volume corpuscular médio das hemácias |

---

## 📚 Referências e leituras

As referências abaixo sustentam a introdução ao hemograma, a descrição de seus componentes e os cuidados com intervalos de referência. O material deve ser atualizado quando novas diretrizes ou fontes técnicas relevantes forem incorporadas.

1. **MedlinePlus — Complete Blood Count (CBC).** Visão geral dos componentes, finalidade e realização do exame.  
   https://medlineplus.gov/lab-tests/complete-blood-count-cbc/

2. **Merck Manual — Complete Blood Count (CBC).** Tabela de parâmetros e o que cada medida representa.  
   https://www.merckmanuals.com/home/multimedia/table/complete-blood-count-cbc

3. **El Brihi, J.; Pathak, S. — Normal and Abnormal Complete Blood Count With Differential.** StatPearls / NCBI Bookshelf, atualização de 2024. Revisão dos parâmetros e interpretação contextual.  
   https://www.ncbi.nlm.nih.gov/books/NBK604207/

4. **World Health Organization — Guideline on haemoglobin cutoffs to define anaemia in individuals and populations.** Diretriz publicada em 2024 sobre pontos de corte de hemoglobina e avaliação de anemia.  
   https://www.who.int/publications/i/item/9789240088542

5. **Introduction to the Complete Blood Count for Clinical Chemists: Red Blood Cells.** The Journal of Applied Laboratory Medicine, 2024. Revisão dos parâmetros da série vermelha, unidades e importância dos intervalos de referência.  
   https://academic.oup.com/jalm/article/9/5/1025/7655759

6. **MedlinePlus — CBC blood test.** Descrição complementar dos parâmetros e da coleta.  
   https://medlineplus.gov/ency/article/003642.htm

### 📝 Nota sobre as referências

As fontes possuem finalidades diferentes: materiais de educação em saúde ajudam na compreensão inicial; revisões técnicas aprofundam parâmetros; e diretrizes oficiais orientam critérios específicos. Para decisões clínicas, protocolos laboratoriais ou implementação de interpretação automatizada, será necessário consultar literatura especializada atualizada e profissionais qualificados.

---

## ✅ Próximos passos de estudo

Para transformar a leitura em aprendizado, recomenda-se avançar nesta ordem:

1. estudar as seções 1 e 2 até compreender a origem e a função das células;
2. estudar separadamente série vermelha, série branca e plaquetas;
3. montar uma tabela própria com cada parâmetro, significado, unidade e origem (medido ou calculado);
4. comparar laudos de exemplo autorizados ou sintéticos, identificando diferenças de nomenclatura e apresentação;
5. revisar a seção de aplicação no BioTrace e usar os achados para orientar o catálogo de parâmetros e o modelo de dados.

**Este documento é uma base de estudo em evolução.** Novas informações devem ser adicionadas com referência identificável, distinguindo conteúdo confirmado, hipótese e decisão de implementação.
