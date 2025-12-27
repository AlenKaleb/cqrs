# internal/command/create_product.go (anotado)

## Papel do arquivo
Comando responsável por criar um produto, persistir no MySQL e emitir um evento para projeção no MongoDB.

## Trecho anotado

```go
type CreateProductCommand struct { // (1)
	Repository          domain.ProductRepository
	EventDispatcher     events.EventDispatcherInterface
	ProductCreatedEvent events.EventInterface
}

func (c *CreateProductCommand) Handle(input *CreateProductInput) { // (2)
	product := domain.NewProduct(input.Name, input.Price)
	c.Repository.Save(product)
	c.ProductCreatedEvent.SetPayload(
		CreateProductEventPayload{
			ID:    product.ID,
			Name:  product.Name,
			Price: product.Price,
		},
	)
	c.EventDispatcher.Dispatch(c.ProductCreatedEvent)
}
```

## Explicações

1. **Dependências**: repositório do domínio e dispatcher de eventos.
2. **Fluxo do comando**:
   - cria o produto no domínio,
   - salva no banco de escrita (MySQL),
   - define payload específico para projeção,
   - dispara evento para a camada de leitura.

## Boas práticas e observações

- **Payload explícito**: evita acoplamento direto ao modelo de domínio no lado de leitura.
- **Evento como integração**: reduz dependências entre write e read side.
