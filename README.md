
# automato-ex

Este repositório contém a implementação de um autômato finito determinístico (AFD) para validar cadeias de caracteres de acordo com regras específicas.

## Descrição do Exercício

O exercício selecionado é o número 30, que define a seguinte linguagem:

- **Linguagem:** Cadeias com uma quantidade par de símbolos "b".
- **Alfabeto (Σ):** {a, b, c}

O autômato aceita apenas cadeias formadas pelos símbolos 'a', 'b' e 'c', e que contenham uma quantidade par de letras 'b'.

### Exemplos de cadeias aceitas

- ɛ (cadeia vazia)
- bb
- bcb
- bbcc
- bcababab
- caa
- acaacabba

### Exemplos de cadeias rejeitadas

- b
- ab
- bbb
- bac

## Como funciona

O programa principal solicita ao usuário que insira uma cadeia para validação. Em seguida, é feita a verificação se a cadeia:

1. Contém apenas os caracteres permitidos: 'a', 'b' ou 'c'.
2. Possui um número **par** de letras 'b'.

Caso ambas as regras sejam atendidas, a cadeia é **aceita**; caso contrário, é **rejeitada**.

## Como executar

1. Abra o notebook `Automato.ipynb` e execute as células.
2. Digite a cadeia a ser validada quando solicitado.

## Exemplo de uso

```
Digite a cadeia para validar (apenas com a, b, c): ba

A cadeia 'ba' foi REJEITADA.
```
