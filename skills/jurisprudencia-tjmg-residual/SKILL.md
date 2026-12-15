---
name: jurisprudencia-tjmg-residual
description: "fecha a cobertura da jurisprudência cível do TJMG: 320.054 acórdãos de 2020 a novembro de 2026 que não receberam área do direito ou cuja ementa só fala do recurso — embargos de declaração e agravos internos —, com a ementa integral. Encontra por palavra na ementa e no assunto, por câmara, relator, classe, assunto CNJ, ano, resultado e número de acórdão ou CNJ, e faz jurimetria desses recortes. Use quando a busca nas skills de área do TJMG vier vazia, quando um número de acórdão do TJMG não for achado nelas, ou para perguntas por metadado (quantos agravos internos a 5ª Câmara julgou em 2025). Para matéria definida, a skill da área responde melhor."
---

# Residual — Jurisprudência Cível do TJMG

**320.054 acórdãos** do 2º grau cível do TJMG, em duas fatias: os que **não
receberam área do direito** — o que sobra depois de classificar o acervo por três
sinais (marcador do próprio tribunal, assunto CNJ do DataJud e regras sobre a
ementa), mais a herança pelo processo — e **101.453 acórdãos de consumidor cuja
ementa só fala do recurso** (embargos de declaração, agravos), sem matéria.

Esta skill fecha a cobertura: com ela, **todo acórdão do acervo é alcançável por
alguma skill**. Os dados ficam na base única do TJMG (as nove áreas), atualizada no
servidor do Orbita a cada nova carga do tribunal (a coleta do TJMG é manual, com
CAPTCHA).

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_tjmg`, `obter_acordao_tjmg`, `jurimetria_tjmg` e
`cobertura_tjmg`; em `pesquisar_tjmg` e `jurimetria_tjmg`, sempre com `area="residual"` — sem ela, a ferramenta usa o
tribunal inteiro). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

## O que ela tem, e o que não tem

Cada acórdão traz número, CNJ, classe, relator, câmara, datas, assunto CNJ,
resultado, a URL do inteiro teor e **a ementa integral**.

Na prática:

- ✅ **encontra** por palavra na ementa e no assunto, por câmara, relator, classe,
  ano, resultado e número
- ✅ **leva ao texto completo** — toda ficha traz `url_inteiro_teor`, e a URL
  aponta para o PDF no TJMG, que responde **sem CAPTCHA e sem sessão**
- ⚠️ **a ementa costuma falar só do recurso** ("omissão, contradição,
  obscuridade") — o mérito está em outro acórdão do mesmo processo

Quando o usuário precisar do teor, abra o link. Não suponha o conteúdo a partir
da classe ou do assunto.

## Antes de usar esta skill, considere as irmãs

Se a pergunta tem matéria definida, a skill da área responde melhor — a ementa
dela fala da matéria, e a destes acórdãos, quase sempre, só do recurso:

| Se a pergunta for sobre | Use |
|---|---|
| tributos, execução fiscal, ICMS, ISS, IPTU | `orbita-fiscal:jurisprudencia-tjmg-tributario` |
| improbidade, licitação, servidor, Estado | `orbita-juridica:jurisprudencia-tjmg-administrativo` |
| empréstimo, cartão, tarifas, consignado, alienação fiduciária | `orbita-juridica:jurisprudencia-tjmg-consumidor-bancario` |
| negativação, cobrança indevida, cláusula abusiva, dano moral do consumidor | `orbita-juridica:jurisprudencia-tjmg-consumidor-contratos-negativacao` |
| vício do produto, veículo, imóvel, voo, telefonia, energia, plano de saúde | `orbita-juridica:jurisprudencia-tjmg-consumidor-produtos-servicos` |
| divórcio, guarda, alimentos, herança | `orbita-juridica:jurisprudencia-tjmg-familia-sucessoes` |
| dano moral, usucapião, locação, empresarial | `orbita-juridica:jurisprudencia-tjmg-civil-empresarial` |
| plano de saúde, medicamento, benefício | `orbita-juridica:jurisprudencia-tjmg-saude-previdencia` |

Esta residual serve quando a busca nas outras vier vazia, quando o número do
acórdão não for encontrado nelas, ou quando a pergunta for por metadado —
"quantos agravos internos a 5ª Câmara julgou em 2025".

## Por que estes acórdãos ficaram sem área

Não é falha aleatória: são majoritariamente **recursos acessórios**. A ementa de
um Embargos de Declaração fala do recurso — "omissão, contradição, obscuridade,
inexistência" — e não da matéria discutida. O mesmo vale para o Agravo Interno.
Sem assunto no DataJud e sem irmão classificado no mesmo processo, não há sinal
de onde tirar a área. O assunto CNJ não resolve: medido em 09/09/2026, só 136
dos 210 mil ganhariam área única por ele.

São **23% do acervo**, e a maioria tem um acórdão irmão que a skill da área
correspondente já guarda: se o usuário procura o mérito, ele provavelmente está
lá, sob outro número — `obter_acordao_tjmg(cnj=...)` traz todas as decisões do
processo, de qualquer área.

## Chamadas

| Objetivo | Chamada |
|---|---|
| Recorte por câmara e ano | `pesquisar_tjmg(area="residual", orgao="1-5", ano="2025")` |
| Por classe e assunto CNJ | `pesquisar_tjmg(area="residual", assunto="Embargos", classe="Agravo")` |
| Por palavra | `pesquisar_tjmg(area="residual", texto="fornecimento medicamento oncologico")` |
| Por relator ou resultado | `relator="..."`, `resultado="nao_provimento"` |
| Os mais novos primeiro / mais resultados | `ordem="recente"`, `max=30` (padrão 10) |
| Um acórdão pelo número | `obter_acordao_tjmg(acordao="1.0000.19.066667-7/002")` |
| Todas as decisões de um processo | `obter_acordao_tjmg(cnj="0005941-66.2019.8.13.0473")` |
| Composição de um recorte | `jurimetria_tjmg(comando="perfil", area="residual", orgao="1-5", ano="2025")` |
| Volume e taxa ano a ano | `jurimetria_tjmg(comando="serie", area="residual", classe="Agravo Interno", orgao="1-5")` |
| O que a base cobre | `cobertura_tjmg()` |

Os códigos de câmara (`orgao`) estão em `references/orgaos.md`. Sem `texto`,
`pesquisar_tjmg` lista pelos filtros, os mais novos primeiro. `jurimetria_tjmg`
tem ainda `taxa` (taxa de provimento por `por="camara"`, `"relator"`, `"classe"`,
`"ano"` ou `"assunto"`; `min` é o mínimo por grupo, padrão 30) e `tempo` (dias da
chegada ao tribunal até o julgamento; `desde="ajuizamento"` ou `"distribuicao"`),
com os mesmos filtros (`termo`, `orgao`, `relator`, `classe`, `assunto`,
`resultado`, `ano`); a resposta vem no campo `saida`, como tabela de texto, com a
linha de cobertura.

**Busca por palavra alcança a ementa e o assunto do DataJud**:
`texto="fornecimento medicamento oncologico"` acha os acórdãos com essas palavras
na ementa ou no assunto. Como a ementa destes acórdãos costuma falar só do
recurso, a busca serve para achar o **tipo** de caso, não o argumento: quando a
pergunta é pelo que o tribunal decidiu, a skill da área é que responde. Quando o
casamento com todas as palavras devolve menos de três acórdãos, a busca recua
sozinha para a **ampla** (pelo menos uma das palavras, por relevância, quem casou
com todas primeiro) e diz isso em `notas` e na marca `_casamento` de cada acórdão
— diga isso ao usuário; `estrito=true` desliga e `amplo=true` força. O recuo
também não entra quando a consulta traz **número de processo** ou **frase curta
entre aspas**. Para o resto, os filtros: câmara, ano, classe, relator, resultado,
assunto, número do acórdão e CNJ.

## O que vale para todas as skills desta família

**Só o 2º grau cível**, de 01/01/2020 a 01/12/2026 (2026 parcial). Não há
criminal, 1º grau, Turmas Recursais, monocráticas nem súmulas.

**O resultado é derivado**, dos movimentos do DataJud, não da leitura do
acórdão — e é resultado do **processo**, não daquela decisão: em processo com
mais de uma decisão o rótulo é o da última, e a ficha marca isso. Serve para
agregação; para afirmar o resultado de um acórdão, confira
no inteiro teor.

**O que "resultado do processo" quer dizer.** O rótulo (`dj_resultado`) é o do
**último** movimento de resultado da linha do tempo do processo, com a data desse
movimento (`dj_data_resultado`). Em processo de decisão única é o desfecho dela.
Em processo com **mais de uma** decisão — 214.860 processos, 19,9% do acervo —
todas herdam o rótulo da última: o acórdão julgado em 2025 aparece com o
resultado do julgamento de 2026. São 243.650 registros nessa situação. A ficha
permite ver isso:

- `dj_post` preenchido -> o processo tem decisão **posterior** nesta base, nessa
  data (`dj_nd` diz quantas decisões há ao todo): o `dj_resultado` é o último
  resultado do processo, **não o desfecho desta sessão**. Use
  `obter_acordao_tjmg(cnj=...)` para ver todas.
- `dj_data_resultado` a mais de um mês da `data_julgamento`, sem decisão
  posterior -> confira se é o desfecho desta sessão.
- sem nenhuma dessas marcas -> o rótulo é da sessão que a ficha mostra.

`jurimetria_tjmg` conta por `dj_resultado`: as taxas são do **processo**, e um
processo com três decisões entra três vezes com o mesmo desfecho.

**As ementas contêm nomes de partes.** Pseudonimize pessoas físicas em qualquer
saída que circule fora do escritório.

## O recente que não coube na lista

O ranqueamento por relevância (BM25) é **cego à data**, e isso tem preço medido: em 11/09/2026, com perguntas
geradas do próprio acervo e documento certo conhecido, quando a resposta certa era **recente** ela ficava fora
dos dez primeiros em 37% dos casos — o primeiro documento recente costuma estar por volta da **posição 16**.

Por isso a resposta traz, além de `resultados`, o bloco `anexo_recentes`: os documentos mais novos melhor
ranqueados que ficaram de fora, cada um marcado com `_anexo_recente`. **A lista principal não é reordenada** —
nenhum documento sai dela, e por isso o anexo não custa nenhum resultado antigo; leia o anexo como complemento,
não como continuação do ranqueamento. Medido nos dois acervos em que a pergunta tem alvo conhecido, o alvo recente
passou de 63% para 78% (consultas de MG) e de 76% para 85% (SEFAZ-SP), com o alvo antigo inalterado nos dois.

`sem_anexo=true` omite o bloco. `ordem="recente"` e `ordem="antiga"` ordenam a lista inteira por data (aí o anexo
não sai, porque o pedido já é sobre data).
