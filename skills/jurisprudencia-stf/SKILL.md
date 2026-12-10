---
name: jurisprudencia-stf
description: >-
  jurisprudência do STF (Supremo Tribunal Federal): TODOS os 371 mil acórdãos desde 1892 com ementa integral, tese,
  tema, relator, datas e link; os 1.487 temas de repercussão geral com tese, situação e vigência; as 799 súmulas (63
  vinculantes); as 753 mil decisões monocráticas com o texto inteiro; o inteiro teor de 119 mil acórdãos; o
  Informativo; e os precedentes qualificados com o voto vencedor. Use SEMPRE que perguntarem como o STF decide um tema,
  pedirem precedente, tese, ementa ou acórdão do Supremo, citarem tema de RG (ex. Tema 69), ADI, ADC, ADO, ADPF, RE,
  ARE, súmula ou súmula vinculante, ou tratarem de controle de constitucionalidade, repercussão geral, modulação de
  efeitos, tributário constitucional ou direitos fundamentais. Acione mesmo sem a palavra STF: responda A PARTIR DESTA
  BASE, não de memória, citando tema, classe, número e data.
---

# Jurisprudência do STF

Extraída da API de jurisprudência do Supremo Tribunal Federal (`jurisprudencia.stf.jus.br`) e do portal de
repercussão geral, atualizada toda noite no servidor do Orbita. **Sem recorte**: a base inteira.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_stf`, `integral_stf` e `cobertura_stf`). Se as
ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações ›
Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a
assinatura não está ativa, diga isso ao usuário — não responda de memória.

| Base (`base=`) | Conteúdo | Registros | Período |
|---|---|---|---|
| `acordaos` (padrão) | acórdãos com ementa integral, classe, relator, órgão, datas, tese e tema de RG quando há, link do PDF; inteiro teor de 119 mil (com `integral=true` e `integral_stf`) | **371.655 (todos)**, inclusive os anteriores à CF/88 | 1892–2026 |
| `rg` | temas de repercussão geral: título, descrição, leading case, situação, tese integral, acórdão vinculado com ementa, avisos de vigência | 1.487 (todos) | 2007–2026 |
| `sumulas` | súmulas e súmulas vinculantes: enunciado, situação, legislação, observações | 799 (736 + 63 vinculantes, todas) | 1963–2025 |
| `decisoes` | decisões monocráticas, **todas as classes** (RE, ARE, HC, Rcl, MS, ADI...): início do texto na ficha, texto inteiro com `integral_stf` | **753.435 (todas)** | 1968–2026 |
| `informativos` | resumos oficiais do Informativo STF: ramo, matéria, título, resumo, texto da notícia, tese | 11.619 (todos) | 1995–2026 |
| `qualificados` | precedentes qualificados do STF (repercussão geral, controle concentrado do Plenário desde 2010) com a tese, o VOTO VENCEDOR e os avisos de vigência — ver a seção própria | 6,6 mil | 2007–2026 |

As contagens crescem a cada carga noturna; `cobertura_stf()` dá os números do dia, quantos documentos têm texto
integral e a data da última carga.

Responda a partir desta base. Ementas, teses e números de tema são fáceis de reconstruir errado de memória: um "Tema
985" plausível quase nunca é o tema certo, e a tese de memória costuma vir com uma palavra a mais ou a menos que muda
o sentido. Aqui estão os textos oficiais.

## Fluxo de trabalho

1. **Se a pergunta é sobre um tema de RG ou uma súmula, comece por eles**: `pesquisar_stf(base="rg", tema=69)` ou
   `pesquisar_stf(base="sumulas", numero=473)` (ou por palavras, em `texto`). A ficha do tema já traz tese, situação,
   leading case, acórdão de mérito e ementa.
2. **Depois desça aos acórdãos** (`base="acordaos"`, o padrão) para ver como o STF aplica a tese: filtre por classe,
   período, relator, tema (`tema=69` lista os acórdãos que fixaram ou aplicaram o tema).
3. **Leia a ementa integral com `texto_inteiro=true` antes de citar.** O padrão mostra 700 caracteres.
4. **Cite** classe e número (`ADI 6688`, `RE 574706`), órgão, relator, data de julgamento e, se houver, o tema e a
   tese. Separe o que o STF decidiu do que você conclui a partir disso.

## Busca

`pesquisar_stf(texto="icms \"base de calculo\" pis cofins")`

A resposta vem em `saida`: o texto das fichas, como o tribunal as publica, com um cabeçalho que diz quantos
resultados há e em que ordem vieram; `total` traz o número de resultados e `avisos`, quando houver, o que a busca
ajustou. A saída às vezes fala em opções de linha de comando (`--max`, `--base acordaos`, `--texto`, `--amplo`,
`--sem-anexo`): são os parâmetros `max`, `base`, `texto_inteiro` e `amplo` desta ferramenta (o anexo dos recentes não
se desliga).

Acentos e maiúsculas são ignorados (`prescricao` acha `prescrição` e `prescricional`). Todas as palavras de `texto`
precisam aparecer; o que vier `"entre aspas"` busca a frase exata. **Não há exclusão de termo**: para afastar um
assunto vizinho, acrescente o termo do caso concreto ou filtre por `classe`, `orgao` ou `ano`. **Pergunta comprida não
volta vazia:** quando o casamento com todas as palavras devolve menos de três acórdãos, a busca recua sozinha para a
**ampla** — valem os acórdãos com pelo menos uma das palavras, fora as de ligação; os que casaram com todas vêm
primeiro e o resto sai por relevância, com a palavra mais rara pesando mais. A linha `busca ampla:` no alto da `saida`
declara o recuo — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true` desliga (é
como se confere se um termo existe mesmo na base) e `amplo=true` força, inclusive com `ordem="recente"`, onde o recuo
não entra sozinho. O recuo também não entra quando a consulta traz **número de processo** ou **frase curta entre
aspas**: nesses casos a saída diz qual campo usar. Sigla de até quatro letras casa palavra inteira (`iss` não acha
"comissão"); termo de cinco ou mais casa por prefixo (`prescricao` acha "prescricional"). A ordem padrão é por
**relevância** dos termos, com a **força do precedente como desempate** — entre dois acórdãos que tratam igualmente do
tema, o vinculante vem primeiro. `ordem="hierarquia"` ordena só por força (tese de RG, Plenário, Turmas, cada nível do
mais recente ao mais antigo) e `ordem="recente"` ou `ordem="antiga"` ordenam só por data. O trecho exibido é a
**passagem que casou** com a busca, não o começo da ementa. Cada acórdão vem com uma linha `Precedente:` por tema que
ele fixa ou cita, com a situação atual do tema e se o acórdão é anterior ou posterior à tese (ver "Hierarquia e
decisões contraditórias").

| Objetivo | Chamada |
|---|---|
| Tema de RG pelo número | `pesquisar_stf(base="rg", tema=69)` |
| Temas de RG por assunto, texto inteiro | `pesquisar_stf(base="rg", texto="iptu", texto_inteiro=true)` |
| Temas pendentes de mérito | `pesquisar_stf(base="rg", texto="servidor", situacao="repercussao geral publicado")` |
| Acórdãos que fixaram ou citam um tema | `pesquisar_stf(tema=69, ano="2024-2026")` |
| Só por data, sem ordenar por força | `pesquisar_stf(texto='"coisa julgada"', ordem="recente")` |
| Uma ADI específica, ementa integral | `pesquisar_stf(classe="ADI", numero=6688, texto_inteiro=true)` |
| Só cautelares em ADI | `pesquisar_stf(classe="ADI-MC", texto='"efeito suspensivo"')` |
| Controle concentrado num período | `pesquisar_stf(texto="modulacao de efeitos", classe="ADPF", ano="2020-2026")` |
| Por relator e órgão | `pesquisar_stf(texto="imunidade", relator="Dias Toffoli", orgao="pleno")` |
| Súmula vinculante por palavra | `pesquisar_stf(base="sumulas", vinculante=true, texto="algemas")` |
| Súmula pelo número | `pesquisar_stf(base="sumulas", numero=473, texto_inteiro=true)` |
| Decisões monocráticas numa ADC | `pesquisar_stf(base="decisoes", classe="ADC", numero=99)` |
| Informativo por matéria | `pesquisar_stf(base="informativos", texto='"coisa julgada"', ano="2023-2026")` |
| Procurar também no inteiro teor e na decisão inteira | `pesquisar_stf(texto='"sigilo bancario"', integral=true)` |
| Ler o inteiro teor ou a decisão monocrática inteira | `integral_stf(id="sjur574706")` (o `id` vem na ficha) |
| O que a base cobre hoje | `cobertura_stf()` |

`classe` aceita a classe base (`ADI` casa com `ADI`, `ADI-MC`, `ADI-ED`, `ADI-AgR`…) ou a sigla exata com incidente
(`ADI-MC`). `ano` aceita `"2020"` ou `"2015-2020"`. `max` amplia a lista (padrão 10). Uma varredura completa dos
acórdãos leva alguns segundos; súmulas e temas respondem em menos de 1 segundo.

A descrição de cada campo e dos incidentes (`MC`, `ED`, `AgR`, `QO`, `RG`) está em `references/campos.md`.

## Como ler um tema de repercussão geral

- `Há repercussão geral` + `Trânsito em Julgado` ou `Acórdão de mérito publicado` = tese fixada e vinculante (art.
  1.036 ss. do CPC). É o que se cita.
- `Há repercussão geral` + `Acórdão de Repercussão Geral publicado` = o STF reconheceu a relevância, mas **ainda não
  julgou o mérito**: não há tese; há suspensão nacional só se a situação for `Suspensão Nacional`.
- `Há repercussão geral com reafirmação de Jurisprudência` = a tese nasce no próprio acórdão de admissibilidade
  (plenário virtual); o acórdão vinculado vem como `RG com tese fixada`.
- `Não há repercussão geral` (494 temas) = o STF **não vai decidir** a questão em RG; a "tese" registrada é a
  declaração de que a matéria é infraconstitucional ou sem relevância. Não a cite como precedente de mérito; cite-a
  para mostrar que a palavra final é do STJ ou dos tribunais de origem.
- **O rótulo de situação é mais velho que a tese em 615 dos 1.481 temas (41,5%).** O portal registra a situação numa
  data e não a atualiza quando a tese é fixada: no Tema 32 o rótulo é `Suspensão Nacional`, registrado em
  **23/02/2008**, e a tese é de **23/02/2017** — o tema não está sobrestado. A ficha traz, por isso, uma linha
  `datas:` com **cada data pelo nome do que ela é** e um `[!]` quando o rótulo é anterior à tese. **Leia a data do
  rótulo antes de acreditar no rótulo.** Dos 60 temas em `Suspensão Nacional`, 59 já têm trânsito anotado e 44 já têm
  tese fixada. Casos: Temas 32, 45, 437, 653, 669.
- **`trânsito anotado pelo portal` não é o trânsito do mérito.** Essa data sai do tooltip da coluna de situação e o
  portal não diz de que decisão ela é: em **226 temas** o acórdão vinculado é `RG admissibilidade (mérito pendente)` e
  a data é o trânsito da **admissão** da repercussão geral, com o mérito ainda pendente — a ficha diz isso num `[!]`.
  Nunca escreva "transitou em julgado em DD/MM/AAAA" a partir dessa data sem conferir no link.
- Todo tema traz `data_situacao`, `data_tese`, `data_transito` e o acórdão vinculado com tipo (`mérito`, `RG com tese
  fixada`, `RG admissibilidade (mérito pendente)`).

## Hierarquia e decisões contraditórias

A base guarda tudo o que o STF publicou, inclusive decisões que o próprio Tribunal depois superou. Contradições
aparecem em quatro formas, e a ficha ajuda a detectar cada uma:

1. **Órgão.** Tese de repercussão geral e súmula vinculante obrigam todos os juízos; acórdão do Plenário sem tese vale
   como jurisprudência do Tribunal; acórdão de Turma é a posição de 5 ministros e pode divergir da outra Turma; decisão
   monocrática é a posição de um ministro. O desempate da ordem padrão, o `ordem="hierarquia"` e o rótulo no fim da
   primeira linha (`★ fixa tese…`, `Plenário`, `Turma`) seguem essa escala. Nunca apresente decisão de Turma como
   "entendimento do STF" quando o Plenário decidiu em sentido contrário.
2. **Tempo.** Um acórdão de 2015 sobre ICMS na base do PIS/COFINS foi superado pela tese de 2017. A linha
   `Precedente:` diz `acórdão ANTERIOR à tese: confira se foi superado` ou `posterior à tese`; cite a tese e, se for
   citar o acórdão antigo, diga que é anterior. Quando dois acórdãos do mesmo nível divergem, o mais recente prevalece
   só se for do Plenário ou fixar tese; entre Turmas divergentes, a divergência é real e deve ser dita.
3. **Modulação e embargos.** A tese pode ter sido ajustada nos embargos (`ED`) do leading case, com marco temporal.
   **Isso já não precisa ser procurado à mão:** em **230 dos 1.481 temas** existem embargos julgados **depois** da
   `data_tese`, e a ficha do tema (e a linha `Precedente:` de cada acórdão) os nomeia com a data, num `[!]`. O aviso
   só cobre embargos opostos ao próprio caso (`RE 566622 ED`, `RE 956304 RG-ED`, `RE 566622 ED-ED`), não a um
   incidente dele (`ADI 773 MC-ED`, `ADI 1797 MC-AgR-ED`), e todos os 230 têm embargos julgados pelo Tribunal Pleno.
   Leia os embargos antes de afirmar efeitos retroativos; a lista completa de acórdãos do processo sai com
   `pesquisar_stf(classe="RE", numero=<leading case>)`.
4. **Situação do precedente.** `Cancelado`, tema `Revisado`, súmula `Cancelada`/`Superada` e temas `Não há
   repercussão geral` vêm marcados com `ATENÇÃO` ou com a declaração de ausência de RG. Tema sem RG não é precedente de
   mérito: a palavra final é do STJ (skill `orbita-juridica:jurisprudencia-stj`) ou dos tribunais de origem.

**Acórdão não é norma.** A ementa e a tese dizem como o tribunal interpretou o texto; não o substituem. Para o texto
vigente de lei, decreto ou medida provisória federal, use `orbita-juridica:legislacao-federal-planalto`, que declara quando a norma
está revogada e por qual. Para a interpretação do fisco federal, `orbita-fiscal:solucoes-consulta-rfb`; para o contencioso
administrativo federal, `orbita-fiscal:jurisprudencia-carf`. Citar acórdão no lugar do dispositivo legal é erro de fonte, não de
ênfase.

**Entre STF e STJ.** Matéria constitucional é do STF; interpretação de lei federal é do STJ. Se o STF declarou `Não
há repercussão geral (questão infraconstitucional)`, consulte a skill `orbita-juridica:jurisprudencia-stj`. Se um tema repetitivo do
STJ está `Acórdão Publicado - RE Pendente` ou indica tema de RG correlato, o STF pode reverter: verifique aqui o tema
de RG (`pesquisar_stf(base="rg", tema=N)`) e informe as duas situações ao usuário, com datas.

Ao responder, siga a ordem: (a) tese vinculante vigente e sua data; (b) como o Plenário ou as Turmas a aplicam
(acórdãos posteriores); (c) decisões divergentes ou anteriores, identificadas como tal. Separe sempre o que o Tribunal
decidiu do que você conclui.

## O que esta base NÃO cobre — diga isso ao usuário

**Não se sabe, para a esmagadora maioria dos acórdãos, se um precedente posterior os superou.** A linha
`Precedente:` — com `acórdão ANTERIOR à tese: confira se foi superado` — depende de o acórdão dizer a que tema ele
pertence ou de citar o número do tema no texto. Nos **acórdãos desta base não existe campo de tema**: há só o
booleano `is_rg_merito` (marcado em 401 dos 62.415 acórdãos da faixa de 2020 em diante) e o `rg_tema_numero` dos
próprios julgados de repercussão geral. No STJ o quadro é o mesmo: `temas_numeros` está preenchido em 2.703 de 117.814
acórdãos (2,29%), só nos que fixaram a tese. O cruzamento, portanto, é impossível para **100% dos acórdãos do STF** e
para **97,7% dos do STJ**. A promessa "Precedente: acórdão ANTERIOR à tese" só opera quando a consulta é feita por
`tema=N` ou quando o número do tema foi **casado no texto** da citação. **A ausência dessa linha não atesta que o
acórdão continua válido** — para saber o que vale hoje, consulte a base `rg` e a base `qualificados`.

**Sem recorte de período.** Estão aqui todos os 371.655 acórdãos, desde 1892, Turmas inclusive: o vazio de uma busca é
do tribunal, não de recorte. Para precedente anterior a 1988, lembre que a ordem constitucional era outra.

**Decisões monocráticas de todas as classes** (753 mil). A ficha mostra o início do texto (1.200 caracteres) e o
tamanho; `integral=true` procura no texto inteiro e `integral_stf(id=...)` o lê. Monocrática não forma precedente:
cite como decisão do relator.

**Inteiro teor de 119 mil acórdãos** (os que a API do STF publica, sobretudo de 2011 em diante). A busca padrão é na
ementa, na tese e no título; `integral=true` procura também no inteiro teor, e `integral_stf(id="sjur…")` devolve o
texto inteiro em `documentos[].texto_integral` (com a ficha do documento ao lado). O texto vem inteiro, sem corte:
procure nele a passagem que interessa (o termo, a modulação, o dispositivo) e cite o trecho, não o documento todo.
Quando o documento não tem inteiro teor nesta base, a resposta diz isso e a ficha traz o link do PDF.

**2026 é parcial**: a API do STF publica com poucos dias de atraso.

## Atualização

A base é atualizada toda noite no servidor do Orbita, logo depois da coleta do STF: o acórdão julgado ontem aparece
hoje, sem reinstalar nada.

## Armadilhas conhecidas

**Um processo, vários acórdãos.** ADI 5766 aparece como `ADI 5766`, `ADI 5766 MC`, `ADI 5766 ED`… São decisões
distintas (cautelar, mérito, embargos). Ao citar "a ADI 5766", confira `classe_sigla` e a data: cautelar deferida e
mérito julgado em sentido contrário coexistem na base.

**Relator vencido.** Quando `relator_acordao` está preenchido, o acórdão foi redigido por outro ministro; cite "Rel. X,
redator do acórdão Min. Y".

**Tese ≠ ementa.** A tese (`tese_texto`) é o enunciado vinculante fixado pelo Plenário; a ementa resume o caso. Em RG,
cite a tese. Em ADI, o dispositivo está no fim da ementa ou na ata.

**Numeração de tema é única aqui, mas não entre tribunais.** Dentro do STF um número de tema identifica um tema;
**1.012 números, porém, existem também no STJ**, com objeto inteiramente distinto (Tema 1217/STF = juros de créditos
tributários municipais; Tema 1217/STJ = cancelamento de precatórios). Ao escrever a peça, sempre "Tema N **do STF**".
A de súmula também não é única: "Súmula 11" e "Súmula vinculante 11" são enunciados diferentes; use `vinculante=true`
ou leia o título.

**Modulação de efeitos vem em embargos.** No Tema 69, a tese é do RE 574706 (2017) e a modulação (15/03/2017 como
marco) é do `RE 574706 ED` (2021) — e é por isso que a ficha do tema avisa quando há embargos posteriores à tese. A
linha `modulacao:` aparece quando a modulação está na tese (13 temas) ou na ementa do leading case (28); nos demais
ela está no corpo do voto, que não viaja na ementa — a fundamentação dos precedentes qualificados, com o voto
vencedor, está em `base="qualificados"`, e o inteiro teor em `integral_stf`.

## LGPD

Ementas e decisões citam nomes de partes. Em texto que circule fora do escritório, pseudonimize pessoas físicas. Não
compile perfis de indivíduos a partir desta base.

## Base completa

A base do Orbita tem o acervo inteiro, sem recorte: mais de 1,1 milhão de documentos do STF (371.655 acórdãos desde
1892, 753.435 decisões monocráticas, 11.619 informativos, 799 súmulas, 1.487 temas de RG) e 119.379 textos integrais
de acórdãos, nos números da carga de outubro de 2026; os de hoje, em `cobertura_stf()`.

## A linha `resultado:` da ficha de acórdão

Antes de `EMENTA:` a ficha traz **`resultado:`** — o desfecho lido do fim da ementa (provido, desprovido,
parcialmente provido, não conhecido, prejudicado…), com `· unânime` ou `· por maioria` quando a ementa declara a
votação. Nas ementas do padrão CNJ ("IV. Dispositivo e tese") ele vem da seção de dispositivo, que fica além dos 700
caracteres exibidos. Leia a linha antes de citar, para não invocar um acórdão contra o próprio argumento, e confirme
no inteiro teor quando for decisivo. Sem a linha, a ementa não declara desfecho reconhecível.

## O recente que não coube na lista

O ranqueamento por relevância (BM25) é **cego à data**, e isso tem preço medido: em 11/09/2026, com perguntas geradas
do próprio acervo e documento certo conhecido, quando a resposta certa era **recente** ela ficava fora dos dez
primeiros em 37% dos casos — o primeiro documento recente costuma estar por volta da **posição 16**.

Por isso a `saida` traz duas coisas a mais. No alto, a linha **`↻ a mais recente sobre este tema é …`** diz qual é a
decisão mais nova que casou, e se ela está ou não entre os resultados mostrados (com o `id`, que abre o texto em
`integral_stf`). Depois da lista, o bloco **"mais recente(s) sobre o tema"**: os documentos mais novos melhor
ranqueados que ficaram de fora. **A lista principal não é reordenada** — nenhum documento sai dela, e por isso o anexo
não custa nenhum resultado antigo. Leia o bloco como complemento, não como continuação do ranqueamento. Medido nos dois
acervos em que a pergunta tem alvo conhecido, o alvo recente passou de 63% para 78% (consultas de MG) e de 76% para
85% (SEFAZ-SP), com o alvo antigo inalterado nos dois.

Depois vem a **cauda** ("mais N candidatos que casaram"): só a classe, a data e o começo da ementa dos resultados
seguintes. Para ver um deles por inteiro, aumente `max`, refaça a busca por `classe` e `numero`, ou abra o texto
integral com `integral_stf`. `ordem="recente"` e `ordem="antiga"` ordenam a lista inteira por data (aí o anexo não
sai, porque o pedido já é sobre data).

## Precedentes qualificados (`base="qualificados"`)

Os acórdãos do STF que formam precedente qualificado — repercussão geral (mérito e admissibilidade, com o tema e a
tese) e ADI, ADC, ADO e ADPF julgados pelo Plenário de 2010 em diante —, cada um com a tese, o **voto vencedor** (o do
redator do acórdão ou do relator, isolado do inteiro teor) e os avisos de vigência. Filtros nesta base: `tema`,
`classe` e `numero` (o processo: `classe="ADPF", numero=635`), `situacao`, `relator`, `orgao`, `ano`, `ordem`
(`relevancia`, `recente` ou `antiga`) e `texto_inteiro=true` (o voto inteiro). `vinculante` e `integral` não se
aplicam aqui. Não há filtro pelo tipo de precedente: o tipo (`RG mérito`, `RG admissibilidade`, `controle
concentrado`) vem na primeira linha de cada ficha — para isolar um deles, combine com `classe` (`"ADI"`, `"ADPF"`,
`"RE"`) ou com `tema`.

| Objetivo | Chamada |
|---|---|
| Os acórdãos de um tema, com a tese e o voto | `pesquisar_stf(base="qualificados", tema=69)` |
| Por assunto | `pesquisar_stf(base="qualificados", texto="modulacao de efeitos")` |
| Um processo, com o voto vencedor inteiro | `pesquisar_stf(base="qualificados", classe="ADPF", numero=635, texto_inteiro=true)` |

São 6.619 acórdãos (4.480 de controle concentrado, 1.315 de admissibilidade e 824 de mérito de RG), 4.850 com o voto.

- **A tese vale pelo tema, o voto vale pelo caso.** O campo `tese` é o enunciado oficial do tema; o voto embarcado é o
  do redator do acórdão (ou do relator) naquele processo. Quando a maioria seguiu outro voto (voto médio), a tese é o
  que vincula e o voto explica só uma das posições — diga isso ao citar.
- **Confira a `situacao` do tema antes de citar**: 'Trânsito em Julgado' e 'Tese firmada' são definitivos; 'Acórdão
  publicado' e 'Aguardando julgamento' não. A regra não vale para o controle concentrado: o portal não publica
  situação de tema nas ADI/ADC/ADO/ADPF, e ali o desfecho está na linha `resultado:`.
- **Leia os avisos** (`⚠`): cautelar (decisão provisória, e se há decisão posterior do mesmo processo), embargos de
  declaração posteriores à tese, tema cancelado, revisado, sobrestado ou em suspensão nacional, modulação de efeitos.
  **Cautelar não é mérito**: a classe MC/TPI sai com `⚠ CAUTELAR/LIMINAR`, e a falta de decisão posterior nesta base
  não prova que o mérito não foi julgado.
- **Voto vencedor, não inteiro teor.** O voto é isolado do PDF pelo cabeçalho de página do STF; votos vencidos e
  vogais, votos-vista, debates, relatório e extrato de ata ficam no inteiro teor (`base="acordaos"` com
  `integral=true`, e `integral_stf`, ou o link). Acórdãos de admissibilidade de RG não têm voto (só a manifestação do
  relator) e vêm com ementa e tese; o campo `voto_de` diz de quem é o voto e avisa quando o redator não foi localizado
  no texto (recuo ao primeiro voto) ou quando não há texto.
- **Ordem de leitura**: tese → ementa → voto vencedor (`texto_inteiro=true`) → inteiro teor, quando precisar dos votos
  vencidos e dos debates.
- O número de tema aqui é o do STF: o Tema 1217/STJ é outro tema, na skill do STJ. Para a aplicação dos precedentes
  pelos tribunais, as skills `jurisprudencia-tj*` e `jurisprudencia-trf*`.
- Os precedentes do STJ (repetitivos e IAC) estão na skill `orbita-juridica:jurisprudencia-stj`, base `qualificados`.
