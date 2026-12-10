---
name: jurisprudencia-tcu
description: >-
  jurisprudência do TCU (Tribunal de Contas da União): 166.078 acórdãos e decisões de 1991 a 2026, cada um com o
  SUMÁRIO indexado pelo próprio Tribunal, o colegiado (Plenário, Primeira e Segunda Câmara), o relator, o número do
  processo, a data da sessão e o link do inteiro teor, pesquisáveis por texto e por filtro. Use SEMPRE que perguntarem o
  que o TCU decidiu sobre um tema, pedirem acórdão ou precedente do controle externo, citarem número de acórdão ou de
  processo do TCU, ou tratarem de tomada de contas, licitação, contrato administrativo, convênio, débito e multa de
  gestor, responsabilidade, terceirização, renúncia de receita, benefício fiscal, desestatização, obra pública ou
  fiscalização federal. Responda A PARTIR DESTA BASE, citando tipo, número/ano, colegiado, relator e data. O sumário é
  resumo indexado, não ementa: o inteiro teor vem por link. Não vincula o Judiciário. Para a tese destilada use
  precedentes-tcu.
---

# Jurisprudência do TCU (Tribunal de Contas da União)

Base com **166.078 acórdãos e decisões de 02/1991 a 09/2026** do TCU, atualizada toda semana no servidor do Orbita.
Responda **a partir desta base**. Cite sempre tipo, número/ano, colegiado, relator e data da sessão — é o que permite
ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_contas`, `obter_contas` e `cobertura_contas`, sempre com
`base="tcu"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

## Como pesquisar

`pesquisar_contas(base="tcu", texto="sobrepreco obra rodovia")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_contas(base="tcu", texto="sobrepreco obra rodovia")` |
| Frase exata | `texto='"tomada de contas especial"'` |
| Excluir termo | `texto="terceirizacao", sem=["vigilancia"]` |
| Um período | `texto="pregao eletronico", ano="2026"` (ou `"2020-2026"`) |
| Um relator (trecho do nome) | `texto="responsabilidade parecerista", relator="ZYMLER"` |
| Um colegiado (Plenário, Primeira ou Segunda Câmara) | `texto="sobrepreco", colegiado="plenario"` |
| Os mais novos primeiro | `texto="sobrepreco", ordem="recente"` |
| Um acórdão por processo | `texto="convenio", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as decisões de um processo | `obter_contas(base="tcu", documento="604520085")` |
| Um documento pelo identificador | `obter_contas(base="tcu", documento="ACORDAO-COMPLETO-27713")` |
| O que a base cobre (anos, colegiados, filtros) | `cobertura_contas(base="tcu")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `licitacao` encontra `licitação`.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos,
a busca recua sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas
as de ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai por relevância,
com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo (`estrito`) e
quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true`
desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força, inclusive na ordem por data,
onde o recuo não entra sozinho. Ele também não entra quando a consulta traz **número de processo** ou **frase curta
entre aspas**. Medido em 10/09/2026 em 47 bases, com 120 perguntas de frase inteira por base (5.640 no total): a busca
estrita achava o documento certo entre os dez primeiros em 0% dos casos, e a ampla em 80% (nos três primeiros, 67%).

Filtros desta base: `relator`, `tipo`, `processo`, `situacao`, `colegiado`. Todos aceitam trecho, não precisam do
valor exato. `ano` recorta o período pela data da sessão (`"2025"` ou `"2020-2026"`).

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual a decisão
mais nova sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data.

**O documento recente que não coube na lista vem à parte.** O BM25 é cego à data: medido em 11/09/2026, quando a
resposta certa era **recente** ela ficava fora dos dez primeiros em 37% dos casos (o primeiro documento recente
costuma estar por volta da posição 16). Por isso a resposta traz `anexo_recentes`: os documentos mais novos bem
ranqueados que ficaram de fora, e `mais_recente` aponta a decisão mais nova sobre o tema quando ela não está na lista.
**A lista principal não é reordenada** — leia o anexo como complemento, não como continuação do ranqueamento. A
`cauda` lista só os títulos dos resultados seguintes: para ver um deles por inteiro, aumente `max` ou chame
`obter_contas` com o `identificador`. `agrupamento` avisa quando documentos de texto idêntico (processos distintos
julgados em bloco) foram reunidos; `um_por_processo=true` deixa um acórdão por processo, útil quando o mesmo caso
aparece várias vezes (mérito, embargos, recurso de reconsideração, pedido de reexame).

Cada resultado traz o `sumario` inteiro (os termos que casaram vêm marcados com `<em>`), além de `tipo`, `numero`,
`ano`, `colegiado`, `relator`, `processo`, `data_sessao`, `ata`, `situacao`, `url_inteiro_teor` e `url_pdf`. A
`ressalva` da resposta resume como citar — siga-a.

**Leia o `resultado` antes de citar.** É o desfecho lido do fim do sumário (provido, desprovido, parcialmente provido,
não conhecido, seguimento negado…), com a votação quando o sumário a declara. Ele existe porque em boa parte dos
sumários o desfecho fica longe do começo: confira-o para não invocar um acórdão contra o próprio argumento, e confirme
no inteiro teor quando for decisivo. Sem `resultado`, o sumário não declara desfecho reconhecível (tese,
determinação, recomendação, texto só temático).

## O que está na base

| | |
|---|---|
| Acórdãos e decisões na base | 166.078 |
| Período | 02/1991 a 09/2026 |
| Recorte | integral: todo acórdão e toda decisão com sumário publicado |
| Campo de data usado no filtro | `data_sessao` |
| Campo de texto pesquisado | `sumario` |

**O recorte é integral.** Estão aqui os acórdãos e decisões do TCU que têm sumário publicado, de 1991 a 2026 — não há
corte por matéria. O que não está são os 363.965 *acórdãos de relação*: decisão em lote (registro de aposentadoria,
pensão, admissão) que a fonte publica **sem texto algum** (sumário em 0,2% deles); para esses, só há ficha e link no
portal do TCU. Os números exatos do dia (e a última carga) vêm em `cobertura_contas(base="tcu")`.

## Cronologia: a data decide

Decisão de controle externo não se lê sem data. Ao citar qualquer documento desta base:

1. **Informe a data da sessão.** Um entendimento de 2012 pode ter sido superado por acórdão posterior do Plenário, por
   súmula ou pela lei nova (a Lei 14.133/2021 substituiu a 8.666/1993); a base guarda o que o Tribunal decidiu
   naquele dia, não o que vale hoje.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter vários acórdãos (o de mérito, embargos de declaração, recurso de reconsideração, pedido de
   reexame) — confira qual decidiu o mérito.
3. **Confira o entendimento firmado** em `orbita-juridica:precedentes-tcu` (a jurisprudência selecionada) e, se a matéria foi ao
   Judiciário, em `orbita-juridica:jurisprudencia-stf` (o STF revê decisão do TCU).

## Hierarquia: onde esta decisão pesa

- **O TCU não é tribunal judiciário.** Suas decisões vinculam a Administração federal e os gestores sob sua
  jurisdição, não o Poder Judiciário: acórdão do TCU não afasta lei nem substitui precedente judicial, e pode ser
  revisto pelo STF. Ao usar, diga que é controle externo.
- **Dentro do TCU manda o Plenário**, depois as Câmaras; a jurisprudência selecionada (skill `orbita-juridica:precedentes-tcu`) é o
  que o próprio Tribunal destaca como entendimento firmado.
- **Para matéria tributária**, o TCU decide sobre renúncia de receita, benefício fiscal e arrecadação — não sobre o
  lançamento contra o contribuinte. Para esse, as skills judiciais e as administrativas (CARF, TIT-SP, CCMG).
- `orbita-juridica:precedentes-tcu` traz os 17.836 enunciados de jurisprudência selecionada, com área, tema e subtema — comece por lá
  quando a pergunta for "qual o entendimento do TCU sobre X".

## Especialidade: a regra específica manda

Antes de responder pela regra geral, procure a regra do caso: a lei de licitações aplicável (14.133/2021 ou
8.666/1993, conforme a data do certame), a modalidade (pregão, concorrência, dispensa, inexigibilidade, adesão a ata),
o tipo de processo (tomada de contas especial, representação, denúncia, auditoria, consulta, prestação de contas), o
ente e a fonte do recurso (União, estado, município; convênio, transferência fundo a fundo) e o responsável (gestor,
parecerista, empresa contratada). Combine os termos do caso concreto em vez de buscar um só: `sobrepreco bdi obra`
acerta mais que `irregularidade`.

## Limites

- **Sumário, não inteiro teor.** O texto integral está no sistema do TCU; cada resultado traz `url_inteiro_teor` e o
  `url_pdf` quando a fonte publica.
- **⚠ 746 documentos (menos de 1%) não têm data na fonte:** a busca por palavra alcança todos; o `ano` alcança esses
  documentos pelo ano próprio do acórdão; na ordenação por data, vêm por último.
- **Acórdão de relação não está aqui** (363.965 documentos sem texto na fonte): a ausência de um processo nesta base
  não significa ausência de decisão.
- **Só o que o portal publica.** Decisão sem sumário publicado não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **LGPD:** os documentos citam nomes de gestores, responsáveis e interessados. Pseudonimize pessoas físicas em texto
  que circule fora do escritório.
