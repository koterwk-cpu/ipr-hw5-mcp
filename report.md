# Отчет по ДЗ 5

Котлечков Егор
Я нарешал на 10.

## 4. Готовый инструмент на localhost

- `initialize`:

Команда
```bash
 curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream'   -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {
        "name": "client",
        "version": "1.0.0"
      }
    }
  }'
```
Ответ
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 10:52:26 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```
- `notifications/initialized`:

Команда
```bash
curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25'  -d '
{
  "jsonrpc": "2.0",
  "method": "notifications/initialized"
}'
```
Ответ
```
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 11:28:05 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
- `tools/list`:

Команда
```bash
curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25'  -d '
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list"
}'
```
Ответ
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 11:48:26 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```
- `tools/call`:

Команда

```bash
curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25'  -d '
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "ping",
    "arguments": {}
  }
}'
```
Ответ
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 11:56:09 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```
- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

```
"inputSchema": {
                    "properties": {},
                    "type": "object",
                    "title": "pingArguments"
                },
```
В `inputSchema` поле "properties" пустое, поэтому у `ping` нет аргументов, значит, передаем пустой объект.

## 6. Поиск аудитории на localhost

- Вывод тестов:

До реализации:
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ...
  test_all_clubs (test_lookup.LookupTests.test_all_clubs) (club_id='orbit') ... ERROR
  test_all_clubs (test_lookup.LookupTests.test_all_clubs) (club_id='rook') ... ERROR
  test_all_clubs (test_lookup.LookupTests.test_all_clubs) (club_id='prism') ... ERROR
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ERROR
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ERROR
test_ping (test_ping.PingTests.test_ping) ... ok
```
После:
```
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.001s

OK
```

- Список инструментов после регистрации поиска:

```bash
curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25'  -d '
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/list"
}'
```
Появился новый инструмент "Найти аудиторию клуба по точному идентификатору".
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:31:14 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":7,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

```bash
curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25'  -d '
{
  "jsonrpc": "2.0",
  "id": 8,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "orbit"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:41:34 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":8,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```


```bash
curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25'  -d '
{
  "jsonrpc": "2.0",
  "id": 9,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 12:47:37 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":9,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 8. Контейнер на ноутбуке

- Мои команды сборки и запуска:

```bash
docker build -t mcp .
```

```bash
docker run --name "mcp_server" -p 127.0.0.1:8000:8000 -d mcp
```
```
cd0b9bc214a090de8fe05d3cc2c30fcf9aba70c312feb48d0b16d1eab7753efa
```

- Вывод одного сеанса: `docker ps`, список инструментов и вызов поиска с результатом:
```bash
docker ps
```
```
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                      NAMES
cd0b9bc214a0   16fbed70305b   "python server.py --…"   3 minutes ago   Up 3 minutes   127.0.0.1:8000->8000/tcp   mcp_server
```

```bash
curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25'  -d '
{
  "jsonrpc": "2.0",
  "id": 10,
  "method": "tools/list"
}'
```
```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:32:49 GMT
server: uvicorn
content-type: application/json
content-length: 768

{"jsonrpc":"2.0","id":10,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

```bash
curl -i -s -X POST 'http://127.0.0.1:8000/mcp' -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' -H 'MCP-Protocol-Version: 2025-11-25'  -d '
{
  "jsonrpc": "2.0",
  "id": 11,
  "method": "tools/call",
  "params": {
    "name": "lookup_club_room",
    "arguments": {
      "club_id": "ORBIT"
    }
  }
}'
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 13:34:54 GMT
server: uvicorn
content-type: application/json
content-length: 176

{"jsonrpc":"2.0","id":11,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):

В качестве MCP-клиента использовалось расширение Cline 4.1.30
для VS Code. В качестве языковой модели использовал локальную
Qwen3 0.6B, запущенную через Ollama.

MCP-сервер запущен в Docker-контейнере на локальном ноутбуке
с использованием WSL2. Подключение осуществлено через
Streamable HTTP по адресу `http://127.0.0.1:8000/mcp`.
Сервер добавлен в конфигурационный файл Cline
`cline_mcp_settings.json`.

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

![Демонстрация работы MCP-сервера](<screenshots/Диалог с ассистентом.png>)