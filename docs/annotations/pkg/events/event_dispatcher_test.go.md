# pkg/events/event_dispatcher_test.go (anotado)

## Papel do arquivo
Testes do dispatcher de eventos, validando registro, remoção, limpeza e disparo de handlers.

## Trecho anotado

```go
type TestEvent struct { // (1)
	Name    string
	Payload interface{}
}

func (e *TestEvent) GetName() string { // (2)
	return e.Name
}
```

## Explicações

1. **Evento fake**: usado exclusivamente para testes.
2. **Implementação mínima**: atende ao contrato `EventInterface`.

## Trecho anotado

```go
type EventDispatcherTestSuite struct { // (3)
	suite.Suite
	event           TestEvent
	event2          TestEvent
	handler         TestEventHandler
	handler2        TestEventHandler
	handler3        TestEventHandler
	eventDispatcher *EventDispatcher
}

func (suite *EventDispatcherTestSuite) SetupTest() { // (4)
	suite.eventDispatcher = NewEventDispatcher()
	// ...
}
```

## Explicações

3. **Test Suite**: estrutura do `stretchr/suite` para organizar cenários.
4. **Setup**: inicializa estado limpo antes de cada teste.

## Trecho anotado

```go
func (suite *EventDispatcherTestSuite) TestEventDispatcher_Register() { // (5)
	err := suite.eventDispatcher.Register(suite.event.GetName(), &suite.handler)
	// ...
}

func (suite *EventDispatcherTestSuite) TestEventDispatch_Dispatch() { // (6)
	eh := &MockHandler{}
	eh.On("Handle", &suite.event)
	// ...
	suite.eventDispatcher.Dispatch(&suite.event)
}
```

## Explicações

5. **Registro**: valida quantidade de handlers por evento.
6. **Dispatch**: usa mocks para garantir que handlers são chamados.

## Boas práticas e observações

- **Mocks**: isolam o dispatcher de implementações reais de handlers.
