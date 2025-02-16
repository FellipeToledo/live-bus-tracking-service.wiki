### 1. Pré-requisitos
* Java 21
* Maven
* Spring Boot 3.x

### 2. Passos para Executar
* Clone o repositório:
```bash
git clone https://github.com/seu-usuario/live-bus-tracking-service.git
cd live-bus-tracking-service
```

* Configure o endpoint de GPS no arquivo application.yml:
```yaml
gps:
  endpoint: https://endpoint
```

* Execute o projeto:
```bash
mvn spring-boot:run
```