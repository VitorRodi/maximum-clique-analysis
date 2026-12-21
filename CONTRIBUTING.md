# Contribuindo para o MaxClique

Use uma branch separada e descreva qual comportamento mudou. Para correções nos algoritmos, inclua um grafo pequeno em que o resultado possa ser verificado manualmente. Informe se o resultado é apenas válido, maximal ou certificado como máximo.

## Verificação local

```bash
npm ci
npm run test
npm run lint
npm run format:check
npm run build
```

O build já inclui a checagem de tipos. Para mudanças no laboratório, abra `npm run dev`, execute o exemplo padrão e confira o resultado e as etapas afetadas. Para mudanças exclusivamente em documentação, confira os comandos e os links relativos; não é necessário regenerar os resultados.

O comando `npm run benchmark` reescreve arquivos em `results/`. Rode-o separadamente e compare os dados apenas quando a alteração afetar o protocolo ou as medições. Veja a [metodologia](docs/experimental-methodology.md).

## Formatação sem alterar arquivos fora do escopo

Depois de `npm ci`, confira apenas o arquivo que você editou. Por exemplo:

```bash
npm exec -- prettier --check README.md
```

Esse comando não reescreve arquivos. Se precisar formatar, substitua
`--check` por `--write` e mantenha o caminho explícito. Evite
`npm run format` numa revisão pequena: ele formata todos os arquivos
não ignorados no repositório. `npm run format:check` verifica esse
conjunto sem escrever. A [CI](.github/workflows/ci.yml) roda tipos,
lint, testes e build, mas não roda a checagem de formatação.
