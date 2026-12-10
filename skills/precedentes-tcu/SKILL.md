---
name: precedentes-tcu
description: >-
  jurisprudência selecionada do TCU: 17.836 enunciados de 1973 a 2026, incluindo as 230 súmulas, cada um com a ÁREA, o
  TEMA e o SUBTEMA atribuídos pelo próprio Tribunal, a indexação, o autor da tese e o acórdão de origem, pesquisáveis por
  texto e por filtro. É a destilação oficial do que o TCU decidiu: comece por aqui quando a pergunta for qual o
  entendimento do TCU sobre alguma coisa. Use SEMPRE que pedirem tese, enunciado, súmula ou orientação do TCU, ou
  tratarem de contas públicas, licitação, contrato administrativo, convênio, pessoal e aposentadoria sob registro,
  responsabilidade de gestor, débito, multa, renúncia de receita ou controle externo. Responda A PARTIR DESTA BASE,
  citando área, tema, o acórdão de origem e a data. O enunciado resume; o caso está em jurisprudencia-tcu.
---

# Jurisprudência selecionada do TCU (enunciados e súmulas)

Base com **17.836 enunciados de 12/1973 a 09/2026**, incluindo as 230 súmulas, atualizada toda semana no servidor do
Orbita. Responda **a partir desta base**. Cite sempre a área, o tema, o acórdão de origem e a data da sessão — é o que
permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_contas`, `obter_contas` e `cobertura_contas`, sempre com
`base="tcuteses"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

## Como pesquisar

`pesquisar_contas(base="tcuteses", texto="sobrepreco bdi obra")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_contas(base="tcuteses", texto="sobrepreco bdi obra")` |
| Frase exata | `texto='"tomada de contas especial"'` |
| Excluir termo | `texto="adesao ata", sem=["estatal"]` |
| Um período | `texto="pregao eletronico", ano="2026"` (ou `"2020-2026"`) |
| Uma área (trecho do valor) | `texto="credenciamento", assunto="licitacao"` (ou `texto="parecerista", assunto="responsabilidade"`) |
| Um tema ou subtema | `texto="parecer juridico", tema="parecer"` |
| Uma súmula pelo número | `pesquisar_contas(base="tcuteses", sumula="287")` |
| Os mais novos primeiro | `texto="sobrepreco", ordem="recente"` |
| Mais resultados | `max=30` (padrão 10) |
| Um enunciado pelo identificador | `obter_contas(base="tcuteses", documento="JURISPRUDENCIA-SELECIONADA-22830")` |
| O que a base cobre (anos, áreas, filtros) | `cobertura_contas(base="tcuteses")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `licitacao` encontra `licitação`.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos,
a busca recua sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas
as de ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai por relevância,
com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo (`estrito`) e
quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true`
desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força, inclusive na ordem por data,
onde o recuo não entra sozinho. Ele também não entra quando a consulta traz **número** ou **frase curta entre aspas**.
Medido em 10/09/2026 em 47 bases, com 120 perguntas de frase inteira por base (5.640 no total): a busca estrita achava
o documento certo entre os dez primeiros em 0% dos casos, e a ampla em 80% (nos três primeiros, 67%).

Filtros desta base: `assunto` (a área), `tema`, `subtema`, `colegiado`, `sumula`. Os quatro primeiros aceitam trecho;
`sumula` compara o valor inteiro (o número: `"287"`). `ano` recorta o período pela data da sessão (`"2025"` ou
`"2020-2026"`).

**Ordenação.** Com `texto` o padrão é **relevância** (BM25): vem primeiro o enunciado em que os termos pesam mais, não
o mais recente. `ordem="recente"` e `ordem="antiga"` ordenam por data — é o que se usa para responder "qual o
entendimento mais novo sobre isto". Numa consulta só de filtro, sem texto, o padrão é a data.

**O documento recente que não coube na lista vem à parte.** O BM25 é cego à data: medido em 11/09/2026, quando a
resposta certa era **recente** ela ficava fora dos dez primeiros em 37% dos casos. Por isso a resposta pode trazer
`anexo_recentes` (os enunciados mais novos bem ranqueados que ficaram de fora) e `mais_recente`. **A lista principal
não é reordenada** — leia o anexo como complemento, não como continuação do ranqueamento. A `cauda` lista só os
títulos dos resultados seguintes: para ver um deles por inteiro, aumente `max` ou chame `obter_contas` com o
`identificador`.

Cada resultado traz o `enunciado` inteiro, a `area`, o `tema`, o `subtema`, o `colegiado`, a `indexacao`, o
`autor_tese`, o `acordao` de origem, a `data_sessao`, o `numero_sumula` (quando é súmula) e a marca `paradigmatico`. A
`ressalva` da resposta resume como citar — siga-a.

## O que está na base

| | |
|---|---|
| Enunciados na base | 17.836 |
| Período | 12/1973 a 09/2026 |
| Recorte | integral: todos os enunciados publicados pelo Tribunal |
| Campo de data usado no filtro | `data_sessao` |
| Campo de texto pesquisado | `enunciado` |

**O recorte é integral:** os enunciados que o próprio TCU selecionou e classificou, de 1973 a 2026, incluindo as 230
súmulas. É a destilação oficial do que o Tribunal decidiu — não uma seleção nossa. A fonte publica o número da súmula
(230 enunciados) e a marca de enunciado paradigmático (1.079): eles vêm na ficha, e `sumula="287"` acha a súmula pelo
número.

## Cronologia: a data decide

Enunciado não se lê sem data. Ao citar qualquer um desta base:

1. **Informe a data da sessão que fixou o entendimento.** O TCU não marca, nesta base, o enunciado superado: um de
   2010 pode ter sido revisto por acórdão posterior do Plenário, por súmula ou pela lei nova (a Lei 14.133/2021
   substituiu a 8.666/1993).
2. **Desconfie do primeiro resultado.** Com texto a ordenação padrão é por relevância, não por data:
   `ordem="recente"` mostra o entendimento mais novo sobre o tema.
3. **Confira o acórdão de origem** (campo `acordao`) em `orbita-juridica:jurisprudencia-tcu` antes de citar, e, se a matéria foi ao
   Judiciário, `orbita-juridica:jurisprudencia-stf`.

## Hierarquia: onde este entendimento pesa

- **É o entendimento destilado pelo próprio TCU**, com o acórdão de origem indicado. Vincula a Administração federal,
  não o Judiciário.
- **Súmula pesa mais que enunciado comum**: quando o resultado traz `numero_sumula`, é posição sumulada do Tribunal.
- **O enunciado resume; o acórdão decide.** Antes de citar, confira o acórdão de origem na skill
  `orbita-juridica:jurisprudencia-tcu` ou pelo link do inteiro teor.
- `orbita-juridica:jurisprudencia-tcu` tem os 166.078 acórdãos e decisões com sumário, de 1991 a 2026.

## Especialidade: a regra específica manda

Antes de responder pela regra geral, procure a regra do caso: a lei de licitações aplicável (14.133/2021 ou
8.666/1993, conforme a data do certame), a modalidade (pregão, concorrência, dispensa, inexigibilidade, adesão a ata),
o tipo de processo (tomada de contas especial, representação, denúncia, auditoria, consulta, prestação de contas), o
ente e a fonte do recurso (União, estado, município; convênio, transferência fundo a fundo) e o responsável (gestor,
parecerista, empresa contratada). Combine os termos do caso concreto em vez de buscar um só: `sobrepreco bdi obra`
acerta mais que `irregularidade`.

## Limites

- **Enunciado, não acórdão.** Cada linha é a tese como o TCU a redigiu; o caso concreto, os fatos e o dispositivo
  estão no acórdão de origem (campo `acordao`).
- **Não há campo de vigência**: o TCU não publica, nesta base, se um enunciado foi superado. Enunciado antigo pode
  estar vencido — confira a data e procure o tema em `orbita-juridica:jurisprudencia-tcu`.
- **Só o que o TCU seleciona.** Entendimento que o Tribunal não destacou como jurisprudência selecionada não está
  aqui: procure o tema em `orbita-juridica:jurisprudencia-tcu`.
- **LGPD:** os documentos citam nomes de gestores, responsáveis e interessados. Pseudonimize pessoas físicas em texto
  que circule fora do escritório.
