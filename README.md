# Exercícios de Repetição em Java

Coleção de exercícios práticos sobre **estruturas de repetição** em Java, resolvidos com os três tipos de laço: `while`, `do..while` e `for`. Cada exercício trabalha um conceito diferente, como validação de entrada, menus interativos, acumuladores, vetores e sequências numéricas, e há um desafio final que combina laços com condicionais.

## Tecnologias

- **Java 17 ou superior** (o código usa `switch` com múltiplos rótulos e `Random.nextInt(origem, limite)`)
- `java.util.Scanner` para entrada de dados no terminal
- `java.util.Random` para números aleatórios

## Estrutura do repositório

Os arquivos seguem o padrão `ExercicioNN<laço>.java`, onde `NN` é o número do exercício e `<laço>` é a estrutura usada.

```
Exercicios-de-Repeticao/
├── Exercicio01while.java    ├── Exercicio01for.java    ├── Exercicio01dowhile.java
├── Exercicio02while.java    ├── Exercicio02for.java    ├── Exercicio02dowhile.java
├── Exercicio03while.java    ├── Exercicio03for.java    ├── Exercicio03dowhile.java
├── Exercicio04while.java    ├── Exercicio04for.java    ├── Exercicio04dowhile.java
├── Desafio.java
├── LICENSE
└── README.md
```

## Exercícios

### Laço `while`

| Arquivo | Enunciado |
| --- | --- |
| `Exercicio01while.java` | Imprimir os números de 1 a 50, um por linha. |
| `Exercicio02while.java` | Somar números digitados enquanto forem positivos; ao receber um negativo, exibir o total acumulado. |
| `Exercicio03while.java` | Pedir uma senha até que o usuário digite a correta (`1234`) e então exibir "Acesso concedido". |
| `Exercicio04while.java` | Imprimir os 10 primeiros números da sequência de Fibonacci. |

### Laço `for`

| Arquivo | Enunciado |
| --- | --- |
| `Exercicio01for.java` | Exibir a tabuada do 5, de 1 a 10, no formato `5 x [número] = [resultado]`. |
| `Exercicio02for.java` | Ler um inteiro positivo e calcular seu fatorial com um método auxiliar. |
| `Exercicio03for.java` | Percorrer um vetor de 10 inteiros e exibir a soma de todos os elementos. |
| `Exercicio04for.java` | Imprimir todos os números ímpares entre 1 e 100 usando o operador de módulo. |

### Laço `do..while`

| Arquivo | Enunciado |
| --- | --- |
| `Exercicio01dowhile.java` | Pedir um número entre 1 e 100, repetindo até que o valor esteja no intervalo. |
| `Exercicio02dowhile.java` | Menu interativo (Adicionar, Remover, Sair) que se repete até o usuário escolher sair. Aceita o número ou o nome da opção. |
| `Exercicio03dowhile.java` | Jogo de adivinhação de 1 a 20 com dicas de "maior" ou "menor", contagem de tentativas e opção de jogar de novo. |
| `Exercicio04dowhile.java` | Ler várias notas (0 a 10) e calcular a média ao final. |

### Desafio

**`Desafio.java`** é uma calculadora de investimentos. Ela recebe o valor inicial, a taxa de juros anual e o período em anos, calcula o montante com **juros simples** ou **juros compostos** e permite repetir o cálculo quantas vezes o usuário quiser.

```
Simples:   M = P × (1 + r/100 × t)
Composto:  M = P × (1 + r/100)^t
```

## Conceitos praticados

- Laços `while`, `do..while` e `for`, e quando escolher cada um
- Validação de entrada com repetição até o valor ser válido
- Acumuladores e contadores
- Menus interativos com `switch`
- Vetores (arrays) e métodos auxiliares
- Geração de números aleatórios
- Formatação de saída com `printf`
