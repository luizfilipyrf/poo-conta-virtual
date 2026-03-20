# Java - Simulador Bancário com Menu Interativo

Este projeto foi desenvolvido como parte do meu aprendizado em Java, aplicando conceitos de controle de fluxo, entrada de dados e lógica de programação em um sistema bancário simples.

## O que eu aprendi

- **Controle de Fluxo:** Utilizei `while` para manter o menu ativo enquanto o usuário não escolhe sair, e `if/else if` para tratar cada opção de forma independente.
- **Scanner:** Aprendi a capturar diferentes tipos de entrada do usuário, como `nextInt()` para opções e `nextDouble()` para valores monetários.
- **Text Block:** Usei o recurso de `"""` do Java para escrever o menu de forma limpa e organizada, sem precisar de vários `println`.
- **Validação de Dados:** Implementei uma verificação de saldo antes de realizar transferências, exibindo uma mensagem de erro caso o saldo seja insuficiente.

## Desafios e Aplicação Prática

1. **Menu Interativo:** Desenvolvi um menu com 4 opções que se repete até o usuário escolher sair, tratando também entradas inválidas com uma mensagem de aviso.
2. **Consulta de Saldo:** Implementei a exibição do saldo atualizado a cada consulta, refletindo todas as movimentações realizadas na sessão.
3. **Transferência com Validação:** Criei a lógica de transferência que verifica se o saldo é suficiente antes de debitar, protegendo a conta de saldo negativo.
4. **Recebimento de Valores:** Implementei a opção de crédito na conta, somando o valor informado ao saldo atual e exibindo o novo saldo em seguida.
