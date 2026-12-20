# ДЗ 5. Свой инструмент для ассистента

Менщиков Артём, БПМИ2613. Выполнено на **10**.

- [report.md](report.md) — отчёт по шаблону: команды curl и ответы, тесты, Docker, диалог с ассистентом
- [starter/](starter/) — код сервера
  - `tools.py` — реализация `lookup_club_room`
  - `server.py` — регистрация инструмента
  - `Dockerfile` — образ сервера
- [screenshot_dialog.png](screenshot_dialog.png) — диалог в Claude Code
- [call_log.jsonl](call_log.jsonl) — журнал вызовов клиента (имя инструмента, аргументы, результат)

## Запуск

```bash
cd starter
docker build -t club-mcp .
docker run -d --name club-mcp -p 127.0.0.1:8000:8000 club-mcp
```

Сервер: `http://127.0.0.1:8000/mcp`
