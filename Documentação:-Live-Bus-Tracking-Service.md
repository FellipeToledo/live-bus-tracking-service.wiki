# Live Bus Tracking Service

## Visão Geral do Projeto
O Live Bus Tracking Service é um microserviço desenvolvido em Java 21 com Spring Boot que:
* Faz polling em um endpoint de GPS para coletar dados de localização de ônibus em tempo real.
* Aplica regras de negócio para processar os dados.
* Notifica clientes via WebSocket com os dados atualizados.

O objetivo é fornecer dados de localização de ônibus em tempo real para sistemas clientes, como aplicativos de monitoramento ou painéis de controle.

##  Passo a Passo do Desenvolvimento
### Passo 1: Definição dos Requisitos
* Coleta de Dados: Fazer polling em um endpoint de GPS público.
* Processamento de Dados: Aplicar regras de negócio, como filtragem e transformação dos dados.
* Notificação em Tempo Real: Enviar dados atualizados para clientes via WebSocket.
* Escalabilidade: Garantir que o serviço seja eficiente e capaz de lidar com grandes volumes de dados.

### Passo 2: Configuração do Projeto
1. Criação do Projeto Spring Boot:
* Usamos o Spring Initializr para criar o projeto com as seguintes dependências:
* Spring Web: Para requisições HTTP.
* Spring WebSocket: Para notificações em tempo real.
* Spring Scheduling: Para agendar o polling periódico.
* Jackson Datatype JSR310: Para suporte a datas do Java 8.
* Spring Boot Actuator: Para monitoramento do serviço.

2. Estrutura de Pastas:

```bash
 live-bus-tracking-service/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── azvtech/
│   │   │           ├── config/                  # Configurações do projeto
│   │   │           ├── dto/                     # Objetos de Transferência de Dados (DTOs)
│   │   │           ├── handler/                 # Handler do WebSocket
│   │   │           ├── service/                 # Lógica de negócio
│   │   │           ├── utils/                   # Utilitários
│   │   │           └── LiveBusTrackingServiceApplication.java  # Classe principal
│   │   └── resources/
│   │       └── application.yml                  # Configurações do Spring Boot
│   └── test/                                    # Testes unitários e de integração
├── pom.xml                                      # Configuração do Maven
└── README.md                                    # Documentação do projeto
```

### Passo 3: Implementação do Polling
1. Classe GpsPollingService:
* Responsável por fazer polling no endpoint de GPS.
* Usa o RestTemplate para fazer requisições HTTP.
* Aplica regras de negócio, como filtragem de dados e conversão de tipos.

Código Inicial:
```java
@Service
public class GpsPollingService {

    private final RestTemplate restTemplate = new RestTemplate();
    private static final String GPS_ENDPOINT = "https://dados.mobilidade.rio/gps/sppo";

    @Scheduled(fixedRate = 10000) // Polling a cada 10 segundos
    public void checkForUpdates() {
        try {
            Map<String, Object> newData = fetchGpsData();
            if (newData != null) {
                processData(newData);
            }
        } catch (Exception e) {
            System.err.println("Erro ao buscar dados de GPS: " + e.getMessage());
        }
    }

    private Map<String, Object> fetchGpsData() {
        return restTemplate.getForObject(GPS_ENDPOINT, Map.class);
    }

    private void processData(Map<String, Object> data) {
        // Aplicar regras de negócio e notificar clientes
    }
}
```

### Passo 4: Implementação do WebSocket
1. Classe GpsWebSocketHandler:

* Responsável por gerenciar conexões WebSocket e enviar dados para os clientes.

Código Inicial:
```java
@Component
public class GpsWebSocketHandler extends TextWebSocketHandler {

    private final List<WebSocketSession> sessions = new CopyOnWriteArrayList<>();

    @Override
    public void afterConnectionEstablished(WebSocketSession session) {
        sessions.add(session);
        System.out.println("Novo cliente conectado: " + session.getId());
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) {
        System.out.println("Mensagem recebida: " + message.getPayload());
    }

    public void broadcastUpdate(Object data) {
        for (WebSocketSession session : sessions) {
            try {
                session.sendMessage(new TextMessage(data.toString()));
            } catch (IOException e) {
                sessions.remove(session);
            }
        }
    }
}
```
2. Configuração do WebSocket:

* Registra o GpsWebSocketHandler e define o endpoint do WebSocket.

Código:
```java
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    @Autowired
    private GpsWebSocketHandler webSocketHandler;

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(webSocketHandler, "/gps-updates").setAllowedOrigins("*");
    }
}
```

### Passo 5: Refatoração para Melhorar o Formato dos Dados
1. Problema Identificado:
* Os dados retornados pelo WebSocket estavam no formato incorreto:
* Latitude e longitude como strings com vírgulas.
* Datas como arrays de números.

2. Solução:
* Criamos a classe GpsDataDTO para representar os dados de forma estruturada.
* Configuramos o ObjectMapper para serializar as datas no formato ISO-8601.

Código Refatorado:
```java
public class GpsDataDTO {

    private String ordem;
    private double latitude;
    private double longitude;
    private LocalDateTime datahora;
    private int velocidade;
    private String linha;
    private LocalDateTime datahoraenvio;
    private LocalDateTime datahoraservidor;

    // Getters e Setters
}
```

3. Ajustes no GpsPollingService:
* Convertemos os dados recebidos do endpoint de GPS para objetos GpsDataDTO.
* Adicionamos logs para verificar o formato dos dados antes de enviá-los via WebSocket.

Código:
```java
private void processData(Map<String, GpsDataDTO> data) {
    if (data == null || data.isEmpty()) {
        System.out.println("Dados inválidos ou vazios recebidos.");
        return;
    }

    // Log do primeiro objeto da lista
    GpsDataDTO firstObject = data.values().iterator().next();
    System.out.println("Primeiro objeto da lista: " + firstObject);

    // Notificar clientes via WebSocket
    webSocketHandler.broadcastUpdate(data.values());
}
```

### Passo 6: Testes e Validações
1. Testes Manuais:
* Usamos o WebSocket King e o Postman para testar a conexão WebSocket e verificar o formato dos dados.

2. Logs:
* Adicionamos logs em pontos estratégicos para monitorar o fluxo de dados e identificar problemas.

3. Resultados:
* Os dados foram enviados no formato esperado:

```json
[
    {
        "ordem": "C47991",
        "latitude": -22.93827,
        "longitude": -43.34925,
        "datahora": "2025-02-18T12:27:03",
        "velocidade": 5,
        "linha": "2112",
        "datahoraenvio": "2025-02-18T12:27:12",
        "datahoraservidor": "2025-02-18T12:27:20"
    }
]
```

### Passo 7: Melhorias Futuras
1. Paginação e Filtros:
* Implementar endpoints RESTful para consultas paginadas e filtradas.

2. Segurança:
* Adicionar autenticação e autorização para proteger o WebSocket.

3. Monitoramento:
* Integrar com ferramentas como Prometheus e Grafana para monitoramento em tempo real.

### Conclusão
O Live Bus Tracking Service foi desenvolvido seguindo boas práticas de arquitetura de microserviços. A refatoração garantiu que os dados sejam enviados no formato ideal, facilitando o consumo pelos clientes.