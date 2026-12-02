# RPG_Kayo — Trabalho Prático 3 (T3): Caminhos Mínimos

Repositório do grupo para o Trabalho Prático 3 da disciplina de Resolução de Problemas com Grafos (orientador: Prof. Me. Ricardo Carubbi, UNIFOR). Esta é a entrega da classe **caminhos mínimos**. O problema atribuído é **Shortest Routes I**, do CSES Problem Set.

## Integrantes

- Rafael da Silva Leites
- Kayo Nicholas Gomes Alcântara
- Gustavo Viana

## Problema

[CSES 1671 — Shortest Routes I](https://cses.fi/problemset/task/1671/). Há `n` cidades e `m` voos. Cada voo vai de `a` para `b` com custo `c`. O objetivo é calcular o custo mínimo para ir da cidade 1 até cada uma das cidades `1..n`.

- **Entrada:** `n m`, seguido de `m` linhas `a b c`.
- **Saída:** `n` inteiros em uma linha, com a menor distância de 1 a cada cidade.
- **Restrições:** `1 ≤ n ≤ 10^5`, `1 ≤ m ≤ 2·10^5`, `1 ≤ c ≤ 10^9`. Todas as cidades são alcançáveis a partir da 1.

## Linguagem e execução

Python 3, sem dependências externas.

```bash
cd src
python main_submissao.py < ../dados/casos-de-teste.txt
```

Exemplo de entrada e saída:

```text
3 4
1 2 6
1 3 2
3 2 3
1 3 4
```

Saída esperada: `0 5 2`

A versão de desenvolvimento, que usa as classes de referência da disciplina, roda com `python main.py < ../dados/casos-de-teste.txt` e produz a mesma saída.

## Organização

```text
T3/
├── README.md
├── acompanhamento/
│   ├── marco-1.md
│   ├── marco-2.md
│   ├── marco-3.md
│   └── marco-4.md
├── apresentacao/
├── dados/
│   └── casos-de-teste.txt
├── evidencias/
│   └── accepted.png
├── src/
│   ├── main.py                   # usa as classes de referência
│   ├── edge_weighted_digraph.py  # referência
│   ├── directed_edge.py          # referência
│   ├── index_min_pq.py           # referência
│   ├── dijkstra_sp.py            # referência
│   └── main_submissao.py         # versão única, sem imports, submetida ao CSES
└── Problema_Shortest_Routes_I.pdf
```

Os nomes dos módulos de referência devem coincidir com os arquivos efetivamente copiados para `src/`.

## Acompanhamento

- [Marco 1 — Formulação](acompanhamento/marco-1.md): enunciado em linguagem própria, entrada, saída, restrições, modelo de grafo e instância pequena.
- [Marco 2 — Representação e validação](acompanhamento/marco-2.md): estrutura escolhida, representação da instância, validação da saída esperada e classificação preliminar.
- [Marco 3 — Escolha do algoritmo](acompanhamento/marco-3.md): justificativa do Dijkstra, condições de aplicabilidade, invariante e complexidade.
- [Marco 4 — Adaptação e integração](acompanhamento/marco-4.md): integração da referência, alterações, execução reproduzível e testes.

## Modelagem

- **Vértices:** as cidades `1..n`.
- **Arestas:** cada voo é uma aresta **dirigida** `a → b`, com peso `c`. Voos paralelos entre o mesmo par são permitidos.
- **Pesos:** custos inteiros positivos.
- **Objetivo:** caminhos mínimos de fonte única, a partir do vértice 1, até todos os demais.
- **Representação:** lista de adjacência, adequada a grafo esparso (`m ≤ 2·10^5`). A matriz de adjacência exigiria `n²` posições, inviável para `n = 10^5`.

## Algoritmo: Dijkstra

- **Condição de aplicabilidade:** todos os pesos são não negativos (aqui, positivos).
- **Operação central:** relaxamento de arestas. Se `dist[u] + w < dist[v]`, então `dist[v]` é atualizado.
- **Invariante:** ao retirar `u` da fila de prioridade com distância `d`, esse valor já é a distância mínima de 1 a `u`. Os pesos são positivos e todo vértice ainda não finalizado tem distância provisória maior ou igual a `d`.
- **Complexidade:** tempo `O((V + E) log V)` e memória `O(V + E)`.

## Implementação de referência e alterações

| Componente | Status | Justificativa |
|:---|:---:|:---|
| `EdgeWeightedDigraph`, `DirectedEdge`, `IndexMinPQ`, `DijkstraSP` | Reutilizados sem modificação em `main.py` | Implementação de referência da disciplina; `main.py` apenas lê a entrada e imprime `dist_to[1:]`. |
| `main_submissao.py` | Adaptação própria | O juiz aceita um único arquivo e a versão não pode ter `import`. O digrafo virou `adj` com pares `(destino, peso)`. A `IndexMinPQ` foi trocada por um heap binário próprio (`heap_push`, `heap_pop`) com exclusão preguiçosa, que descarta entradas obsoletas e dispensa `decrease_key`. A complexidade se mantém. |

Leitura da entrada com `open(0).read().split()` e saída com `print`, sem nenhum módulo importado. O Python tem inteiros de precisão arbitrária, então não há *overflow* com distâncias da ordem de `10^14`.

## Correção esperada

Para o exemplo acima, o caminho de 1 até 2 é `1 → 3 → 2`, com custo `2 + 3 = 5`, melhor que o voo direto de custo 6. A saída `0 5 2` foi conferida. Uma execução em instância com `n = 10^5` e `m = 2·10^5` (cadeia mais arestas aleatórias, pesos até `10^9`) rodou em cerca de 0,8 s localmente, com resultado idêntico ao de uma referência com `heapq`.

## Casos especiais

- Arestas paralelas: vale a de menor custo, pelo relaxamento.
- Autolaços (`a = b`): nunca melhoram uma distância, pois os pesos são positivos.
- Distâncias grandes: passam de `3·10^9`, mas são tratadas sem *overflow*.
- Vértice inalcançável: o enunciado garante que não ocorre; o código manteria um valor muito grande (`1 << 62`) nesse caso.
- `n = 1`: a saída é `0`.

## Evidência do `Accepted`

- **Plataforma:** CSES, problema 1671 (Shortest Routes I)
- **Submissor:** Kayo_gms
- **Linguagem:** Python 3 (PyPy3)
- **Data e hora:** 02/12/2026 04:14:36 (+0200)
- **Tempo de CPU:** no máximo 0,42 s entre os testes (limite: 1,00 s)
- **Casos aprovados:** 24 / 24
- **Veredito:** `ACCEPTED`

Captura de tela em [`evidencias/accepted.png`](evidencias/accepted.png).

## Referência

[CSES Problem Set — Shortest Routes I](https://cses.fi/problemset/task/1671/)

## Declaração de uso de inteligência artificial

Foi utilizada uma ferramenta de inteligência artificial como apoio à organização e revisão da documentação dos marcos, à tradução do enunciado e à elaboração da versão de submissão `main_submissao.py` e do Marco 4. A modelagem, as justificativas, os testes e as adaptações foram revisados, testados e compreendidos pelos integrantes do grupo.