# internal/command/repository/product_repository_mysql.go (anotado)

## Papel do arquivo
Repositório concreto para produtos no MySQL (write side).

## Trecho anotado

```go
type ProductRepositoryMysql struct { // (1)
	DB *sql.DB
}

func (r *ProductRepositoryMysql) FindByID(id string) *domain.Product { // (2)
	var product domain.Product
	r.DB.QueryRow("SELECT id, name, price FROM products WHERE id = ?", id).
		Scan(&product.ID, &product.Name, &product.Price)
	return &product
}

func (r *ProductRepositoryMysql) Save(product *domain.Product) { // (3)
	r.DB.Exec("INSERT INTO products (id, name, price) VALUES (?, ?, ?)", product.ID, product.Name, product.Price)
}
```

## Explicações

1. **Wrapper de DB**: mantém `*sql.DB` para executar comandos SQL.
2. **Busca**: usa `QueryRow` para retornar um produto por ID.
3. **Persistência**: grava o produto na tabela `products`.

## Boas práticas e observações

- **Erro silencioso**: as chamadas `Exec/Scan` não tratam erro; em produção, deve-se retornar erros e tratar adequadamente.
