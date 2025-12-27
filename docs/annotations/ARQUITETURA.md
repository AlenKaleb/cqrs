# Arquitetura e conceitos (CQRS + Eventos)

Este projeto implementa **CQRS (Command Query Responsibility Segregation)** com **eventos de domínio** e uma camada de **event dispatcher** para desacoplar escrita e leitura. Em alto nível:

- **Write side (command)**: comandos criam/modificam estado em um banco relacional (MySQL).
- **Read side (query)**: projeções são armazenadas em MongoDB para consultas rápidas.
- **Eventos** conectam esses dois lados, permitindo atualização assíncrona de projeções.

## Principais conceitos

- **CQRS**: separa comandos (mutação) e consultas (leitura). No código, isso está dividido em `internal/command` e `internal/query`.
- **Eventos de domínio**: `ProductCreated` e `OrderCreatedEvent` carregam dados relevantes para disparar handlers.
- **Dispatcher de eventos**: `pkg/events/EventDispatcher` permite registrar handlers por nome de evento e dispará-los concorrentemente.
- **Repositórios**: isolam acesso a banco de dados, permitindo trocar implementação sem afetar o domínio.

## Padrões e boas práticas observadas

- **Inversão de Dependência**: comandos dependem de interfaces (`OrderRepository`, `ProductRepository`), não de implementações concretas.
- **Separação de responsabilidades**:
  - `internal/command/domain` concentra as regras do domínio.
  - `internal/command/repository` integra com MySQL.
  - `internal/command/event/handler` escreve projeções no MongoDB.
  - `internal/query` fornece consultas para as projeções.
- **Concorrência controlada**: handlers de eventos usam `sync.WaitGroup` para garantir conclusão antes de retornar.
- **Modelos de projeção**: structs em `internal/query` e handlers definem a forma esperada dos documentos no MongoDB.

## Fluxo típico (exemplo: criação de produto)

1. **Command** (`CreateProductCommand.Handle`) cria um produto e salva no MySQL.
2. O comando publica um **evento** (`ProductCreated`) com o payload necessário.
3. O **dispatcher** chama o handler registrado.
4. O **handler** persiste uma projeção em MongoDB.
5. **Queries** (`FindProductQuery`) consultam a projeção no MongoDB.

## Observações importantes

- Os eventos e handlers dependem de um **payload serializado**, no caso do código atual, `[]byte`. Essa decisão afeta fortemente o contrato entre produtores e consumidores.
- A consistência entre write side e read side é **eventual**, característica comum em arquiteturas CQRS com eventos.

Nos arquivos a seguir, cada módulo é explicado tecnicamente com anotações.
