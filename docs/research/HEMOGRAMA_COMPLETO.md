# 🩸 Hemograma completo: fundamentos, componentes e aplicação no BioTrace

> **Versão revisada** (2026-12-19). As alterações em relação à versão anterior estão resumidas em [🧾 Histórico de revisões](#-histórico-de-revisões). Itens marcados com **[verificar]** dependem de conferência na fonte primária ou de validação por profissional de laboratório.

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
[⚠️ 9. Limitações e interferências](#9-limitações-e-interferências) ·
[🧠 10. Leitura integrada](#-10-como-pensar-sobre-um-hemograma) ·
[💻 11. Aplicação no BioTrace](#-11-aplicação-no-biotrace) ·
[📖 12. Glossário](#-12-glossário) ·
[📚 Referências](#-referências-e-leituras) ·
[🧾 Histórico de revisões](#-histórico-de-revisões)

> **Nota sobre o âncora da seção 9:** o título dessa seção usa um emoji com seletor de variação, que pode quebrar âncoras em alguns renderizadores. O link acima aponta para o texto sem o emoji; testar na renderização final.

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

O sangue é um tecido conjuntivo especializado, de matriz líquida, que circula pelo sistema cardiovascular. Ele participa do transporte de gases, nutrientes, hormônios e resíduos metabólicos; contribui para a defesa do organismo; e participa da manutenção da temperatura, do equilíbrio ácido-base e da hemostasia — conjunto de mecanismos que limita perdas sanguíneas após uma lesão vascular.

De forma didática, o sangue pode ser dividido em duas grandes partes: **plasma** e **elementos figurados**.

### 1.1 Plasma

O plasma é a porção líquida do sangue. É composto principalmente por água e contém proteínas, eletrólitos, nutrientes, hormônios, gases dissolvidos e produtos do metabolismo.

Entre suas proteínas estão:

- **Albumina:** contribui para a pressão oncótica do plasma e transporta diversas substâncias.
- **Globulinas:** grupo heterogêneo que inclui proteínas de transporte e imunoglobulinas.
- **Fibrinogênio:** participa da coagulação, sendo convertido em fibrina durante a formação do coágulo.

O plasma não deve ser confundido com o soro. O **soro** é a fração líquida obtida após a coagulação do sangue. Como o fibrinogênio e outros fatores da coagulação são consumidos nesse processo, o soro não os contém nas mesmas condições do plasma, e contém substâncias liberadas pelas plaquetas durante a coagulação.

### 1.2 Elementos figurados

Os elementos figurados são as células e fragmentos celulares presentes no sangue:

- **Hemácias ou eritrócitos:** células especializadas no transporte de oxigênio e de parte do dióxido de carbono.
- **Leucócitos:** conjunto de células envolvidas em diferentes mecanismos de defesa.
- **Plaquetas ou trombócitos:** fragmentos celulares que participam da hemostasia.

O hemograma avalia principalmente a quantidade e as características mensuráveis desses elementos. Ele não mede toda a composição química do plasma, não equivale a um painel bioquímico completo e **não avalia a coagulação** (exames como tempo de protrombina e TTPA são solicitados separadamente).

### 1.3 Por que o sangue é importante para o hemograma?

O hemograma transforma aspectos do sangue em medidas laboratoriais. Ele informa, por exemplo, quantas hemácias foram contadas em determinado volume, qual a concentração de hemoglobina, qual o volume médio das hemácias e quantos leucócitos e plaquetas foram identificados.

Essas medidas são diferentes entre si. Uma contagem celular não é a mesma coisa que uma concentração de proteína, e uma porcentagem não é a mesma coisa que uma contagem absoluta.

---

## 🌱 2. Hematopoiese

**Hematopoiese** (ou hemopoese) é o processo de produção, diferenciação e maturação das células sanguíneas. Na vida fetal, ela ocorre em diferentes locais ao longo do desenvolvimento (saco vitelino, fígado e baço, e depois medula óssea). Em seres humanos, após o nascimento, a **medula óssea** é o principal local de produção; no adulto, a medula hematopoética concentra-se sobretudo em ossos do esqueleto axial. Em algumas situações patológicas pode haver produção fora da medula (hematopoiese extramedular).

### 2.1 Células-tronco hematopoéticas

A produção começa com células-tronco hematopoéticas, capazes de se autorrenovar e originar diferentes linhagens celulares. Por meio de sinais biológicos e etapas sucessivas de diferenciação, surgem células precursoras que amadurecem até formar os elementos encontrados no sangue periférico.

Em uma visão simplificada, a diferenciação dá origem a duas grandes linhas:

- **Linhagem mieloide:** origina, entre outras células, hemácias, megacariócitos (que liberam plaquetas), granulócitos e monócitos.
- **Linhagem linfoide:** origina linfócitos B, linfócitos T e células natural killer (NK). A maturação dos linfócitos T envolve o timo.

Essa divisão é uma simplificação didática de uma rede de desenvolvimento mais complexa.

### 2.2 Eritropoiese

A **eritropoiese** é a produção de hemácias. Durante a maturação, os precursores passam por mudanças de tamanho, conteúdo celular e núcleo. Antes de se tornar hemácia madura, a célula passa pelo estágio de **reticulócito**: uma hemácia jovem, já sem núcleo, que ainda conserva resquícios de RNA e que é liberada na circulação. A contagem de reticulócitos é um indicador da atividade de produção da medula. A hemácia madura tem formato bicôncavo, característica que favorece sua flexibilidade e suas trocas gasosas.

A eritropoietina, hormônio produzido principalmente pelos rins, é um dos reguladores importantes desse processo. A disponibilidade de ferro, vitamina B12, folato e outros fatores também é relevante para a produção adequada de hemácias.

### 2.3 Leucopoiese

A **leucopoiese** corresponde à formação dos leucócitos. Cada tipo celular passa por uma trajetória de desenvolvimento própria. Neutrófilos, eosinófilos e basófilos pertencem ao grupo dos **granulócitos** (também chamados polimorfonucleares); monócitos e linfócitos são células **mononucleares**.

A presença de células imaturas no sangue periférico pode ter significado laboratorial e precisa ser interpretada no contexto apropriado. A nomenclatura e a capacidade de identificação variam conforme o método e o equipamento.

### 2.4 Trombopoiese

A **trombopoiese** é a produção de plaquetas. Na medula óssea, megacariócitos desenvolvem prolongamentos citoplasmáticos dos quais são liberadas plaquetas para a circulação. A trombopoietina é um dos principais reguladores desse processo.

### 2.5 Renovação e remoção

As células sanguíneas têm tempos de vida diferentes, e por isso a produção precisa ser contínua. Como ordem de grandeza: hemácias circulam cerca de 120 dias; plaquetas, cerca de 7 a 10 dias; e neutrófilos permanecem na circulação por poucas horas, migrando para os tecidos. **[verificar]** valores exatos na bibliografia adotada.

Células envelhecidas ou danificadas são removidas principalmente por órgãos e sistemas especializados, em especial o baço, além do fígado e de outros tecidos com macrófagos.

**Conexão com o BioTrace:** o hemograma é uma fotografia quantitativa de uma amostra em determinado momento. Ele não mostra diretamente toda a atividade da medula óssea nem explica sozinho por que uma contagem mudou.

---

## 🧪 3. O hemograma

O **hemograma completo** é um exame laboratorial que avalia quantitativa e, conforme o método e o laudo, qualitativamente as células do sangue. Em laudos brasileiros, costuma ser organizado em **eritrograma** (série vermelha), **leucograma** (série branca) e **plaquetograma** (plaquetas). O hemograma "completo" geralmente inclui o diferencial leucocitário, mas laudos podem apresentar variações (por exemplo, contagem global sem diferencial, quando assim solicitado).

O conteúdo exato varia entre laboratórios, equipamentos, protocolos e solicitações médicas. Portanto, não existe uma única lista universal de campos que apareça em todos os laudos.

### 3.1 O que costuma compor o exame?

| Grupo | Exemplos de parâmetros |
|---|---|
| Eritrograma (série vermelha) | Hemácias, hemoglobina, hematócrito, VCM, HCM, CHCM e RDW |
| Leucograma (série branca) | Leucócitos totais e diferencial leucocitário |
| Plaquetograma | Contagem de plaquetas e, quando reportados, índices plaquetários |
| Observações | Comentários morfológicos, alertas instrumentais e revisão microscópica, quando aplicável |

"Série vermelha" e "série branca" são usos informais; os termos eritrograma e leucograma são os mais comuns em laudos.

### 3.2 Amostra e processamento

O hemograma costuma ser realizado a partir de sangue total coletado em tubo com anticoagulante apropriado, frequentemente **EDTA** (que atua quelando o cálcio). O sangue pode ser venoso ou, em situações específicas, capilar. A amostra é homogeneizada e processada por um analisador hematológico. Dependendo do resultado, dos alertas do equipamento e dos protocolos do laboratório, pode ser necessária revisão de lâmina ou investigação adicional.

O equipamento pode combinar princípios como impedância elétrica, métodos ópticos, citometria de fluxo e técnicas fotométricas. A tecnologia utilizada depende do fabricante e do modelo. Não se deve presumir que todos os equipamentos medem cada parâmetro da mesma maneira.

### 3.3 Medido, calculado e observado

Um aspecto essencial para entender o laudo é distinguir a origem do resultado:

- **Medido:** obtido diretamente por um método analítico do equipamento.
- **Calculado:** derivado matematicamente de outros parâmetros.
- **Diferencial percentual:** representa a proporção de um tipo de leucócito entre os leucócitos contados.
- **Diferencial absoluto:** representa a quantidade estimada daquele tipo celular por volume.
- **Observação morfológica:** descrição baseada na avaliação de características celulares, automatizada ou microscópica conforme o contexto.

**Importante:** o que é medido e o que é calculado **depende do analisador**. Em muitos equipamentos por impedância, a **contagem de hemácias e o VCM são medidos**, e o **hematócrito é calculado** (Hct = RBC × VCM ÷ 10); a hemoglobina é medida por método fotométrico; e HCM e CHCM são calculados. Em outros métodos (como o microhematócrito por centrifugação, manual), o hematócrito é medido diretamente. Por isso, o BioTrace deve poder registrar o método ou equipamento quando constar no laudo, e não assumir a origem de cada índice.

Essa distinção será importante para o modelo de dados do BioTrace.

### 3.4 Variações fisiológicas e populacionais

O resultado de um hemograma reflete a pessoa e as circunstâncias. Entre os fatores que influenciam os valores estão: idade (recém-nascidos e crianças têm valores muito diferentes dos adultos), sexo, gestação (com hemodiluição fisiológica), altitude, tabagismo, estado de hidratação, posição na coleta e exercício recente. Algumas variantes de contagem de neutrófilos associadas a ancestralidade também são descritas na literatura, o que reforça que intervalos de referência dependem da população de origem. **[verificar]** formulação e fontes antes de aprofundar.

---

## 🔴 4. Série vermelha

A série vermelha, também chamada de eritrograma, reúne medidas relacionadas às hemácias e à hemoglobina.

### 4.1 Hemácias (RBC)

A contagem de hemácias informa quantas células vermelhas existem em determinado volume de sangue. Pode aparecer como RBC, eritrócitos ou hemácias.

A contagem precisa ser interpretada junto a outros parâmetros. Um número de hemácias, isoladamente, não descreve a quantidade total de hemoglobina nem o volume ocupado por essas células.

**Unidades comuns:** milhões/µL ou 10¹²/L (valores numericamente iguais).

### 4.2 Hemoglobina (Hb)

A hemoglobina é uma proteína presente nas hemácias. Sua estrutura contém grupos heme com ferro, permitindo a ligação reversível ao oxigênio. A hemoglobina é fundamental para o transporte de oxigênio dos pulmões aos tecidos.

A concentração de hemoglobina representa a quantidade dessa proteína em determinado volume de sangue.

**Unidades comuns:** g/dL ou g/L (1 g/dL = 10 g/L).

A concentração de hemoglobina é um parâmetro central na avaliação de anemia, mas seus limites dependem de características como idade, sexo, gestação, altitude, tabagismo e diretrizes adotadas. A Organização Mundial da Saúde publicou em 2024 uma diretriz específica sobre pontos de corte de hemoglobina para definir anemia em indivíduos e populações, reforçando que a definição deve considerar a população e o contexto.

### 4.3 Hematócrito (Hct)

O hematócrito representa a fração do volume de sangue ocupada pelas hemácias. Geralmente é apresentado em porcentagem ou como fração decimal (L/L).

Ele não é a contagem de hemácias: duas amostras podem ter contagens celulares diferentes e hematócritos semelhantes, dependendo do volume das células.

**Unidades comuns:** % ou L/L (Hct em % = L/L × 100).

### 4.4 Índices hematimétricos (eritrocitários)

Os índices hematimétricos descrevem as características médias das hemácias: VCM, HCM e CHCM. O RDW descreve a variação de tamanho e é um índice de distribuição, não calculado pelas fórmulas da seção 4.8.

#### Volume corpuscular médio (VCM / MCV)

O VCM representa o volume médio das hemácias e ajuda a descrever seu tamanho médio.

**Unidade comum:** femtolitro (fL).

Em contextos didáticos, as hemácias podem ser classificadas como microcíticas, normocíticas ou macrocíticas em relação ao intervalo de referência aplicável. Essas categorias descrevem o tamanho médio e não identificam, por si só, a causa de uma alteração.

### 4.5 Hemoglobina corpuscular média (HCM / MCH)

A HCM representa a quantidade média de hemoglobina por hemácia.

**Unidade comum:** picograma (pg).

Ela é diferente da concentração de hemoglobina: uma medida expressa quantidade média por célula; a outra expressa concentração em relação ao volume de sangue.

### 4.6 Concentração de hemoglobina corpuscular média (CHCM / MCHC)

A CHCM representa a concentração média de hemoglobina dentro do volume das hemácias.

**Unidades comuns:** g/dL ou g/L, conforme o sistema do laboratório (1 g/dL = 10 g/L).

HCM e CHCM não são sinônimos. Essa diferença deve ser preservada ao extrair e padronizar laudos.

### 4.7 Amplitude de distribuição dos eritrócitos (RDW)

O RDW descreve a variação de tamanho entre as hemácias, ou seja, o grau de heterogeneidade volumétrica (anisocitose). Pode ser reportado em formatos como **RDW-CV (%)** ou **RDW-SD (fL)**, conforme o equipamento.

O RDW-CV é um coeficiente de variação e, portanto, depende também do volume médio das células; o RDW-SD é um desvio medido em fL no histograma de volume. São medidas relacionadas, mas não idênticas, e suas unidades diferem. Não devem ser confundidas nem comparadas diretamente.

### 4.8 Reticulócitos

Os reticulócitos são hemácias jovens (ver seção 2.2). Quando solicitados, são reportados como percentual das hemácias, como contagem absoluta e, em alguns equipamentos, com parâmetros adicionais (por exemplo, fração de reticulócitos imaturos). A contagem de reticulócitos **não faz parte do hemograma básico** e costuma ser pedida à parte; ao aparecer no laudo, deve ser tratada como parâmetro próprio.

### 4.9 Fórmulas dos índices hematimétricos

Alguns índices são calculados a partir de outros parâmetros. As fórmulas abaixo são apresentadas para compreensão conceitual e para **verificações de consistência**; o BioTrace deve preservar o valor efetivamente reportado pelo laboratório e não substituir silenciosamente um resultado por um recálculo próprio.

Considerando as unidades convencionais:

- **Hct (%)** = hemácias (milhões/µL) × VCM (fL) ÷ 10
- **VCM (fL)** = hematócrito (%) × 10 ÷ hemácias (milhões/µL)
- **HCM (pg)** = hemoglobina (g/dL) × 10 ÷ hemácias (milhões/µL)
- **CHCM (g/dL)** = hemoglobina (g/dL) × 100 ÷ hematócrito (%)

Exemplo numérico puramente ilustrativo (não é intervalo de referência): com Hct 40% e hemácias 5,0 milhões/µL, VCM = 40 × 10 ÷ 5,0 = 80 fL.

As fórmulas dependem das unidades de entrada, e os valores reportados podem diferir ligeiramente do recálculo por **arredondamento**. Aplicá-las a números sem verificar as unidades pode produzir resultados incorretos.

---

## ⚪ 5. Série branca

A série branca, ou leucograma, avalia os leucócitos. Essas células participam da defesa do organismo, mas não atuam todas da mesma forma.

### 5.1 Leucócitos totais

A contagem total informa o número de leucócitos por volume de sangue. Ela reúne diferentes tipos celulares e não revela, sozinha, como essa população está distribuída.

**Unidades comuns:** células/µL, células/mm³ (equivalentes) ou 10⁹/L (1.000 células/µL = 1 × 10⁹/L).

Alguns analisadores podem contar **eritroblastos circulantes (NRBC)** como leucócitos. Quando há NRBC, muitos laboratórios reportam uma contagem de leucócitos **corrigida**. O BioTrace deve distinguir contagem bruta e corrigida quando o laudo trouxer ambas.

### 5.2 Diferencial leucocitário

O diferencial descreve a distribuição dos principais tipos de leucócitos. Pode ser apresentado em porcentagens, contagens absolutas ou ambas.

#### Neutrófilos

São granulócitos importantes na resposta imune inata. Participam da defesa contra microrganismos e podem migrar para tecidos onde há sinais de inflamação. Alguns laudos distinguem neutrófilos **segmentados** e **bastonetes**; outros apresentam categorias ou alertas diferentes. A presença aumentada de formas jovens é descrita como "desvio à esquerda", termo que descreve o padrão, não uma causa.

#### Linfócitos

Incluem diferentes populações celulares, entre elas linfócitos B, linfócitos T e células NK. Participam do reconhecimento de antígenos, da produção de anticorpos e de respostas imunes celulares.

Um hemograma convencional não identifica necessariamente subtipos de linfócitos. Essa caracterização pode exigir exames específicos (como imunofenotipagem). Alguns laudos mencionam linfócitos atípicos ou reativos, termo morfológico que não indica, por si só, uma causa.

#### Monócitos

São células que circulam no sangue e podem se diferenciar em macrófagos ou células relacionadas nos tecidos. Participam da fagocitose, da apresentação de antígenos e da regulação de respostas inflamatórias.

#### Eosinófilos

São granulócitos envolvidos em respostas imunes, incluindo mecanismos relacionados a parasitas e processos alérgicos. Sua contagem deve ser interpretada com contexto clínico e laboratorial.

#### Basófilos

São granulócitos menos numerosos no sangue periférico. Participam de processos inflamatórios e de respostas de hipersensibilidade, liberando mediadores químicos.

### 5.3 Percentual e valor absoluto

O percentual de um tipo de leucócito indica sua participação relativa no total. O valor absoluto estima a quantidade daquele tipo celular por volume de sangue. Os percentuais do diferencial devem somar aproximadamente 100% (pequenas diferenças de arredondamento são esperadas).

Uma fórmula didática é:

**Contagem absoluta = leucócitos totais × percentual ÷ 100**

Exemplo puramente matemático: se o total fosse 8.000 células/µL e uma população correspondesse a 25%, a contagem absoluta seria 2.000 células/µL.

O exemplo não representa um intervalo de referência nem uma interpretação clínica. Ele demonstra por que o percentual e o valor absoluto não devem ser tratados como o mesmo campo.

### 5.4 Células imaturas, alterações reativas e alertas

Alguns laudos podem registrar células imaturas, formas jovens ou alertas emitidos pelo equipamento. Exemplos de itens que podem aparecer: **granulócitos imaturos (IG)**, metamielócitos, mielócitos, promielócitos, blastos, NRBC, granulação tóxica, corpos de Döhle e vacuolização citoplasmática. A nomenclatura e a capacidade de identificação variam. Um alerta instrumental não é necessariamente um diagnóstico nem deve ser convertido automaticamente em uma afirmação clínica.

Quando houver revisão microscópica, o laudo pode apresentar uma descrição complementar. O sistema deve preservar o texto original e a origem dessa observação.

---

## 🟣 6. Plaquetas

As plaquetas são fragmentos celulares derivados dos megacariócitos da medula óssea. Participam da hemostasia primária: aderem a regiões lesionadas, são ativadas e interagem entre si para formar um tampão plaquetário inicial. Também interagem com proteínas e mecanismos da coagulação.

### 6.1 Contagem de plaquetas (PLT)

A contagem informa o número de plaquetas por volume de sangue.

**Unidades comuns:** plaquetas/µL (ou /mm³) ou 10⁹/L (1.000/µL = 1 × 10⁹/L).

A contagem é uma medida quantitativa. Ela não descreve completamente a função plaquetária, e o hemograma não substitui testes de função plaquetária ou de coagulação.

### 6.2 Volume plaquetário médio (VPM / MPV)

Quando reportado, o VPM representa o volume médio das plaquetas.

**Unidade comum:** femtolitro (fL).

A disponibilidade e a confiabilidade desse índice podem variar conforme o equipamento e as condições pré-analíticas. Não se deve pressupor que todo laudo contenha VPM.

### 6.3 Outros índices plaquetários

Alguns analisadores reportam parâmetros adicionais, como a amplitude de distribuição do volume plaquetário (PDW), o plaquetócrito (PCT), a fração de plaquetas grandes (P-LCR) ou a fração de plaquetas imaturas (IPF). A nomenclatura, a metodologia e a disponibilidade variam entre plataformas.

### 6.4 Agregados plaquetários e pseudotrombocitopenia

A agregação de plaquetas na amostra pode interferir na contagem automatizada e produzir resultados artificialmente baixos ou sinalizações do equipamento. Uma causa conhecida é a **pseudotrombocitopenia dependente de EDTA**, em que o anticoagulante induz agregação ou "satelitismo" plaquetário in vitro; o laboratório pode verificar a lâmina e, quando indicado, repetir a contagem com outro anticoagulante (como citrato). Plaquetas muito grandes (macroplaquetas) e fragmentos celulares também podem ser contados de forma imprecisa.

**Aplicação no BioTrace:** registrar alertas e comentários do laudo é importante. O sistema não deve interpretar automaticamente uma contagem como verdadeira quando o próprio documento indica possível interferência.

---

## 🔬 7. Esfregaço sanguíneo e microscopia

O esfregaço de sangue periférico é uma preparação em que uma pequena quantidade de sangue é espalhada em uma lâmina, corada (por exemplo, com corantes do tipo Romanowsky, como May-Grünwald-Giemsa ou Wright) e examinada ao microscópio.

Ele permite observar aspectos que uma contagem numérica não descreve integralmente, como:

- tamanho, forma e coloração das hemácias;
- variações morfológicas entre células;
- características dos leucócitos;
- presença de determinadas células imaturas;
- agrupamentos ou alterações plaquetárias;
- inclusões e parasitas intraeritrocitários (como os do gênero *Plasmodium*, relevantes em regiões endêmicas).

Termos frequentes em descrições morfológicas incluem: **anisocitose** (variação de tamanho), **poiquilocitose** (variação de forma), **hipocromia** (menor coloração por menor conteúdo de hemoglobina), **policromasia**, hemácias em alvo, esferócitos, esquistócitos (fragmentos), *rouleaux* (empilhamento), corpúsculos de Howell-Jolly, entre outros. Cada termo descreve um achado, não uma causa. A nomenclatura e a graduação seguem, idealmente, recomendações padronizadas (por exemplo, do ICSH).

A avaliação morfológica depende de preparação, coloração, qualidade da lâmina e experiência de quem realiza a análise. Nem todo hemograma inclui uma revisão microscópica. Ela pode ser solicitada ou realizada conforme critérios laboratoriais e alertas do equipamento.

Para o BioTrace, observações morfológicas devem ser armazenadas como resultados ou comentários com origem explícita, sem serem reduzidas a um número ou confundidas com a contagem automatizada.

---

## 📏 8. Unidades e intervalos de referência

### 8.1 O que é um intervalo de referência?

Um intervalo de referência é uma faixa estabelecida a partir de uma população de referência e de procedimentos estatísticos e laboratoriais definidos. Em geral, abrange os 95% centrais dos resultados de indivíduos de referência. Isso significa que, **por construção, cerca de 5% de pessoas saudáveis ficam fora do intervalo** em determinado parâmetro. O intervalo ajuda a contextualizar um resultado, mas não representa uma fronteira absoluta entre saúde e doença.

Um resultado fora do intervalo não confirma, sozinho, uma doença. Da mesma forma, um resultado dentro do intervalo não garante ausência de condições clínicas.

### 8.2 Por que os intervalos variam?

Os intervalos podem variar conforme:

- idade (crianças e recém-nascidos têm intervalos próprios);
- sexo e características fisiológicas relevantes;
- gestação (e, em alguns casos, trimestre);
- população de referência;
- altitude, tabagismo e condições ambientais, quando pertinentes;
- método analítico e equipamento;
- critérios e validação do laboratório.

A Organização Mundial da Saúde publicou em 2024 diretrizes atualizadas sobre pontos de corte de hemoglobina para avaliação de anemia em indivíduos e populações. Essas diretrizes não autorizam aplicar um único valor indistintamente a todas as pessoas e situações.

### 8.3 Intervalo de referência não é meta universal

O BioTrace deve preservar o intervalo apresentado no laudo original. Se no futuro houver uma camada de referência padronizada, ela deverá ser identificada separadamente, com fonte, população, versão e critérios.

Não se deve substituir a faixa original por outra sem informar a mudança. Também não se deve comparar diretamente resultados de métodos diferentes sem avaliar se são comparáveis.

Um mesmo parâmetro pode aparecer com **mais de um intervalo** no mesmo laudo (por exemplo, por sexo ou faixa etária). O sistema precisa registrar todos e identificar qual se aplica à pessoa, sem escolher por suposição.

### 8.4 Unidades e conversões

Alguns exemplos de unidades encontradas em hemogramas:

| Parâmetro | Unidades que podem aparecer |
|---|---|
| Hemácias | milhões/µL; 10¹²/L |
| Hemoglobina | g/dL; g/L |
| Hematócrito | %; L/L |
| VCM | fL |
| HCM | pg |
| CHCM | g/dL; g/L |
| RDW-CV | % |
| RDW-SD | fL |
| Leucócitos | células/µL; células/mm³; 10⁹/L; 10³/µL |
| Diferencial | % e contagem absoluta por volume |
| Plaquetas | células/µL; células/mm³; 10⁹/L; 10³/µL |
| VPM | fL |

**Fatores de conversão usuais** (só aplicar quando a dimensão e a equivalência forem conhecidas):

| Conversão | Fator |
|---|---|
| g/dL → g/L (Hb, CHCM) | × 10 |
| % → L/L (Hct) | ÷ 100 |
| células/µL = células/mm³ | × 1 |
| células/µL → 10⁹/L (leucócitos, plaquetas) | ÷ 1.000 |
| milhões/µL → 10¹²/L (hemácias) | × 1 |

**Atenção a separadores em PT-BR:** em laudos brasileiros, o ponto costuma ser separador de milhar e a vírgula separador decimal. Assim, **"8.000" significa oito mil**, e "4,5" significa quatro vírgula cinco. Um parser que trate "8.000" como 8,0 produz um erro grave. Em documentos de outros países, o sentido pode ser o inverso, e o formato deve ser decidido pelo contexto, não por suposição.

A unidade original precisa continuar armazenada, mesmo que exista uma representação padronizada.

### 8.5 Sinalizações do laboratório e valores críticos

Laudos podem usar marcações como alto, baixo, H, L, setas, asteriscos ou cores. O significado visual precisa ser interpretado conforme a legenda e o contexto do próprio documento. Laboratórios também definem **valores críticos** (de pânico) que devem ser comunicados ao solicitante; quando constarem no laudo, devem ser preservados como informação do documento.

O BioTrace deve registrar separadamente:

1. o valor extraído;
2. a unidade;
3. o intervalo de referência;
4. a sinalização original;
5. a origem da informação;
6. eventual valor padronizado calculado pelo sistema.

---

## 9. Limitações e interferências

Um resultado laboratorial depende de mais do que o equipamento. A qualidade do processo pode ser compreendida em três etapas.

### 9.1 Fase pré-analítica

Envolve tudo o que ocorre antes da análise, como identificação da pessoa, coleta, tipo de tubo, volume, homogeneização, transporte, armazenamento e tempo até o processamento.

Problemas nessa fase podem alterar a qualidade da amostra ou interferir em medidas específicas. Exemplos: amostra com muitas horas de armazenamento (podem ocorrer alterações no VCM e na morfologia celular), microcoágulos, hemólise in vitro, lipemia, e crioaglutininas (que podem alterar contagem de hemácias, VCM e CHCM).

### 9.2 Fase analítica

É a etapa de medição pelo método laboratorial. Equipamentos, reagentes, calibração, controles de qualidade e características da amostra influenciam o resultado.

Diferentes analisadores podem usar tecnologias e algoritmos distintos. Por isso, o mesmo nome de parâmetro não garante que todo detalhe metodológico seja idêntico entre laboratórios. Interferências analíticas conhecidas incluem: lipemia, hemólise e hiperbilirrubinemia (afetando a medida de hemoglobina), leucocitose extrema, NRBC contados como leucócitos, e fragmentos celulares ou macroplaquetas contados como plaquetas.

### 9.3 Fase pós-analítica

Inclui validação, revisão, liberação, formatação e comunicação do resultado. Transcrição, formatação de PDF, OCR e extração automática introduzem riscos adicionais quando os dados são transferidos para sistemas digitais.

### 9.4 Limitações de interpretação

O hemograma é um exame amplo, mas não responde a todas as perguntas clínicas. Ele não mede diretamente todas as funções celulares, não identifica sozinho a causa de alterações e pode precisar ser complementado por histórico, exame físico, outros exames laboratoriais ou avaliação especializada.

Um resultado pode variar ao longo do tempo, inclusive por variação biológica normal da própria pessoa. A comparação longitudinal precisa considerar mudanças fisiológicas, variação biológica, condições de coleta, laboratório, método e unidades.

### 9.5 Limitações de OCR e extração

Em documentos digitais, erros podem ocorrer por:

- baixa resolução ou imagem inclinada;
- tabelas com colunas próximas;
- separadores decimais e de milhar diferentes (ver seção 8.4);
- símbolos ou unidades pouco legíveis (por exemplo, µ confundido com u, ou expoentes perdidos);
- cabeçalhos repetidos;
- resultados e referências em linhas desalinhadas;
- colunas de **resultado anterior** ao lado do resultado atual, com risco de extrair o valor errado;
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

Termos como microcitose, macrocitose, anisocitose, hipocromia, leucocitose, leucopenia, neutropenia, linfocitose, eosinofilia, trombocitose, trombocitopenia, eritrocitose (ou policitemia) e pancitopenia descrevem padrões de medidas ou características laboratoriais. Eles não devem ser tratados automaticamente como diagnósticos ou como explicações causais.

O estudo desses termos pode ajudar a compreender a linguagem dos laudos, mas sua aplicação clínica exige conhecimento especializado e contexto.

### 10.2 Comparação entre exames

Ao comparar dois hemogramas, é necessário verificar:

- se os parâmetros têm o mesmo significado;
- se as unidades são iguais ou convertíveis;
- se os métodos e laboratórios são conhecidos;
- se os intervalos de referência mudaram;
- se a população e as condições relevantes são comparáveis;
- se o valor foi corrigido ou retificado posteriormente;
- se a diferença é maior do que a variação biológica e analítica esperada.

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
| Código padronizado | Código LOINC do conceito, quando mapeado **[verificar]** |
| Valor original | Guardar o texto ou número extraído |
| Operador/qualificador | Registrar `<`, `>`, "ausente", "presente" e valores qualitativos |
| Valor numérico | Guardar o número interpretado, sem descartar o original |
| Unidade original | Preservar a unidade reportada |
| Unidade normalizada | Registrar conversão e regra aplicada (por exemplo, em UCUM), se aplicável |
| Intervalo inferior/superior | Guardar os limites apresentados; permitir mais de um intervalo por resultado |
| Texto de referência | Preservar referências não estruturadas |
| Sinalização | Registrar alto, baixo, crítico, alerta ou símbolo original |
| Tipo de resultado | Medido, calculado, percentual, absoluto, morfológico (quando conhecido) |
| Data de coleta / data de liberação | Registrar separadamente, conforme o laudo |
| Laboratório | Identificar apenas quando constar no documento |
| Método/equipamento | Registrar quando essa informação estiver disponível |
| Status do laudo | Original, retificado, complementar |
| Origem | Documento, página, trecho ou região de onde veio o dado |
| Confiança | Guardar a confiança do processo de extração, se o método fornecer uma medida válida |
| Estado de revisão | Indicar se está pendente, conferido ou corrigido |

Nem todo documento terá todos esses campos. Ausência de informação deve ser representada como ausência, não preenchida com suposições.

Para interoperabilidade, vale considerar padrões como **LOINC** (códigos de exames), **UCUM** (unidades) e **HL7 FHIR** (recursos como `Observation` e `DiagnosticReport`, com `referenceRange` e `interpretation`). Os códigos exatos devem ser conferidos nas tabelas oficiais antes do uso.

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
| RDW; RDW-CV | Distribuição do tamanho das hemácias (coeficiente de variação, %) |
| RDW-SD | Distribuição do tamanho das hemácias (desvio, fL) |
| Leucócitos; WBC | Contagem total de leucócitos |
| Neutrófilos; Segmentados; Bastonetes; Linfócitos; Monócitos; Eosinófilos; Basófilos | Diferencial leucocitário (percentual e absoluto como campos distintos) |
| NRBC; Eritroblastos | Eritroblastos circulantes |
| IG; Granulócitos imaturos | Granulócitos imaturos |
| Reticulócitos; RET | Contagem/percentual de reticulócitos |
| Plaquetas; PLT | Contagem de plaquetas |
| VPM; MPV | Volume plaquetário médio |
| PDW; PCT; P-LCR; IPF | Outros índices plaquetários |

A correspondência não deve depender apenas de uma palavra isolada. É necessário considerar unidade, posição no documento, grupo, contexto e validação. Siglas podem variar entre equipamentos e países. Um catálogo completo deve ser mantido como artefato próprio, versionado, com o código padronizado e a unidade esperada de cada conceito.

### 11.4 Extração com revisão

Um fluxo conceitual seguro pode ser:

1. usuário envia o documento;
2. sistema preserva o arquivo original;
3. sistema identifica se há texto selecionável ou se será necessário OCR;
4. processo extrai candidatos a parâmetros, valores, unidades e referências;
5. regras de validação verificam consistência estrutural e numérica (seção 11.5);
6. sistema apresenta os campos para conferência conforme critérios de confiança;
7. usuário revisa ou corrige quando necessário;
8. sistema registra a versão confirmada e mantém histórico de alterações.

A confiança do OCR não é sinônimo de certeza clínica. Uma extração pode reconhecer perfeitamente um texto que já estava incorreto no documento ou associar um número ao campo errado.

### 11.5 Regras de validação (sinalizar, não sobrescrever)

Regras de consistência podem apontar prováveis erros de extração ou de transcrição. **Elas devem gerar alertas para conferência, nunca alterar o valor reportado.**

- **Coerência dos índices:** recalcular VCM, HCM e CHCM (seção 4.9) e sinalizar divergência além de uma tolerância que considere arredondamento.
- **Coerência de unidade:** valor incompatível com a unidade extraída (por exemplo, hemoglobina "150" em g/dL) sugere unidade ou casa decimal errada.
- **Plausibilidade fisiológica:** valores impossíveis ou extremamente improváveis para o parâmetro indicam erro de leitura.
- **Soma do diferencial:** percentuais devem fechar ~100%; o absoluto deve ser compatível com leucócitos totais × percentual ÷ 100.
- **Heurística da "regra dos três"** (hemoglobina ≈ 3 × hemácias; hematócrito ≈ 3 × hemoglobina): é uma verificação grosseira que **falha em várias condições** (como anemias microcíticas ou hipocrômicas) e deve servir apenas como alerta fraco, nunca como critério de rejeição.
- **CHCM inesperadamente alto:** pode indicar interferência pré-analítica ou erro de leitura e merece revisão.
- **Colunas ambíguas:** quando o laudo mostra resultado atual e anterior, validar qual coluna foi lida.
- **Laudos duplicados ou retificados:** detectar para evitar contar o mesmo exame duas vezes ou usar versão superada.

### 11.6 Padronização sem perda

A padronização deve facilitar a comparação, mas nunca destruir a informação de origem. O princípio recomendado é armazenar lado a lado:

- valor, unidade, nome e referência originais;
- conceito padronizado, quando identificado;
- conversão realizada e regra utilizada;
- fonte e versão da regra;
- estado de revisão.

Se a conversão não for segura, o sistema deve preservar o dado original e não forçar uma equivalência.

### 11.7 Histórico longitudinal

Para acompanhar resultados ao longo do tempo, cada observação precisa estar associada ao exame e à data correta. A visualização deve permitir que a pessoa veja de qual laboratório veio o resultado e qual intervalo foi apresentado naquele laudo.

Gráficos não devem sugerir continuidade quando os parâmetros não são comparáveis. Diferenças de unidade, método ou referência precisam ser visíveis. Variações pequenas podem estar dentro da variação biológica e analítica esperada; o sistema não deve destacar como "mudança" qualquer diferença numérica sem esse cuidado.

### 11.8 Alertas e responsabilidade

Uma sinalização de resultado fora do intervalo de referência deve ser apresentada como informação do laudo, e não como diagnóstico. O sistema deve evitar frases que afirmem doença, causa ou urgência sem base validada.

Qualquer funcionalidade futura de interpretação clínica exigirá evidências, validação apropriada, supervisão profissional e análise das exigências legais e regulatórias aplicáveis, incluindo a regulamentação de software como dispositivo médico (SaMD) da Anvisa, se for o caso **[verificar]**.

### 11.9 Privacidade e pesquisa

Dados de saúde são dados pessoais sensíveis. O desenvolvimento do BioTrace deve considerar privacidade, segurança, controle de acesso, minimização de dados, transparência e base legal desde a concepção. Se o produto for usado no Brasil, aplica-se a **LGPD (Lei nº 13.709/2018)**, com atenção ao tratamento de dados sensíveis, à base legal, à retenção e ao relatório de impacto (RIPD) **[verificar com assessoria jurídica]**.

Para testes de software, priorizar documentos sintéticos ou exemplos cujo uso esteja autorizado. O uso de dados reais em pesquisa exige avaliação ética, governança e fundamento legal apropriados; não basta retirar o nome de um PDF para garantir anonimização.

### 11.10 Lacunas a resolver antes da implementação

Itens que este documento **ainda não define** e que devem ser tratados em especificações próprias:

- catálogo completo e versionado de parâmetros (com LOINC, UCUM e unidade esperada);
- modelo de dados de exame, amostra, observação e pessoa (incluindo como evitar misturar identidades);
- conjunto de laudos **sintéticos** de teste, com layouts variados (incluindo colunas de resultado anterior e múltiplos intervalos);
- métricas de acurácia da extração por campo e definição operacional de "confiança";
- política de retenção do arquivo original e de histórico de correções.

---

## 📖 12. Glossário

| Termo | Definição resumida |
|---|---|
| Analisador hematológico | Equipamento que realiza medições relacionadas às células sanguíneas |
| Anisocitose | Variação de tamanho entre as hemácias |
| Anticoagulante | Substância que impede ou reduz a coagulação da amostra |
| Bastonete | Neutrófilo em estágio de maturação anterior ao segmentado |
| Desvio à esquerda | Aumento de formas jovens de neutrófilos no sangue periférico (descreve um padrão, não uma causa) |
| Eritrócito / hemácia | Célula responsável pelo transporte de gases, especialmente oxigênio |
| Eritrograma | Conjunto de parâmetros da série vermelha |
| Esfregaço | Preparação de sangue em lâmina para avaliação microscópica |
| Femtolitro (fL) | Unidade de volume equivalente a 10⁻¹⁵ litro |
| Hematócrito | Fração do volume sanguíneo ocupada pelas hemácias |
| Hematopoiese | Processo de formação das células sanguíneas |
| Hemoglobina | Proteína transportadora de oxigênio presente nas hemácias |
| Hemostasia | Conjunto de mecanismos que limita a perda de sangue |
| Hipocromia | Menor coloração das hemácias, por menor conteúdo de hemoglobina |
| Índices hematimétricos | Índices que descrevem as características médias das hemácias (VCM, HCM, CHCM) |
| Intervalo de referência | Faixa de valores derivada de uma população de referência, usada para contextualizar resultados |
| Leucócito | Célula sanguínea relacionada à defesa do organismo |
| Leucograma | Conjunto de parâmetros da série branca |
| Medula óssea | Tecido onde ocorre a produção das células sanguíneas |
| Morfologia | Estudo da forma e das características estruturais das células |
| NRBC | Eritroblasto circulante (hemácia nucleada no sangue periférico) |
| Plaqueta | Fragmento celular que participa da hemostasia |
| Plaquetograma | Conjunto de parâmetros relativos às plaquetas |
| Plasma | Porção líquida do sangue |
| Poiquilocitose | Variação de forma entre as hemácias |
| RDW | Medida da variação do tamanho das hemácias |
| Reticulócito | Hemácia jovem, sem núcleo, que ainda conserva restos de RNA |
| UCUM | Sistema padronizado de representação de unidades de medida |
| VCM | Volume corpuscular médio das hemácias |

---

## 📚 Referências e leituras

As referências abaixo sustentam a introdução ao hemograma, a descrição de seus componentes e os cuidados com intervalos de referência. O material deve ser atualizado quando novas diretrizes ou fontes técnicas relevantes forem incorporadas.

### Referências já utilizadas

1. **MedlinePlus — Complete Blood Count (CBC).** Visão geral dos componentes, finalidade e realização do exame (educação em saúde).
   https://medlineplus.gov/lab-tests/complete-blood-count-cbc/

2. **Merck Manual — Complete Blood Count (CBC).** Tabela de parâmetros e o que cada medida representa. *Observação:* é a versão para o público leigo; considerar a versão profissional.
   https://www.merckmanuals.com/home/multimedia/table/complete-blood-count-cbc

3. **El Brihi, J.; Pathak, S. — Normal and Abnormal Complete Blood Count With Differential.** StatPearls / NCBI Bookshelf, atualização de 2024. Revisão dos parâmetros e interpretação contextual. Registrar a data de acesso. **[verificar]**
   https://www.ncbi.nlm.nih.gov/books/NBK604207/

4. **World Health Organization — Guideline on haemoglobin cutoffs to define anaemia in individuals and populations.** Diretriz publicada em 2024. **[verificar título, ISBN e URL]**
   https://www.who.int/publications/i/item/9789240088542

5. **Introduction to the Complete Blood Count for Clinical Chemists: Red Blood Cells.** The Journal of Applied Laboratory Medicine, 2024. Revisão dos parâmetros da série vermelha, unidades e importância dos intervalos de referência. **[verificar autoria e DOI; a entrada original não os trazia]**
   https://academic.oup.com/jalm/article/9/5/1025/7655759

6. **MedlinePlus — CBC blood test.** Descrição complementar dos parâmetros e da coleta (parcialmente redundante com a referência 1).
   https://medlineplus.gov/ency/article/003642.htm

### Referências adicionais sugeridas

*Confirmar edição, ano e dados completos antes de incluir.*

**Hematologia (livros-texto)**
- Hoffbrand — *Essential Haematology*.
- Dacie & Lewis — *Practical Haematology*.
- Bain, B. J. — *Blood Cells: A Practical Guide*.
- *Williams Hematology*.

**Padrões e qualidade laboratorial**
- CLSI EP28 — estabelecimento e verificação de intervalos de referência.
- CLSI H26 — validação, verificação e garantia da qualidade de analisadores hematológicos automatizados.
- ICSH — recomendações para nomenclatura e graduação de características morfológicas das células do sangue periférico, e diretrizes de avaliação de analisadores hematológicos.
- ISO 15189 — requisitos de qualidade e competência de laboratórios médicos.

**Dados e interoperabilidade**
- LOINC (códigos de exames laboratoriais).
- UCUM (unidades de medida).
- HL7 FHIR — recursos `Observation` e `DiagnosticReport`.

**Contexto regulatório (Brasil)**
- Anvisa — RDC nº 786/2023 (requisitos para o funcionamento de laboratórios clínicos).
- Lei nº 13.709/2018 (LGPD).
- Diretrizes da SBPC/ML sobre coleta e fase pré-analítica.
- Regulamentação da Anvisa sobre software como dispositivo médico, quando aplicável.

### 📝 Nota sobre as referências

As fontes possuem finalidades diferentes: materiais de educação em saúde ajudam na compreensão inicial; revisões técnicas aprofundam parâmetros; livros-texto e padrões (CLSI, ICSH, ISO) sustentam definições e práticas laboratoriais; e diretrizes oficiais orientam critérios específicos. Para decisões clínicas, protocolos laboratoriais ou implementação de interpretação automatizada, será necessário consultar literatura especializada atualizada e profissionais qualificados.

**Recomendação de formato:** adotar citação numerada no corpo do texto (por exemplo, [3]) para vincular afirmações específicas às fontes, e registrar a data de acesso das referências online.

---

## ✅ Próximos passos de estudo

Para transformar a leitura em aprendizado, recomenda-se avançar nesta ordem:

1. estudar as seções 1 e 2 até compreender a origem e a função das células;
2. estudar separadamente eritrograma, leucograma e plaquetograma;
3. montar uma tabela própria com cada parâmetro, significado, unidade e origem (medido ou calculado, lembrando que isso varia por equipamento);
4. comparar laudos de exemplo autorizados ou sintéticos, identificando diferenças de nomenclatura, unidades, separadores numéricos e apresentação;
5. revisar a seção de aplicação no BioTrace e usar os achados para orientar o catálogo de parâmetros, as regras de validação e o modelo de dados.

**Este documento é uma base de estudo em evolução.** Novas informações devem ser adicionadas com referência identificável, distinguindo conteúdo confirmado, hipótese e decisão de implementação.

---

## 🧾 Histórico de revisões

| Data | Revisão | Autoria | Escopo |
|---|---|---|---|
| (versão anterior) | Versão inicial do documento | Mantenedor do projeto | Documento original |
| 2026-12-19 | Revisão científica e técnica (precisão, abrangência, terminologia, referências, aplicação no BioTrace) e incorporação das correções | Claude (Anthropic), assistente de IA, a pedido do mantenedor | Correções e complementações descritas abaixo; **pendente de validação por profissional de laboratório/hematologia** |

**Resumo das principais alterações da revisão de 2026-12-19**

- *Correção:* distinção "medido vs. calculado" reescrita como dependente do analisador (Hct frequentemente calculado; RBC e VCM medidos) — seções 3.3 e 4.9.
- *Correção:* definição de soro (1.1); inclusão de ordens de grandeza de vida das células (2.5); notação de unidades sem LaTeX cru; inclusão de fórmula do Hct.
- *Complementação:* reticulócitos, NRBC, granulócitos imaturos, alterações reativas, pseudotrombocitopenia por EDTA, índices plaquetários, achados morfológicos, hematopoiese fetal/extramedular, variações fisiológicas e populacionais, valores críticos, variação biológica.
- *Complementação:* tabela de conversões de unidades e alerta sobre separadores numéricos em PT-BR (ex.: "8.000").
- *Aplicação no BioTrace:* campos adicionais (qualificadores, tipo de resultado, status do laudo, datas de coleta e liberação, múltiplos intervalos), regras de validação, padrões LOINC/UCUM/FHIR, LGPD e seção de lacunas a resolver.
- *Terminologia e glossário:* inclusão de eritrograma/leucograma/plaquetograma e de novos termos.
- *Referências:* observações sobre cada fonte, itens marcados para verificação e lista de referências adicionais sugeridas.
