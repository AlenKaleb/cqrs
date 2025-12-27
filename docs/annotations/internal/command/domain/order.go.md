# internal/command/domain/order.go (anotado)

## Papel do arquivo
Define entidades do domínio e contratos de repositório para o lado de escrita (command). É a base do modelo de negócio independente de infraestrutura.

## Trecho anotado

```go
type OrderRepository interface { // (1)
	Save(order *Order)
}

type ProductRepository interface { // (2)
	Save(product Product)
	FindByID(id string) Product
}

type Order struct { // (3)
	ID         string
	Total      float64
	OrderItems []OrderItem
}

func NewOrder() *Order { // (4)
	return &Order{
		ID: uuid.New().String(),
	}
}
```

## Explicações

1. **Interface de repositório de pedidos**: abstrai persistência (MySQL hoje) e permite trocar implementação.
2. **Interface de repositório de produtos**: separa o domínio da fonte de dados.
3. **Entidade Order**: representa o agregado de pedido e seus itens.
4. **Fábrica com UUID**: garante identidade única sem depender do banco.

## Trecho anotado

```go
type Product struct { // (5)
	ID    string
	Name  string
	Price float64
}

func NewProduct(name string, price float64) Product { // (6)
	return Product{
		ID:    uuid.New().String(),
		Name:  name,
		Price: price,
	}
}
```

## Explicações

5. **Entidade Product**: item comercial vendido.
6. **Construtor**: encapsula criação e validações futuras.

## Trecho anotado

```go
type OrderItem struct { // (7)
	ID       string
	Product  Product
	Quantity int
	Price    float64
}

func NewOrderItem(product Product, quantity int, price float64) OrderItem { // (8)
	return OrderItem{
		ID:       uuid.New().String(),
		Product:  product,
		Quantity: quantity,
		Price:    price,
	}
}

func (o *Order) AddOrderItem(orderItem OrderItem) { // (9)
	o.OrderItems = append(o.OrderItems, orderItem)
}
```

## Explicações

7. **OrderItem**: item do pedido, com preço e quantidade.
8. **Construtor do item**: centraliza criação e geração de ID.
9. **Comportamento do agregado**: encapsula adição de itens.

## Trecho anotado

```go
func (o *Order) GetTotal() float64 { // (10)
	var total float64
	for _, item := range o.OrderItems {
		total += item.Price * float64(item.Quantity)
	}
	return total
}
```

## Explicações

10. **Cálculo derivado**: total do pedido é uma derivação dos itens (evita inconsistências).
