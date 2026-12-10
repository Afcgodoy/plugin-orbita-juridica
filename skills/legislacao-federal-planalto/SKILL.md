---
name: legislacao-federal-planalto
description: >-
  legislação federal do acervo oficial do Planalto: 75.405 normas de 1808 a 2026 — Constituição, emendas, leis
  complementares e ordinárias, MPs, decretos-leis, decretos, leis delegadas e resoluções — com espécie, número, data,
  ementa, SITUAÇÃO DE VIGÊNCIA, norma revogadora e o TEXTO INTEGRAL em vigor de TODAS, pesquisável e legível por
  artigo. Use SEMPRE que perguntarem se uma lei federal está em vigor, quando e por qual norma foi revogada, o que diz
  um artigo de lei federal, qual norma rege um tributo federal, em que lei ou decreto aparece um tema, ou citarem
  número de lei, decreto, MP, lei complementar ou emenda; também para reforma tributária (IBS, CBS, IS), CTN,
  prescrição e decadência, processo administrativo fiscal e execução fiscal. Responda A PARTIR DESTA BASE, não de
  memória: a vigência, a norma revogadora e o texto estão aqui.
---

# Legislação federal — acervo do Planalto

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_normas_planalto`, `texto_norma_planalto` e
`cobertura_planalto`). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o
Orbita em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso
foi negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

Duas camadas, que se completam:

| Camada | O que é | Como consultar | Quando usar |
|---|---|---|---|
| Catálogo + texto | **75.405 normas** (1808–2026), uma por norma, com espécie, número, ano, data, ementa, **situação de vigência**, norma revogadora e o texto integral em vigor | `pesquisar_normas_planalto` | "Essa lei existe? de quando é? ainda vale? quem a revogou? em que norma aparece este tema?" |
| Texto de uma norma | O texto de **qualquer** norma do catálogo: o artigo, os trechos com um termo ou o texto inteiro | `texto_norma_planalto` | "O que diz o artigo?" |

`cobertura_planalto()` diz o que a base contém hoje: normas por década, espécie e situação, quantas têm texto
compilado, redação superada ou revogação parcial, o núcleo tributário e a última carga.

## Camada 1 — a busca

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_normas_planalto(texto="execucao fiscal")` |
| Todas as normas com um número | `pesquisar_normas_planalto(numero="5172")` |
| Uma espécie, só as vigentes | `pesquisar_normas_planalto(especie="lei_complementar", situacao="vigente", max=20)` |
| O que já caiu sobre um tema | `pesquisar_normas_planalto(texto="cofins", situacao="revogada", max=10)` |
| Tema e espécie num período | `pesquisar_normas_planalto(texto="simples nacional", especie="lei_complementar", ano="2019-2026")` |
| As emendas constitucionais, das mais novas | `pesquisar_normas_planalto(especie="emenda_constitucional", ordem="recente", max=50)` |
| Um termo que só aparece no corpo | `pesquisar_normas_planalto(texto="cashback", amplo=true)` |

**Como a busca procura.** Todas as palavras de `texto` precisam estar no **catálogo** (título, ementa, número,
espécie). Quando isso devolve menos de três normas, a busca recua sozinha para a **ampla**, que passa a procurar
também no **texto integral**: valem as normas com **pelo menos uma** das palavras, descartadas as de ligação; as que
casaram com todas vêm **primeiro** e o resto sai por relevância, com a palavra mais rara pesando mais e o catálogo
pesando mais que o corpo. O campo `busca_ampla` da resposta diz quantas casaram com tudo (`estrito`) e quais palavras
entraram — **diga isso ao usuário**, senão a lista se leria como casamento exato. Com `estrito: 0`, nenhuma norma
casou com o pedido inteiro e a lista é só de casamentos parciais, que podem ser ruído (normas que só têm uma das
palavras); nesse caso refaça com o termo mais característico, por `numero` e `especie`, ou diga que o catálogo não
tem o tema com essas palavras. `estrito=true` desliga o recuo; `amplo=true` o força (é o que se usa para achar em que
norma um termo aparece **só no corpo**, quando o catálogo já tem três ou mais). Ele também não entra quando a consulta
traz **número** ou **frase curta entre aspas**: nesses casos o campo `explicacao` diz qual campo usar. Quando a norma
casou pelo corpo, o resultado traz `texto_trecho` (o trecho onde casou). Acentos são indiferentes. Não há exclusão de
termo: refine com mais palavras, com `especie` ou com `ano`.

Cada resultado traz `titulo` (`espécie número/ano · situação · data`), a `ementa`, o endereço oficial (`url`) e os
`avisos`. Quando a norma consta como revogada, vem `⚠ REVOGADA — não cite como direito vigente` **com o número da
norma revogadora** (`revogada_por`) e o endereço dela (`revogada_por_url`). Quando existe texto compilado (consolidado
com as alterações), o endereço vem em `url_compilado`. A `ressalva` repete os limites da marca de vigência.

Filtros: `especie` (`lei`, `lei_complementar`, `decreto`, `decreto_lei`, `medida_provisoria`,
`emenda_constitucional`, `constituicao`…), `situacao` (`vigente`, `revogada`), `numero` (exato), `ano` (`"2024"` ou
`"2020-2026"`), `ordem` (`antiga` ou `recente`), `max`. Para o texto integral de uma norma achada, passe o `url` dela a
`texto_norma_planalto`.

**O recente que não coube na lista vem à parte.** O ranqueamento é cego à data: `anexo_recentes` traz as normas mais
novas bem ranqueadas que ficaram de fora (marcadas `anexo_recente`), e `mais_recente` diz qual é a norma mais nova que
casou e se ela está na lista. **A lista principal não é reordenada** — leia o anexo como complemento. A `cauda` lista
só o título e o endereço dos resultados seguintes: para ver um deles, aumente `max` ou abra o texto pelo `url`. Normas
de texto idêntico (duas páginas do mesmo ato, como o original e o compilado) saem agrupadas, e o campo `agrupamento`
diz quantas.

## Camada 2 — o texto de uma norma

| Objetivo | Chamada |
|---|---|
| O dispositivo, pelo nome do núcleo | `texto_norma_planalto(ref="Lei-5172-1966-CTN", artigo="174")` |
| O dispositivo, por espécie e número | `texto_norma_planalto(especie="lei", numero="9430", artigo="74")` |
| As passagens com um termo | `texto_norma_planalto(ref="LC-214-2025-IBS-CBS-Imposto-Seletivo", trecho="cashback")` |
| Passagens numa norma grande, com limite | `texto_norma_planalto(especie="decreto", numero="9580", ano=2018, trecho="juros sobre o capital proprio", max_trechos=5)` |
| Pelo endereço que a busca devolveu | `texto_norma_planalto(url="https://www.planalto.gov.br/ccivil_03/leis/l5172.htm", artigo="174")` |
| Com a redação superada rotulada | `texto_norma_planalto(ref="Lei-5172-1966-CTN", artigo="174", superado=true)` |
| O texto inteiro de uma norma curta | `texto_norma_planalto(especie="lei_complementar", numero="236")` |

A resposta vem em `normas`: para cada norma, a ficha (`titulo_ficha`, `avisos`, `ementa`, `url`, `url_compilado`,
`ref_nucleo` quando é do núcleo, `caracteres`, `n_superados`, `versao`) e o texto pedido — `dispositivos` (com
`artigo`), `trechos` (com `trecho`) ou `texto` (sem os dois). **Espécie e número sem `ano` podem trazer mais de uma
norma** (há o Decreto 9.580 de 1942 e o de 2018): passe o `ano` ou confira o `titulo_ficha` antes de citar.

O texto é o **em vigor** na página do Planalto: o que ele publica tachado (a redação superada) fica fora, e o artigo
sai só com a redação atual. `superado=true` traz o texto com as versões anteriores rotuladas `[REDAÇÃO SUPERADA]`, o
que serve para aplicar a redação da época a um fato passado — **não cite linha com esse rótulo como atual**. `artigo`
aceita `"174"`, `"150"`, `"19-E"`; norma que altera outra transcreve artigos dela, e aí saem todas as ocorrências.
**Não peça o texto inteiro de norma grande** (o RIR tem 1,2 milhão de caracteres, a LC 214/2025 mais de 900 mil):
localize a passagem com `trecho` e leia o dispositivo com `artigo`; o `caracteres` da ficha diz o tamanho antes de
pedir o resto.

**O núcleo tributário** — 28 normas centrais — tem atalho pelo nome em `ref` (com ou sem o `.md`):

| Nome | Norma | Use para |
|---|---|---|
| `Constituicao-1988-compilada` | CF/1988 consolidada | Competência tributária, limitações ao poder de tributar, imunidades, art. 145 a 162 |
| `EC-132-2023-Reforma-Tributaria` | EC 132/2023 | Regra constitucional do IBS, da CBS e do Imposto Seletivo, e a transição |
| `LC-214-2025-IBS-CBS-Imposto-Seletivo` | LC 214/2025 | Instituição e regulamentação do IBS, da CBS e do IS |
| `Lei-5172-1966-CTN` | CTN | Obrigação, lançamento, prescrição, decadência, responsabilidade, crédito tributário |
| `LC-87-1996-ICMS-Kandir` | LC 87/1996 | Regra nacional do ICMS: incidência, base de cálculo, crédito, ST |
| `LC-116-2003-ISS` | LC 116/2003 | Lista de serviços, local da prestação, alíquotas do ISS |
| `LC-123-2006-Simples-Nacional` | LC 123/2006 | Simples Nacional, MEI, sublimites, exclusões |
| `LC-24-1975-Convenios-ICMS` | LC 24/1975 | Convênios do CONFAZ e a exigência de unanimidade |
| `LC-118-2005-Prescricao-Repeticao` | LC 118/2005 | Prazo de repetição do indébito e o art. 3º |
| `Lei-6830-1980-Execucao-Fiscal` | LEF | Execução fiscal, CDA, embargos, penhora, prescrição intercorrente |
| `Decreto-70235-1972-Processo-Administrativo-Fiscal` | PAF | Processo administrativo fiscal federal, impugnação, recursos |
| `Lei-9430-1996-IRPJ-Procedimento-Fiscal` | Lei 9.430/1996 | IRPJ, multas, compensação, consulta, arbitramento |
| `Lei-9249-1995-IRPJ-CSLL`, `Lei-7689-1988-CSLL` | IRPJ e CSLL | Base de cálculo, JCP, dedutibilidade |
| `Lei-9718-1998-PIS-Cofins-Cumulativo`, `Lei-10637-2002-PIS-Nao-Cumulativo`, `Lei-10833-2003-Cofins-Nao-Cumulativo`, `Lei-10865-2004-PIS-Cofins-Importacao` | PIS/Cofins | Regimes cumulativo e não cumulativo, insumos, importação |
| `Decreto-9580-2018-RIR` | RIR/2018 | Regulamento do Imposto de Renda |
| `Decreto-7212-2010-RIPI` | RIPI | Regulamento do IPI |
| `Decreto-6759-2009-Regulamento-Aduaneiro` | Regulamento Aduaneiro | Importação, exportação, regimes aduaneiros, perdimento |
| `Lei-4502-1964-IPI`, `Lei-9393-1996-ITR` | IPI e ITR | Leis instituidoras |
| `Lei-8212-1991-Custeio-Previdenciario` | Lei 8.212/1991 | Contribuições previdenciárias, salário de contribuição |
| `Lei-12973-2014-Lucros-no-Exterior-IFRS` | Lei 12.973/2014 | Convergência contábil, lucros no exterior |
| `Lei-14596-2023-Precos-de-Transferencia` | Lei 14.596/2023 | Preços de transferência no padrão OCDE |
| `Lei-13988-2020-Transacao-e-Voto-de-Qualidade`, `Lei-14689-2023-Voto-de-Qualidade` | Transação e desempate | Transação tributária e os regimes de desempate no CARF |

## Cronologia: a vigência é o cerne desta base

O catálogo traz **48.466 normas sem nota de revogação** e **26.939 marcadas como revogadas**, com o número da norma
revogadora. Ao responder:

1. **Diga a situação.** Nunca cite norma como aplicável sem conferir a situação e os `avisos`. Se veio `⚠ REVOGADA`,
   vá à norma revogadora antes de responder.
2. **A marca é piso, não teto.** "Sem nota de revogação" **não** é o mesmo que "em vigor". Cinco casos concretos:
   - **Medida provisória** perde eficácia por decurso de prazo se não convertida em lei, e o Planalto **não registra**
     essa perda. As 4.011 medidas provisórias do catálogo aparecem como vigentes; confira a conversão antes de citar
     qualquer uma.
   - **Revogação tácita** (norma posterior incompatível) não gera nota.
   - **Norma de vigência temporária** ("produz efeitos até") pode ter expirado sem nota.
   - **Revogação parcial.** A situação é da norma inteira. 2.344 normas sem nota de revogação têm dispositivos
     revogados no corpo — a CLT tem 814, o CTN 103, a Lei 8.212/1991 249, e o Decreto-lei 406/1968 perdeu os arts.
     8º, 10, 11 e 12 para a LC 116/2003. Quando existem, a ficha traz `⚠ REVOGAÇÃO PARCIAL` com a contagem
     (`revogacao_parcial`). Cite o artigo, não a norma: leia-o com `texto_norma_planalto(..., artigo=...)`.
   - **Vigência diferida ou escalonada.** Publicada não é o mesmo que em vigor. A LC 214/2025 e a EC 132/2023 saem
     "vigente" na data da publicação, e a maior parte dos seus efeitos começa depois, em degraus até 2033; o art. 8º-B
     da LC 116/2003 só opera de 2029 a 2032. A cláusula de vigência do dispositivo é que decide.
3. **Redação superada.** O Planalto publica tachadas, na mesma página, as versões anteriores de cada dispositivo (208
   trechos só no CTN; 32.580 normas têm algum). O texto desta base as deixa fora; com `superado=true` elas voltam
   rotuladas `[REDAÇÃO SUPERADA]`. **Não cite linha com esse rótulo** como direito atual.
4. **Prefira o texto compilado.** 413 normas têm versão consolidada; o endereço vem em `url_compilado`. O texto da
   página original pode mostrar a redação de origem, não a atual.
5. **Datar é obrigatório.** Ao aplicar norma a fato do passado, use a redação da época: o texto aqui é o de hoje (da
   coleta), e a alteração intermediária tem de ser conferida na norma modificadora ou com `superado=true`.

## Hierarquia: a ordem que a resposta deve refletir

Constituição → emenda constitucional → **lei complementar** → lei ordinária, medida provisória, lei delegada,
decreto-lei → **decreto** (regulamento) → portaria, resolução, instrução normativa → parecer e orientação.

O que essa ordem decide na prática, em matéria tributária:

- **Só lei complementar** pode fixar normas gerais de direito tributário (CF, art. 146), instituir empréstimo
  compulsório, IGF, contribuição residual e disciplinar o ICMS nacional. Decreto que crie obrigação nova é ilegal, não
  apenas irregular.
- **Decreto regulamenta, não institui.** RIR, RIPI e Regulamento Aduaneiro consolidam o que a lei já disse; ao
  citá-los, aponte também a lei de origem.
- **Convênio do CONFAZ** condiciona benefício de ICMS (LC 24/1975): sem ele o benefício estadual é inválido, ainda que
  previsto em lei estadual. O texto dos convênios está em `orbita-fiscal:legislacao-confaz`.
- **Medida provisória** não pode tratar de matéria reservada a lei complementar.

O catálogo permite ver a hierarquia direto: `especie="lei_complementar"`, `especie="emenda_constitucional"`,
`especie="decreto"`. Ao responder, diga em que nível está a regra.

## Especialidade: qual norma rege o quê

Antes de responder pela regra geral, ache a norma do caso:

| Tema | Norma que manda |
|---|---|
| Normas gerais, lançamento, prescrição, decadência, responsabilidade | CTN (Lei 5.172/1966) |
| ICMS | LC 87/1996 + convênios (LC 24/1975) + lei estadual |
| ISS | LC 116/2003 + lei municipal |
| IBS, CBS e Imposto Seletivo | EC 132/2023 + LC 214/2025 |
| Simples Nacional | LC 123/2006 |
| IRPJ e CSLL | Leis 9.249/1995, 9.430/1996, 12.973/2014 e RIR/2018 |
| PIS/Cofins | Leis 9.718/1998 (cumulativo), 10.637/2002 e 10.833/2003 (não cumulativo), 10.865/2004 (importação) |
| IPI | Lei 4.502/1964 e RIPI |
| Aduaneiro | Regulamento Aduaneiro (Decreto 6.759/2009) |
| Contribuições previdenciárias | Lei 8.212/1991 |
| ITR | Lei 9.393/1996 |
| Execução fiscal | Lei 6.830/1980 |
| Processo administrativo fiscal federal | Decreto 70.235/1972 |
| Transação e desempate no CARF | Leis 13.988/2020 e 14.689/2023 |
| Preços de transferência | Lei 14.596/2023 |

A regra específica afasta a geral: uma dúvida de PIS/Cofins não se responde pelo CTN, e uma dúvida de prazo não se
responde pela lei do tributo.

## Limites

- **Uma linha por norma.** O acervo bruto do Planalto tem 106.261 páginas, incluindo versões de impressão, anexos
  avulsos e a página compilada ao lado da original; a base tem uma linha por norma, com a maior versão de texto, e o
  endereço do compilado quando existe.
- **O texto é o da página na data da coleta**, não uma consolidação oficial: a página baixada não é baixada de novo
  quando a norma é alterada depois. Para norma alterada recentemente, confira o endereço oficial.
- **A situação vem do Planalto**, que é a fonte oficial, mas não é registro de vigência: ver **Cronologia**.
- **Não cobre** legislação estadual e municipal (use as skills de legislação estadual, como
  `orbita-fiscal:legislacao-tributaria-mineira`), atos infralegais da Receita (IN, portaria, ADI — em `orbita-fiscal:normas-receita-federal`) nem
  jurisprudência.
