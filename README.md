# Banco de Dados – Aula 09 | Consultas SQL

## Apresentação

Repositório criado para armazenar os exercícios práticos de Banco de Dados da Aula 09. As atividades foram realizadas com SQL, utilizando o banco de dados de uma pizzaria como referência para explorar consultas e organização de informações.

## Desenvolvimento das atividades

### Consultas e filtros de dados
Foram realizadas pesquisas na tabela de clientes, utilizando comandos para localizar registros específicos pelo nome e verificar a estrutura da tabela.

### Otimização de consultas
Foi trabalhada a criação de índices com `CREATE INDEX`, utilizando a coluna nome da tabela clientes para facilitar as pesquisas.

### Relatórios com Views
Foram elaboradas consultas relacionando diferentes tabelas do banco de dados, permitindo visualizar informações sobre pedidos, clientes, pizzas e quantidades.

Também foram desenvolvidos relatórios para apresentar:
- Pedidos associados aos respectivos clientes.
- Pizzas incluídas em cada pedido.
- Quantidade de pizzas por pedido.
- Subtotal dos itens e valor total dos pedidos.

### Funções de agregação e relacionamentos
As consultas também utilizaram `COUNT()` e `SUM()` para realizar contagens e somas, além de `INNER JOIN` para relacionar informações armazenadas em tabelas diferentes.

## Organização dos arquivos

- `consultas.sql` – Consultas para verificar clientes, pizzas e pedidos, utilizando relacionamentos entre tabelas.
- `index.sql` – Pesquisas por nome e criação de índice para otimização.
- `views.sql` – Consultas com JOIN, cálculos e criação de Views para gerar relatórios.

## Ferramentas

- MySQL
- MySQL Workbench
- Linguagem SQL
