# internal/command/event/handler/product_created_handler_test.go (anotado)

## Papel do arquivo
Teste de integração do handler de produto criado com MongoDB real.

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

1. **Configuração**: aponta para o MongoDB do docker-compose.
2. **Conexão real**: teste depende de infraestrutura local.

## Trecho anotado

```go
eventData := handler.ProductCreatedEventData{ // (3)
	ID:    "123456789012",
	Name:  "Test Product 2",
	Price: 9.99,
}

payload, err := json.Marshal(eventData)

event := event.NewProductCreated() // (4)
event.SetPayload(payload)
```

## Explicações

3. **Dados de evento**: simulam payload vindo do comando.
4. **Evento real**: usa implementação do domínio.

## Trecho anotado

```go
eventHandler := handler.ProductCreatedEventHandler{
	MongoDBConnection: mongoClient, // (5)
}

var wg sync.WaitGroup
wg.Add(1)

eventHandler.Handle(event, &wg) // (6)
wg.Wait()
```

## Explicações

5. **Handler real**: escreve em MongoDB.
6. **Sincronização**: aguarda conclusão do handler.

## Boas práticas e observações

- **Teste de integração**: precisa do MongoDB ativo.
- **Isolamento**: ideal limpar coleção antes/depois para evitar efeitos colaterais.
