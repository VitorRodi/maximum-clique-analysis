# Como ler os CSVs do benchmark

- **[Amostras](../results/benchmark-samples.csv):** use `instance`, `algorithm` e `repetition` para localizar uma execução. Para comparar tempos, agrupe apenas linhas `completed` e use `elapsedMs`, não `generationMs`.
- **[Instâncias](../results/benchmark-instances.csv):** compare algoritmos pelo mesmo `instance`. Use `size` para cardinalidade e `optimum` para identificar quando há uma referência certificada. Por exemplo, em `n5-p0.2-s11`, a força bruta e o guloso retornaram tamanho 2, e o ótimo conhecido era 2. O guloso igualou a referência, mas não a certificou.
- **[Resumo](../results/benchmark-summary.csv):** `completed`, `skipped` e `interrupted` contam execuções; `instances`, `known` e `optimalMatches` contam grafos. Compare `optimalMatches` com `known`, não com `completed`. `density` é a densidade nominal; `effectiveDensity` descreve a densidade observada.

Célula vazia de qualidade não significa 0%. Qualidade e desvio só são definidos quando existe um ótimo conhecido e positivo. Consulte também a [metodologia completa](experimental-methodology.md).

## Compare duas heurísticas sem misturar instâncias

No CSV por instância, filtre `algorithm` para `greedy` e `localSearch`. Coloque `instance` nas linhas e `algorithm` nas colunas de uma tabela dinâmica, usando `size` como valor. Há uma linha por par instância–algoritmo, então a soma dentro de cada célula é a própria cardinalidade. Calcule `localSearch - greedy` e filtre diferenças positivas. Separe o exemplo do TPE dos grafos aleatórios.

Na amostra aleatória publicada, o cruzamento retorna:

- `n100-p0.2-s71`: 4 → 5.
- `n100-p0.5-s53`: 9 → 10.
- `n100-p0.8-s37`: 20 → 21.

Nessas três instâncias, `optimum` está vazio. A diferença mede vértices ganhos em relação ao guloso, não uma redução comprovada no desvio em relação ao ótimo.

## Reproduza a mediana do resumo a partir das amostras

Em [amostras](../results/benchmark-samples.csv), filtre `n=5`,
`nominalDensity=0.2`, `algorithm=localSearch` e `status=completed`.
Reúna as 25 medições de `elapsedMs` (cinco repetições para cada uma das
cinco sementes). Ordenadas do menor ao maior, a 13ª vale **0,0254 ms**
com arredondamento, o mesmo `medianMs` da linha correspondente no
[resumo](../results/benchmark-summary.csv), onde a coluna se chama `density`.

Se você calcular a mediana dos cinco valores de `medianMs` do
[CSV por instância](../results/benchmark-instances.csv), obterá **0,0268 ms**.
As duas contas resumem coisas diferentes: o resumo usa as medições
individuais concluídas, não as medianas por grafo. Use os arquivos
publicados para reproduzir esses valores; uma nova execução mede novos tempos.
