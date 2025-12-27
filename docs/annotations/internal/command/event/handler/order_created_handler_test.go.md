# internal/command/event/handler/order_created_handler_test.go (anotado)

## Papel do arquivo
Teste de integração do handler de pedido criado com MongoDB real.

## Trecho anotado

```go
clientOptions := options.Client().ApplyURI("mongodb://localhost:27017") // (1)
clientOptions.Auth = &options.Credential{
	Username: "root",
	Password: "example",
}

mongoClient, err := mongo.Connect(context.Background(), clientOptions) // (2)
```

## Explicações

1. **Configuração**: aponta para o MongoDB local.
2. **Conexão**: depende da infraestrutura em execução.

## Trecho anotado

```go
orderItems := []handler.OrderItem{ // (3)
	{
		ID:       "456",
		Product:  handler.Product{ID: "789", Name: "Test Product", Price: 50.0},
		Quantity: 2,
		Price:    100.0,
	},
}

collection := mongoClient.Database("ecommerce").Collection("orders")
_, err = collection.InsertOne(context.Background(), // (4)
	bson.M{
		"_id":         orderID,
		"total":       total,
		"order_items": orderItems,
	},
)
```

## Explicações

3. **Dados de teste**: simulam itens do pedido.
4. **Inserção**: prepara dados existentes para validação do handler.

## Trecho anotado

```go
event := event.NewOrderCreatedEvent() // (5)

eventHandler := &handler.OrderCreatedEventHandler{
	MongoDBConnection: mongoClient,
}

var wg sync.WaitGroup
wg.Add(1)

eventHandler.Handle(event, &wg) // (6)
wg.Wait()
```

## Explicações

5. **Evento real**: dispara o fluxo do handler.
6. **Sincronização**: garante execução antes das asserções.

## Boas práticas e observações

- **Testes com banco real**: podem ser mais lentos, porém validam integração completa.
- **Dados pré-existentes**: importante limpar a coleção para evitar interferência.
