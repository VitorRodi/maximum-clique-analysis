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
