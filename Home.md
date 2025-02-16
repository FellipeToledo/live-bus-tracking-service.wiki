# Live Bus Tracking Service 🚌

O **Live Bus Tracking Service** é um microserviço empresarial responsável por coletar dados de GPS de ônibus em tempo real, aplicar regras de negócio e notificar clientes via WebSocket. Este documento fornece uma visão detalhada do projeto, incluindo funcionalidades, arquitetura, configuração e boas práticas.

---



---

## 2. Funcionalidades

- **Coleta de Dados**: Faz polling periódico em um endpoint de GPS para coletar dados de localização de ônibus.
- **Processamento de Dados**: Aplica regras de negócio, como conversão de tipos e divisão de mensagens em lotes.
- **Notificação em Tempo Real**: Envia dados processados para clientes conectados via WebSocket.

---

## 3. Arquitetura do Projeto

O **Live Bus Tracking Service** é composto pelos seguintes componentes principais:

1. **Polling Service**: Faz requisições periódicas ao endpoint de GPS.
2. **Data Processor**: Processa os dados recebidos, aplicando regras de negócio.
3. **WebSocket Server**: Notifica clientes em tempo real sobre as atualizações.

### Diagrama de Arquitetura

```plaintext
+-------------------+       +-------------------+       +-------------------+
| Endpoint de GPS   | ----> | Live Bus Tracking | ----> | Clientes WebSocket|
| (API Externa)     |       | Service           |       | (ex: Bus Tracker  |
+-------------------+       +-------------------+       | API Gateway)      |
                                                       +-------------------+