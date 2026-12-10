# Campos da base do STJ

O que cada ficha devolvida por `pesquisar_stj` traz, por base. Campos vazios não aparecem. Datas em `AAAA-MM-DD` nos
campos e `DD/MM/AAAA` nas fichas.

## Espelhos de acórdãos e acórdãos do DJ (`base="acordaos"`)

Os "espelhos" são os acórdãos que a Secretaria de Jurisprudência do STJ trata e indexa: é a mesma base que a pesquisa
de jurisprudência do site consulta. Estão aqui **todos**: Corte Especial, as três Seções e as seis Turmas, de 1989 em
diante. Completam a base os acórdãos publicados no Diário da Justiça que não têm espelho (2021 em diante), marcados
"publicado no DJ", com ementa extraída do texto e sem órgão nem tese.

| Campo | Conteúdo |
|---|---|
| `id` | identificador do espelho na base do STJ (aparece na ficha, na cauda e na linha `↻`) |
| `sigla_classe`, `numero_processo` | como o STJ cita: `REsp 1633613`, `AgInt no AREsp 1943027`, `EREsp 1234567` |
| `numero_registro` | nº de registro no STJ (`AAAA` + sequência, 12 dígitos); chave para o inteiro teor e para cruzar com os processos afetados (filtro `registro`) |
| `orgao_julgador` | `CORTE ESPECIAL`, `PRIMEIRA SEÇÃO`, `SEGUNDA SEÇÃO`, `TERCEIRA SEÇÃO`, `PRIMEIRA TURMA` … `SEXTA TURMA` (registros antigos podem vir sem acento: `TERCEIRA SECAO`) |
| `ministro_relator` | relator (ou relator para o acórdão, se o relator original foi vencido) |
| `data_decisao`, `data_publicacao` | sessão de julgamento e publicação (DJ/DJe/DJEN); os acórdãos do DJ não têm data de julgamento |
| `ementa` | ementa integral (a ficha mostra a passagem que casou; `texto_inteiro=true` traz a ementa inteira) |
| `tese_juridica` | tese firmada, quando o acórdão é de precedente qualificado |
| `temas_numeros` | números de tema repetitivo indicados no espelho (campo preenchido pelo STJ só nos acórdãos mais recentes) |

Inteiro teor: a ficha traz o link
`https://processo.stj.jus.br/SCON/GetInteiroTeorDoAcordao?num_registro=<registro>&dt_publicacao=<dd/mm/aaaa>`, que
devolve o PDF sem bloqueio (verificado em 04/09/2026, 10 de 10).

Competências: 1ª Seção (1ª e 2ª Turmas) direito público, inclusive tributário e previdenciário; 2ª Seção (3ª e 4ª
Turmas) direito privado; 3ª Seção (5ª e 6ª Turmas) direito penal; Corte Especial matérias comuns, embargos de
divergência entre Seções e casos de competência originária.

## Precedentes qualificados (`base="precedentes"`)

Um registro por precedente do Sistema de Gestão de Precedentes (NUGEP), com as colunas dos dados abertos.

| Campo | Conteúdo |
|---|---|
| `tipo_precedente` | `Tema` (recurso repetitivo), `Controvérsia` (fase anterior à afetação), `IAC` (incidente de assunção de competência), `SIRDR` (suspensão em IRDR), `PUIL` (pedido de uniformização de lei) — é o que o filtro `classe` escolhe nesta base |
| `numero_precedente` | número do tema/controvérsia/IAC — a numeração é própria de cada tipo |
| `situacao` | `Trânsito em Julgado`, `Acórdão Publicado`, `Acórdão Publicado - RE Pendente`, `Afetado`, `Em Julgamento`, `Sobrestado`, `Revisado`, `Cancelado`, `Vinculada a Tema` (controvérsia que virou tema)… |
| `orgao_julgador` | `CE`, `S1`, `S2`, `S3` |
| `data_primeira_afetacao`, `data_julgamento`, `data_publicacao_acordao` | marcos do rito |
| `questao_submetida_a_julgamento` | a controvérsia, como delimitada na afetação |
| `tese_firmada` | tese fixada (vazia enquanto pendente) |
| `informacoes_complementares` | suspensão nacional de processos, súmulas relacionadas, exceções |
| `anotacoes_nugepnac`, `delimitacao_julgado`, `entendimento_anterior` | notas do NUGEP, limites do julgado, tese revista |
| `referencia_legislativa`, `referencia_sumular`, `sumula_originada` | normas e súmulas envolvidas; súmula criada a partir do tema |
| `numero_repercussao_geral_stf`, `descricao_repercussao_geral` | tema de repercussão geral do STF correlato, quando houver |

## Processos afetados (`base="processos"`)

`tipo_precedente`, `numero_precedente`, `processo` (`REsp 1633613`), `numero_registro`, `ministro_relator`,
`leading_case` (marcado `LEADING CASE` na ficha), `data_afetacao`, `data_julgamento`, `data_publicacao_acordao`,
`processo_stf`, `situacao_processo_stf`, `tribunal_origem`, `origem_uf`, `desafetacao`.

Use o `numero_registro` para achar o espelho do leading case em `acordaos` (`pesquisar_stj(registro="<nº>")`), que
traz a ementa integral e o PDF.

## Súmulas (`base="sumulas"`)

Do PDF oficial "Súmulas do STJ" (nº 1 a 649): número, ramo, órgão, data, `enunciado`, fonte, legislação, precedentes e
observações. A marca `ATENÇÃO: CANCELADA` sai da deliberação de cancelamento escrita no próprio enunciado.

## Decisões monocráticas (`base="decisoes"`)

Só os metadados do DJ: processo, registro, ministro, data de publicação, teor ("Negando", "Concedendo", "Não
Conhecendo"…) e o desfecho-modelo. O texto da decisão não está na base: leia a íntegra no DJe ou na consulta
processual pelo registro.

## Precedentes qualificados com o voto (`base="qualificados"`)

Um acórdão por linha: tribunal, processo, tema (`Tema N/STJ`), tipo (`repetitivo`, `IAC`, `afetação`), órgão,
relator, data, situação do tema, `resultado`, `ementa`, `tese`, `voto_de` (de quem é o voto embarcado), o voto
vencedor (inteiro com `texto_inteiro=true`) e os avisos `⚠` de vigência.
