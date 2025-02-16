# Live Bus Tracking Service 🚌

O **Live Bus Tracking Service** é um microserviço empresarial responsável por coletar dados de GPS de ônibus em tempo real, aplicar regras de negócio e notificar clientes via WebSocket. Este documento fornece uma visão detalhada do projeto, incluindo funcionalidades, arquitetura, configuração e boas práticas.

---

## 1. Visão Geral

O **Live Bus Tracking Service** faz polling em um endpoint de GPS público, coleta dados de localização de ônibus, aplica regras de negócio e notifica clientes em tempo real via WebSocket. Ele foi desenvolvido em **Java 21** com **Spring Boot** e segue as melhores práticas de arquitetura de microserviços.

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