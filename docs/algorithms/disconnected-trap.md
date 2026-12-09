# Quando uma troca de vértice não basta

O [exemplo principal](example.md) mostra uma troca que melhora o resultado. Este grafo sintético mostra o limite oposto. Copie o JSON em **Outros grafos** para experimentar.

```json
{
  "vertices": [
    "X",
    "E",
    "F",
    "G",
    "H",
    "A",
    "B",
    "C",
    "D"
  ],
  "edges": [
    [
      "X",
      "E"
    ],
    [
      "X",
      "F"
    ],
    [
      "X",
      "G"
    ],
    [
      "X",
      "H"
    ],
    [
      "A",
      "B"
    ],
    [
      "A",
      "C"
    ],
    [
      "A",
      "D"
    ],
    [
      "B",
      "C"
    ],
    [
      "B",
      "D"
    ],
    [
      "C",
      "D"
    ]
  ]
}
```

O grafo tem dois componentes: a estrela centrada em X e o grupo totalmente conectado A–D. X tem grau 4, maior que o grau 3 dos vértices de A–D. Assim, seguindo a estratégia descrita no README, o guloso começa em X e só consegue incluir uma folha. O tamanho é 2.

Uma troca por vez não atravessa os componentes: manter X ou uma folha e inserir um vértice de A–D quebra a adjacência. Trocar uma folha por outra produz apenas um empate, que a busca local não aceita. Já A–D forma uma clique de tamanho 4, e nenhum componente contém uma clique maior. Esse é o ótimo por inspeção.
