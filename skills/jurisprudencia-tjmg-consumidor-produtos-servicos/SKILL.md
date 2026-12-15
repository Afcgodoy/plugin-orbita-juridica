---
name: jurisprudencia-tjmg-consumidor-produtos-servicos
description: "jurisprudência do TJMG em consumidor: produtos, imóveis, veículos e serviços — 88.049 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órgão, relator, classe, assunto, ano e desfecho. Use SEMPRE que perguntarem como o TJMG ou uma Câmara Cível mineira decide tema de consumidor: produtos, imóveis, veículos e serviços, pedirem acórdão, ementa, precedente ou jurisprudência de Minas Gerais nessa matéria, citarem número de acórdão do TJMG ou número CNJ, ou quiserem taxa de provimento, jurimetria, estatística de julgamento ou ranking de relator e câmara. Acione para: vício do produto, fato do produto, garantia, compra e venda de veículo, imóvel na planta, atraso na entrega. Acione mesmo sem a palavra “acórdão” ou “TJMG”: se a dúvida for como o Tribunal de Justiça de Minas Gerais decide algo nessa área, responda A PARTIR DESTA BASE, não de memória."
---

# Consumidor: produtos, imóveis, veículos e serviços — Jurisprudência Cível do TJMG

Base com **88.049 acórdãos** de consumidor: produtos, imóveis, veículos e serviços do 2º grau cível do Tribunal de Justiça de Minas Gerais, julgados entre
01/01/2020 e 01/12/2026, com **ementa integral**, voto vencido, câmara, relator e o resultado do julgamento. Fica na
base única do TJMG (as nove áreas), atualizada no servidor do Orbita a cada nova carga do tribunal (a coleta do TJMG é
manual, com CAPTCHA). Responda **a partir desta base**. Cite sempre número do acórdão, número CNJ, câmara, relator e
data de julgamento — é o que permite ao usuário localizar o original.

**Os dados vêm do conector Orbita** (ferramentas `pesquisar_tjmg`, `obter_acordao_tjmg`, `jurimetria_tjmg` e
`cobertura_tjmg`; em `pesquisar_tjmg` e `jurimetria_tjmg`, sempre com `area="consumidor-produtos-servicos"` — sem ela, a ferramenta usa o
tribunal inteiro). Se as ferramentas não estiverem disponíveis nesta conversa, peça ao usuário para conectar o Orbita
em **Configurações › Conectores › Orbita › Conectar** (entra com a conta do Orbita). Se responderem que o acesso foi
negado ou que a assinatura não está ativa, diga isso ao usuário — não responda de memória.

## Busca

`pesquisar_tjmg(area="consumidor-produtos-servicos", texto="vício do produto")`

Acentos são ignorados. Palavras soltas em `texto` são todas obrigatórias; o que vier **entre aspas** é frase exata.
Cada acórdão da resposta já vem com a ficha inteira: ementa integral, voto vencido, câmara, relator, datas, resultado
e o endereço do inteiro teor (`url_inteiro_teor`).

**Pergunta comprida não volta vazia.** Quando o casamento com **todas** as palavras devolve menos de três
acórdãos, a busca recua sozinha para a **ampla**: passam a valer os acórdãos com **pelo menos uma** das palavras,
descartadas as de ligação ("como", "decide", "tribunal"); os que casaram com todas vêm **primeiro** e o resto sai
por relevância, com a palavra mais rara pesando mais. Quando isso acontece, a resposta traz `notas` (quantos casaram
com tudo e quais palavras entraram) e cada acórdão vem marcado em `_casamento` (`parcial (busca ampla)`) e
`_busca_ampla_palavras` — **diga isso ao usuário**, senão a lista se leria como casamento exato. `estrito=true`
desliga o recuo, e é o que se usa para conferir se um termo existe mesmo na base; `amplo=true` o força, inclusive na
ordem por data, onde o recuo não entra sozinho. Ele também não entra quando a consulta traz **número de processo** ou
**frase curta entre aspas**. Medido em 10/09/2026 nas 47 bases do acervo, com 120 perguntas de frase inteira por base
(5.640 no total): a busca estrita achava o documento certo entre os dez primeiros em 0% dos casos, e a ampla em 80%
(nos três primeiros, 67%).

| Objetivo | Chamada |
|---|---|
| Busca livre | `pesquisar_tjmg(area="consumidor-produtos-servicos", texto="vício do produto")` |
| Frase exata | `texto='"boa-fé objetiva"'` |
| Só de uma câmara | `texto="fato do produto", orgao="1-5"` (códigos em `references/orgaos.md`) |
| Só provimentos | `texto="fato do produto", resultado="provimento"` |
| Com voto vencido | `texto="fato do produto", voto_vencido=true` |
| Por relator | `texto="fato do produto", relator="Vilas Boas"` |
| Por classe ou assunto CNJ | `classe="Agravo"`, `assunto="..."` (aceitam trecho) |
| Recorte de período | `texto="fato do produto", ano="2023-2026"` |
| Os mais novos primeiro | `ordem="recente"` (ou `"antiga"`) |
| Mais resultados | `max=30` (padrão 10) |
| Ficha e ementa integral de um acórdão | `obter_acordao_tjmg(acordao="1.0611.15.003885-3/002")` |
| Todas as decisões de um processo | `obter_acordao_tjmg(cnj="0038853-32.2015.8.13.0611")` |
| O que a base cobre (áreas, anos, última carga) | `cobertura_tjmg()` |

Sem `texto`, `pesquisar_tjmg` lista pelos filtros, os mais novos primeiro. `obter_acordao_tjmg` procura na base
inteira do TJMG: o campo `area` da ficha diz a que área o acórdão pertence.

## Jurimetria

```
jurimetria_tjmg(comando="taxa", area="consumidor-produtos-servicos", termo="fato do produto", por="camara")
jurimetria_tjmg(comando="serie", area="consumidor-produtos-servicos", termo="fato do produto")
jurimetria_tjmg(comando="perfil", area="consumidor-produtos-servicos", orgao="1-5", ano="2025")
```

`taxa` dá a taxa de provimento por câmara, relator, classe, ano ou assunto (`por="camara"`, `"relator"`, `"classe"`,
`"ano"`, `"assunto"`; `min` é o mínimo de acórdãos por grupo, padrão 30); `serie`, o volume e a taxa ano a ano;
`tempo`, os dias da chegada ao tribunal até o julgamento (`desde="ajuizamento"`, o padrão, ou `"distribuicao"`);
`perfil`, a composição de um recorte (classes, relatores, resultados). Os filtros são os da busca: `termo` (palavras
na ementa), `orgao`, `relator`, `classe`, `assunto`, `resultado`, `ano`. A resposta vem no campo `saida`, como tabela
de texto — mostre-a ou resuma-a, **sempre com a linha de cobertura**.

## O que esta skill NÃO cobre — diga isso ao usuário

**Só consumidor: produtos, imóveis, veículos e serviços.** Este é um recorte por área. Pergunta de outra matéria não
tem resposta aqui — avise, em vez de responder de memória. As demais áreas têm
skills próprias (as outras skills de jurisprudência do TJMG, uma por área, e a
`orbita-juridica:jurisprudencia-tjmg-residual`), e `pesquisar_tjmg` sem
`area` alcança o acervo cível inteiro do TJMG, de todas as áreas.

**Só o 2º grau cível.** Não há criminal, 1º grau, Turmas Recursais, decisões
monocráticas nem súmulas.

**Começa em 2020**, e **2026 é parcial** (até 01/12/2026).

**A classificação por área é derivada da ementa**, por regras validadas contra
60.179 ementas que o próprio TJMG rotulou. Ela erra: o consumidor (44% do acervo) está dividido em TRÊS skills por subtema, e esta é `orbita-juridica:jurisprudencia-tjmg-consumidor-produtos-servicos`: `orbita-juridica:jurisprudencia-tjmg-consumidor-bancario` (empréstimo, cartão, tarifas, consignado, cédula, financiamento, alienação fiduciária), `orbita-juridica:jurisprudencia-tjmg-consumidor-contratos-negativacao` (negativação indevida, cobrança, repetição de indébito, cláusula abusiva, dano moral do consumidor) e `orbita-juridica:jurisprudencia-tjmg-consumidor-produtos-servicos` (vício do produto, veículo, imóvel, transporte aéreo, telefonia, energia, água, plano de saúde). Se a matéria for de outra das três, vá a ela. As ementas de consumidor que só falam do recurso (100 mil embargos e agravos) estão no residual. 16% do acervo (210 mil acórdãos, sobretudo embargos de declaração e agravos internos cuja ementa só fala do recurso) não recebeu área e está em `orbita-juridica:jurisprudencia-tjmg-residual` — com a ementa (que ali quase sempre só fala do recurso) e o link do inteiro teor. Quando a busca vier vazia onde se esperava resultado, procure lá pelo número do acórdão, câmara ou relator.

**E é resultado do PROCESSO, não daquela decisão.** O rótulo (`dj_resultado`) é o
do **último** movimento de resultado da linha do tempo do processo, com a data
desse movimento (`dj_data_resultado`). Em processo de decisão única isso é o
desfecho dela. Em processo com **mais de uma** decisão — 214.860 processos, 19,9%
do acervo — todas as decisões herdam o mesmo rótulo, que é o da última: o acórdão
julgado em 2025 aparece com o resultado do julgamento de 2026. São 243.650
registros nessa situação, e em nenhum deles o campo, por si, distingue uma decisão
da outra. A ficha permite ver isso:

- `dj_post` preenchido -> o processo tem decisão **posterior** nesta base, nessa
  data (`dj_nd` diz quantas decisões há ao todo): o `dj_resultado` é o **último
  resultado do processo, não o desfecho desta sessão**. Use
  `obter_acordao_tjmg(cnj=...)` para ver todas as decisões do processo.
- `dj_data_resultado` a mais de um mês da `data_julgamento`, sem decisão
  posterior -> o registro está longe desta sessão; confira se é o desfecho dela.
- sem nenhuma dessas marcas -> o rótulo é da sessão que a ficha mostra.

`jurimetria_tjmg` conta por `dj_resultado`: as taxas são do **processo**, e um
processo com três decisões entra três vezes com o mesmo desfecho. Para taxa por
decisão não há campo — só o inteiro teor.

**O resultado é derivado, não lido.** Vem dos movimentos do DataJud/CNJ, não da
leitura do acórdão. Serve para agregação; para afirmar o resultado de **um**
acórdão, confira na ementa. Toda saída de `jurimetria_tjmg` informa a cobertura —
**ler a taxa sem olhar a cobertura é o erro mais fácil de cometer aqui.**
Os valores que **de fato ocorrem** são `nao_provimento`, `provimento`,
`provimento_parcial`, `prejudicado`, `nao_conhecimento`, `desistencia`,
`nao_homologacao` e `homologacao_transacao`; as três variantes de embargos
(`acolhimento_embargos` e companhia) existem no filtro e **não têm registro
nenhum** — filtrar por elas devolve zero, e isso não significa ausência de
embargos na base.

**Ementa, não inteiro teor.** Toda ficha traz `url_inteiro_teor`; o texto
completo está no TJMG nesse endereço, que responde **sem CAPTCHA e sem sessão**.

## Armadilhas conhecidas

**Câmara comum × Especializada.** A 4ª Câmara Cível caiu de 7.387 acórdãos em
2021 para 212 em 2024 — o acervo migrou para a 4ª Câmara Cível Especializada
(`21-4`). O mesmo vale para a 8ª, 16ª e 21ª. Ao comparar séries por câmara,
**some a comum com a especializada**.

**Um processo pode ter vários acórdãos**, e o mesmo número de acórdão pode ter
espelhos sucessivos. **Ao citar, confira a data** — o primeiro da lista pode ter
sido superado.

**Abril de 2020 é vazio em várias câmaras** (pandemia). **Janeiro é recesso.**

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

## LGPD

As ementas contêm nomes de partes. Em qualquer saída que circule fora do
escritório, pseudonimize pessoas físicas.
