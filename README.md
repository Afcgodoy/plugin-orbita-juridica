# Orbita Jurídica

Pesquisa jurídica no Claude, com fonte: jurisprudência do STF e do STJ, a jurisprudência cível do TJMG por área (consumidor, bancário, família, empresarial, administrativo, saúde), o previdenciário do TRF6, o controle externo (TCU e TCE-MG) e a legislação federal do Planalto com situação de vigência. Os dados vêm do conector Orbita, com login e assinatura.

**16 skills de pesquisa com fonte.** Cada uma ensina o Claude a consultar uma base do Orbita — e a ler,
citar e datar o que encontrou — pelo conector `orbita` (`https://api.orbitafiscal.com.br/mcp`). O plugin não traz os
dados nem chave de acesso: as bases ficam no servidor do Orbita, atualizadas toda semana (muitas, toda noite), e o
acesso vem do **login de cada usuário**. Só assinantes ativos consultam as bases.

## Assinatura

Planos e assinatura em **https://orbitafiscal.com.br**. A assinatura é por pessoa, pelo e-mail usado no login do Orbita.

## Instalar

**Claude Code**

```
/plugin marketplace add Afcgodoy/plugin-orbita-juridica
/plugin install orbita-juridica@plugin-orbita-juridica
```

**Claude.ai e Claude Desktop** — em *Configurações › Conectores*, adicione um conector personalizado com o endereço
`https://api.orbitafiscal.com.br/mcp` (o login é detectado sozinho; mantenha o cliente OAuth do Claude).

## Conectar e entrar

Na primeira consulta (ou em *Conectores › Orbita › Conectar*), o Claude abre a tela de login do Orbita: crie a conta
com o e-mail da sua assinatura e confirme o código enviado por e-mail. Sem assinatura ativa, o Claude recebe a
mensagem de acesso negado com o link para assinar.

## Skills incluídas

| Skill | O que consulta |
|---|---|
| `orbita-juridica:deliberacoes-tce-mg` | Deliberações do TCE-MG (Tribunal de Contas do Estado de Minas Gerais) publicadas no Diário Oficial de Contas: 47.803 acórdãos e pareceres de 2011 a 2026, cada um com a EMENTA integral, a natureza do processo, a procedência (o município o… |
| `orbita-juridica:jurisprudencia-stf` | Jurisprudência do STF (Supremo Tribunal Federal): TODOS os 371 mil acórdãos desde 1892 com ementa integral, tese, tema, relator, datas e link; os 1.487 temas de repercussão geral com tese, situação e vigência; as 799 súmulas (63 vinculan… |
| `orbita-juridica:jurisprudencia-stj` | Jurisprudência do STJ (Superior Tribunal de Justiça): TODOS os 877 mil espelhos de acórdão desde 1989 (Corte Especial, Seções e as seis Turmas inteiras) e 355 mil acórdãos do Diário da Justiça sem espelho, com ementa, relator, órgão, dat… |
| `orbita-juridica:jurisprudencia-tcu` | Jurisprudência do TCU (Tribunal de Contas da União): 166.078 acórdãos e decisões de 1991 a 2026, cada um com o SUMÁRIO indexado pelo próprio Tribunal, o colegiado (Plenário, Primeira e Segunda Câmara), o relator, o número do processo, a … |
| `orbita-juridica:jurisprudencia-tjmg-administrativo` | Jurisprudência do TJMG em administrativo — 171.565 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órgão, relator, classe, assunto, ano e… |
| `orbita-juridica:jurisprudencia-tjmg-civil-empresarial` | Jurisprudência do TJMG em civil, imobiliário e empresarial — 119.422 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órgão, relator, clas… |
| `orbita-juridica:jurisprudencia-tjmg-consumidor-bancario` | Jurisprudência do TJMG em consumidor: bancário — 186.280 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órgão, relator, classe, assunto,… |
| `orbita-juridica:jurisprudencia-tjmg-consumidor-contratos-negativacao` | Jurisprudência do TJMG em consumidor: contratos, cobrança e negativação — 223.593 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órgão, … |
| `orbita-juridica:jurisprudencia-tjmg-consumidor-produtos-servicos` | Jurisprudência do TJMG em consumidor: produtos, imóveis, veículos e serviços — 88.049 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órg… |
| `orbita-juridica:jurisprudencia-tjmg-familia-sucessoes` | Jurisprudência do TJMG em família e sucessões — 119.898 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órgão, relator, classe, assunto, … |
| `orbita-juridica:jurisprudencia-tjmg-residual` | Fecha a cobertura da jurisprudência cível do TJMG: 320.054 acórdãos de 2020 a novembro de 2026 que não receberam área do direito ou cuja ementa só fala do recurso — embargos de declaração e agravos internos —, com a ementa integral. Enco… |
| `orbita-juridica:jurisprudencia-tjmg-saude-previdencia` | Jurisprudência do TJMG em saúde e previdência — 42.588 acórdãos cíveis de 2020 a novembro de 2026, com ementa integral, voto vencido, relator, câmara e o RESULTADO do julgamento, pesquisáveis por texto, órgão, relator, classe, assunto, a… |
| `orbita-juridica:jurisprudencia-trf6-previdenciario` | Jurisprudência do TRF6 (Tribunal Regional Federal da 6ª Região) — previdenciário e assistencial: 120.080 decisões de 02/2024 a 09/2026, com ementa integral, classe, órgão, relator, datas e número do processo, pesquisáveis por texto e por… |
| `orbita-juridica:legislacao-federal-planalto` | Legislação federal do acervo oficial do Planalto: 75.405 normas de 1808 a 2026 — Constituição, emendas, leis complementares e ordinárias, MPs, decretos-leis, decretos, leis delegadas e resoluções — com espécie, número, data, ementa, SITU… |
| `orbita-juridica:precedentes-tce-mg` | Teses e súmulas do TCE-MG (Tribunal de Contas do Estado de Minas Gerais): 671 entendimentos fixados em consulta — 124 súmulas e 547 prejulgamentos de tese —, cada um com a VIGÊNCIA declarada pelo próprio Tribunal (vigente, revogada ou ef… |
| `orbita-juridica:precedentes-tcu` | Jurisprudência selecionada do TCU: 17.836 enunciados de 1973 a 2026, incluindo as 230 súmulas, cada um com a ÁREA, o TEMA e o SUBTEMA atribuídos pelo próprio Tribunal, a indexação, o autor da tese e o acórdão de origem, pesquisáveis por … |

## Limites

As respostas citam a fonte (número, órgão, data e link) e avisam quando ela não é oficial; decisões e consultas valem
para o caso e a norma da época. O Orbita é ferramenta de pesquisa e não substitui a análise de um profissional.

Versão 2.2.0. Todos os direitos reservados.
