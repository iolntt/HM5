# Отчет по ДЗ 5

Я нарешал на **<10>**

## 4. Готовый инструмент на localhost

- `initialize`: "protocolVersion":"2025-11-25"

curl --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-client","version":"1.0.0"}}}' http://127.0.0.1:8000/mcp

- `notifications/initialized`: 

curl --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' http://127.0.0.1:8000/mcp

HTTP/1.1 202 Accepted


- `tools/list`: "inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping", те аргументов нет 

curl --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' http://127.0.0.1:8000/mcp

- `tools/call`: {"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}%  

curl --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' http://127.0.0.1:8000/mcp


- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

"name":"ping", "properties":{}

## 6. Поиск аудитории на localhost

- Вывод тестов:

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK

- Список инструментов после регистрации поиска: ping и lookup_club_room 

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}


- Мои вызовы для `orbit` и `ORBIT` и оба результата:

curl --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' http://127.0.0.1:8000/mcp

HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 20:05:15 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}




curl --include --header "Content-Type: application/json" --header "Accept: application/json, text/event-stream" --header "MCP-Protocol-Version: 2025-11-25" --data '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' http://127.0.0.1:8000/mcp
HTTP/1.1 200 OK
date: Sat, 19 Dec 2026 20:05:42 GMT
server: uvicorn
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":5,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:



cd ~/mcp_server/starter
cp Dockerfile.example Dockerfile
ssh -i ~/.ssh/id_ed25519 iolantt@81.26.181.106 "mkdir -p ~/starter"
scp -i ~/.ssh/id_ed25519 -r . iolantt@81.26.181.106:~/starter/


cd ~/starter
docker build -t starter .
docker run -d --name starter -p 127.0.0.1:8000:8000



- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                      NAMES
0198a0d79c39   starter   "uvicorn server:crea…"   8 seconds ago   Up 7 seconds   127.0.0.1:8000->8000/tcp   starter


{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

curl -s -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "Mcp-Session-Id: ВСТАВЬТЕ_ID" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'

  
{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}





## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):  VS Code с расширением Continue, режим Agent.
MCP-сервер запущен на ВМ
SSH-туннель: ssh -N -L 127.0.0.1:18000:127.0.0.1:8000 iolantt@VM_IP
в config.yaml: http://127.0.0.1:18000/mcp

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

Вопрос: «Find the club room with the identifier orbit»
Вызванный инструмент: lookup_club_room
Аргументы: club_id: "orbit"
Результат вызова: B-204
Итоговый ответ ассистента: «The club room with the identifier "orbit" is located at room B-204».