# docker-compose.yaml (anotado)

## Papel do arquivo
Orquestra serviços de infraestrutura necessários para rodar a camada de leitura (MongoDB) e sua interface de administração.

## Trecho anotado

```yaml
services:
  mongodb:
    image: mongo:latest # (1)
    ports:
      - 27017:27017 # (2)
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: root # (3)
      MONGO_INITDB_ROOT_PASSWORD: example

  mongo-express:
    image: mongo-express:latest # (4)
    ports:
      - 8081:8081
    restart: always
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root # (5)
      ME_CONFIG_MONGODB_ADMINPASSWORD: example
      ME_CONFIG_MONGODB_URL: mongodb://root:example@mongodb:27017/
    depends_on:
      - mongodb # (6)
```

## Explicações

1. **MongoDB**: base usada para armazenar projeções de leitura.
2. **Porta 27017**: exposição local para conexões do app/administrador.
3. **Usuário root**: credenciais básicas para inicialização.
4. **Mongo Express**: UI para visualizar dados/projeções.
5. **Credenciais e URL**: conectam o Mongo Express ao MongoDB.
6. **dependência de serviço**: garante que o MongoDB suba antes do Mongo Express.
