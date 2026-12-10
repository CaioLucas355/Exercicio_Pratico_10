# 🏆 EP 10 – Coleção de Times: O Retorno

Implementação de Tipos Abstratos de Dados (TADs) em C, explorando abstração, encapsulamento e estruturas de dados intercambiáveis por meio de duas implementações de uma coleção de times: vetor dinâmico e lista duplamente encadeada.

## 📌 Sobre o projeto

Dando continuidade ao EP 09, este exercício propõe uma evolução na organização e no armazenamento dos times participantes do **Campeonato Computacional de Futebol**.

O objetivo é implementar o TAD `TeamList`, que disponibiliza uma interface única para manipular uma coleção de times, independentemente da estrutura de dados utilizada internamente.

Para isso, foram desenvolvidas duas implementações:

- **Vetor dinâmico (`dynvec`):** utiliza um vetor de ponteiros para `Team`, com expansão automática de capacidade por meio de `realloc`.
- **Lista duplamente encadeada (`dlist`):** utiliza nós que armazenam ponteiros para `Team` e referências para os elementos anterior e seguinte.

A escolha da implementação é realizada pelo arquivo `config.mk`, sem exigir qualquer alteração no `main.c`.

Assim, ambas as estruturas devem produzir exatamente a mesma saída, demonstrando na prática o conceito de abstração de dados.

## ⚙️ Funcionalidades

- **Cadastro de times:** leitura dos dados de `teams.csv`, sem quantidade fixa de registros.
- **TAD Team:** representação de cada time por meio de uma estrutura opaca.
- **TAD TeamList:** interface única para manipulação da coleção.
- **Duas implementações:** armazenamento por vetor dinâmico ou lista duplamente encadeada.
- **Seleção de implementação:** escolha da estrutura utilizada por meio do arquivo `config.mk`.
- **Gerenciamento de memória:** alocação e liberação dinâmica dos elementos e das estruturas.
- **Tabela de classificação:** exibição dos times na ordem em que foram cadastrados.

## 📂 Estrutura do projeto

```text
EP10-Colecao-de-Times/
│
├── main.c                  # Programa principal
├── team.h                  # Interface do TAD Team
├── team.c                  # Implementação do TAD Team
├── teamlist.h              # Interface do TAD TeamList
├── teamlist_dynvec.c       # Implementação com vetor dinâmico
├── teamlist_dlist.c        # Implementação com lista duplamente encadeada
├── Makefile                # Automação da compilação
├── config.mk               # Seleção da implementação
├── teams.csv               # Dados dos times
└── README.md               # Documentação do projeto
```

## 🧩 Organização dos TADs

### Team

Responsável por representar individualmente cada time do campeonato.

A estrutura armazena:

| Atributo | Tipo | Descrição |
|---|---|---|
| `id` | int | Identificador do time |
| `name` | string | Nome do time |
| `wins` | int | Número de vitórias |
| `draws` | int | Número de empates |
| `losses` | int | Número de derrotas |
| `goals_scored` | int | Gols marcados |
| `goals_conceded` | int | Gols sofridos |

Todas as estatísticas começam zeradas e são acessadas por meio das funções disponibilizadas em `team.h`.

### TeamList

Responsável por fornecer uma interface única para armazenar e acessar os times, independentemente da implementação utilizada.

Suas principais operações são:

- `tl_create`: cria uma nova coleção.
- `tl_append`: adiciona um time ao final da coleção.
- `tl_size`: retorna a quantidade de times armazenados.
- `tl_get`: retorna o time de uma determinada posição.
- `tl_free`: libera a coleção e todos os times armazenados.

### Implementações disponíveis

**1. Vetor dinâmico (`teamlist_dynvec.c`)**

Armazena os ponteiros para os times em um vetor alocado dinamicamente.

Quando a capacidade máxima é atingida, o espaço disponível é duplicado utilizando `realloc`.

**2. Lista duplamente encadeada (`teamlist_dlist.c`)**

Armazena os times em nós que possuem três componentes:

- `Team *`: ponteiro para o time armazenado.
- `next`: ponteiro para o próximo nó.
- `prev`: ponteiro para o nó anterior.

A estrutura da lista mantém referências para o primeiro e o último nó, além da quantidade de elementos. Isso permite realizar inserções no final em tempo constante.

## 🔀 Selecionando a implementação

A escolha da estrutura utilizada pelo programa é feita no arquivo `config.mk`, por meio da variável `IMPL`.

**Para utilizar o vetor dinâmico:**

```makefile
IMPL = dynvec
```

**Para utilizar a lista duplamente encadeada:**

```makefile
IMPL = dlist
```

O `Makefile` utiliza essa configuração para selecionar automaticamente o arquivo de implementação correspondente.

O `main.c` permanece inalterado, utilizando exclusivamente as interfaces `team.h` e `teamlist.h`.

## ▶️ Compilação e execução

Com a implementação desejada selecionada em `config.mk`, basta executar:

```bash
make
```

O comando realiza a compilação e executa o programa automaticamente.

Para testar as duas implementações, basta alterar o valor de `IMPL` em `config.mk` e executar `make` novamente.

## 📊 Cálculo da classificação

Assim como no EP 09, o saldo de gols e a pontuação são calculados durante a impressão da tabela, não sendo armazenados diretamente no registro do time.

**Saldo de gols (S):**

```c
S = GM - GS;
```

**Pontos ganhos (PG):**

```c
PG = 3 * V + E;
```

Onde:
- `GM`: gols marcados.
- `GS`: gols sofridos.
- `V`: vitórias.
- `E`: empates.

Neste exercício, todas as estatísticas permanecem zeradas, pois ainda não há processamento de partidas.

## 📋 Resultado esperado

Independentemente da implementação escolhida (`dynvec` ou `dlist`), o programa deve apresentar a mesma tabela de classificação, preservando a ordem de leitura dos times em `teams.csv`.

```text
ID  Time            V   E   D   GM  GS  S   PG
0   JAVAlis         0   0   0   0   0   0   0
1   ESCorpiões      0   0   0   0   0   0   0
2   SemCTRL         0   0   0   0   0   0   0
3   GOrilas         0   0   0   0   0   0   0
4   PYthons         0   0   0   0   0   0   0
5   SeQueLas        0   0   0   0   0   0   0
6   NETunos         0   0   0   0   0   0   0
7   LOOPardos       0   0   0   0   0   0   0
8   RUSTicos        0   0   0   0   0   0   0
9   REACTivos       0   0   0   0   0   0   0
```

## 🎯 Conceitos trabalhados

- Tipos Abstratos de Dados (TADs).
- Encapsulamento e tipos opacos.
- Abstração e independência de implementação.
- Estruturas (`struct`) em linguagem C.
- Ponteiros e alocação dinâmica de memória.
- Vetores dinâmicos e realocação com `realloc`.
- Listas duplamente encadeadas.
- Manipulação de nós e encadeamento de ponteiros.
- Gerenciamento e liberação de memória.
- Modularização e separação entre interface e implementação.
- Automação de compilação com Makefile.

---

**Disciplina:** Estrutura de Dados  
**Atividade:** EP 10 – Coleção de Times: O Retorno  
**Linguagem:** C  
**Projeto:** Campeonato Computacional de Futebol
