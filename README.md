# Desafio iFood: catálogo de produtos

API de catálogo com produtos e categorias, salvos no MongoDB. Quando um produto é criado ou alterado, a aplicação publica o `ownerId` em um tópico AWS SNS, para que outro serviço saiba que o catálogo daquele dono mudou.

## Stack

Java 17, Spring Boot 3, Spring Data MongoDB, AWS SNS, MapStruct, Lombok e JUnit 5.

## Fluxo

```mermaid
flowchart LR
    Cliente -->|REST| API[API de catálogo]
    API -->|salva| Mongo[(MongoDB)]
    API -->|publica ownerId| SNS[Tópico SNS]
    SNS -.->|assinatura configurada na AWS| SQS[Fila SQS]
```

O código deste repositório vai até a publicação no SNS. A fila SQS é ligada ao tópico na própria AWS.

## Endpoints

| Método | Rota | O que faz |
|---|---|---|
| POST | `/api/category` | Cria uma categoria |
| GET | `/api/category` e `/api/category/{id}` | Lista ou busca categorias |
| PUT | `/api/category/{id}` | Atualiza título e descrição |
| DELETE | `/api/category/{id}` | Remove uma categoria |
| POST | `/api/product` | Cria um produto e publica o evento |
| GET | `/api/product` e `/api/product/{id}` | Lista ou busca produtos |
| PUT | `/api/product/{id}` | Atualiza um produto e publica o evento |
| DELETE | `/api/product/{id}` | Remove um produto |

Buscar, alterar ou remover um id que não existe devolve 404.

## Como executar

Você precisa de Java 17 e Docker.

```shell
docker compose up -d
export AWS_ACCESS_KEY_ID=sua-chave
export AWS_SECRET_ACCESS_KEY=seu-segredo
export AWS_SNS_TOPIC_ARN=arn-do-seu-topico
sh mvnw spring-boot:run
```

| Variável | Padrão |
|---|---|
| `MONGODB_URI` | `mongodb://localhost:27017/products-catalog` |
| `AWS_REGION` | `us-east-1` |

Sem credenciais válidas a aplicação sobe e as categorias funcionam, mas criar ou alterar um produto falha na hora de publicar no SNS.

## Testes

Com o MongoDB no ar:

```shell
sh mvnw test
```

O cliente SNS é simulado com Mockito, então os testes não acessam a AWS. Eles limpam as coleções do banco configurado, por isso não aponte `MONGODB_URI` para um banco com dados que importam.
