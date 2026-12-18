# Отчет по ДЗ 5

Я нарешал на **10 баллов**

## 4. Готовый инструмент на localhost

1. initialize
```text
Команда:
curl -i -X POST http://127.0.0.1:8000/mcp \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    --json '{
        "jsonrpc": "2.0",
        "id": 1,
        "method": "initialize",
        "params": {
            "protocolVersion": "2025-11-25",
            "capabilities": {},
            "clientInfo": {
                "name": "curl",
                "version": "1.0.0"
            }
        }
    }'
    
Результат:
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 06:06:44 GMT
server: uvicorn
content-type: application/json
content-length: 275

{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "capabilities": {
      "prompts": {
        "listChanged": false
      },
      "resources": {
        "listChanged": false,
        "subscribe": false
      },
      "tools": {
        "listChanged": false
      }
    },
    "protocolVersion": "2025-11-25",
    "serverInfo": {
      "name": "Клубное расписание",
      "version": "0.1.0"
    }
  }
}
```
По сути та же команда, что в инструкции, но без лишних полей.
Клиент указан, как curl, так как мы его используем для взаимодействия
с сервером. Сервер вернул версию протокола 2025-11-25, как мы и
просили
2. notifications/initialized
```text
Команда:
curl -i -X POST http://127.0.0.1:8000/mcp \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    --json '{
        "jsonrpc": "2.0",
        "method": "notifications/initialized"
    }'
    
Результат:    
HTTP/1.1 202 Accepted
date: Thu, 17 Dec 2026 17:09:51 GMT
server: uvicorn
content-type: application/json
content-length: 0
```
Такая же команда указана в инструкции
3. tools/list
```text
Команда:
curl -i -X POST http://127.0.0.1:8000/mcp \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    --json '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "tools/list"
    }'
Результат:
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 06:14:02 GMT
server: uvicorn
content-type: application/json
content-length: 334

{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      }
    ]
  }
} 
```
Видим, что ping не требует аргументов, так как в inputSchema поле
properties пустое(содержит пустой мап)
4. tools/call
```text
Команда:
curl -i -X POST http://127.0.0.1:8000/mcp \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    --json '{
        "jsonrpc": "2.0",
        "id": 3,
        "method": "tools/call",
        "params": {
            "name": "ping",
            "arguments": {}
        }
    }'
Результат:
HTTP/1.1 200 OK
date: Fri, 18 Dec 2026 06:11:00 GMT
server: uvicorn
content-type: application/json
content-length: 131

{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": [
      {
        "text": "pong",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "pong"
    }
  }
}
```
Используем метод tools/call для вызова ping. В content можем найти
pong, который является текстом

P.S: здесь json отформатированы через | jq

## 6. Поиск аудитории на localhost

- Вывод тестов:
```text
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```
- Список инструментов после регистрации поиска:
```text
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```
- Мои вызовы для `orbit` и `ORBIT` и оба результата:

Для `orbit`:
```text
Команда:
curl -X POST http://127.0.0.1:8000/mcp \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    --json '{
        "jsonrpc": "2.0",
        "id": 4,
        "method": "tools/call",
        "params": {
            "name": "lookup_club_room",
            "arguments": {
                "club_id": "orbit"
            }
        }
    }' | jq
    
Результат:
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```
Для `ORBIT`:
```text
Команда:
curl -X POST http://127.0.0.1:8000/mcp \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    --json '{
        "jsonrpc": "2.0",
        "id": 5,
        "method": "tools/call",
        "params": {
            "name": "lookup_club_room",
            "arguments": {
                "club_id": "ORBIT"
            }
        }
    }' | jq
    
Результат:
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "content": [
      {
        "text": "Клуб не найден",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Клуб не найден"
    }
  }
}
```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:

Сборка image: sudo docker build -t mcp-server .

Запуск контейнера: 
```text
sudo docker run -d \
    --name mcp-server \
    -p 127.0.0.1:8000:8000 \
    mcp-server
```
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов 
поиска с результатом:

Результат `docker ps`:
```text
CONTAINER ID   IMAGE        COMMAND                  CREATED         STATUS         PORTS                      NAMES
af0ade0822d0   mcp-server   "python server.py --…"   3 minutes ago   Up 3 minutes   127.0.0.1:8000->8000/tcp   mcp-server
```

Просмотр всех инструментов на сервере:
```text
torba_alexander@vm-1:~$ curl -X POST http://127.0.0.1:8000/mcp \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    --json '{
        "jsonrpc": "2.0",
        "id": 2,
        "method": "tools/list"
    }' | jq
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100    848 100    767 100     81 195.9k  21193                              0
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "tools": [
      {
        "description": "Проверить связь с сервером",
        "inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
        "name": "ping",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "pingOutput"
        }
      },
      {
        "description": "Найти аудиторию клуба по точному идентификатору",
        "inputSchema": {
          "properties": {
            "club_id": {
              "title": "Club Id",
              "type": "string"
            }
          },
          "required": [
            "club_id"
          ],
          "type": "object",
          "title": "lookup_club_roomArguments"
        },
        "name": "lookup_club_room",
        "outputSchema": {
          "properties": {
            "result": {
              "title": "Result",
              "type": "string"
            }
          },
          "required": [
            "result"
          ],
          "type": "object",
          "title": "lookup_club_roomOutput"
        }
      }
    ]
  }
}
```

Вызов той же самой команды, что и для `orbit` на 6 баллов:
```text
torba_alexander@vm-1:~$ curl -X POST http://127.0.0.1:8000/mcp \
    -H "Accept: application/json, text/event-stream" \
    -H "MCP-Protocol-Version: 2025-11-25" \
    --json '{
        "jsonrpc": "2.0",
        "id": 4,
        "method": "tools/call",
        "params": {
            "name": "lookup_club_room",
            "arguments": {
                "club_id": "orbit"
            }
        }
    }' | jq
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100    363 100    135 100    228  18889  31901                              0
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {
    "content": [
      {
        "text": "Б-204",
        "type": "text"
      }
    ],
    "isError": false,
    "structuredContent": {
      "result": "Б-204"
    }
  }
}
```
Все действия выполнялись на ВМ для дз4 (за исключением того, что
был возвращён доступ к ВМ в обход балансировщика для большего 
удобства)

## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов): 

Я использовал codex в качестве ИИ-ассистента. Регистрировал mcp сервер в кодекс через
```text
codex mcp add club-schedule --url http://127.0.0.1:18000/mcp
```

Сначала создаём ssh-туннель для того, чтобы можно было подключить codex к ВМ:
```text
ssh -N -L 127.0.0.1:18000:127.0.0.1:8000 torba_alexander@153.51.190.100
```
Дальше можно запускать кодекс как обычно командой codex (запуск делал в /tmp чтобы кодекс не лез в директорию
с дз)
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:

копия md записи диалога, который мне предоставил сам codex:
```text
# Codex conversation

## User

Где встречается клуб с идентификатором orbit?

## Assistant

Проверю клуб по идентификатору `orbit` в расписании.

## Activity

    mcp tool: club-schedule/lookup_club_room({"club_id":"orbit"}) · Completed
    Б-204
    structured result: {"result":"Б-204"}

## Assistant

Клуб `orbit` встречается в аудитории **Б-204**.

## User

Какие инструменты доступны в club-schedule?

## Assistant

В `club-schedule` доступны два инструмента.

- `lookup_club_room(club_id: string)` — найти аудиторию клуба по точному идентификатору.
- `ping()` — проверить связь с сервером.

## User

Где встречается клуб с идентификатором ORBIT?

## Assistant

Проверю идентификатор `ORBIT` с учётом регистра.

## Activity

    mcp tool: club-schedule/lookup_club_room({"club_id":"ORBIT"}) · Completed
    Клуб не найден
    structured result: {"result":"Клуб не найден"}

## Assistant

Клуб с идентификатором `ORBIT` не найден.

По идентификатору `orbit` доступна аудитория **Б-204**. Поиск чувствителен к регистру.
```
