# pkg/events/event_dispatcher.go (anotado)

## Papel do arquivo
Implementa o dispatcher que registra handlers e dispara eventos concorrentemente.

## Trecho anotado

```go
var ErrHandlerAlreadyRegistered = errors.New("handler already registered") // (1)

type EventDispatcher struct { // (2)
	handlers map[string][]EventHandlerInterface
}

func NewEventDispatcher() *EventDispatcher { // (3)
	return &EventDispatcher{
		handlers: make(map[string][]EventHandlerInterface),
	}
}
```

## Explicações

1. **Erro de duplicidade**: evita registrar o mesmo handler duas vezes.
2. **Mapa de handlers**: chave é o nome do evento.
3. **Construtor**: inicializa o mapa interno.

## Trecho anotado

```go
func (ev *EventDispatcher) Dispatch(event EventInterface) error { // (4)
	if handlers, ok := ev.handlers[event.GetName()]; ok {
		wg := &sync.WaitGroup{}
		for _, handler := range handlers {
			wg.Add(1)
			go handler.Handle(event, wg)
		}
		wg.Wait()
	}
	return nil
}
```

## Explicações

4. **Dispatch concorrente**: cada handler roda em goroutine, com `WaitGroup` para aguardar todos.

## Trecho anotado

```go
func (ed *EventDispatcher) Register(eventName string, handler EventHandlerInterface) error { // (5)
	if _, ok := ed.handlers[eventName]; ok {
		for _, h := range ed.handlers[eventName] {
			if h == handler {
				return ErrHandlerAlreadyRegistered
			}
		}
	}
	ed.handlers[eventName] = append(ed.handlers[eventName], handler)
	return nil
}
```

## Explicações

5. **Registro de handlers**: previne duplicações para o mesmo evento.

## Boas práticas e observações

- **Concorrência**: útil para handlers independentes, mas exige que eles sejam thread-safe.
- **Remoção/Clear**: permitem testes isolados e reconfiguração em runtime.
