# Como ler os CSVs do benchmark

- **[Amostras](../results/benchmark-samples.csv):** use `instance`, `algorithm` e `repetition` para localizar uma execução. Para comparar tempos, agrupe apenas linhas `completed` e use `elapsedMs`, não `generationMs`.
- **[Instâncias](../results/benchmark-instances.csv):** compare algoritmos pelo mesmo `instance`. Use `size` para cardinalidade e `optimum` para identificar quando há uma referência certificada. Por exemplo, em `n5-p0.2-s11`, a força bruta e o guloso retornaram tamanho 2, e o ótimo conhecido era 2. O guloso igualou a referência, mas não a certificou.
- **[Resumo](../results/benchmark-summary.csv):** `completed`, `skipped` e `interrupted` contam execuções; `instances`, `known` e `optimalMatches` contam grafos. Compare `optimalMatches` com `known`, não com `completed`. `density` é a densidade nominal; `effectiveDensity` descreve a densidade observada.

Célula vazia de qualidade não significa 0%. Qualidade e desvio só são definidos quando existe um ótimo conhecido e positivo. Consulte também a [metodologia completa](experimental-methodology.md).
