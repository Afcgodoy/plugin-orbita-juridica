# Campos da base do STF

O que cada ficha devolvida por `pesquisar_stf` (e o documento de `integral_stf`) traz, por base. Campos vazios não
aparecem. Datas em `AAAA-MM-DD` nos documentos e `DD/MM/AAAA` nas fichas.

## Acórdãos (`base="acordaos"`)

Todos os acórdãos publicados pela API do STF, de 1892 em diante, de todos os órgãos.

| Campo | Conteúdo |
|---|---|
| `id` | identificador na base de jurisprudência do STF (ex.: `sjur478139`); é o que se passa a `integral_stf` |
| `titulo` | classe e número como o STF cita (ex.: `ADI 6688`, `RE 574706`, `ADI 5766 MC`) |
| `classe_sigla` | classe com o incidente: `ADI`, `ADI-MC`, `ADI-ED`, `ADI-AgR`, `RE-RG`, `ARE-AgR`… |
| `classe_base` | só a classe: `ADI`, `ADC`, `ADO`, `ADPF`, `RE`, `ARE`, `HC`, `MS`, `Rcl`… |
| `numero` | número do processo |
| `relator` | relator do processo; `relator_acordao` quando o redator do acórdão é outro (relator vencido) |
| `orgao_julgador` | `Tribunal Pleno`, `Primeira Turma`, `Segunda Turma` |
| `julgamento_data`, `publicacao_data` | julgamento e publicação no DJe |
| `ementa` | ementa integral (a ficha mostra a passagem que casou; `texto_inteiro=true` traz a ementa inteira) |
| `tese_texto`, `tese_tema_texto`, `rg_tema_numero`, `is_rg_merito` | quando o acórdão fixa tese de repercussão geral: texto da tese, "nº - título" do tema, número do tema e se é o acórdão de mérito (1) |
| `inteiro_teor_url` | PDF do acórdão no portal do STF |
| texto integral | o inteiro teor, quando a API do STF o publica (sobretudo de 2011 em diante): procurado com `integral=true`, lido com `integral_stf` |

Glossário de incidentes: `MC` medida cautelar · `MC-Ref` referendo de cautelar · `ED` embargos de declaração · `AgR`
agravo regimental · `QO` questão de ordem · `EDv` embargos de divergência · `RG` acórdão de repercussão geral
(admissibilidade) · `segundo`/`terceiro` = 2º/3º agravo ou embargos no mesmo processo.

## Temas de repercussão geral (`base="rg"`)

| Campo | Conteúdo |
|---|---|
| `tema` | número do tema |
| `titulo`, `descricao` | título e descrição da controvérsia constitucional |
| `assuntos` | assuntos da Tabela Processual Unificada |
| `leading_case`, `relator` | processo paradigma e relator |
| `ha_repercussao` | `Há repercussão geral`, `Há repercussão geral com reafirmação de Jurisprudência`, `Não há repercussão geral`, `Não há repercussão geral (questão infraconstitucional)` |
| `situacao`, `data_situacao`, `data_transito` | situação atual (`Trânsito em Julgado`, `Acórdão de mérito publicado`, `Acórdão de Repercussão Geral publicado`, `Suspensão Nacional`, `Em julgamento`, `Cancelado`…) e datas |
| `tese`, `data_tese` | tese fixada (integral) e data |
| `acordao`, `acordao_tipo`, `acordao_relator`, `acordao_julgamento`, `acordao_publicacao`, `ementa`, `inteiro_teor_url` | acórdão vinculado ao tema: `mérito`, `RG com tese fixada` (reafirmação de jurisprudência ou questão infraconstitucional) ou `RG admissibilidade (mérito pendente)`; ementa e PDF |
| `url_tema` | página do tema no portal |

Leia `situacao` antes de citar: tema com `Acórdão de Repercussão Geral publicado` ainda não tem mérito julgado; `Não há
repercussão geral` significa que o STF não vai decidir a questão (o acórdão de RG diz por quê) e a "tese" desses temas
é a declaração de ausência de repercussão.

## Súmulas (`base="sumulas"`)

`titulo` (`Súmula 473`, `Súmula vinculante 59`), `sumula_numero`, `is_vinculante` (1/0), `situacao_sumula`,
`julgamento_data` (aprovação), `publicacao_data`, `enunciado`, `legislacao_citada`, `observacao` (inclusive
cancelamentos e superações), `aprovacao_url`.

## Decisões monocráticas (`base="decisoes"`)

Decisões monocráticas de todas as classes (RE, ARE, HC, Rcl, MS, ADI, ADC, ADO, ADPF…): cautelares, negativas de
seguimento, despachos relevantes. Campos: `id`, `titulo`, `classe_base`, `numero`, `relator`, `julgamento_data`,
`publicacao_data`, `decisao_inicio` (primeiros 1.200 caracteres, o que a ficha mostra), `decisao_chars` (tamanho
total), `inteiro_teor_url` (PDF completo). O texto inteiro da decisão é procurado com `integral=true` e lido com
`integral_stf(id=...)`.

## Informativo STF (`base="informativos"`)

Resumos oficiais de julgamentos publicados no Informativo (1995 em diante), um por processo noticiado: `id`, `titulo`
(processo), `orgao_julgador`, `relator`, `julgamento_data`, `informativo` (número da edição), `ramo` (ex.:
`Tributário`), `materia` (ex.: `ICMS; Base de cálculo`), `titulo_noticia`, `resumo`, `texto` (a notícia completa, com
o resumo dos votos), `tese_texto`, `tese_tema_texto`, `rg_tema_numero` (quando o julgado fixou tese de RG),
`legislacao_citada`, `informativo_url`.

## Precedentes qualificados (`base="qualificados"`)

Um acórdão por linha: tribunal, processo, tema (`Tema N/STF`), tipo (`RG mérito`, `RG admissibilidade`, `controle
concentrado`), órgão, relator, data, situação do tema, `resultado`, `ementa`, `tese`, `voto_de` (de quem é o voto
embarcado e se o redator foi localizado), o voto vencedor (inteiro com `texto_inteiro=true`), `url_tema` e os avisos
`⚠` de vigência.
