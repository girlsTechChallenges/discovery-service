# Discovery Service

Serviço de descoberta usando Spring Cloud Netflix Eureka Server.

## Tecnologias

- Java 17
- Spring Boot 3.2.2
- Spring Cloud 2023.0.0
- Maven
- Netflix Eureka Server
- Spring Cloud Config
- Spring Boot Actuator

## Como executar

```bash
mvn spring-boot:run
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
- Expor endpoints do Actuator para monitoramento
