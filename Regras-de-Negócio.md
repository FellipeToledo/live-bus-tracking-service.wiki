a. Conversão de Dados com ObjectMapper
* Os dados retornados pelo endpoint de GPS estão no formato text/html. O serviço usa a biblioteca Jackson (ObjectMapper) para converter esses dados em objetos Java (GpsDataDTO).
* O módulo jackson-datatype-jsr310 é utilizado para suportar tipos de data/hora do Java 8, como LocalDateTime.

b. Envio de Dados em Batch
* Para evitar problemas com mensagens grandes, os dados são divididos em lotes menores antes de serem enviados via WebSocket.
* O tamanho do lote é configurável e atualmente definido como 100 registros por mensagem.