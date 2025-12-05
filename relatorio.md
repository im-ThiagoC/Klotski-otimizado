# Relatório do Solucionador Klotski Ultra-Otimizado v5.0

Este relatório analisa o código do solucionador Klotski implementado em `klotski.c`, detalhando as principais lógicas e funções. O algoritmo resolve puzzles de deslizamento de peças (Klotski) usando Busca em Largura (BFS) otimizada com várias técnicas avançadas para maximizar a velocidade.

---

## Visão Geral das Lógicas Implementadas

O solucionador implementa as seguintes lógicas principais:

1. **Hash Zobrist para Estados**  
    Geração de hashes únicos e incrementais para estados do tabuleiro.

2. **HashMap com Open Addressing**  
    Estrutura de dados para armazenar estados visitados.

3. **Fila Circular para BFS**  
    Gerenciamento eficiente da fila de exploração.

4. **Memory Pool**  
    Alocação prévia de memória para nós da busca.

5. **Detecção e Cache de Peças**  
    Identificação e armazenamento de peças do tabuleiro.

6. **Movimento de Peças com Hash Incremental**  
    Movimentação otimizada com atualização de hash.

7. **Canonização de Estados**  
    Normalização de estados equivalentes para reduzir espaço de busca.

8. **Verificação de Solução**  
    Comparação com estado objetivo.

9. **Geração de Sucessores BFS**  
    Expansão de estados na busca.

10. **Impressão de Solução**  
     Reconstrução e exibição do caminho encontrado.

11. **Leitura de Arquivo**  
     Parsing de arquivos de entrada.

12. **Função Principal**  
     Coordenação do processo de resolução.

---

## 1. Hash Zobrist para Estados

- **Lógica:**  
  Utiliza uma tabela de números aleatórios (Zobrist hashing) para gerar hashes únicos de 64 bits para cada configuração do tabuleiro. Permite atualização incremental durante movimentos, evitando recálculo completo.

- **Funções Relacionadas:**
  - `inicializar_zobrist()`: Inicializa a tabela Zobrist com valores pseudo-aleatórios usando xorshift64.
  - `calcular_hash_estado(Estado *e)`: Computa o hash completo de um estado XORando os valores Zobrist de cada célula ocupada.

---

## 2. HashMap com Open Addressing

- **Lógica:**  
  Implementa uma tabela hash com resolução de colisões por endereçamento aberto (linear probing). Usa hashing Fibonacci para distribuição uniforme.

- **Funções Relacionadas:**
  - `hash_to_index(uint64_t hash, int capacidade)`: Converte hash em índice.
  - `criar_hashmap()`: Aloca e inicializa estrutura HashMapNo.
  - `hashmap_buscar(HashMapNo *map, uint64_t hash)`: Busca nó por hash.
  - `hashmap_adicionar(HashMapNo *map, uint64_t hash, No *no)`: Adiciona nó se não existir.
  - `liberar_hashmap(HashMapNo *map)`: Libera memória da hashmap.

---

## 3. Fila Circular para BFS

- **Lógica:**  
  Fila circular expansível para gerenciar a fronteira da busca BFS.

- **Funções Relacionadas:**
  - `criar_fila()`: Cria fila com capacidade inicial.
  - `enfileirar(FilaCircular *f, No *no)`: Adiciona nó ao fim.
  - `desenfileirar(FilaCircular *f)`: Remove e retorna nó do início.
  - `fila_vazia(FilaCircular *f)`: Verifica se fila está vazia.
  - `fila_tamanho(FilaCircular *f)`: Calcula número de elementos.
  - `liberar_fila(FilaCircular *f)`: Libera memória da fila.

---

## 4. Memory Pool

- **Lógica:**  
  Alocação prévia de memória em blocos grandes para evitar overhead de malloc/free.

- **Funções Relacionadas:**
  - `criar_pool()`: Aloca pool inicial.
  - `alocar_no(MemPool *pool)`: Retorna próximo nó disponível.
  - `liberar_pool(MemPool *pool)`: Libera memória do pool.

---

## 5. Detecção e Cache de Peças

- **Lógica:**  
  Identifica todas as peças no tabuleiro, calcula bounding boxes e armazena em cache.

- **Funções Relacionadas:**
  - `encontrar_peca(Estado *e, char letra, Peca *peca)`: Localiza todas as células de uma peça.
  - `construir_cache_pecas(Estado *e)`: Varre tabuleiro e armazena peças únicas em cache.

---

## 6. Movimento de Peças com Hash Incremental

- **Lógica:**  
  Move peças no tabuleiro e atualiza hash Zobrist incrementalmente.

- **Funções Relacionadas:**
  - `pode_mover_peca(Estado *e, Peca *peca, int dx, int dy)`: Verifica se movimento é possível.
  - `mover_peca_com_hash(Estado *e, Peca *peca, int dx, int dy)`: Move peça e atualiza hash.

---

## 7. Canonização de Estados

- **Lógica:**  
  Normaliza estados equivalentes mapeando peças para letras canônicas.

- **Funções Relacionadas:**
  - `cmp_peca_sort(const void *a, const void *b)`: Função de comparação para ordenação.
  - `canonizar_estado(Estado *e)`: Canoniza o estado.

---

## 8. Verificação de Solução

- **Lógica:**  
  Compara estado atual com configuração objetivo, ignorando células vazias.

- **Funções Relacionadas:**
  - `verifica_solucao(Estado *e)`: Verifica correspondência com estado objetivo.

---

## 9. Geração de Sucessores BFS

- **Lógica:**  
  Expande um nó gerando todos os movimentos válidos, aplicando canonização e verificando duplicatas via hashmap.

- **Funções Relacionadas:**
  - `gerar_sucessores_bfs(No *atual, FilaCircular *fila, HashMapNo *visitados, MemPool *pool, HashMapNo *visitados_outro, No **encontro)`: Gera sucessores e verifica encontros bidirecionais.

---

## 10. Impressão de Solução

- **Lógica:**  
  Reconstrói caminho da solução percorrendo ponteiros pai e gera lista de movimentos.

- **Funções Relacionadas:**
  - `coletar_movimentos(No *no, char movimentos[][50], int *count)`: Coleta movimentos do caminho solução.
  - `imprimir_estado(Estado *e)`: Exibe grid do estado (debug).

---

## 11. Leitura de Arquivo

- **Lógica:**  
  Parseia arquivos de entrada com seções: estado inicial, solução desejada e grupos equivalentes.

- **Funções Relacionadas:**
  - `ler_arquivo(const char *nome_arquivo, Estado *inicial)`: Lê arquivo e preenche estruturas de dados.

---

## 12. Função Principal

- **Lógica:**  
  Coordena todo o processo: inicialização, leitura, configuração e execução da busca.

- **Funções Relacionadas:**
  - `main(int argc, char *argv[])`: Inicializa, lê arquivo, exibe configuração e chama `resolver()`.
  - `resolver(Estado *inicial)`: Implementa BFS principal, verifica solução, imprime resultados e libera memória.

---

## Conclusão

O solucionador combina múltiplas otimizações avançadas (Zobrist hashing, memory pools, canonização) para resolver puzzles Klotski de forma eficiente. A BFS garante soluções ótimas, enquanto as estruturas de dados otimizadas permitem exploração rápida de milhões de estados. O código é altamente modular, com cada lógica encapsulada em funções dedicadas.
