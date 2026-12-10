---
name: jurisprudencia-stj
description: >-
  jurisprudência do STJ (Superior Tribunal de Justiça): TODOS os 877 mil espelhos de acórdão desde 1989 (Corte
  Especial, Seções e as seis Turmas inteiras) e 355 mil acórdãos do Diário da Justiça sem espelho, com ementa, relator,
  órgão, datas e o INTEIRO TEOR sob demanda; os 2.364 precedentes qualificados (temas repetitivos, IAC, SIRDR, PUIL) com tese e
  situação; os processos afetados; as 649 súmulas; 2,66 milhões de decisões monocráticas do DJ (metadados); e os
  repetitivos com o voto vencedor. Use SEMPRE que perguntarem como o STJ decide um tema, pedirem precedente, tese ou
  ementa do STJ, citarem tema repetitivo (ex. Tema 1000/STJ), REsp, AREsp, AgInt, EREsp ou IAC, ou tratarem de lei
  federal: tributário, previdenciário, administrativo, civil, consumidor, processo civil e penal. Responda A PARTIR
  DESTA BASE, não de memória, citando tema, classe, número, órgão e data.
---

# Jurisprudência do STJ

Extraída do Portal de Dados Abertos do Superior Tribunal de Justiça ("Precedentes qualificados", "Espelhos de
acórdãos" e as íntegras do Diário da Justiça), atualizada toda noite no servidor do Orbita. **Sem recorte**: a base
inteira.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_stj` e `cobertura_stj`). Se as ferramentas não estiverem
disponíveis nesta conversa, peça ao usuário para conectar o Orbita em **Configurações › Conectores › Orbita ›
Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi negado ou que a assinatura não está ativa,
diga isso ao usuário — não responda de memória.

| Base (`base=`) | Conteúdo | Registros | Período |
|---|---|---|---|
| `acordaos` (padrão) | espelhos de acórdãos: ementa integral, classe, relator, órgão, datas, nº de registro, tese e tema quando há; inteiro teor com `integral_stj` | **877.099 — Corte Especial e Seções: todos; as seis Turmas: todos** | 1989–2026 |
| `acordaos` (mesma base) | acórdãos publicados no Diário da Justiça que não têm espelho: ementa extraída do texto, relator, registro, resultado, PDF (sem órgão nem tese) | 355.063 | 2021–2026 |
| `precedentes` | temas repetitivos, controvérsias, IAC, SIRDR e PUIL: questão, tese firmada, situação, informações complementares, legislação, RG correlata | 2.364 (todos) | 2008–2026 |
| `processos` | processos afetados a cada precedente, com leading case, registro, relator, origem e situação no STF | 5.550 (todos) | 2008–2026 |
| `sumulas` | súmulas do STJ: enunciado, ramo, órgão, data, fonte, legislação, precedentes, observações (do PDF oficial "Súmulas do STJ") | 649 (nº 1 a 649) | 1990–04/2021 |
| `decisoes` | decisões monocráticas publicadas no DJ, **só os metadados**: processo, registro, ministro, data, teor ("Negando", "Concedendo"...) e o desfecho-modelo — sem o texto da decisão | 2.659.622 | 2021–2026 |
| `qualificados` | acórdãos dos temas repetitivos e IAC com a tese, o VOTO VENCEDOR e os avisos de vigência — ver a seção própria | 2,8 mil | 1995–2026 |

As contagens crescem a cada carga noturna; `cobertura_stj()` dá os números do dia e a data da última carga.

Responda a partir desta base. Teses de repetitivo têm redação oficial e o número do tema é fácil de errar de memória;
o espelho traz a ementa como o STJ a publicou e o link do PDF integral.

## Fluxo de trabalho

1. **Precedente qualificado primeiro**: `pesquisar_stj(base="precedentes", tema=1000)` (ou por palavras, em `texto`).
   A ficha traz questão, tese firmada, situação e os processos afetados, com o leading case marcado.
2. **Ementa do leading case**: `pesquisar_stj(registro="201802258148")` (o registro vem na lista de processos
   afetados) ou `pesquisar_stj(tema=1000)` na base `acordaos`, que lista os acórdãos com o tema indicado no espelho.
3. **Como as Seções e Turmas aplicam**: busca livre em `acordaos`, filtrando por órgão, classe, relator e período.
4. **Leia a ementa integral com `texto_inteiro=true` antes de citar** (o padrão mostra 700 caracteres) e, se precisar
   do relatório ou dos votos, leia o inteiro teor com `integral_stj(id=...)` (o `id` vem na ficha).
5. **Cite** classe e número (`REsp 1.763.462`), órgão, relator, data de julgamento e publicação e, se houver, o tema e
   a tese.

## Busca

`pesquisar_stj(texto='"prescricao intercorrente" "execucao fiscal"', orgao="primeira secao")`

A resposta vem em `saida`: o texto das fichas, como o tribunal as publica, com um cabeçalho que diz quantos
resultados há e em que ordem vieram; `total` traz o número de resultados e `avisos`, quando houver, o que a busca
ajustou. A saída às vezes fala em opções de linha de comando (`--max`, `--base acordaos`, `--texto`, `--amplo`,
`--estrito`, `--sem-anexo`): são os parâmetros `max`, `base`, `texto_inteiro`, `amplo` e `estrito` desta ferramenta
(o anexo dos recentes não se desliga).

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
tema, o vinculante vem primeiro. `ordem="hierarquia"` ordena só por força (tese de repetitivo/IAC, Corte Especial e
Seções, Turmas, cada nível do mais recente ao mais antigo) e `ordem="recente"` ou `ordem="antiga"` ordenam só por
data. O trecho exibido é a **passagem que casou** com a busca, não o começo da ementa. Cada acórdão vem com uma linha
`Precedente:` por tema que ele fixa ou cita, com a situação atual do tema e se o acórdão é anterior ou posterior à tese
(ver "Hierarquia e decisões contraditórias").

| Objetivo | Chamada |
|---|---|
| Tema repetitivo pelo número (com processos afetados) | `pesquisar_stj(base="precedentes", tema=1000)` |
| Temas por assunto, texto completo | `pesquisar_stj(base="precedentes", texto="gorjeta simples nacional", texto_inteiro=true)` |
| Temas afetados e pendentes | `pesquisar_stj(base="precedentes", situacao="afetado", texto="icms")` |
| Controvérsias (fase pré-afetação) | `pesquisar_stj(base="precedentes", classe="Controvérsia", texto='"plano de saude"')` |
| IAC | `pesquisar_stj(base="precedentes", classe="IAC")` |
| Processos afetados a um tema | `pesquisar_stj(base="processos", tema=1182)` |
| Acórdãos que fixaram ou citam um tema | `pesquisar_stj(tema=1182)` |
| Só por data, sem ordenar por força | `pesquisar_stj(texto='"prescricao intercorrente"', ordem="recente")` |
| Ementa do leading case pelo registro | `pesquisar_stj(registro="201802258148", texto_inteiro=true)` |
| Um REsp específico | `pesquisar_stj(classe="REsp", numero=1763462, texto_inteiro=true)` |
| Embargos de divergência sobre um assunto | `pesquisar_stj(classe="EREsp", texto='"base de calculo"')` |
| Só a Corte Especial | `pesquisar_stj(texto="competencia", orgao="corte especial")` |
| Turmas de direito público, recente | `pesquisar_stj(texto="compensacao tributaria", orgao="primeira turma", ano="2026")` |
| Por relator | `pesquisar_stj(texto="honorarios", relator="Herman Benjamin")` |
| Temas com repercussão geral correlata | `pesquisar_stj(base="precedentes", texto='"repercussao geral"', texto_inteiro=true)` |
| Súmula pelo número | `pesquisar_stj(base="sumulas", numero=435)` |
| Monocráticas de uma classe num ano (metadados) | `pesquisar_stj(base="decisoes", classe="AREsp", ano="2026")` |
| Ler o inteiro teor (relatório e votos) | `integral_stj(id="1467065")` (o `id` vem na ficha) |
| O que a base cobre hoje | `cobertura_stj()` |

`classe` casa com o início da sigla (`REsp` acha `REsp`; `AgInt` acha `AgInt no REsp`, `AgInt no AREsp`…). `orgao`
aceita parte do nome sem acento (`secao`, `turma`, `corte`). `ano` aceita `"2024"` ou `"2019-2024"`. `registro` é o nº
de registro de 12 dígitos. `max` amplia a lista (padrão 10). Uma varredura completa leva alguns segundos.

Campos, órgãos e competências em `references/campos.md`.

## Como ler um precedente

- `Tema` com `Trânsito em Julgado` ou `Acórdão Publicado` = tese firmada e de observância obrigatória (art. 927, III,
  do CPC). `Acórdão Publicado - RE Pendente` = tese firmada, mas há recurso extraordinário ao STF; verifique o tema de
  RG correlato (`numero_repercussao_geral_stf`).
- `Afetado`, `Em Julgamento`, `Sobrestado` = ainda sem tese; leia `informacoes_complementares` para saber se há
  **suspensão nacional** dos processos sobre a questão.
- `Controvérsia` é a etapa anterior: recursos indicados pelos tribunais como representativos, ainda sem afetação;
  `Vinculada a Tema` diz qual tema resultou dela (em `anotacoes_nugepnac`), `Cancelada` que não virou tema.
- `Revisado` = tese alterada; `entendimento_anterior` guarda a redação antiga.
- `Cancelado` = tema retirado do rito; não cite como precedente.

## Hierarquia e decisões contraditórias

A base guarda o que o STJ publicou, inclusive o que ele depois superou. Contradições aparecem em quatro formas, e a
ficha ajuda a detectar cada uma:

1. **Órgão.** Tese de recurso repetitivo ou de IAC obriga todos os juízos (art. 927, III, do CPC); acórdão de Seção ou
   da Corte Especial sem tese uniformiza a jurisprudência (é onde se julgam os embargos de divergência,
   `EREsp`/`EAREsp`, que resolvem conflito entre Turmas); acórdão de Turma é a posição de 5 ministros e pode divergir
   da Turma irmã. O desempate da ordem padrão, o `ordem="hierarquia"` e o rótulo no fim da primeira linha (`★ fixa
   tese…`, `Corte Especial/Seção`, `Turma`) seguem essa escala. Divergência entre 1ª e 2ª Turmas (ou 3ª e 4ª, 5ª e
   6ª) é real até que a Seção a resolva: procure `classe="EREsp"` ou `classe="EAREsp"` sobre o assunto antes de
   afirmar qual é "a posição do STJ".
2. **Tempo.** A linha `Precedente:` diz se o acórdão é `ANTERIOR à tese: confira se foi superado` ou `posterior à
   tese`. Acórdão de Turma anterior ao repetitivo pode estar superado; cite a tese e, se citar o acórdão antigo, diga
   que é anterior. **Mas a linha só aparece quando o acórdão declara o tema:** `temas_numeros` está preenchido em
   **2.703 dos 117.814 acórdãos (2,29%)**, e só nos que fixaram a tese. Para os outros **97,7% o cruzamento é
   impossível** — não há campo de tema. A linha sai por `tema=N` ou por casamento do número do tema no texto da
   citação; **a ausência dela não atesta que o acórdão continua válido**. Para saber o que vale hoje, consulte
   `base="precedentes"` e `base="qualificados"`. (No STF é pior: nos acórdãos do STF não existe campo de tema
   nenhum.)
3. **Revisão e cancelamento.** Tema `Revisado` tem `entendimento_anterior` (a redação antiga) e `tese_firmada` (a
   atual); tema `Cancelado` não é precedente. A ficha marca ambos com `ATENÇÃO`. Controvérsia `Cancelada` não virou
   tema.
4. **STF.** Tema com `Acórdão Publicado - RE Pendente` ou com `tema de RG correlato no STF` pode ser revertido pelo
   Supremo. Verifique na skill `orbita-juridica:jurisprudencia-stf` (base `rg`, pelo número do tema) e informe as duas situações, com
   datas. Se o STF declarou não haver repercussão geral, a palavra final é do STJ; se o STF fixou tese de mérito em
   sentido diverso, ela prevalece (matéria constitucional).

**Acórdão não é norma.** A ementa e a tese dizem como o tribunal interpretou o texto; não o substituem. Para o texto
vigente de lei, decreto ou medida provisória federal, use `orbita-juridica:legislacao-federal-planalto`, que declara quando a norma
está revogada e por qual. Para a interpretação do fisco federal, `orbita-fiscal:solucoes-consulta-rfb`; para o contencioso
administrativo federal, `orbita-fiscal:jurisprudencia-carf`. Citar acórdão no lugar do dispositivo legal é erro de fonte, não de
ênfase.

Ao responder, siga a ordem: (a) tese vinculante vigente e sua data; (b) como Seções e Turmas a aplicam (acórdãos
posteriores); (c) decisões divergentes ou anteriores, identificadas como tal. Separe sempre o que o Tribunal decidiu
do que você conclui.

## O que esta base NÃO cobre — diga isso ao usuário

**Sem recorte de período.** Estão aqui os 877.099 espelhos (801.824 das Turmas) e os 355.063 acórdãos do DJ que não
têm espelho: o vazio de uma busca é do tribunal, não de recorte.

**Acórdão do DJ: sem data de julgamento.** O DJ não informa a data de julgamento. Aqui o filtro `ano` usa o ano da
publicação para esses acórdãos; na ordem por data (`ordem="recente"` ou `ordem="antiga"`) eles vão para o fim da
lista, depois dos que têm data. A ficha deles diz "publicado no DJ" e traz a data de publicação.

**A marca de cancelamento das súmulas é piso.** A ficha marca `ATENÇÃO: CANCELADA` nas **24 súmulas** cujo
cancelamento o PDF oficial declara **dentro do próprio enunciado** ("A Segunda Seção, na sessão de 11 de abril de
2018, ao apreciar o Projeto de Súmula n. 937, determinou o CANCELAMENTO da Súmula n. 469-STJ"): nºs 61, 68, 91, 94,
142, 152, 157, 174, 183, 217, 230, 256, 263, 276, 321, 343, 348, 366, 408, 418, 469, 470, 512, 603. O PDF não traz
"(CANCELADA)" ao lado do número — a deliberação vem por extenso, e é dela que a marca sai. O filtro `situacao` não
alcança essa marca nas súmulas: para listá-las, procure a palavra da deliberação
(`pesquisar_stj(base="sumulas", texto="cancelamento", max=30)` devolve as 24 marcadas, entre outras que só citam a
palavra) ou abra a súmula pelo número. Súmula
**sem** a marca pode ter sido cancelada sem que o PDF registre a deliberação no enunciado, e pode estar superada por
lei posterior sem cancelamento formal: antes de citar súmula antiga, confira no [SCON](https://scon.stj.jus.br).

**Espelhos e acórdãos do DJ.** Os espelhos são os acórdãos que a Secretaria de Jurisprudência trata (a mesma base da
pesquisa do site); os do DJ completam com os que ela não tratou, com a ementa extraída do texto. **As monocráticas
estão em `base="decisoes"` só com os metadados** (processo, registro, ministro, data, teor e desfecho-modelo): o texto
da decisão não está aqui, e por isso a busca por palavras nessa base não acha o assunto — filtre por `classe`,
`relator` e `ano` e leia a íntegra no DJe ou na consulta processual do STJ pelo registro. Monocrática não forma
precedente.

**Súmulas só até a nº 649 (abril de 2021).** A base `sumulas` vem do PDF oficial publicado pelo STJ, cuja edição
disponível para no nº 649; as súmulas editadas depois (650 em diante) não estão aqui — o sistema de súmulas do STJ
(SCON) fica atrás de verificação anti-robô. Para saber se um tema gerou súmula recente, veja `sumula_originada` no
precedente. Chamadas: `pesquisar_stj(base="sumulas", numero=435)`,
`pesquisar_stj(base="sumulas", texto="prescricao intercorrente", texto_inteiro=true)`.

**Inteiro teor sob demanda.** A busca é na ementa, na tese e no título; o inteiro teor (relatório, votos e certidão)
vem com `integral_stj(id="1467065")` — o `id` da ficha, também no acórdão do DJ (`dj343626463`). Na primeira leitura de
um acórdão o servidor baixa o PDF do STJ e extrai o texto (uns segundos); as seguintes vêm do banco. O inteiro teor
não entra na busca. Os acórdãos **anteriores a 2000** são PDFs digitalizados, sem texto: a resposta diz isso e traz o
link do PDF. Decisão monocrática não tem texto nesta base (só os metadados).

**Publicação com atraso, mitigada.** O STJ publica os espelhos com cerca de um mês de defasagem. Para cobrir o
intervalo — e as Turmas que a Secretaria não trata —, a base traz também os **acórdãos publicados no Diário da Justiça
que não têm espelho**, com ementa extraída do texto integral, relator, nº de registro, resultado e link do PDF, mas sem
órgão julgador e sem tese (o DJ não os informa) e ainda sem o tratamento da Secretaria de Jurisprudência. Na ficha
eles vêm marcados como "publicado no DJ". Nem todo acórdão recente já tem texto no DJ aberto (os arquivos do mês
corrente chegam incompletos e são completados depois).

## Atualização

A base é atualizada toda noite no servidor do Orbita, logo depois da coleta do STJ (espelhos, precedentes e DJ): o
acórdão publicado ontem aparece hoje, sem reinstalar nada.

## Armadilhas conhecidas

**O campo de tema nos espelhos é recente.** Só 2.645 dos 861 mil espelhos trazem o número do tema; `tema=N` acha
esses. Para o acórdão do leading case de temas antigos, use `registro` com o número que vem nos processos afetados.

**Órgãos sem acento nos registros antigos** (`TERCEIRA SECAO`). O filtro `orgao` já ignora acentos; ao agrupar
resultados por órgão, unifique as grafias.

**Relator para o acórdão.** Se o relator original foi vencido, `ministro_relator` traz quem redigiu o acórdão.

**Um processo, vários acórdãos** (REsp, AgInt, EDcl, EREsp). Confira `sigla_classe` e a data antes de citar: os
embargos podem ter alterado o resultado.

**S1, S2, S3 nos precedentes** são 1ª Seção (direito público, inclusive tributário e previdenciário), 2ª Seção
(privado) e 3ª Seção (penal); `CE` é a Corte Especial.

**O identificador da cauda não abre ficha.** As linhas da cauda e do `↻` trazem o `id` interno do espelho; esta
ferramenta não busca por esse id. Para abrir um deles, aumente `max` ou refaça a busca pela classe e número (ou pelo
registro) que a ficha mostra.

## LGPD

Ementas citam nomes de partes. Em texto que circule fora do escritório, pseudonimize pessoas físicas. Não compile
perfis de indivíduos a partir desta base.

## Base completa

A base do Orbita tem o acervo inteiro, sem recorte: 877.099 espelhos de acórdãos (1989–2026), 355.063 acórdãos do DJ
sem espelho, 2.364 precedentes, 5.550 processos afetados, 649 súmulas e 2.659.622 monocráticas do DJ (metadados), nos
números da carga de outubro de 2026; os de hoje, em `cobertura_stj()`.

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
decisão mais nova que casou e se ela está entre os resultados mostrados. Depois da lista, o bloco **"mais recente(s)
sobre o tema"**: os documentos mais novos melhor ranqueados que ficaram de fora. **A lista principal não é
reordenada** — nenhum documento sai dela, e por isso o anexo não custa nenhum resultado antigo. Leia o bloco como
complemento, não como continuação do ranqueamento. Medido nos dois acervos em que a pergunta tem alvo conhecido, o
alvo recente passou de 63% para 78% (consultas de MG) e de 76% para 85% (SEFAZ-SP), com o alvo antigo inalterado nos
dois.

Depois vem a **cauda** ("mais N candidatos que casaram"): só a data e o começo da ementa dos resultados seguintes.
`ordem="recente"` e `ordem="antiga"` ordenam a lista inteira por data (aí o anexo não sai, porque o pedido já é sobre
data).

## Precedentes qualificados com o voto (`base="qualificados"`)

Os acórdãos do STJ vinculados a tema repetitivo ou IAC, cada um com a tese firmada, o **voto vencedor** (a seção VOTO
do texto do DJ ou do PDF do SCON) e os avisos de vigência. A base `precedentes` é a lista dos temas; a `qualificados` é
a dos acórdãos de cada tema, com a fundamentação. Filtros nesta base: `tema`, `classe` e `numero` (o processo:
`classe="REsp", numero=1763462`), `situacao`, `relator`, `orgao`, `ano`, `ordem` (`relevancia`, `recente` ou
`antiga`) e `texto_inteiro=true` (o voto inteiro). `registro` não se aplica aqui. Não há filtro pelo tipo de acórdão:
o tipo (`repetitivo`, `IAC`, `afetação`) vem na primeira linha de cada ficha.

| Objetivo | Chamada |
|---|---|
| Os acórdãos de um tema, com o voto inteiro | `pesquisar_stj(base="qualificados", tema=1000, texto_inteiro=true)` |
| Por assunto | `pesquisar_stj(base="qualificados", texto='"prescricao intercorrente"')` |

São 2.814 acórdãos de 10/1995 a 08/2026 (1.599 de repetitivo, 1.194 de afetação, 21 de IAC), 1.301 com o voto.

- **A tese vale pelo tema, o voto vale pelo caso.** O campo `tese` é o enunciado oficial do tema; o voto embarcado é o
  do relator naquele processo. Quando a maioria seguiu outro voto, a tese é o que vincula — diga isso ao citar.
- **Confira a `situacao` do tema antes de citar**: 'Trânsito em Julgado' e 'Tese firmada' são definitivos; 'Afetado',
  'Acórdão publicado' e 'Aguardando julgamento' não. Acórdão de "afetação (repetitivo)" só delimita a questão; o
  mérito vem em outro acórdão do mesmo tema.
- **Leia os avisos** (`⚠`): embargos de declaração posteriores à tese, tema cancelado, revisado, sobrestado ou com RE
  pendente no STF, modulação de efeitos.
- **Voto vencedor, não inteiro teor.** O voto é a seção VOTO do texto (DJ ou PDF do SCON); votos vencidos, votos-vista,
  relatório e debates ficam no inteiro teor (`integral_stj`, com o id do acórdão na base `acordaos`). O campo `voto_de` diz de quem é o voto: o do relator;
  "votos que prevaleceram (relator vencido)" quando o relator ficou vencido (95 acórdãos — cite o voto que prevaleceu,
  não o do relator); "sem voto no texto" quando o texto não traz a seção VOTO.
- **Ordem de leitura**: tese → ementa → voto vencedor (`texto_inteiro=true`) → inteiro teor (`integral_stj`), quando precisar
  dos votos vencidos e dos debates.
- O número de tema aqui é o do STJ: o Tema 1217/STF é outro tema, na skill do STF — onde está também o controle
  concentrado (ADI, ADC, ADO e ADPF do Plenário de 2010 em diante). Para a aplicação dos precedentes pelos tribunais,
  as skills `jurisprudencia-tj*` e `jurisprudencia-trf*`.
- Os precedentes do STF (repercussão geral, controle concentrado) estão na skill `orbita-juridica:jurisprudencia-stf`, base
  `qualificados`.
