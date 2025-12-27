# internal/command/event/order_created.go (anotado)

## Papel do arquivo
Define o evento de domínio disparado quando um pedido é criado.

## Trecho anotado

```go
type OrderCreatedEvent struct { // (1)
	Name    string
	Payload interface{}
}

func NewOrderCreatedEvent() *OrderCreatedEvent { // (2)
	return &OrderCreatedEvent{
		Name: "OrderCreatedEvent",
	}
}

func (e *OrderCreatedEvent) SetPayload(payload interface{}) { // (3)
	e.Payload = payload
}

func (e *OrderCreatedEvent) GetDateTime() time.Time { // (4)
	return time.Now()
}
```

## Explicações

1. **Estrutura do evento**: nome e payload genérico.
2. **Construtor**: fixa o nome do evento para registro no dispatcher.
3. **Payload**: permite transportar dados do pedido.
4. **Timestamp**: registra o momento do evento.

## Boas práticas e observações

- **Payload genérico** (`interface{}`) aumenta flexibilidade, mas reduz segurança de tipo; uma abordagem alternativa é usar tipos fortes ou serialização explícita.
