# Sistema de Pedidos (Java)

Aplicação de console em Java que simula o registro de um pedido de compra, com cadastro de cliente, itens do pedido e cálculo automático do total.

## O que o projeto demonstra

- **Orientação a Objetos**: relação de composição entre `Order`, `Client`, `OrderItem` e `Product`.
- **Enums**: `OrderStatus` representa o status do pedido (`PENDING_PAYMENT`, `PROCESSING`, `SHIPPED`, `DELIVERED`).
- **Encapsulamento**: atributos privados com getters/setters.
- **Coleções**: uso de `List<OrderItem>` para armazenar os itens de um pedido.
- **Manipulação de datas**: `SimpleDateFormat` para formatação de datas de nascimento e do pedido.
- **Sobrescrita de `toString()`**: para gerar um resumo legível do pedido, incluindo itens e valor total.

## Estrutura

```
src/main/java
├── com/lancherp/Main.java        # Ponto de entrada, leitura de dados via Scanner
├── Entities/
│   ├── Client.java                # Dados do cliente
│   ├── Order.java                 # Pedido (data, status, cliente, itens)
│   ├── OrderItem.java             # Item do pedido (produto, quantidade, subtotal)
│   └── Product.java                # Produto (nome, preço)
└── EntitiesEnums/
    └── OrderStatus.java           # Enum de status do pedido
```

## Como executar

Pré-requisitos: Java 8+ e Maven.

```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.lancherp.Main"
```

O programa pede os dados do cliente, do pedido e de cada item, e ao final exibe um resumo com o total calculado.
