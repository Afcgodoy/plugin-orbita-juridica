---
name: precedentes-tce-mg
description: >-
  teses e súmulas do TCE-MG (Tribunal de Contas do Estado de Minas Gerais): 671 entendimentos fixados em consulta — 124
  súmulas e 547 prejulgamentos de tese —, cada um com a VIGÊNCIA declarada pelo próprio Tribunal (vigente, revogada ou
  eficácia suspensa), a árvore de assunto (área, tema, subtema), o título e o texto integral do entendimento: a
  sistematização oficial do MapJuris. Use SEMPRE que perguntarem o que o TCE-MG já decidiu ou orientou, o que pode um
  município ou uma câmara municipal em Minas, ou tratarem de repasse de duodécimo, subsídio de agente político,
  concurso e contratação temporária, licitação e contrato, convênio, previdência municipal (RPPS), gasto com pessoal e
  limites da LRF, renúncia de receita, Cosip, ISSQN e receitas tributárias municipais, prestação de contas. Responda A
  PARTIR DESTA BASE, citando o título, a área/tema e a VIGÊNCIA. Tese revogada não se cita como vigente.
---

# Teses e súmulas do TCE-MG (MapJuris)

Base com **671 teses e súmulas** do TCE-MG (sem data: o MapJuris publica a vigência, não o dia da tese), atualizada
toda semana no servidor do Orbita, inclusive nas mudanças de vigência. Responda **a partir desta base**. Cite sempre o
título, a área/tema e a VIGÊNCIA — é o que permite ao usuário localizar o original e saber se ele ainda vale.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_contas`, `obter_contas` e `cobertura_contas`, sempre com
`base="tcemgteses"`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o
Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o
acesso foi negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

## Como pesquisar

`pesquisar_contas(base="tcemgteses", texto="duodecimo camara repasse")`

| Objetivo | Chamada |
|---|---|
| Busca livre (todas as palavras) | `pesquisar_contas(base="tcemgteses", texto="duodecimo camara repasse")` |
| Frase exata | `texto='"contratacao temporaria"'` |
| Excluir termo | `texto="subsidio", sem=["vereador"]` |
| Só as vigentes (ou só as revogadas) | `texto="subsidio", vigencia="VIGENTE"` (ou `"REVOGADA"`, `"EFICÁCIA SUSPENSA"`) |
| Uma área, tema ou subtema (trecho) | `texto="cosip", assunto="financas"` |
| Só súmulas (ou só teses) | `texto="subsidio", tipo="SUMULA"` (ou `tipo="TESE"`) |
| Mais resultados | `max=30` (padrão 10) |
| Um entendimento pelo identificador | `obter_contas(base="tcemgteses", documento="TCEMG-958")` |
| O que a base cobre (vigência, tipos, filtros) | `cobertura_contas(base="tcemgteses")` |

**Termos e frases:** palavras soltas em `texto` são todas obrigatórias (AND); o que vier **entre aspas** é frase
exata. Acentos e maiúsculas são indiferentes: `licitacao` encontra `licitação`.

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três documentos,
a busca recua sozinha para a **ampla**: passam a valer os documentos com **pelo menos uma** das palavras, descartadas
as de ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai por relevância,
com a palavra mais rara pesando mais. O campo `busca_ampla` da resposta diz quantos casaram com tudo (`estrito`) e
quais palavras entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true`
desliga o recuo (para conferir se um termo existe mesmo na base); `amplo=true` o força. Ele também não entra quando a
consulta traz **número** ou **frase curta entre aspas**. Medido em 10/09/2026 em 47 bases, com 120 perguntas de frase
inteira por base (5.640 no total): a busca estrita achava o documento certo entre os dez primeiros em 0% dos casos, e
a ampla em 80% (nos três primeiros, 67%).

Filtros desta base: `assunto`, `tipo`, `tema`, `subtema`, `vigencia`. Os quatro primeiros aceitam trecho; `vigencia`
compara o valor inteiro (VIGENTE, REVOGADA, EFICÁCIA SUSPENSA).

**Ordenação.** Com `texto` a ordem é por **relevância** (BM25): vem primeiro o entendimento em que os termos pesam
mais. Esta base não tem data: `ano` não se aplica, e `ordem="recente"`/`"antiga"` seguem a ordem da carga, não a da
tese.

A `cauda` lista só os títulos dos resultados seguintes: para ver um deles por inteiro, aumente `max` ou chame
`obter_contas` com o `identificador`. Cada resultado traz o `entendimento` inteiro, o `tipo` (tese ou súmula), a
`vigencia`, a `area`, o `tema`, o `subtema`, os `assuntos`, o `url` da consulta de origem e, quando a tese não está
vigente, os `avisos`. A `ressalva` da resposta resume como citar — siga-a.

## O que está na base

| | |
|---|---|
| Teses e súmulas na base | 671 |
| Recorte | integral: todo entendimento sistematizado pelo Tribunal |
| Campo de texto pesquisado | `entendimento` |

**O recorte é integral:** as teses e súmulas que o TCE-MG sistematizou no MapJuris, vigentes ou não. As revogadas
ficam na base de propósito — é preciso saber que existiram, e desde quando não valem.

## Vigência: o que o Tribunal declara decide

Esta base não tem data: o MapJuris publica a vigência de cada entendimento, não o dia em que foi fixado. Ao citar:

1. **Leia a vigência.** REVOGADA e EFICÁCIA SUSPENSA vêm com aviso no resultado (`avisos`); tese revogada não se cita
   como orientação vigente (`vigencia="VIGENTE"` filtra só as vigentes).
2. **Desconfie do primeiro resultado.** A ordem é por relevância (o entendimento em que os termos pesam mais vem
   primeiro).
3. **Confira o caso concreto** na consulta de origem (o `url`) e a aplicação recente em `orbita-juridica:deliberacoes-tce-mg`.

## Hierarquia: onde este entendimento pesa

- **Vale para a Administração municipal e estadual mineira**, não para o Judiciário: é controle externo. Tese do
  TCE-MG orienta prefeitura, câmara e autarquia; não decide litígio tributário do contribuinte.
- **Súmula pesa mais que tese**: quando `tipo` começa com SÚMULA, é posição sumulada.
- **A vigência manda.** Antes de citar, leia o campo: REVOGADA e EFICÁCIA SUSPENSA aparecem com aviso no resultado.
- `orbita-juridica:precedentes-tcu` traz os 17.836 enunciados do TCU (controle externo federal); `orbita-fiscal:legislacao-tributaria-mineira` e
  `orbita-fiscal:consultas-contribuinte-icms-mg` cobrem o lado tributário estadual.

## Especialidade: a regra específica manda

Antes de responder pela regra geral, procure a regra do caso: a lei de licitações aplicável (14.133/2021 ou
8.666/1993, conforme a data do certame), a modalidade (pregão, concorrência, dispensa, inexigibilidade, adesão a ata),
o tipo de processo (tomada de contas especial, representação, denúncia, auditoria, consulta, prestação de contas), o
ente e a fonte do recurso (União, estado, município; convênio, transferência fundo a fundo) e o responsável (gestor,
parecerista, empresa contratada). Combine os termos do caso concreto em vez de buscar um só: `subsidio vereador
reajuste` acerta mais que `remuneracao`.

## Limites

- **Entendimento, não acórdão.** Cada linha é a tese como o Tribunal a redigiu na sistematização; o caso concreto está
  na consulta de origem, que se alcança pelo `url` ou pela busca do TC Juris no portal do TCE-MG.
- **Não há data nesta base.** O MapJuris publica a vigência, não a data em que a tese foi fixada: por isso não há
  filtro por ano nem ordenação por data.
- **Só o que o MapJuris sistematiza.** Entendimento que o Tribunal não sistematizou não está aqui: procure o tema em
  `orbita-juridica:deliberacoes-tce-mg`.
- **LGPD:** os documentos citam nomes de gestores, responsáveis e interessados. Pseudonimize pessoas físicas em texto
  que circule fora do escritório.
