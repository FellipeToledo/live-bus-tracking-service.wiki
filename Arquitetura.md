O **Live Bus Tracking Service** é composto pelos seguintes componentes principais:

1. **Polling Service**: Faz requisições periódicas ao endpoint de GPS.
2. **Data Processor**: Processa os dados recebidos, aplicando regras de negócio.
3. **WebSocket Server**: Notifica clientes em tempo real sobre as atualizações.

### 1. Diagrama de Arquitetura

```plaintext
+-------------------+       +-------------------+       +-------------------+
| Endpoint de GPS   | ----> | Live Bus Tracking | ----> | Clientes WebSocket|
| (API Externa)     |       | Service           |       | (ex: Bus Tracker  |
+-------------------+       +-------------------+       | API Gateway)      |
                                                       +-------------------+