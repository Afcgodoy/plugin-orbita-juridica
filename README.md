# Orbita Jurídica

Pesquisa jurídica no Claude, com fonte: jurisprudência do STF e do STJ, a jurisprudência cível do TJMG por área (consumidor, bancário, família, empresarial, administrativo, saúde), o previdenciário do TRF6, o controle externo (TCU e TCE-MG) e a legislação federal do Planalto com situação de vigência. Os dados vêm do conector Orbita, com login e assinatura.

16 skills de pesquisa com fonte, que consultam as bases do Orbita pelo conector MCP `orbita`
(`https://api.orbitafiscal.com.br/mcp`). O plugin não traz dados nem chave: o acesso vem do login de cada
usuário no conector, e só assinantes ativos consultam as bases.

## Instalar no Claude Code

```
/plugin marketplace add Afcgodoy/plugin-orbita-juridica
/plugin install orbita-juridica@plugin-orbita-juridica
```

Na primeira consulta, conecte o Orbita (`/mcp` › orbita › autenticar) e entre com a sua conta.

Todos os direitos reservados.
