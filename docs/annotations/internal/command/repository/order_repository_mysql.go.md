# internal/command/repository/order_repository_mysql.go (anotado)

## Papel do arquivo
Implementação concreta do repositório de pedidos usando MySQL (write side).

## Trecho anotado

```go
type OrderRepositoryMysql struct { // (1)
	DB *sql.DB
}

func (r *OrderRepositoryMysql) Save(order *domain.Order) { // (2)
	r.DB.Exec("INSERT INTO orders (id, total) VALUES (?, ?)", order.ID, order.Total)
	for _, orderItem := range order.OrderItems {
		r.DB.Exec("INSERT INTO order_items (id, order_id, product_id, quantity, price) VALUES (?, ?, ?, ?, ?)", orderItem.ID, order.ID, orderItem.Product.ID, orderItem.Quantity, orderItem.Price)
	}
}
```

## Explicações

1. **Infraestrutura**: o repositório mantém a conexão `*sql.DB`.
2. **Persistência**:
   - grava o pedido na tabela `orders`.
   - grava cada item na tabela `order_items`.

## Boas práticas e observações

- **Separação de banco**: write side em MySQL, read side em MongoDB.
- **Melhoria possível**: usar transações (`BEGIN/COMMIT`) para garantir atomicidade.
