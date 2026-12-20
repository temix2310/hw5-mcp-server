# Отчет по ДЗ 5

Я нарешал на **10**

Окружение: macOS, локально Python 3.12.4 (`python3.14` в системе нет, с 3.12 всё ставится и работает), Docker 29.5.3. Вместо учебной ВМ использовался локальный ноутбук: по критериям на 8 это разрешено.

## 4. Готовый инструмент на localhost

Запуск сервера (терминал 1):

```bash
cd mcp_server/starter
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python server.py --host 127.0.0.1 --port 8000
```

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

- `initialize`: моя команда и ответ

```bash
curl --include \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"temix-curl","version":"1.0"}}}' \
  http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:10:31 GMT
server: uvicorn
content-type: application/json
content-length: 275

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}
```

Сервер вернул версию протокола **2025-11-25**, то есть принял предложенную. Заголовка `Mcp-Session-Id` в ответе нет: сервер работает без сессий, поэтому дальше передаётся только `MCP-Protocol-Version`.

- `notifications/initialized`: моя команда и HTTP-статус

```bash
curl --include \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}' \
  http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 202 Accepted
date: Sun, 20 Dec 2026 18:10:51 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

Статус **202 Accepted**, тело пустое (`content-length: 0`). Это уведомление, поэтому в нём нет `id` и JSON-ответа не будет.

- `tools/list`: моя команда и ответ

```bash
curl --include \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:11:11 GMT
server: uvicorn
content-type: application/json
content-length: 334

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}
```

- `tools/call`: моя команда и ответ

```bash
curl --include \
  --header "Content-Type: application/json" \
  --header "Accept: application/json, text/event-stream" \
  --header "MCP-Protocol-Version: 2025-11-25" \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping","arguments":{}}}' \
  http://127.0.0.1:8000/mcp
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:11:45 GMT
server: uvicorn
content-type: application/json
content-length: 131

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}
```

Результат — **pong**, `isError: false`.

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:

У `ping` схема `{"type":"object","properties":{}}`: в `properties` нет ни одного поля, и `required` тоже отсутствует. Значит, аргументы инструменту не нужны, и в `tools/call` передаётся пустой объект `"arguments": {}`.

## 6. Поиск аудитории на localhost

Код (`starter/tools.py`):

```python
def lookup_club_room(club_id: str) -> str:
    """Найти аудиторию клуба по точному идентификатору"""
    for club in SCHEDULE:
        if club["club_id"] == club_id:
            return club["room"]
    return "Клуб не найден"
```

Сравнение строгое, поэтому поиск чувствителен к регистру. Если клуб не найден, возвращается строка, а не исключение.

Регистрация (`starter/server.py`):

```python
from tools import lookup_club_room, ping
...
    mcp.tool()(ping)
    mcp.tool()(lookup_club_room)
```

- Вывод тестов:

```
$ .venv/bin/python -m unittest discover -s tests -v
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска:

Сервер перезапущен, обмен повторён целиком: `initialize` вернул 200 с версией 2025-11-25, `notifications/initialized` вернул 202 с пустым телом. Общие заголовки вынесены в массивы zsh:

```bash
H=(--header "Content-Type: application/json" --header "Accept: application/json, text/event-stream")
V=(--header "MCP-Protocol-Version: 2025-11-25")
URL=http://127.0.0.1:8000/mcp

curl -s --include "${H[@]}" "${V[@]}" --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' $URL
```

```
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:14:48 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}
```

В списке два инструмента: `ping` и `lookup_club_room`. По `inputSchema` у второго есть обязательный строковый аргумент `club_id`.

- Мои вызовы для `orbit` и `ORBIT` и оба результата:

```bash
curl -s --include "${H[@]}" "${V[@]}" --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' $URL
```

```
HTTP/1.1 200 OK
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

```bash
curl -s --include "${H[@]}" "${V[@]}" --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}' $URL
```

```
HTTP/1.1 200 OK
content-type: application/json
content-length: 175

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}
```

Для `orbit` вернулось **Б-204**, для `ORBIT` — **Клуб не найден**, в обоих случаях `isError: false`.

## 8. Контейнер на ВМ

Контейнер запущен на локальном ноутбуке (macOS, Docker Desktop): по критериям вместо ВМ подходит и он.

`starter/Dockerfile`:

```dockerfile
FROM python:3.14-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY server.py tools.py schedule.json ./

EXPOSE 8000
CMD ["python", "server.py", "--host", "0.0.0.0", "--port", "8000"]
```

- Зависимости ставятся отдельным слоем до копирования кода, поэтому при правках кода они не переустанавливаются.
- В образ попадают только файлы, нужные для работы. `.venv` (он собран под macOS) и тесты не копируются.
- `--host 0.0.0.0` нужен, чтобы сервер внутри контейнера принимал соединения извне.

- Мои команды сборки и запуска:

```bash
docker build -t club-mcp .
docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
```

```
[+] Building 17.1s (10/10) FINISHED                        docker:desktop-linux
 => [1/5] FROM docker.io/library/python:3.14-slim@sha256:f184ac0582d6fbb9  2.6s
 => [2/5] WORKDIR /app                                                     0.1s
 => [3/5] COPY requirements.txt .                                          0.0s
 => [4/5] RUN pip install --no-cache-dir -r requirements.txt               8.4s
 => [5/5] COPY server.py tools.py schedule.json ./                         0.0s
 => exporting to image                                                     1.2s
 => => naming to docker.io/library/club-mcp:latest                         0.0s
b212debf8abc181edac76977ad03b599f506f293970a46d5d4b975c822232637
```

`-p 127.0.0.1:8000:8000` привязывает порт контейнера только к localhost хоста, поэтому наружу MCP-порт не открыт.

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:

```
$ docker ps
CONTAINER ID   IMAGE      COMMAND                  CREATED                  STATUS                  PORTS                      NAMES
b212debf8abc   club-mcp   "python server.py --…"   Less than a second ago   Up Less than a second   127.0.0.1:8000->8000/tcp   club-mcp

$ curl -s --include "${H[@]}" "${V[@]}" --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' $URL
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:16:38 GMT
server: uvicorn
content-type: application/json
content-length: 767

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}

$ curl -s --include "${H[@]}" "${V[@]}" --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}' $URL
HTTP/1.1 200 OK
date: Sun, 20 Dec 2026 18:16:38 GMT
server: uvicorn
content-type: application/json
content-length: 135

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}
```

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):

Клиент: **Claude Code v2.1.353** (CLI), модель Opus 5.5. Контейнер работает на этом же ноутбуке, поэтому SSH-туннель не нужен. Сервер подключён как HTTP MCP-сервер:

```bash
claude mcp add --scope user --transport http club http://127.0.0.1:8000/mcp
```

Диалог шёл в **пустой папке** `~/mcp_demo`, где нет `schedule.json` и кода. Так ассистент не мог подсмотреть ответ в файлах, и аудиторию можно было узнать только через инструмент.

- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

**Вопрос** (без имени функции): «Где встречается клуб с идентификатором orbit?»

Скриншот интерактивного диалога: [screenshot_dialog.png](screenshot_dialog.png). На нём видны вопрос, запись вызова `Called club` и ответ.

Чтобы были видны имя инструмента, аргументы и результат, тот же вопрос задан ещё раз с записью журнала вызовов клиента. Полный журнал: [call_log.jsonl](call_log.jsonl).

```bash
cd ~/mcp_demo
claude -p "Где встречается клуб с идентификатором orbit?" \
  --allowedTools "mcp__club__lookup_club_room" \
  --output-format stream-json --verbose > call_log.jsonl
```

Ключевые события из журнала:

1. Вызов инструмента: имя и аргументы.

```json
{"type":"tool_use","id":"toolu_01GuoVtAHnAUBteAtPRkcZo6","name":"mcp__club__lookup_club_room","input":{"club_id":"orbit"}}
```

```json
"tool_use_meta":[{"id":"toolu_01GuoVtAHnAUBteAtPRkcZo6","display_name":"Lookup Club Room","server_display_name":"Клубное расписание","tool_name":"lookup_club_room"}]
```

2. Результат инструмента.

```json
{"tool_use_id":"toolu_01GuoVtAHnAUBteAtPRkcZo6","type":"tool_result","content":"{\"result\":\"Б-204\"}"}
```

```json
"tool_use_result":{"content":"{\"result\":\"Б-204\"}","_meta":{"io.modelcontextprotocol/serverInfo":{"name":"Клубное расписание","version":"0.1.0"}},"structuredContent":{"result":"Б-204"}}
```

3. Итоговый ответ ассистента.

> Клуб `orbit` встречается в аудитории **Б-204**.

| Что | Значение |
|---|---|
| Клиент | Claude Code v2.1.353 |
| Вопрос | Где встречается клуб с идентификатором orbit? |
| Инструмент | `lookup_club_room` (сервер `club`, «Клубное расписание») |
| Аргументы | `{"club_id": "orbit"}` |
| Результат | `Б-204` |
| Ответ | Клуб `orbit` встречается в аудитории **Б-204**. |

Перед основным вызовом клиент один раз вызвал служебный `ToolSearch` (`select:mcp__club__lookup_club_room`), чтобы загрузить схему MCP-инструмента. Других вызовов и чтения файлов не было.

После демонстрации контейнер остановлен командой `docker stop club-mcp`. ВМ и облачные ресурсы не использовались.
