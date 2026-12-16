# Modulo-1-PDA

Exercícios de JavaScript do Módulo 1 do Programadores do Amanhã, sobre
destructuring, spread e rest. Cada arquivo simula o pedido de uma loja:
dados do cliente, carrinho e pagamento.

```
==========================================
         PROGRAMADORES DO AMANHÃ
          Módulo 1 . JavaScript
==========================================
ITEM                         AULA  REVISÃO
------------------------------------------
Destructuring de objeto         1        1
Valor padrão                    2        1
Destructuring do cliente        3        2
Spread em array                 4        3
Spread em objeto                5        4
Rest em objeto (tira o CPF)     6        5
Destructuring de array          7        6
Rest em parâmetros          extra        7
------------------------------------------
Total do pedido da Ana         R$ 2.070,00
Total do pedido da Dani          R$ 320,00
Carrinho original                 intacto
CPF na tela                           não
==========================================
       * dados de clientes fictícios *
```

## Como rodar

```bash
node exercicios/exercicio-aula.js
node exercicios/exercicio-revisao.js
```

## Troca e devolução

No fim de `exercicio-revisao.js`, descomente `gerarRecibo(nome, ...carrinho)`.
Ele quebra com `TypeError`, porque a função espera exatamente 3 itens e esse
carrinho tem 2. A saída é somar com `reduce`:

```js
const total = itens.reduce((soma, { preco }) => soma + preco, 0)
```
