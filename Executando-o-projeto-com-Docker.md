## Inicializar os serviços dependentes

### Rede compartilhada
```
docker network create fasttechfoods-network
```

### Mensageria
```
docker run -d --name fasttechfoods-rabbitmq --hostname messagebroker --network fasttechfoods-network -p 5672:5672 -p 15672:15672 rabbitmq:management-alpine
```

### Banco de dados
```
docker run --name fasttechfoods-kitchen-mongodb `
           --hostname mongodb `
           --network fasttechfoods-network `
           -p 27017:27017 `
           -d `
           mongo:latest

```

```
docker run --name fasttechfoods-mongo-express `
           --hostname mongo-express `
           --network fasttechfoods-network `
           -p 8081:8081 `
           -e ME_CONFIG_MONGODB_SERVER=mongodb `
           -e ME_CONFIG_BASICAUTH_USERNAME=mongoexpress_user `
           -e ME_CONFIG_BASICAUTH_PASSWORD=mongoexpress_password `
           mongo-express
```

### Micro serviço

### Build
```
docker build -t gricardo10/fasttechfoods/kitchen-api -f .\src\Kitchen.Api\Dockerfile .
```

### Push (Kubernetes only)
```
docker push gricardo10/fasttechfoods-ordering-api
```

### Run
```
docker run --name fasttechfoods-kitchen-api `
           --network fasttechfoods-network `
           -p 6001:8080 `
           -e "ASPNETCORE_ENVIRONMENT=Development" `
           -e "ConnectionStrings__MongoDb=mongodb://mongodb:27017" `
           -e "ConnectionStrings__RabbitMq=amqp://messagebroker:5672" `
           -d `
           gricardo10/fasttechfoods/kitchen-api
```