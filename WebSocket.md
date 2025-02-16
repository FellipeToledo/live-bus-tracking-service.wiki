O WebSocket está disponível em ws://localhost:8080/gps-updates. Os clientes recebem atualizações em tempo real no formato JSON.

### Exemplo de Mensagem WebSocket

```json
{
    "ordem": "C27069",
    "latitude": -22.8575,
    "longitude": -43.35285,
    "datahora": "2024-02-14 16:50:00",
    "velocidade": 0,
    "linha": "928",
    "datahoraenvio": "2024-02-14 16:51:08",
    "datahoraservidor": "2024-02-14 16:51:13"
}
```