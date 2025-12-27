# internal/command/event/product_created.go (anotado)

## Papel do arquivo
Define o evento disparado após a criação de um produto.

## Trecho anotado

```go
type ProductCreated struct { // (1)
	Name    string
	Payload interface{}
}

func NewProductCreated() *ProductCreated { // (2)
	return &ProductCreated{
		Name: "ProductCreated",
	}
}

func (e *ProductCreated) GetPayload() interface{} { // (3)
	return e.Payload
}
```

## Explicações

1. **Estrutura do evento**: contém metadados e conteúdo (payload).
2. **Construtor**: garante nome consistente para registro em handlers.
3. **Getter do payload**: padrão necessário pela interface de eventos.

## Boas práticas e observações

- **Nome de evento**: deve ser estável, pois é a chave de roteamento no dispatcher.
