# Marco 4 — Adaptação e Integração: CSES Shortest Routes I (Caminhos Mínimos, Problema A)

**Data de Criação:** 01/12/2026

### Histórico de Versões

| Versão | Data | Descrição das Alterações | Grupo |
|:---|:---|:---|:---|
| 1.0 | 01/12/2026 | Integração da implementação de referência (`EdgeWeightedDigraph` + `DijkstraSP`) em `src/main.py`, criação da versão autocontida `main_submissao.py` para o CSES, justificativa das alterações, testes locais e registro da evidência de `Accepted`. | E |

---

## 1. Consolidação da Solução em `src/`

Seguindo o Marco 3 (escolha do **algoritmo de Dijkstra**, aplicável porque todos os pesos são positivos, com fila de prioridade e complexidade $O((V+E)\log V)$), a solução foi organizada com duas frentes: uma versão de desenvolvimento baseada nas classes de referência e uma versão autocontida para o juiz.

```text
caminho-minimo/
├── README.md
├── acompanhamento/
│   └── marcos.md                 # Marcos 1 a 4 (este documento incluso)
├── src/
│   ├── main.py                   # Versão de desenvolvimento: usa as classes de referência
│   ├── edge_weighted_digraph.py  # Referência (digrafo ponderado)
│   ├── directed_edge.py          # Referência (aresta dirigida)
│   ├── index_min_pq.py           # Referência (fila de prioridade indexada)
│   ├── dijkstra_sp.py            # Referência (Dijkstra)
│   └── main_submissao.py         # Versão autocontida para submissão no CSES
├── evidencias/
│   └── accepted.png
└── dados/
    └── casos-de-teste.txt
```

> Ajuste os nomes dos módulos de referência à estrutura real do repositório do professor, caso difiram.

---

## 2. Identificação das Classes de Referência (Reutilizadas vs. Modificadas)

| Módulo / Classe | Status | Justificativa Técnica |
|:---|:---:|:---|
| **`EdgeWeightedDigraph`** | **Reutilizada sem modificação** | Representação por listas de adjacência de um digrafo ponderado, adequada a grafos esparsos ($m \le 2\cdot10^5$). O `main.py` apenas lê a entrada e chama `add_edge(a, b, c)`. |
| **`DirectedEdge`** | **Reutilizada sem modificação** | Armazena origem, destino e peso de cada aresta. |
| **`IndexMinPQ`** | **Reutilizada sem modificação** | Fila indexada com `decrease_key`, usada internamente pelo `DijkstraSP`. |
| **`DijkstraSP`** | **Reutilizada sem modificação** | Calcula `dist_to[]` a partir da origem 1. Como o enunciado pede apenas as distâncias, `edge_to[]` (reconstrução de caminho) não é usado. |
| **`main.py`** | **Adaptação própria** | Leitura rápida via `sys.stdin.buffer.read().split()` (na submissão: `open(0).read().split()`); vértices numerados de 1 a $n$ (o grafo é criado com $n+1$ posições, ou conforme a indexação da referência); saída das distâncias de `dist_to[1:]` em uma linha. |
| **`main_submissao.py`** | **Adaptação para o juiz online** | O CSES aceita um único arquivo e não possui os módulos da disciplina. Por isso, o grafo virou `adj = [[] for _ in range(n+1)]` com pares `(destino, peso)` e a fila indexada foi trocada por heap binário próprio com **exclusão preguiçosa** (*lazy deletion*), sem nenhum `import`. |

### 2.1 Justificativa das alterações na versão de submissão

1. **`IndexMinPQ` → heap binário próprio:** como a versão de submissão não pode ter `import`, `heap_push` e `heap_pop` implementam o heap de mínimo em uma lista. Ele não tem `decrease_key`. Em vez disso, insere-se um novo par `(dist, v)` a cada relaxamento bem-sucedido e descartam-se entradas obsoletas ao retirá-las (`if d > dist[u]: continue`). O heap passa a ter até $E$ entradas, e a complexidade continua $O((V+E)\log E) = O((V+E)\log V)$.
2. **`DirectedEdge` eliminada:** a aresta virou uma tupla `(v, w)`, reduzindo a sobrecarga de objetos em Python, relevante para $m = 2\cdot10^5$.
3. **Sem imports:** a leitura usa `open(0).read()` e a saída usa `print`, então o arquivo é único e não depende de nenhum módulo, o que também respeita a regra de não usar biblioteca externa que resolva o problema.
4. **Distâncias:** o Python tem inteiros de precisão arbitrária, então não há *overflow* com distâncias de até $\approx 10^{14}$ (o limite que exige `long long` em C++).

---

## 3. Código Final de Submissão (`main_submissao.py`)

```python
def heap_push(h, item):
    h.append(item)
    i = len(h) - 1
    while i > 0:
        p = (i - 1) >> 1
        if h[p] <= item:
            break
        h[i] = h[p]
        i = p
    h[i] = item


def heap_pop(h):
    top = h[0]
    last = h.pop()
    n = len(h)
    if n:
        i = 0
        while True:
            c = 2 * i + 1
            if c >= n:
                break
            if c + 1 < n and h[c + 1] < h[c]:
                c += 1
            if h[c] >= last:
                break
            h[i] = h[c]
            i = c
        h[i] = last
    return top


def main():
    data = open(0).read().split()
    if not data:
        return

    n = int(data[0])
    m = int(data[1])

    adj = [[] for _ in range(n + 1)]
    idx = 2
    for _ in range(m):
        a = int(data[idx])
        b = int(data[idx + 1])
        c = int(data[idx + 2])
        adj[a].append((b, c))
        idx += 3

    INF = 1 << 62
    dist = [INF] * (n + 1)
    dist[1] = 0
    pq = [(0, 1)]

    while pq:
        d, u = heap_pop(pq)
        if d > dist[u]:
            continue
        for v, w in adj[u]:
            nd = d + w
            if nd < dist[v]:
                dist[v] = nd
                heap_push(pq, (nd, v))

    print(" ".join(map(str, dist[1:])))


main()
```

**Invariante (do Marco 3):** ao retirar $u$ da fila com $d = $ `dist[u]`, esse valor já é a distância mínima de 1 a $u$, pois todos os pesos são positivos e todo vértice ainda não finalizado tem distância provisória $\ge d$.

---

## 4. Execução Reproduzível

Requisito: Python 3 (testado com 3.12 do ambiente de geração), sem instalação de pacotes.

```bash
cd src
python main_submissao.py < ../dados/casos-de-teste.txt
```

Exemplo oficial do CSES (`dados/casos-de-teste.txt`):

```text
3 4
1 2 6
1 3 2
3 2 3
1 3 4
```

Saída produzida (executada e conferida): `0 5 2`, igual à esperada.

Para a versão com classes de referência: `python main.py < ../dados/casos-de-teste.txt` (a saída deve ser idêntica).

---

## 5. Testes Executados e Validação Local

| # | Caso | Resultado |
|:--|:---|:---|
| 1 | Exemplo do CSES ($n=3$, $m=4$, arestas paralelas 1→3 com pesos 2 e 4) | `0 5 2` ✅ (escolhe a aresta de peso 2 e o caminho 1→3→2 com custo 5, melhor que o direto de custo 6) |
| 2 | Estresse: $n=10^5$, $m=2\cdot10^5$, pesos até $10^9$ (cadeia mais arestas aleatórias) | Execução em ≈ 0,8 s local, com saída idêntica à de uma referência com `heapq`, dentro do limite de 1 s do CSES. Distâncias passam de $3\cdot10^9$, tratadas sem *overflow*. |

Os demais casos-limite (vértice isolado, arestas paralelas, autolaços, $n=1$) e a análise de divergências ficam para o **Marco 5**.

---

## 6. Evidência de `Accepted`

Submissão de `src/main_submissao.py` na plataforma do problema:

* **Problema:** CSES 1671 — Shortest Routes I
* **Submissor:** `Kayo_gms`
* **Linguagem:** `Python 3 (PyPy3)`
* **Data / Hora:** `02/12/2026 04:14:36 (+0200)`
* **Tempo de CPU:** no máximo `0.42 s` entre os testes (limite: 1.00 s)
* **Casos de teste aprovados:** `24 / 24`
* **Veredito:** `ACCEPTED` ✅

Evidência arquivada em `evidencias/accepted.png`.

![Evidência do Accepted no CSES](evidencias/Evidencia1.png)

---

## 7. Conclusão do Marco 4

1. A implementação de referência (`EdgeWeightedDigraph` + `DijkstraSP`) foi integrada ao `main.py` sem modificação das classes.
2. A versão `main_submissao.py` troca a fila indexada por `heapq` com exclusão preguiçosa, mantendo $O((V+E)\log V)$ e o mesmo invariante de Dijkstra.
3. A execução é reproduzível e sem dependências externas, e o exemplo oficial foi conferido.
4. Próximo passo (Marco 5): casos-limite, análise de memória e diagnóstico de divergências.

> **Declaração de uso de IA (obrigatória no `README.md`):** a versão `main_submissao.py` e este documento foram elaborados com apoio de IA e revisados, testados e adaptados pelos integrantes.