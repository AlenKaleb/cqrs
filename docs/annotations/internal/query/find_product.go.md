# internal/query/find_product.go (anotado)

## Papel do arquivo
Implementa consultas de leitura (query) no MongoDB para produtos projetados.

## Trecho anotado

```go
type FindProductQuery struct { // (1)
	mongoClient *mongo.Client
}

type Product struct { // (2)
	ID    string  `bson:"_id" json:"id"`
	Name  string  `json:"name"`
	Price float64 `json:"price"`
}

func NewFindProductQuery(mongoClient *mongo.Client) *FindProductQuery { // (3)
	return &FindProductQuery{mongoClient: mongoClient}
}
```

## Explicações

1. **Objeto de consulta**: encapsula o cliente MongoDB.
2. **DTO de leitura**: mapeia campos BSON/JSON para a API.
3. **Construtor**: injeta dependência e favorece testes.

## Trecho anotado

```go
func (q *FindProductQuery) FindAll() ([]*Product, error) { // (4)
	collection := q.mongoClient.Database("ecommerce").Collection("products")
	cursor, err := collection.Find(context.TODO(), bson.M{})
	// ...
}

func (q *FindProductQuery) FindByID(id string) (*Product, error) { // (5)
	collection := q.mongoClient.Database("ecommerce").Collection("products")
	f := collection.FindOne(context.TODO(), bson.M{"_id": id})
	// ...
}
```

## Explicações

4. **FindAll**: retorna todos os produtos projetados no MongoDB.
5. **FindByID**: consulta por chave primária (`_id`).

## Boas práticas e observações

- **Read model desacoplado**: `Product` aqui é um DTO de leitura e pode divergir do domínio.
- **Erros tratados**: funções retornam erro para o chamador decidir a estratégia.
