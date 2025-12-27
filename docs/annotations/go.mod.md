# go.mod (anotado)

## Papel do arquivo
Define o módulo Go, a versão da linguagem e as dependências diretas/indiretas do projeto.

## Trecho anotado

```go
module github.com/devfullcycle/cqrs // (1)

go 1.21.1 // (2)

require (
	github.com/go-chi/chi/v5 v5.0.10 // (3)
	github.com/google/uuid v1.3.1 // (4)
	github.com/stretchr/testify v1.8.4 // (5)
	go.mongodb.org/mongo-driver v1.12.1 // (6)
)
```

## Explicações

1. **Módulo raiz**: identifica o caminho do módulo (import path) para o gerenciamento de dependências.
2. **Versão do Go**: define a versão mínima do compilador compatível com o projeto.
3. **chi**: framework HTTP leve, útil para camadas de API (mesmo que não apareça nos trechos principais).
4. **uuid**: gera identificadores únicos para entidades (ex.: `Order`, `Product`).
5. **testify**: utilitários para testes e asserções.
6. **mongo-driver**: integração oficial com MongoDB usada nos handlers e queries.
