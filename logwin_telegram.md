# Паспорт проекта и внедрения — Уведомитель удаленных логов в Telegram

Dec 10, 2026 · @Алт Кова

Скрипт на Python читает журналы событий безопасности Windows, которые доставляет агент NxLOG, фильтрует их и отправляет короткие уведомления в чат Telegram. Скрипт находится в эксплуатации.

| Параметр | Значение |
| --- | --- |
| Идентификатор документа | RLN-PASS-001 |
| Версия документа | 1.2 |
| Стиль документа | Принципы ASD-STE100: короткие предложения, активный залог, одна инструкция в одном предложении |
| Структура документа | По образцу ATA iSpec 2200 |
| Язык документа | Русский |
| Источник событий | Агент NxLOG на хостах Windows |
| Целевая платформа | Linux, Python 3.9 и новее |
| Зависимости | Только стандартная библиотека Python |
| Состав поставки | Один файл: скрипт мониторинга журналов и отправки уведомлений в Telegram |
| Статус | В эксплуатации |
| Площадка размещения | GitHub |

Примечание: стандарт ASD-STE100 определен для английского языка. В этом документе применены его принципы, а не формальные правила словаря.

## 1. Назначение и область применения

Документ определяет архитектуру, логику работы, исходный код и порядок внедрения скрипта мониторинга удаленных журналов.

Скрипт выполняет три функции:

1. Отслеживает файлы журналов по маске `/var/log/remote/*/*.log`. Эти файлы содержат события безопасности Windows от агента NxLOG.
2. Отбрасывает события служебных учетных записей и доверенных IP-адресов.
3. Формирует однострочное уведомление и отправляет его в чат Telegram.

Скрипт не изменяет журналы и не хранит состояние на диске.

## 2. Архитектура и логика работы

Событие проходит путь из пяти шагов: хост Windows → NxLOG → сервер сбора → скрипт → Telegram.

### 2.1 Поток данных

1. Агент NxLOG на хосте Windows формирует запись события безопасности в формате JSON.
2. NxLOG передает запись на сервер сбора журналов под управлением Linux.
3. Сервер сбора записывает события каждого хоста в отдельный каталог: `/var/log/remote/<IP хоста>/*.log`. Имя каталога скрипт использует как адрес хоста в уведомлении.
4. Скрипт читает новые строки, фильтрует события и формирует уведомление.
5. Скрипт отправляет уведомление через Telegram Bot API.

### 2.2 Параметры конфигурации

Все параметры задаются в начале скрипта.

| Параметр | Тип | Назначение |
| --- | --- | --- |
| `BOT_TOKEN` | строка | Токен Telegram-бота для запросов к Bot API |
| `CHAT_ID` | строка | Идентификатор целевого чата, группы или канала |
| `IGNORE_IPS` | кортеж | IP-адреса клиентов, события которых не отправляются. Для одного элемента запятая в конце обязательна |
| `IGNORE_PREFIXES` | кортеж | Префиксы служебных учетных записей: `UMFD-`, `DWM-`, `SYSTEM`, `LOCAL SERVICE`, `NETWORK SERVICE`, `ANONYMOUS LOGON`, `N/A`, `СИСТЕМА` (для русской локализации Windows) |

### 2.3 Мониторинг файлов журналов

- Основной цикл проверяет маску `/var/log/remote/*/*.log` один раз в секунду.
- Для каждого файла скрипт хранит открытый дескриптор и номер индексного дескриптора (`st_ino`).
- Новый файл скрипт открывает и переходит в его конец. Скрипт читает только строки, добавленные после открытия.
- Если файл удален, скрипт закрывает дескриптор и удаляет файл из таблицы отслеживания.
- Если файл пересоздан (изменился `st_ino`) или урезан (позиция чтения больше размера файла), скрипт открывает файл заново и переходит в его конец.
- Скрипт обрабатывает только завершенные строки (с символом `\n` в конце).

### 2.4 Разбор и фильтрация событий

1. Скрипт выделяет из строки JSON-фрагмент от первого символа `{` до последнего символа `}`.
2. Скрипт определяет поля события:
   - пользователь — `TargetUserName`, иначе `SubjectUserName`, иначе `N/A`;
   - адрес клиента — `IpAddress`, иначе `Workstation` (имя рабочей станции), иначе `-`;
   - код события — `EventID`;
   - время — часть `ЧЧ:ММ:СС` из `EventTime`, иначе из `EventReceivedTime`;
   - хост — имя родительского каталога файла.
3. Скрипт отбрасывает событие, если имя пользователя заканчивается на `$` (учетная запись компьютера) или начинается с префикса из `IGNORE_PREFIXES`. Сравнение учитывает регистр.
4. Скрипт отбрасывает событие, если адрес клиента входит в `IGNORE_IPS`.

Фильтра по коду события нет: скрипт отправляет все события, которые прошли фильтры по пользователю и адресу. Состав событий определяет конфигурация NxLOG.

### 2.5 Формат уведомления

Уведомление занимает одну строку:

```
<b>EventID</b> | <code>пользователь</code> | IP: <code>адрес</code> | Хост: <code>хост</code> | ЧЧ:ММ:СС
```

Перед подстановкой в HTML-шаблон скрипт экранирует все значения функцией `html.escape()`.

### 2.6 Доставка в Telegram и обработка ошибок

- Скрипт отправляет запрос `POST` на `https://api.telegram.org/bot<BOT_TOKEN>/sendMessage` с таймаутом 15 секунд и режимом `parse_mode=HTML`.
- Скрипт выводит все ошибки в стандартный поток вывода с меткой. Скрипт не пропускает исключения молча.

| Метка | Значение |
| --- | --- |
| `[START]` | Мониторинг запущен |
| `[WATCH]` | Файл взят на отслеживание |
| `[REOPEN]` | Файл открыт заново после пересоздания или урезания |
| `[STAT FAIL]`, `[OPEN FAIL]`, `[REOPEN FAIL]` | Ошибка доступа к файлу |
| `[JSON FAIL]` | Ошибка разбора JSON |
| `[TG ERROR]` | Telegram вернул ответ с `ok: false` |
| `[TG HTTP <код>]` | Telegram вернул ошибку HTTP |
| `[TG SEND FAIL]` | Сетевая или иная ошибка отправки |

## 3. Исходный код

Код приведен без изменений. Значения `BOT_TOKEN` и `CHAT_ID` — заполнители. Рабочие значения в репозиторий не публикуйте (см. 4.4).

```python
#!/usr/bin/env python3
import glob
import html
import json
import os
import time
import urllib.error
import urllib.parse
import urllib.request

# === ФИЛЬТРЫ И ИСКЛЮЧЕНИЯ ===
# Игнорируемые IP-адреса клиентов (для одного элемента обязательна запятая в конце)
IGNORE_IPS = ("192.168.0.123",)

# === НАСТРОЙКИ TELEGRAM ===
BOT_TOKEN = "NNNNN:ххх"
CHAT_ID = "-NNNNNN"

# Игнорируемые системные учетки
IGNORE_PREFIXES = (
    "UMFD-",
    "DWM-",
    "SYSTEM",
    "LOCAL SERVICE",
    "NETWORK SERVICE",
    "ANONYMOUS LOGON",
    "N/A",
    "СИСТЕМА",
)


def send_telegram_msg(text: str) -> None:
    """Отправка сообщения в Telegram."""
    url = f"https://api.telegram.org/bot{BOT_TOKEN}/sendMessage"
    data = urllib.parse.urlencode(
        {
            "chat_id": CHAT_ID,
            "text": text,
            "parse_mode": "HTML",
        }
    ).encode("utf-8")

    try:
        req = urllib.request.Request(url, data=data, method="POST")
        with urllib.request.urlopen(req, timeout=15) as response:
            body = response.read().decode("utf-8", errors="replace")
            parsed = json.loads(body)
            if not parsed.get("ok"):
                print(f"[TG ERROR] {parsed.get('description')}")
    except urllib.error.HTTPError as e:
        err_body = e.read().decode("utf-8", errors="replace")
        print(f"[TG HTTP {e.code}] {err_body}")
    except Exception as e:
        print(f"[TG SEND FAIL] {e}")


def extract_time(data: dict) -> str:
    """Извлекает время ЧЧ:ММ:СС из полей события."""
    raw = str(data.get("EventTime") or data.get("EventReceivedTime") or "")
    if not raw:
        return "N/A"
    if "T" in raw:
        time_part = raw.split("T", 1)[1]
        return time_part[:8] if len(time_part) >= 8 else time_part
    if " " in raw:
        time_part = raw.split(" ", 1)[1]
        return time_part[:8] if len(time_part) >= 8 else time_part
    return raw


def parse_and_notify(line: str, filepath: str) -> None:
    start = line.find("{")
    end = line.rfind("}")
    if start == -1 or end == -1 or end <= start:
        return

    json_str = line[start : end + 1]
    try:
        data = json.loads(json_str)
    except json.JSONDecodeError as e:
        print(f"[JSON FAIL] {filepath}: {e}")
        return

    if not isinstance(data, dict):
        return

    user = str(data.get("TargetUserName") or data.get("SubjectUserName") or "N/A")
    ip = str(data.get("IpAddress") or data.get("Workstation") or "-")

    # 1. Фильтр по учетным записям ($ и системные службы)
    if user.endswith("$") or user.startswith(IGNORE_PREFIXES):
        return

    # 2. Фильтр по IP-адресам клиента
    if ip in IGNORE_IPS:
        return

    event_id = str(data.get("EventID") or "N/A")
    event_time = extract_time(data)
    host_ip = os.path.basename(os.path.dirname(filepath))

    # Экранируем спецсимволы для безопасного HTML в Telegram
    safe_event_id = html.escape(event_id)
    safe_user = html.escape(user)
    safe_ip = html.escape(ip)
    safe_host_ip = html.escape(host_ip)
    safe_time = html.escape(event_time)

    message = (
        f"<b>{safe_event_id}</b> | <code>{safe_user}</code> | "
        f"IP: <code>{safe_ip}</code> | Хост: <code>{safe_host_ip}</code> | {safe_time}"
    )
    send_telegram_msg(message)


def open_tail_file(filepath: str):
    f = open(filepath, "r", encoding="utf-8", errors="ignore")
    f.seek(0, os.SEEK_END)
    return f


def main() -> None:
    # Храним кортеж (file_obj, inode)
    opened_files: dict[str, tuple] = {}
    print("[START] Мониторинг логов запущен...")

    while True:
        current_files = set(glob.glob("/var/log/remote/*/*.log"))

        # Закрываем дескрипторы для удаленных файлов
        for path in list(opened_files.keys()):
            if path not in current_files:
                file_obj, _ = opened_files.pop(path)
                try:
                    file_obj.close()
                except Exception:
                    pass

        for filepath in sorted(current_files):
            try:
                st = os.stat(filepath)
            except OSError as e:
                print(f"[STAT FAIL] {filepath}: {e}")
                continue

            if filepath not in opened_files:
                try:
                    f = open_tail_file(filepath)
                    opened_files[filepath] = (f, st.st_ino)
                    print(f"[WATCH] {filepath}")
                except OSError as e:
                    print(f"[OPEN FAIL] {filepath}: {e}")
                continue

            f, old_inode = opened_files[filepath]

            # Если файл пересоздан (сменился inode) или урезан (truncate)
            if st.st_ino != old_inode or f.tell() > st.st_size:
                try:
                    f.close()
                    f = open_tail_file(filepath)
                    opened_files[filepath] = (f, st.st_ino)
                    print(f"[REOPEN] {filepath}")
                except OSError as e:
                    print(f"[REOPEN FAIL] {filepath}: {e}")
                    continue

            while True:
                line = f.readline()
                if not line:
                    break
                if line.endswith("\n"):
                    parse_and_notify(line, filepath)

        time.sleep(1)


if __name__ == "__main__":
    main()
```

## 4. Внедрение и эксплуатация

### 4.1 Системные требования

- Агент NxLOG на хостах Windows. Агент отправляет события безопасности в формате JSON на сервер сбора.
- Сервер сбора под управлением Linux. Сервер записывает события каждого хоста в каталог `/var/log/remote/<IP хоста>/`.
- Python 3.9 или новее. Сторонние пакеты не нужны.
- Исходящий доступ по HTTPS к `api.telegram.org`.
- Права на чтение файлов `/var/log/remote/*/*.log` для учетной записи, от имени которой работает скрипт.

### 4.2 Порядок установки

1. Скопируйте скрипт в каталог `/opt/log-notifier/notifier.py`. Назначьте права на исполнение:

   ```bash
   chmod +x /opt/log-notifier/notifier.py
   ```
2. Задайте рабочие значения `BOT_TOKEN`, `CHAT_ID`, `IGNORE_IPS` и `IGNORE_PREFIXES` в блоке настроек скрипта.
3. Выполните пробный запуск в терминале:

   ```bash
   python3 /opt/log-notifier/notifier.py
   ```
4. Проверьте результат. В выводе есть метки `[START]` и `[WATCH]`. В Telegram приходят уведомления. Меток ошибок нет.
5. Остановите пробный запуск (Ctrl+C). Настройте службу systemd (4.3).

### 4.3 Служба systemd

Создайте файл `/etc/systemd/system/log-notifier.service`:

```ini
[Unit]
Description=Remote log notifier to Telegram
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 -u /opt/log-notifier/notifier.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Ключ `-u` отключает буферизацию вывода. Без него сообщения скрипта попадают в журнал с задержкой.

Включите и запустите службу. Проверьте журнал:

```bash
systemctl daemon-reload
systemctl enable --now log-notifier.service
journalctl -u log-notifier.service -f
```

### 4.4 Чек-лист перед публикацией на GitHub

- [ ] Значения `BOT_TOKEN` и `CHAT_ID` заменены на заполнители (`NNNNN:ххх` и `-NNNNNN`).
- [ ] В истории коммитов нет рабочего токена. Если токен попал в репозиторий, отзовите его через @BotFather и выпустите новый.
- [ ] В корне репозитория есть файл `.gitignore` (`__pycache__/`, локальные файлы конфигурации, временные журналы).
- [ ] В корне репозитория есть файл лицензии (например, MIT).
- [ ] Настоящий паспорт добавлен в репозиторий (например, как `README.md`).

## 5. Известные ограничения

Текущая версия кода имеет ограничения, перечисленные ниже. Код в рамках этой версии паспорта не изменялся.

| Ограничение | Последствие | Возможное решение |
| --- | --- | --- |
| Новый или пересозданный файл открывается в конце | Строки, записанные до обнаружения файла (до 1 секунды после ротации), не обрабатываются | Для пересозданного файла читать с начала |
| После перезапуска скрипт начинает с конца файлов | События за время простоя не отправляются | Сохранять позицию чтения на диск |
| Отправка выполняется синхронно, таймаут 15 секунд | При недоступности Telegram задерживается обработка всех файлов | Очередь отправки в отдельном потоке |
| Нет ограничения частоты отправки | При всплеске событий Telegram отвечает ошибкой 429, сообщения теряются | Пауза между отправками, повтор по `retry_after` |
| Фильтр по префиксам учитывает регистр | Учетная запись `system` не будет отброшена | Сравнивать в верхнем регистре |
| Префикс `N/A` отбрасывает события без имени пользователя | События без `TargetUserName` и `SubjectUserName` не отправляются | Принять как ожидаемое поведение или убрать префикс |
| Токен и идентификатор чата хранятся в коде | Риск публикации токена | Переменные окружения или файл `EnvironmentFile` в systemd |

## 6. Участие сторон

| Участник | Роль | Вклад |
| --- | --- | --- |
| avk013 | Владелец проекта | Постановка задачи. Исходный код и правила фильтрации. Настройка потока событий Windows через NxLOG. Проверка модифицированной версии в рабочей среде. Подготовка репозитория на GitHub |
| Gemini (Google) | ИИ-ассистент, разработка, доработка кода | Диагностика отказов предыдущей версии: молчаливый пропуск исключений, нет обработки ротации журналов, нет HTML-экранирования. Отслеживание файлов по `st_ino` и `st_size`. Диагностический вывод. Редакция 1.1 паспорта |
| Claude Sonnet 5.5 (Anthropic) | ИИ-ассистент, редактура документации | Редакция 1.2 паспорта: новая структура разделов, перевод текста в упрощенный технический стиль, таблицы параметров и диагностических меток, описание формата уведомления, пример юнита systemd, раздел известных ограничений, расширенный чек-лист публикации. Код не изменялся |

## 7. История изменений

| Версия | Дата | Изменения | Автор |
| --- | --- | --- | --- |
| 1.2 | 10.12.2026 | Редактура паспорта. Добавлены формат уведомления, таблица диагностических меток, юнит systemd, известные ограничения. Код без изменений | avk013, Claude Sonnet 5.5 |
| 1.1 | 09.12.2026 | Модификация скрипта: обработка ротации журналов по `st_ino` и `st_size`, HTML-экранирование, диагностический вывод ошибок | avk013, Gemini |
| 1.0 | 10.09.2026 | Первая версия скрипта и паспорта | avk013, gemini |
