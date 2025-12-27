# pkg/events/interfaces.go (anotado)

## Papel do arquivo
Define contratos para eventos, handlers e dispatcher. É o núcleo de integração assíncrona da arquitetura.

## Trecho anotado

```go
type EventInterface interface { // (1)
	GetName() string
	GetDateTime() time.Time
	GetPayload() interface{}
	SetPayload(payload interface{})
}

type EventHandlerInterface interface { // (2)
	Handle(event EventInterface, wg *sync.WaitGroup)
}

type EventDispatcherInterface interface { // (3)
	Register(eventName string, handler EventHandlerInterface) error
	Dispatch(event EventInterface) error
	Remove(eventName string, handler EventHandlerInterface) error
	Has(eventName string, handler EventHandlerInterface) bool
	Clear() error
}
```

## Explicações

1. **Contrato do evento**: nome, data e payload tornam o evento rastreável e transportável.
2. **Contrato do handler**: padroniza tratamento de eventos com sincronização.
3. **Contrato do dispatcher**: gerencia registro, disparo e limpeza de handlers.

## Boas práticas e observações

- **Interfaces** reduzem acoplamento e facilitam testes com mocks.
