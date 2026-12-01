# Baozi Store

API REST simples para o trabalho de Desenvolvimento Web Back-End. O projeto usa Java 17, Spring Boot, Spring Data JPA e banco relacional H2.

## Como executar

Abra o projeto no Eclipse como um projeto Maven e execute `BaoziStoreApplication.java`. Também é possível iniciar pelo terminal, na pasta do projeto, com:

```text
mvn spring-boot:run
```

A API fica em `http://localhost:8080`. O banco H2 é salvo em `data/baozistore`.

## Organização

- `model`: entidades Cliente, Produto e Pedido.
- `repository`: interfaces JPA para acessar o banco.
- `controller`: endpoints REST.

## Endpoints

| Método | Endereço | Ação |
|---|---|---|
| POST | `/clientes` | Cadastrar cliente |
| GET | `/clientes` | Listar clientes |
| GET | `/clientes/{id}` | Consultar cliente por ID |
| DELETE | `/clientes/{id}` | Excluir cliente |
| POST | `/produtos` | Cadastrar produto |
| GET | `/produtos` | Listar produtos |
| GET | `/produtos/{id}` | Consultar produto por ID |
| DELETE | `/produtos/{id}` | Excluir produto |
| POST | `/pedidos` | Registrar pedido |
| GET | `/pedidos` | Listar pedidos |
| GET | `/pedidos/{id}` | Consultar pedido por ID |
| DELETE | `/pedidos/{id}` | Excluir pedido |

Os endpoints recebem e retornam JSON. Para testar, selecione `Body > raw > JSON` no Postman.

## Exemplos de cadastro

Cadastre primeiro o cliente em `POST http://localhost:8080/clientes`:

```json
{
  "nome": "Antonio Eris Kwiatkowski Junior - RU 5249414",
  "clienteDesde": "2026-11-30"
}
```

Cadastre o produto em `POST http://localhost:8080/produtos`:

```json
{
  "nome": "Pao chines tradicional",
  "preco": 8.50,
  "estoque": true
}
```

Use os IDs que a API devolver para registrar o pedido em `POST http://localhost:8080/pedidos`:

```json
{
  "cliente": { "id": 1 },
  "produto": { "id": 1 },
  "quantidade": 3
}
```

Se os IDs forem diferentes de 1, substitua pelos IDs devolvidos nos cadastros. O cliente e o produto precisam existir antes de criar o pedido.

## Banco H2

O console do banco está disponível em `http://localhost:8080/h2-console`.

- JDBC URL: `jdbc:h2:file:./data/baozistore`
- User Name: `sa`
- Password: deixe em branco

## Documentação da atividade

O arquivo `documentacao/atividade-pratica.md` contém a situação fictícia, o diagrama de casos de uso, a especificação da API e a lista de capturas que ainda precisam ser inseridas após os testes no Postman.
