# Execução no grafo do TPE

A instância está em `src/graphs/predefinedGraphs.ts`. A, B, C e D formam K₄. X tem seis vizinhos, A, B, E, F, G e H. E, F, G e H são folhas. A e B têm grau quatro. C e D têm grau três. A configuração dispõe os vértices como na Figura 1 do [TPE](../academic/TPE.pdf).

| Método      | Trajetória observável                        | Resultado                            |
| ----------- | -------------------------------------------- | ------------------------------------ |
| Força bruta | Enumera 512 subconjuntos e visita A, B, C, D | 4, ótimo certificado                 |
| Guloso      | X → A → B                                    | 3, clique maximal                    |
| Busca local | {X, A, B} → {A, B, C} → {A, B, C, D}         | 4, coincide com o ótimo da instância |

No guloso, o primeiro conjunto de candidatos contém todos os vértices e X tem o maior grau. Após escolher X, A e B empatam com um vizinho no conjunto restante e A aparece antes na entrada. Escolher A deixa apenas B. Depois de escolher B, nenhum candidato pode ser incluído.

Na busca local, remover X e inserir C preserva a adjacência entre todos em {A, B, C}. D é o candidato adjacente a esses três vértices. A inserção completa a primeira melhoria estrita. A clique de quatro é máxima por enumeração e também por inspeção: qualquer clique contendo X tem até três membros, qualquer clique com folha tem até dois e só A, B, C e D sobram.

Os métodos, o pseudocódigo e seus invariantes estão no [README](../../README.md) e na [análise de complexidade](../complexity-analysis.md).

## Quando o desempate altera a cardinalidade

O X do TPE tem grau inicial maior que os demais. Para isolar o efeito da ordem em um **empate**, use estes dois JSONs em **Outros grafos**. Eles descrevem o mesmo grafo: um triângulo B–C–D ligado a A, que também tem duas folhas, E e F.

**A antes de B:**

```json
{
  "vertices": ["A", "B", "C", "D", "E", "F"],
  "edges": [
    ["A", "B"],
    ["A", "E"],
    ["A", "F"],
    ["B", "C"],
    ["B", "D"],
    ["C", "D"]
  ]
}
```

**B antes de A:**

```json
{
  "vertices": ["B", "A", "C", "D", "E", "F"],
  "edges": [
    ["A", "B"],
    ["A", "E"],
    ["A", "F"],
    ["B", "C"],
    ["B", "D"],
    ["C", "D"]
  ]
}
```

Em cada importação, execute o **Guloso** e abra **Ver etapas**. A e B empatam com grau 3 no conjunto inicial, e o primeiro da lista vence:

- **A primeiro:** os candidatos restantes são B, E e F, sem arestas entre si. B vem primeiro entre eles, e o guloso termina em {A, B}, tamanho 2.
- **B primeiro:** os candidatos restantes são A, C e D. Só C e D têm uma aresta entre si. O guloso escolhe C e depois D, chegando a {B, C, D}, tamanho 3.

Ambos os resultados são maximais, mas só o segundo é máximo. As seis arestas não mudaram: o desempate mudou a primeira escolha e, com ela, a cardinalidade da solução gulosa.
