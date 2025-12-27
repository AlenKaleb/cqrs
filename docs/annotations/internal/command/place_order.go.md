# internal/command/place_order.go (anotado)

## Papel do arquivo
Implementa o comando de criação de pedido no lado de escrita e dispara evento para atualização das projeções.

## Trecho anotado

```go
type PlaceOrderCommand struct { // (1)
	Repository        domain.OrderRepository
	ProductRepository domain.ProductRepository
	EventDispatcher   events.EventDispatcherInterface
	OrderCreatedEvent events.EventInterface
}

func (c *PlaceOrderCommand) Handle(input *PlaceOrderInput) { // (2)
	order := domain.NewOrder()
	for _, itemID := range input.OrderItems {
		product := c.ProductRepository.FindByID(itemID)
		orderItem := domain.NewOrderItem(product, 1, product.Price)
		order.AddOrderItem(orderItem)
	}
	c.Repository.Save(order)
	c.OrderCreatedEvent.SetPayload(order)
	c.EventDispatcher.Dispatch(c.OrderCreatedEvent)
}
```

## Explicações

1. **Injeção de dependências**: repositórios e dispatcher via interfaces, facilitando testes.
2. **Fluxo do comando**:
   - cria pedido (`NewOrder`),
   - busca produtos por ID,
   - cria itens e adiciona ao agregado,
   - persiste no MySQL,
   - publica evento com payload do pedido.

## Boas práticas e observações

- **Segregação de responsabilidades**: o comando não sabe como o evento será tratado.
- **Eventual consistency**: a leitura será atualizada via handlers assíncronos.
