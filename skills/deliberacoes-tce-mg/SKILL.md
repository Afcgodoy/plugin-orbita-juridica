---
name: deliberacoes-tce-mg
description: >-
  deliberações do TCE-MG (Tribunal de Contas do Estado de Minas Gerais) publicadas no Diário Oficial de Contas: 47.803
  acórdãos e pareceres de 2011 a 2026, cada um com a EMENTA integral, a natureza do processo, a procedência (o município
  ou órgão fiscalizado), o relator, o número do processo, a data da sessão e o link da edição do diário. Use SEMPRE que
  perguntarem como o TCE-MG decidiu um caso, pedirem acórdão, parecer prévio ou precedente do controle externo mineiro,
  citarem número de processo do Tribunal, ou tratarem de prestação de contas de prefeitura e câmara, parecer prévio,
  denúncia e representação, tomada de contas especial, licitação e contrato municipal, aposentadoria e pensão sob
  registro, gasto com pessoal, LRF, ou fiscalização de município mineiro. Responda A PARTIR DESTA BASE, citando
  natureza, processo, relator e data. Não vincula o Judiciário: é controle externo. Para a tese sistematizada use
  precedentes-tce-mg.
---

# Deliberações do TCE-MG (Tribunal de Contas do Estado de Minas Gerais)

Base com **47.803 deliberações de 02/2011 a 10/2026** publicadas no Diário Oficial de Contas, atualizada toda semana
no servidor do Orbita. Responda **a partir desta base**. Cite sempre natureza, número do processo, relator e data — é
o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_contas`, `obter_contas` e `cobertura_contas`, sempre com
`base="tcemg"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita em
**Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

## Como pesquisar

`pesquisar_contas(base="tcemg", texto="parecer previo aprovacao contas")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_contas(base="tcemg", texto="parecer previo aprovacao contas")` |
| Frase exata | `texto='"tomada de contas especial"'` |
| Excluir termo | `texto="licitacao", sem=["pregao"]` |
| Um período | `texto="duodecimo", ano="2026"` (ou `"2020-2026"`) |
| Uma natureza (trecho do valor) | `texto="licitacao", natureza="DENÚNCIA"` |
| Um município ou órgão | `pesquisar_contas(base="tcemg", procedencia="Belo Horizonte")` |
| Os mais novos primeiro | `texto="prestacao contas", ordem="recente"` |
| Uma deliberação por processo | `texto="nepotismo", um_por_processo=true` |
| Mais resultados | `max=30` (padrão 10) |
| Todas as deliberações de um processo | `obter_contas(base="tcemg", documento="1167038")` |
| Uma deliberação pelo identificador | `obter_contas(base="tcemg", documento="DOC-20241001-001")` |
| O que a base cobre (anos, naturezas, filtros) | `cobertura_contas(base="tcemg")` |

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

Filtros desta base: `relator`, `processo`, `natureza`, `procedencia` (o município ou órgão), `interessado`. Todos
aceitam trecho, não precisam do valor exato. Filtro somado a texto restringe muito: se voltar vazio, tente o filtro
sozinho ou o texto sozinho. `ano` recorta o período pela data de **publicação** no diário (`"2025"` ou
`"2020-2026"`).

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o documento em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual a decisão
mais nova sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data.

**O documento recente que não coube na lista vem à parte.** O BM25 é cego à data: medido em 11/09/2026, quando a
resposta certa era **recente** ela ficava fora dos dez primeiros em 37% dos casos (o primeiro documento recente
costuma estar por volta da posição 16). Por isso a resposta traz `anexo_recentes`: os documentos mais novos bem
ranqueados que ficaram de fora, e `mais_recente` aponta a deliberação mais nova sobre o tema quando ela não está na
lista. **A lista principal não é reordenada** — leia o anexo como complemento, não como continuação do ranqueamento.
A `cauda` lista só os títulos dos resultados seguintes: para ver um deles por inteiro, aumente `max` ou chame
`obter_contas` com o `identificador`. `agrupamento` avisa quando documentos de texto idêntico (processos distintos
julgados em bloco) foram reunidos; `um_por_processo=true` deixa uma deliberação por processo, útil quando o mesmo caso
aparece várias vezes (mérito, recurso ordinário, embargos, pedido de rescisão).

Cada resultado traz a `ementa` inteira e o `texto` da deliberação publicado no diário, além de `natureza`, `processo`,
`relator`, `data_publicacao`, `data_sessao` e o `url` da edição; o `titulo` resume natureza, procedência, processo,
relator e sessão. A `ressalva` da resposta resume como citar — siga-a.

**Leia o `resultado` antes de citar.** É o desfecho lido do fim da ementa (provido, desprovido, parcialmente provido,
não conhecido, procedente, rejeitados…), com a votação quando a ementa a declara. Ele existe porque em metade das
ementas o desfecho fica longe do começo: confira-o para não invocar uma deliberação contra o próprio argumento, e
confirme no texto integral quando for decisivo. Sem `resultado`, a ementa não declara desfecho reconhecível (tema sem
julgamento, diligência, ementa só temática). Quando ele termina em **`(pela texto)`**, a ementa não declarou o
desfecho e ele foi lido do texto da deliberação publicado no diário.

## O que está na base

| | |
|---|---|
| Deliberações na base | 47.803 |
| Período | 02/2011 a 10/2026 |
| Recorte | integral: toda deliberação publicada com ementa |
| Campo de data usado no filtro | `data_publicacao` |
| Campos de texto pesquisados | `ementa` (pesa mais) e `texto` |

**O recorte é integral dentro do que o diário ementa.** São as deliberações publicadas com EMENTA entre 2011 e 2026 —
não há corte por matéria. Ficaram fora 92.204 blocos sem ementa: despachos, intimações, pautas e atos
administrativos, que o diário publica sem ementar. Os números exatos do dia (e a última carga) vêm em
`cobertura_contas(base="tcemg")`.

## Cronologia: a data decide

Decisão de controle externo não se lê sem data. Ao citar qualquer documento desta base:

1. **Informe a data.** A desta base é a da publicação no Diário Oficial de Contas (o `ano` e a ordenação usam ela); a
   da sessão vem na ficha (`data_sessao`) quando o diário a publica. Diga qual das duas está citando. Um entendimento
   antigo pode ter sido superado por tese ou súmula posterior (`orbita-juridica:precedentes-tce-mg`) ou pela lei nova.
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data; e um mesmo
   processo pode ter várias deliberações (a de mérito, recurso ordinário, embargos, pedido de rescisão).
3. **Confira a tese sistematizada e a vigência** em `orbita-juridica:precedentes-tce-mg` antes de afirmar que a posição do Tribunal é
   a atual.

## Hierarquia: onde esta decisão pesa

- **É controle externo, não Judiciário.** A deliberação vincula o gestor e a Administração municipal e estadual
  mineira; não decide litígio tributário do contribuinte nem afasta lei.
- **Parecer prévio não é julgamento de contas**: nas contas de prefeito, o Tribunal emite parecer e quem julga é a
  Câmara Municipal (art. 31 da CR/88). Diga qual dos dois está citando.
- **Dentro do Tribunal**, o Pleno decide o que as Câmaras não decidem em definitivo; a tese sistematizada está em
  `orbita-juridica:precedentes-tce-mg`, com a vigência declarada.
- `orbita-juridica:precedentes-tce-mg` traz as 671 teses e súmulas sistematizadas, com vigência; `orbita-juridica:precedentes-tcu` e
  `orbita-juridica:jurisprudencia-tcu` cobrem o controle externo federal.

## Especialidade: a regra específica manda

Antes de responder pela regra geral, procure a regra do caso: a lei de licitações aplicável (14.133/2021 ou
8.666/1993, conforme a data do certame), a modalidade (pregão, concorrência, dispensa, inexigibilidade, adesão a ata),
o tipo de processo (tomada de contas especial, representação, denúncia, auditoria, consulta, prestação de contas), o
ente e a fonte do recurso (União, estado, município; convênio, transferência fundo a fundo) e o responsável (gestor,
parecerista, empresa contratada). Combine os termos do caso concreto em vez de buscar um só: `subsidio vereador
reajuste` acerta mais que `remuneracao`.

## Limites

- **O `texto` da deliberação publicado no diário está em todos os documentos, de 02/2011 a 10/2026.** A busca varre os
  dois campos (a ementa pesa mais no ranking); quando o termo casa só no `texto`, é nele que está a passagem. O acórdão
  completo está na edição do diário, cujo link vem no `url`.
- **Ementa do diário, não inteiro teor.** O acórdão completo está na edição publicada; cada resultado traz o link do
  PDF do dia.
- **Sem ementa não entrou** (92.204 blocos): despacho, intimação e pauta não estão aqui, e a ausência de um processo
  nesta base não significa ausência de decisão.
- **Relator em 49% e data de sessão em 65%**: o diário nem sempre publica esses campos no bloco da ementa. Campo vazio
  é silêncio da fonte, não erro da coleta.
- **Só o que o portal publica.** Decisão sem ementa publicada não está aqui, e a ausência de resultado não prova
  ausência de julgado.
- **LGPD:** os documentos citam nomes de gestores, responsáveis e interessados. Pseudonimize pessoas físicas em texto
  que circule fora do escritório.
