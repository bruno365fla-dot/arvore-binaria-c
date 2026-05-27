# Árvore Binária de Busca em C

## Descrição do Projeto

Este projeto foi desenvolvido em linguagem C e tem como objetivo implementar uma Árvore Binária de Busca (ABB) utilizando estruturas dinâmicas e ponteiros.

O programa permite ao usuário inserir valores, buscar elementos, exibir os dados em ordem crescente, visualizar a árvore de forma estruturada e reiniciar toda a árvore através de um menu interativo no terminal.

--- 

## Funcionalidades

- Inserção de elementos na árvore
- Busca de valores
- Exibição dos elementos em ordem crescente
- Visualização gráfica da árvore no terminal
- Reinicialização da árvore
- Liberação da memória utilizada

---

## Estrutura Utilizada

O programa utiliza uma estrutura chamada `No`, responsável por armazenar:

- Valor inteiro
- Ponteiro para o filho da esquerda
- Ponteiro para o filho da direita

```c
typedef struct No {
    int valor;
    struct No *esquerda;
    struct No *direita;
} No;
```

---

## Conceitos Aplicados

Durante o desenvolvimento do projeto foram utilizados os seguintes conceitos da linguagem C:

- Structs
- Ponteiros
- Alocação dinâmica de memória (`malloc`)
- Recursividade
- Funções
- Estruturas condicionais
- Estruturas de repetição
- Manipulação de árvores binárias

---

## Funcionamento do Programa

Ao executar o programa, um menu é exibido:

```text
=== MENU ===
1 - Inserir elemento
2 - Buscar elemento
3 - Exibir em ordem
4 - Exibir arvore
5 - Reiniciar arvore
0 - Sair
```

O usuário escolhe a operação desejada digitando o número correspondente.

---

## Exemplo de Inserção

Valores inseridos:

```text
50 30 70 20 40 60 80
```

Visualização da árvore:

```text
          80
     70
          60
50
          40
     30
          20
```

Exibição em ordem:

```text
20 30 40 50 60 70 80
```

---

## Compilação e Execução

### Compilar no GCC

```bash
gcc arvore.c -o arvore
```

### Executar

```bash
./arvore
```

No Windows:

```bash
arvore.exe
```

---

## Objetivo Acadêmico

O trabalho tem como finalidade praticar os conceitos de:

- Estruturas de dados
- Árvores binárias de busca
- Organização hierárquica de dados
- Recursividade
- Gerenciamento de memória em C

---

## Autor

Bruno Rosa  
Graduando em Engenharia da Computação
