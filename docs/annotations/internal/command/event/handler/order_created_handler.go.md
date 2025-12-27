# internal/command/event/handler/order_created_handler.go (anotado)

## Papel do arquivo
Handler que materializa pedidos no MongoDB para o lado de leitura.

## Trecho anotado

```go
type OrderCreatedEventHandler struct { // (1)
	MongoDBConnection *mongo.Client
}

func (h *OrderCreatedEventHandler) Handle(e events.EventInterface, wg *sync.WaitGroup) { // (2)
	defer wg.Done()

	var eventData OrderCreatedEventData
	payload, ok := e.GetPayload().([]byte) // (3)
	if !ok {
		log.Printf("Error getting event payload as []byte")
		return
	}
	err := json.Unmarshal(payload, &eventData) // (4)
	if err != nil {
		log.Printf("Error unmarshalling event data: %v", err)
		return
	}

	collection := h.MongoDBConnection.Database("ecommerce").Collection("orders") // (5)
	_, err = collection.InsertOne(context.Background(),
		bson.M{
			"_id":         eventData.ID,
			"total":       eventData.Total,
			"order_items": eventData.OrderItems,
		},
	)
}
```

## Explicações

1. **Cliente MongoDB**: dependência para persistir projeções.
2. **Contrato do handler**: executado pelo dispatcher com sincronização.
3. **Payload JSON**: exige serialização prévia no produtor do evento.
4. **Parse**: converte payload para struct tipado.
5. **Inserção**: grava pedido e itens na coleção `orders`.

## Boas práticas e observações

- **Estrutura do documento**: mantém `order_items` embutidos para leitura eficiente.
