# Atividade Prática — Baozi Store

**Centro Universitário Internacional UNINTER**  
**Curso:** Desenvolvimento Web Back End  
**Aluno:** Antonio Eris Kwiatkowski Junior — **RU 5249414**  
**Cidade/Estado:** Lapa — Paraná  
**Ano:** 2026

## 1. Situação fictícia

A Baozi Store é uma pequena loja da cidade da Lapa, no Paraná, que vende pão chinês. Para organizar os cadastros e as vendas, a loja passou a usar uma API REST simples. O cliente Antonio Eris Kwiatkowski Junior, RU 5249414, realizou seu cadastro. A loja cadastrou o produto pão chinês tradicional, pelo valor de R$ 8,50, com estoque disponível. Depois, o cliente registrou um pedido de três unidades desse produto. A API guarda o cliente, o produto e a quantidade comprada para ajudar no controle da loja.

## 2. Diagrama de caso de uso

O ator é o usuário que acessa a API. Cada entidade pode ser cadastrada, consultada por ID, listada e excluída.

```plantuml
@startuml
left to right direction
actor "Usuário da API" as Usuario
rectangle "API REST Baozi Store" {
  usecase "Cadastrar cliente" as CadastrarCliente
  usecase "Consultar cliente por ID" as ConsultarCliente
  usecase "Listar clientes" as ListarClientes
  usecase "Excluir cliente" as ExcluirCliente
  usecase "Cadastrar produto" as CadastrarProduto
  usecase "Consultar produto por ID" as ConsultarProduto
  usecase "Listar produtos" as ListarProdutos
  usecase "Excluir produto" as ExcluirProduto
  usecase "Registrar pedido" as RegistrarPedido
  usecase "Consultar pedido por ID" as ConsultarPedido
  usecase "Listar pedidos" as ListarPedidos
  usecase "Excluir pedido" as ExcluirPedido
}
Usuario -- CadastrarCliente
Usuario -- ConsultarCliente
Usuario -- ListarClientes
Usuario -- ExcluirCliente
Usuario -- CadastrarProduto
Usuario -- ConsultarProduto
Usuario -- ListarProdutos
Usuario -- ExcluirProduto
Usuario -- RegistrarPedido
Usuario -- ConsultarPedido
Usuario -- ListarPedidos
Usuario -- ExcluirPedido
@enduml
```

## 3. Especificação da API desenvolvida

A API foi feita em Java com Spring Boot e Spring Data JPA. O banco relacional usado é H2. As requisições e respostas usam JSON. O projeto está separado nos pacotes `model`, `repository` e `controller`.

### Entidades e campos

| Entidade | Campos |
|---|---|
| Cliente | `id` (Long), `nome` (String), `clienteDesde` (LocalDate) |
| Produto | `id` (Long), `nome` (String), `preco` (BigDecimal), `estoque` (Boolean) |
| Pedido | `id` (Long), `cliente` (referência a Cliente), `produto` (referência a Produto), `quantidade` (Integer) |

O pedido possui relacionamento com um cliente e um produto. Assim, cada pedido registra quem comprou, qual produto foi comprado e a quantidade.

### Endpoints

| Entidade | Método | Caminho | Descrição |
|---|---|---|---|
| Cliente | POST | `/clientes` | Cadastra cliente |
| Cliente | GET | `/clientes` | Lista clientes |
| Cliente | GET | `/clientes/{id}` | Busca cliente por ID |
| Cliente | DELETE | `/clientes/{id}` | Exclui cliente |
| Produto | POST | `/produtos` | Cadastra produto |
| Produto | GET | `/produtos` | Lista produtos |
| Produto | GET | `/produtos/{id}` | Busca produto por ID |
| Produto | DELETE | `/produtos/{id}` | Exclui produto |
| Pedido | POST | `/pedidos` | Registra pedido |
| Pedido | GET | `/pedidos` | Lista pedidos |
| Pedido | GET | `/pedidos/{id}` | Busca pedido por ID |
| Pedido | DELETE | `/pedidos/{id}` | Exclui pedido |

Quando um ID não é encontrado nas consultas ou exclusões, a API responde com HTTP 404. Uma exclusão feita com sucesso responde com HTTP 204.

### Exemplos de JSON usados

**Cliente — POST `/clientes`**

```json
{
  "nome": "Antonio Eris Kwiatkowski Junior - RU 5249414",
  "clienteDesde": "2026-11-30"
}
```

**Produto — POST `/produtos`**

```json
{
  "nome": "Pao chines tradicional",
  "preco": 8.50,
  "estoque": true
}
```

**Pedido — POST `/pedidos`**

```json
{
  "cliente": { "id": 1 },
  "produto": { "id": 1 },
  "quantidade": 3
}
```

Os IDs do pedido devem ser os IDs retornados pelo cadastro do cliente e do produto.

## 4. Prints do Postman

Depois de iniciar a aplicação, fazer as requisições reais no Postman e substituir os espaços abaixo pelas capturas de tela. Nas imagens, deixar visíveis o método, o endereço, o JSON enviado ou recebido e o status da resposta.

1. **POST Cliente:** inserir a captura mostrando o nome e RU do caso fictício.
2. **POST Produto:** inserir a captura mostrando pão chinês tradicional, preço e estoque.
3. **POST Pedido:** inserir a captura mostrando a quantidade de três unidades e os IDs usados.
4. **GET geral:** inserir capturas das listagens de clientes, produtos e pedidos.
5. **GET por ID:** inserir capturas da consulta de cliente, produto e pedido.
6. **DELETE:** inserir capturas das exclusões. Excluir primeiro o pedido e depois cliente/produto para não deixar um pedido ligado a esses registros.

> As capturas ainda precisam ser feitas no Postman após executar o projeto. Não foram incluídas imagens simuladas.

## 5. Repositório

**Link do repositório:** inserir aqui o endereço público do GitHub ou similar depois de publicar o projeto.
