# 🎂 Projeto Final de Banco de Dados - Confeitaria

Projeto desenvolvido pro mim e por meus amigos para a avaliação final de `Modelagem de Banco de Dados`. O trabalho modela e implementa em MySQL o banco de dados de uma confeitaria fictícia, desde o modelo conceitual (MER) até o script SQL com consultas.

## 📌 Sobre o projeto
 
A confeitaria produz e vende bolos, doces e salgados. O banco de dados controla:
 
- o **cardápio**, com os produtos e suas categorias;
- as **receitas**, ou seja, quais ingredientes e quanto de cada um cada produto usa;
- o **estoque de ingredientes** e os **fornecedores**;
- os **clientes**, os **funcionários** e os **pedidos** (balcão ou encomenda);
- os **pagamentos**, que podem ser feitos em partes e por formas diferentes.
 
A ideia central é ligar **receitas, estoque e vendas!**

## Modelagem 👩🏻‍💻 (Todos os modelos e o script estão na pasta Modelagens)

### Modelo conceitual (MER)

O modelo MER foi dividido em duas partes

- **Módulo de produção e estoque**: categorias, produtos, receitas, ingredientes e fornecedores
 
 
- **Módulo de vendas**: clientes, funcionários, pedidos e pagamentos

### Modelo lógico (DER)
 
#### O modelo lógico tem **11 tabelas** e **10 chaves estrangeiras**.
 
| Tabela | Descrição |
|---|---|
| `categoria` | Categorias de produtos (bolos, doces, salgados) |
| `produto` | Itens vendidos, com preço e categoria |
| `ingrediente` | Ingredientes, com estoque, estoque mínimo, custo e fornecedor |
| `fornecedor` | Quem fornece os ingredientes |
| `receita` | Tabela de ligação N:N entre produto e ingrediente (quantidade usada) |
| `cliente` | Clientes da confeitaria |
| `funcionario` | Funcionários, seus cargos e salários |
| `pedido` | Pedidos de balcão ou encomenda, com status |
| `item_pedido` | Tabela de ligação N:N entre pedido e produto (quantidade e preço unitário) |
| `forma_pagamento` | Dinheiro, Pix, cartão |
| `pagamento` | Pagamentos de cada pedido |

### Pontos Importantes!
 
- `receita` e `item_pedido` existem porque o modelo relacional não aceita relacionamento N:N direto. As duas guardam atributos próprios (`quantidade` e `preco_unitario`).
- O **preço unitário** é guardado no item do pedido, para que mudar o preço do produto não altere pedidos antigos.
- O **total do pedido** não é uma coluna. Ele é calculado nas consultas com `SUM(quantidade * preco_unitario)`.
- `pagamento` e `forma_pagamento` são tabelas separadas porque um pedido pode ser pago em mais de uma parcela (por exemplo, sinal e restante).

## Consultas SQL 🔎

Um dos principais requisitos era pelo menos ter 20 consultas em SQL em três níveis de dificuldade. Todas usam os dados de exemplo inseridos no próprio script. Infelizmente só foi possivel realizar até 18 consultas.
 
| Nível | Consultas | Objetivo |
|---|---|---|
| Básicas | 1 a 5 | Ler dados de uma tabela e escolher colunas |
| Intermediárias | 6 a 18 | Filtros, cálculos, agregações, agrupamentos, subconsulta, junções e união |
| Avançadas | 19 e 20 | Automatizar regras do negócio com *trigger* e *procedure* |

### Consultas feitas:

| Nº | Nível | Comando | O que o comando faz na ***Tabela*** |
|---|---|---|---|
| 1 | Básica | `SELECT *` | Todas as colunas da tabela `Produtos`|
| 2 | Básica | `SELECT` com colunas | Somente as colunas nome e preço de `Produtos` |
| 3 | Básica | `DISTINCT` | Status do pedido sem repetição |
| 4 | Básica | `SELECT` com colunas | Dados dos funcionários |
| 5 | Básica | `SELECT` com colunas | Contato dos clientes |
| 6 | Intermediária | `WHERE`, `AS` | Ajusta o valor dos produtos|
| 7 | Intermediária | `AND`, `OR`, `NOT` | Operadores lógicos, |
| 8 | Intermediária | `LIKE`, `IN` | Produtos que começam com uma letra específica|
| 9 | Intermediária | `BETWEEN`, `ORDER BY` `DESC` | Mostra pedidos feitos entre uma determinada data e organiza em ordem decresente |
| 10 | Intermediária | `GROUP BY`, `COUNT` | Mostra quantos produtos tem em cada categoria |
| 11 | Intermediária | `GROUP BY`, `HAVING` | Mostra quantos clientes fizeram mais de um pedido |
| 12 | Intermediária | Subconsulta com `AVG` | Exibe os produtos mais caros e a média de preço|
| 13 | Intermediária | `JOIN` `ON` | Junção de três tabelas , exibe o id do pedido, o nome do cliente e o funcionário que o atendeu|
| 14 | Intermediária | `LEFT JOIN`, `COUNT` | Todos os clientes, mesmo que nunca tenham feito um pedido |
| 15 | Intermediária | `JOIN`, `SUM`, `GROUP BY` | O valor total de cada pedido que já foi feito |
| 16 | Intermediária | `UNION` | Exibe uma lista única de todas as pessoas cadastradas no sistema, seja funcionário ou cliente e mostra o tipo de cada um|
| 17 | Avançada | `CREATE TRIGGER` | Baixa o estoque dos ingredientes automaticamente quando um pedido é feito e um produto é vendido |
| 18 | Avançada | `CREATE PROCEDURE` | Mostra os pedidos de um cliente com o total de cada um |

## 🛠️ Tecnologias
 
- **BR Modelo Web** (Criação do modelo MER)
- **MySQL Workbench** (execução do script e geração do diagrama)

