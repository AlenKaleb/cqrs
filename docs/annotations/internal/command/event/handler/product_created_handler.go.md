# internal/command/event/handler/product_created_handler.go (anotado)

## Papel do arquivo
Handler que escuta o evento de produto criado e materializa uma projeção em MongoDB.

## Trecho anotado

```go
type ProductCreatedEventHandler struct { // (1)
	MongoDBConnection *mongo.Client
}

func (h *ProductCreatedEventHandler) Handle(event events.EventInterface, wg *sync.WaitGroup) { // (2)
	defer wg.Done()

	var eventData ProductCreatedEventData
	payload, ok := event.GetPayload().([]byte) // (3)
	if !ok {
		log.Printf("Error getting event payload as []byte")
		return
	}
	err := json.Unmarshal(payload, &eventData) // (4)
	if err != nil {
		log.Printf("Error unmarshalling event data: %v", err)
		return
	}

	collection := h.MongoDBConnection.Database("ecommerce").Collection("products") // (5)
	_, err = collection.InsertOne(context.Background(),
		bson.M{
			"_id":   eventData.ID,
			"name":  eventData.Name,
			"price": eventData.Price,
		},
	)
}
```

## Explicações

1. **Dependência de infraestrutura**: conexão com MongoDB.
2. **Contrato do handler**: recebe evento e `WaitGroup` para sincronização.
3. **Payload serializado**: espera `[]byte` para desserializar o conteúdo.
4. **Desserialização JSON**: transforma o payload em struct tipado.
5. **Projeção**: grava documento na coleção `products`.

## Boas práticas e observações

- **Eventual consistency**: projeção é gravada após o write side.
- **Validação de payload**: erro é logado e o handler retorna sem interromper outros handlers.
