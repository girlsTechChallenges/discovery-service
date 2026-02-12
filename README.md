# Discovery Service

Serviço de descoberta usando Spring Cloud Netflix Eureka Server.

## Tecnologias

- Java 17
- Spring Boot 3.4.2
- Spring Cloud 2024.0.0
- Maven
- Netflix Eureka Server
- Spring Cloud Config Client
- Spring Boot Actuator
- Docker

## Como executar

### Com Maven
```bash
mvn spring-boot:run
```

### Com Docker
```bash
# Build da imagem
docker build -t discovery-service:latest .

# Executar container
docker run -p 8761:8761 discovery-service:latest
```

O serviço estará disponível em: http://localhost:8761

## Endpoints

- **Eureka Dashboard**: http://localhost:8761
- **Health Check**: http://localhost:8761/actuator/health
- **Metrics**: http://localhost:8761/actuator/metrics
- **Info**: http://localhost:8761/actuator/info

## Configuração

O serviço está configurado para:
- Não se registrar como cliente (register-with-eureka: false)
- Não buscar registro de outros serviços (fetch-registry: false)
- Self-preservation desabilitado para ambiente de desenvolvimento
- Intervalo de eviccão de 15 segundos
- Preferência por endereço IP ao invés de hostname
- Expor endpoints do Actuator para monitoramento
- Integração opcional com Spring Cloud Config Server (http://localhost:8888)
