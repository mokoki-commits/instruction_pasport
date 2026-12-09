# backup-www: паспорт проекта и внедрения

| Параметр | Значение |
|---|---|
| Название проекта | `backup-www` |
| Файлы скриптов | `backup_www.sh` (копирование), `restore_www.sh` (восстановление) |
| Тип документа | Паспорт проекта и внедрения |
| Версия документа | 1.1 |
| Дата | 2026-12-09 |
| Автор | Claude (Anthropic) |
| Инициатор правок | Cline |
| Платформа | Debian Linux |
| Язык скриптов | Bash |
| Стиль документа | Принципы ASD-STE100: короткие предложения, активный залог, одна инструкция в одном предложении |

Примечание: Стандарт ASD-STE100 определён для английского языка. В этом документе применены его принципы, а не формальные правила словаря.

## Содержание

**Часть А. Проект**

1. [Назначение](#1-назначение)
2. [Границы проекта](#2-границы-проекта)
3. [Термины](#3-термины)
4. [Принцип работы копирования](#4-принцип-работы-копирования)
5. [Символические ссылки](#5-символические-ссылки)
6. [Структура архива](#6-структура-архива)
7. [Принцип работы восстановления](#7-принцип-работы-восстановления)
8. [Исходный код backup_www.sh](#8-исходный-код-backup_wwwsh)
9. [Исходный код restore_www.sh](#9-исходный-код-restore_wwwsh)
10. [Настройка копирования](#10-настройка-копирования)
11. [Параметры восстановления](#11-параметры-восстановления)
12. [Требования](#12-требования)
13. [Коды выхода](#13-коды-выхода)
14. [Ограничения](#14-ограничения)
15. [Безопасность](#15-безопасность)

**Часть Б. Внедрение**

16. [Перед началом](#16-перед-началом)
17. [Установка](#17-установка)
18. [Первый запуск и приёмка](#18-первый-запуск-и-приёмка)
19. [Расписание](#19-расписание)
20. [Эксплуатация](#20-эксплуатация)
21. [Проверка восстановления на копии](#21-проверка-восстановления-на-копии)
22. [Восстановление на рабочем сервере](#22-восстановление-на-рабочем-сервере)
23. [Откат восстановления](#23-откат-восстановления)
24. [Ручное восстановление без скрипта](#24-ручное-восстановление-без-скрипта)
25. [Неисправности](#25-неисправности)
26. [Удаление](#26-удаление)
27. [Чек-лист приёмки](#27-чек-лист-приёмки)
28. [История изменений](#28-история-изменений)

---

# Часть А. Проект

## 1. Назначение

Проект `backup-www` делает резервную копию каталога сайта (www) и настроек веб-сервера (lighttpd и PHP). Он состоит из двух скриптов:

- `backup_www.sh` кладёт все данные в один архив `tar.gz`.
- `restore_www.sh` безопасно восстанавливает данные из этого архива.

Скрипт копирования учитывает такие особенности:

- В каталоге www могут быть базы SQLite, которые открыты в других приложениях.
- В каталоге www могут быть символические ссылки на файлы, каталоги и базы. Цели ссылок могут лежать внутри www и в других местах файловой системы.
- Распаковка архива в абсолютные пути опасна. Поэтому архив устроен так, что обычная распаковка ничего не перезаписывает. Восстановление идёт только через `restore_www.sh`.

## 2. Границы проекта

Проект выполняет такие задачи:

- Копирует каталог www рекурсивно с владельцами, правами, датами и ссылками.
- Копирует базы SQLite через встроенную функцию онлайн-копирования.
- Сохраняет цели ссылок, которые лежат вне www.
- Сохраняет настройки lighttpd и PHP и другие пути, которые вы укажете.
- Записывает в архив манифест: версии пакетов, список ссылок, список сохранённых путей.
- Создаёт файл контрольной суммы SHA-256.
- Удаляет старые архивы через заданное число дней.
- Показывает план восстановления и применяет его только по явной команде.
- Сохраняет все перезаписываемые файлы перед восстановлением, чтобы можно было откатить изменения.

Проект не выполняет такие задачи:

- Не устанавливает пакеты lighttpd и PHP. Версии пакетов записаны в манифест.
- Не шифрует архив.
- Не отправляет архив на удалённый сервер.
- Не копирует журналы сервера.
- Не сохраняет ACL и расширенные атрибуты файлов.

## 3. Термины

| Термин | Значение |
|---|---|
| Каталог www | Каталог сайта. По умолчанию `/var/www` |
| Каталог назначения | Каталог, в который скрипт кладёт архивы |
| Онлайн-копирование | Команда `.backup` программы `sqlite3`. Она делает согласованную копию открытой базы |
| WAL | Журнал упреждающей записи SQLite. Файлы `-wal` и `-shm` открытой базы |
| Символическая ссылка | Файл, который указывает на другой файл или каталог |
| Внешняя цель | Цель ссылки, которая лежит вне каталога www |
| Группа | Имя набора путей в архиве: `www`, `lighttpd`, `php`, `external` и другие |
| Корневой объект | Каталог или файл, который скрипт сохраняет целиком. Список лежит в `meta/paths.map` |
| Staging | Временный каталог, в который `restore_www.sh` распаковывает архив перед проверкой |
| Pre-restore | Каталог, в который `restore_www.sh` сохраняет файлы, которые собирается перезаписать |

## 4. Принцип работы копирования

1. Скрипт проверяет наличие `sqlite3` и каталога www.
2. Скрипт определяет корневые объекты: каталог www, пути из `PATHS` и внешние цели ссылок.
3. Скрипт ищет символические ссылки в каталоге www (подробности в [разделе 5](#5-символические-ссылки)).
4. Скрипт обходит каждый корневой объект. Каталоги с именами из `EXCLUDE_NAMES` попадают в архив пустыми.
5. Скрипт находит базы SQLite (файлы `.db`, `.sqlite`, `.sqlite3` с заголовком `SQLite format 3`). Скрипт делает копию каждой базы командой `.backup`. Права, владелец и дата копии совпадают с исходной базой.
6. Скрипт не включает в архив файлы `-wal`, `-shm` и `-journal` найденных баз. Команда `.backup` уже учла их данные.
7. Скрипт записывает служебные файлы: манифест, список ссылок и список корневых объектов.
8. Скрипт упаковывает всё в архив с расширением `.part`, проверяет его и только потом переименовывает.
9. Скрипт создаёт файл контрольной суммы.
10. Скрипт удаляет архивы старше `KEEP_DAYS` дней.

## 5. Символические ссылки

Скрипт использует гибридную политику.

| Тип цели ссылки | Что делает скрипт |
|---|---|
| Цель внутри каталога www | Сохраняет ссылку как ссылку. Цель уже входит в архив |
| Цель вне www | Сохраняет ссылку как ссылку. Добавляет цель в архив по её настоящему пути. Это может быть файл, база или каталог целиком |
| Цель уже входит в другой сохраняемый путь | Ничего не добавляет. Помечает ссылку в списке как "уже в архиве" |
| Цель запрещена или слишком большая | Пропускает цель. Сохраняет ссылку и пишет предупреждение |
| Цель не существует или ссылки образуют цикл | Сохраняет ссылку. Записывает её в список как битую |

Дополнительные правила:

- Скрипт находит настоящую цель каждой ссылки, включая цепочки ссылок и относительные ссылки.
- Скрипт копирует одну цель один раз, даже если на неё ведёт много ссылок.
- Скрипт обрабатывает ссылки и внутри внешних каталогов. Глубина ограничена параметром `LINK_DEPTH` (по умолчанию 3).
- Базы SQLite по ссылкам копируются через `.backup`, а не как обычные файлы.
- Скрипт не обрабатывает ссылки внутри путей из `PATHS` (например, внутри `/etc/php`). Он сохраняет такие ссылки как ссылки.

Защита от аварий:

| Параметр | Действие |
|---|---|
| `EXTERNAL_DENY_EXACT` | Скрипт пропускает цель, если её путь совпадает с одним из этих путей (например, `/` или `/home`) |
| `EXTERNAL_DENY_TREES` | Скрипт пропускает цель, если она лежит внутри одного из этих каталогов (например, `/usr`) |
| `MAX_EXTERNAL_MB` | Скрипт пропускает цель, если её размер больше этого значения |
| `LINK_DEPTH` | Скрипт не обрабатывает цепочки глубже этого значения |

Результат обработки каждой ссылки записан в файл `meta/LINKS.txt` внутри архива. Статусы: "внутри www", "внешняя цель сохранена", "уже в архиве", "пропущена: ...", "битая ссылка или цикл".

## 6. Структура архива

Скрипт кладёт все файлы под префикс `rootfs/`, а служебные данные под `meta/`. Пример:

```text
backup_www_2026-12-09_03-00-00.tar.gz
├── rootfs/
│   ├── var/www/...                (сайт; ссылки сохранены как ссылки)
│   ├── data/db/energy.db          (внешняя цель; безопасная копия базы)
│   ├── srv/shared/uploads/...     (внешний каталог)
│   ├── etc/lighttpd/...
│   └── etc/php/...
└── meta/
    ├── MANIFEST.txt               (дата, сервер, версии пакетов, модули PHP)
    ├── LINKS.txt                  (ссылка, цель, статус)
    ├── paths.map                  (группа, исходный путь и тип каждого корневого объекта)
    └── LIGHTTPD_CONFIG.txt        (действующая конфигурация lighttpd, если lighttpd установлен)
```

Рядом с архивом лежит файл `backup_www_ГГГГ-ММ-ДД_ЧЧ-ММ-СС.tar.gz.sha256`.

Если распаковать такой архив обычным `tar -xzf`, получатся каталоги `rootfs/` и `meta/` в текущем каталоге. Система не пострадает.

## 7. Принцип работы восстановления

Скрипт `restore_www.sh` работает по этапам.

1. **Проверка.** Скрипт сверяет SHA-256. Затем он читает список записей архива и отвергает архив, если в нём есть:
   - имена вне `rootfs/` и `meta/`;
   - имена с `..` и абсолютные имена;
   - записи, чей путь проходит через символическую ссылку;
   - жёсткие ссылки на объекты вне `rootfs/`;
   - устройства и другие недопустимые типы записей.
2. **Распаковка в staging.** Скрипт распаковывает архив в новый каталог внутри `STAGE_BASE`. Реальная система не затрагивается.
3. **Проверка списка путей.** Скрипт читает `meta/paths.map`. Он отвергает архив, если путь не абсолютный, содержит `..` или запрещён списками `EXTERNAL_DENY_EXACT` и `EXTERNAL_DENY_TREES`. Скрипт записывает данные только в пути из этого списка.
4. **План.** Скрипт сравнивает staging с реальными файлами и показывает результат по каждому корневому объекту. Это режим по умолчанию. Ничего не записывается.
5. **Применение.** Скрипт записывает данные только с параметром `--apply` и после подтверждения.

План показывает для каждого корневого объекта:

| Показатель | Значение |
|---|---|
| новых | Объектов нет в назначении. Скрипт создаст их |
| перезаписывается | Объект есть в назначении, но отличается от архива. Скрипт заменит его |
| без изменений | Объект совпадает. Скрипт не трогает его |
| лишних в назначении | Объекта нет в архиве. Скрипт оставит его (с `--delete` удалит) |
| конфликтов типов | В архиве каталог, а в назначении файл (или наоборот). Применение невозможно |

Скрипт определяет различие так: для файла сравниваются размер и время изменения (в секундах), для ссылки сравнивается цель. Различие только в правах или владельце не вызывает перезаписи.

Защиты при применении:

- **Группы.** Параметры `--only` и `--include-external` выбирают, что восстанавливать. Группа `external` не входит в выбор по умолчанию.
- **Pre-restore.** Скрипт сохраняет каждый перезаписываемый файл в `PRE_RESTORE_DIR/pre-restore-ГГГГ-ММ-ДД_ЧЧ-ММ-СС/rootfs/` по его настоящему пути.
- **Без удаления.** Скрипт не удаляет лишние файлы, пока вы не укажете `--delete`. С `--delete` скрипт сначала сохраняет удаляемое в pre-restore.
- **Службы.** Если работают lighttpd или php-fpm, скрипт отказывается применять восстановление. С `--stop-services` он останавливает службы, проверяет конфигурацию командой `lighttpd -tt` и запускает службы заново. Если проверка не пройдена, lighttpd остаётся остановленным.
- **Базы SQLite.** Перед записью базы скрипт убирает рядом лежащие старые файлы `-wal`, `-shm` и `-journal` (в pre-restore).
- **Подтверждение.** Скрипт просит ввести `yes`. Параметр `--yes` отключает вопрос.
- **Другой корень.** Параметр `--target-root` восстанавливает данные в другой каталог. Так можно проверить восстановление, не трогая сервер. С этим параметром скрипт не проверяет и не останавливает службы.

## 8. Исходный код backup_www.sh

Файл: `backup_www.sh`. Этот код проверен на тестовом дереве.

```bash
#!/usr/bin/env bash
# backup_www.sh - резервная копия каталога www и настроек lighttpd/PHP
set -euo pipefail
umask 077

# ====== Настройки ======
WWW_DIR="${1:-/var/www}"                # каталог сайта
DEST_DIR="${2:-/var/backups/www}"       # куда класть архивы
KEEP_DAYS=30                            # хранить архивы N дней (0 = не удалять)

# Настройки сервера: "группа:путь". Группа нужна при восстановлении (--only группа)
PATHS=(
    "lighttpd:/etc/lighttpd"
    "php:/etc/php"
)

# Каталоги с такими именами сохраняются пустыми (содержимое не копируется)
EXCLUDE_NAMES=(cache tmp)

# Обработка символических ссылок
LINK_DEPTH=3                            # глубина обработки цепочек ссылок
MAX_EXTERNAL_MB=2048                    # максимальный размер одной внешней цели
EXTERNAL_DENY_TREES=(/proc /sys /dev /run /boot /bin /sbin /lib /lib32 /lib64 /usr /tmp)
EXTERNAL_DENY_EXACT=(/ /var /etc /home /root /opt /srv /mnt /media)
# =======================

WARNINGS=0
warn() { echo "ПРЕДУПРЕЖДЕНИЕ: $*" >&2; WARNINGS=$((WARNINGS + 1)); }
die()  { echo "ОШИБКА: $*" >&2; exit 1; }

# 0, если путь $1 совпадает с $2 или лежит внутри $2
is_inside() {
    [ "$2" = "/" ] && return 0
    case "$1" in "$2" | "$2"/*) return 0 ;; esac
    return 1
}

# 0, если $1 - обычный файл базы SQLite 3
is_sqlite() {
    [ -f "$1" ] && [ ! -L "$1" ] && [ -r "$1" ] || return 1
    LC_ALL=C head -c 15 -- "$1" 2>/dev/null | LC_ALL=C grep -qaF "SQLite format 3"
}

# Печатает причину и возвращает 0, если цель запрещена
deny_reason() {
    local t="$1" d
    for d in "${EXTERNAL_DENY_EXACT[@]}"; do
        if [ "$t" = "$d" ]; then echo "запрещённый путь"; return 0; fi
    done
    for d in "${EXTERNAL_DENY_TREES[@]}"; do
        if is_inside "$t" "$d"; then echo "системный каталог $d"; return 0; fi
    done
    return 1
}

command -v sqlite3 >/dev/null || die "Установите sqlite3: sudo apt install sqlite3"
[ -d "$WWW_DIR" ] || die "Нет папки $WWW_DIR"
[ "$KEEP_DAYS" -ge 0 ] 2>/dev/null || die "KEEP_DAYS должно быть числом"
[ "$(id -u)" -eq 0 ] || echo "Примечание: запуск не от root. Владельцы файлов и закрытые файлы могут не сохраниться." >&2

WWW_REAL="$(readlink -f -- "$WWW_DIR")"
mkdir -p "$DEST_DIR"
DEST_REAL="$(readlink -f -- "$DEST_DIR")"
TS="$(date +%Y-%m-%d_%H-%M-%S)"
ARCHIVE="$DEST_REAL/backup_www_$TS.tar.gz"
PART="$ARCHIVE.part"

TMP="$(mktemp -d)"
trap 'rm -rf "$TMP"; rm -f "${PART:-}"' EXIT
mkdir -p "$TMP/stage/meta" "$TMP/stage/rootfs" "$TMP/base"
ln -s / "$TMP/base/rootfs"

# ---------- Корневые объекты архива ----------
ROOT_GROUP=(); ROOT_PATH=(); ROOT_TYPE=()

covered_by_root() {
    local r
    for r in "${ROOT_PATH[@]}"; do
        if is_inside "$1" "$r"; then return 0; fi
    done
    return 1
}

add_root() {   # группа путь
    local type=f
    case "$2" in *$'\t'* | *$'\n'*) warn "Путь с табуляцией или переводом строки не поддерживается: $2"; return 0 ;; esac
    [ -d "$2" ] && type=d
    ROOT_GROUP+=("$1"); ROOT_PATH+=("$2"); ROOT_TYPE+=("$type")
}

add_root www "$WWW_REAL"

for entry in "${PATHS[@]}"; do
    group="${entry%%:*}"
    path="${entry#*:}"
    if ! [[ "$group" =~ ^[A-Za-z0-9_-]+$ ]] || [ "$group" = "external" ] || [ "$group" = "www" ]; then
        warn "Недопустимое имя группы в PATHS: $entry"; continue
    fi
    case "$path" in /*) ;; *) warn "Путь в PATHS должен быть абсолютным: $entry"; continue ;; esac
    if [ ! -e "$path" ]; then warn "Нет пути $path (пропуск)"; continue; fi
    real="$(readlink -f -- "$path")"
    if covered_by_root "$real"; then
        echo "Пропуск $real: уже входит в другой сохраняемый путь"; continue
    fi
    add_root "$group" "$real"
done

# ---------- Символические ссылки ----------
NAME_ARGS=()
for n in "${EXCLUDE_NAMES[@]}"; do
    if [ "${#NAME_ARGS[@]}" -gt 0 ]; then NAME_ARGS+=(-o); fi
    NAME_ARGS+=(-name "$n")
done

find_links() {
    if [ "${#NAME_ARGS[@]}" -gt 0 ]; then
        find -H "$@" -path "$DEST_REAL" -prune -o \( "${NAME_ARGS[@]}" \) -prune -o -type l -print0
    else
        find -H "$@" -path "$DEST_REAL" -prune -o -type l -print0
    fi
}

list_tree() {
    if [ "${#NAME_ARGS[@]}" -gt 0 ]; then
        find -H "$1" -path "$DEST_REAL" -prune -o \
            \( "${NAME_ARGS[@]}" \) -type d -print0 -prune -o \
            \( "${NAME_ARGS[@]}" \) -prune -o -print0
    else
        find -H "$1" -path "$DEST_REAL" -prune -o -print0
    fi
}

LINKS_FILE="$TMP/stage/meta/LINKS.txt"
printf 'ссылка\tцель\tстатус\n' > "$LINKS_FILE"
record() { printf '%s\t%s\t%s\n' "$1" "$2" "$3" >> "$LINKS_FILE"; }

EXT_PATHS=()
next_roots=()

process_link() {
    local link="$1" target r e reason size
    if ! target="$(readlink -f -- "$link" 2>/dev/null)" || [ -z "$target" ] || [ ! -e "$target" ]; then
        record "$link" "${target:-?}" "битая ссылка или цикл"; return 0
    fi
    if is_inside "$target" "$WWW_REAL"; then
        record "$link" "$target" "внутри www"; return 0
    fi
    for r in "${ROOT_PATH[@]}"; do
        if is_inside "$target" "$r"; then record "$link" "$target" "уже в архиве"; return 0; fi
    done
    for e in "${EXT_PATHS[@]}"; do
        if is_inside "$target" "$e"; then record "$link" "$target" "уже в архиве"; return 0; fi
    done
    if reason="$(deny_reason "$target")"; then
        record "$link" "$target" "пропущена: $reason"
        warn "Ссылка $link -> $target пропущена ($reason)"; return 0
    fi
    case "$target" in *$'\t'* | *$'\n'*)
        record "$link" "$target" "пропущена: недопустимое имя"
        warn "Ссылка $link: цель с табуляцией или переводом строки не поддерживается"; return 0 ;;
    esac
    size="$(du -sb -- "$target" 2>/dev/null | cut -f1 || true)"
    if [ "${size:-0}" -gt $((MAX_EXTERNAL_MB * 1048576)) ]; then
        record "$link" "$target" "пропущена: размер больше $MAX_EXTERNAL_MB МБ"
        warn "Ссылка $link -> $target пропущена (размер больше $MAX_EXTERNAL_MB МБ)"; return 0
    fi
    EXT_PATHS+=("$target")
    record "$link" "$target" "внешняя цель сохранена"
    if [ -d "$target" ]; then next_roots+=("$target"); fi
}

scan_roots=("$WWW_REAL")
depth=1
while [ "${#scan_roots[@]}" -gt 0 ] && [ "$depth" -le "$LINK_DEPTH" ]; do
    next_roots=()
    while IFS= read -r -d '' link; do
        process_link "$link"
    done < <(find_links "${scan_roots[@]}")
    scan_roots=("${next_roots[@]}")
    depth=$((depth + 1))
done
if [ "${#scan_roots[@]}" -gt 0 ]; then
    warn "Достигнута глубина LINK_DEPTH=$LINK_DEPTH: ссылки в каталогах ${scan_roots[*]} не обработаны"
fi

# Убираем цели, которые лежат внутри других внешних целей
FINAL_EXT=()
for i in "${!EXT_PATHS[@]}"; do
    keep=1
    for j in "${!EXT_PATHS[@]}"; do
        [ "$i" -eq "$j" ] && continue
        if is_inside "${EXT_PATHS[$i]}" "${EXT_PATHS[$j]}"; then keep=0; break; fi
    done
    if [ "$keep" -eq 1 ]; then FINAL_EXT+=("${EXT_PATHS[$i]}"); fi
done
for e in "${FINAL_EXT[@]}"; do add_root external "$e"; done

# ---------- Списки файлов и копии баз ----------
LIST_MAIN="$TMP/list_main"
LIST_STAGE="$TMP/list_stage"
exec 3>"$LIST_MAIN" 4>"$LIST_STAGE"
FILES=0
DBS=0

backup_db() {
    local db="$1" out
    case "$db" in *"'"*) warn "База с кавычкой в имени не поддерживается: $db (в архив не включена)"; return 0 ;; esac
    out="$TMP/stage/rootfs/${db#/}"
    mkdir -p -- "$(dirname -- "$out")"
    if sqlite3 "$db" ".timeout 30000" ".backup '$out'"; then
        chmod --reference="$db" -- "$out" 2>/dev/null || true
        chown --reference="$db" -- "$out" 2>/dev/null || true
        touch -r "$db" -- "$out" 2>/dev/null || true
        printf '%s\0' "rootfs/${out#"$TMP/stage/rootfs/"}" >&4
        DBS=$((DBS + 1))
        echo "SQLite: $db"
    else
        warn "Не удалось скопировать базу: $db (в архив не включена)"
    fi
}

add_main() { printf '%s\0' "rootfs/${1#/}" >&3; FILES=$((FILES + 1)); }

for i in "${!ROOT_PATH[@]}"; do
    root="${ROOT_PATH[$i]}"
    echo "Обработка: [${ROOT_GROUP[$i]}] $root"
    if [ "${ROOT_TYPE[$i]}" = "f" ]; then
        if is_sqlite "$root"; then backup_db "$root"; else add_main "$root"; fi
        continue
    fi
    while IFS= read -r -d '' p; do
        case "$p" in
            *.db | *.sqlite | *.sqlite3)
                if is_sqlite "$p"; then backup_db "$p"; continue; fi ;;
            *-wal) if is_sqlite "${p%-wal}"; then continue; fi ;;
            *-shm) if is_sqlite "${p%-shm}"; then continue; fi ;;
            *-journal) if is_sqlite "${p%-journal}"; then continue; fi ;;
        esac
        add_main "$p"
    done < <(list_tree "$root")
done

# ---------- Служебные файлы meta/ ----------
for i in "${!ROOT_PATH[@]}"; do
    printf '%s\t%s\t%s\n' "${ROOT_GROUP[$i]}" "${ROOT_PATH[$i]}" "${ROOT_TYPE[$i]}"
done > "$TMP/stage/meta/paths.map"

{
    echo "backup-www: манифест архива"
    echo "Дата: $(date '+%Y-%m-%d %H:%M:%S %z')"
    echo "Сервер: $(hostname)"
    echo "Каталог www: $WWW_REAL"
    echo "Объектов в архиве (без копий баз): $FILES"
    echo "Баз SQLite (безопасные копии): $DBS"
    echo "Внешних целей ссылок: ${#FINAL_EXT[@]}"
    echo "Предупреждений до упаковки: $WARNINGS"
    echo
    echo "== Пакеты lighttpd и PHP =="
    dpkg -l 'lighttpd*' 'php*' 2>/dev/null | awk '/^ii/ {print $2, $3}' || true
    echo
    echo "== PHP =="
    if command -v php >/dev/null; then php -v 2>/dev/null | head -n 1 || true; php -m 2>/dev/null || true; fi
    echo
    echo "== lighttpd =="
    if command -v lighttpd >/dev/null; then lighttpd -v 2>/dev/null || true; fi
} > "$TMP/stage/meta/MANIFEST.txt"

META_FILES=(MANIFEST.txt LINKS.txt paths.map)
if command -v lighttpd >/dev/null && [ -f /etc/lighttpd/lighttpd.conf ]; then
    if lighttpd -p -f /etc/lighttpd/lighttpd.conf > "$TMP/stage/meta/LIGHTTPD_CONFIG.txt" 2>/dev/null; then
        META_FILES+=(LIGHTTPD_CONFIG.txt)
    fi
fi
for f in "${META_FILES[@]}"; do printf '%s\0' "meta/$f" >&4; done
exec 3>&- 4>&-

# ---------- Архив ----------
rc=0
tar -czf "$PART" --null --no-recursion \
    -C "$TMP/base" -T "$LIST_MAIN" \
    -C "$TMP/stage" -T "$LIST_STAGE" || rc=$?
if [ "$rc" -eq 1 ]; then
    warn "tar: некоторые файлы изменились во время копирования"
elif [ "$rc" -ne 0 ]; then
    die "tar завершился с кодом $rc"
fi

gzip -t "$PART" && tar -tzf "$PART" > /dev/null || die "Проверка архива не пройдена"
mv -- "$PART" "$ARCHIVE"
( cd "$DEST_REAL" && sha256sum "$(basename "$ARCHIVE")" > "$(basename "$ARCHIVE").sha256" )

echo "Готово: $ARCHIVE (объектов: $FILES, баз SQLite: $DBS, внешних целей: ${#FINAL_EXT[@]}, предупреждений: $WARNINGS)"

# ---------- Ротация старых архивов ----------
if [ "$KEEP_DAYS" -gt 0 ]; then
    find "$DEST_REAL" -maxdepth 1 \( -name 'backup_www_*.tar.gz' -o -name 'backup_www_*.tar.gz.sha256' \) \
        -mtime +"$KEEP_DAYS" -delete
fi

[ "$WARNINGS" -eq 0 ] || exit 2
```

Описание блоков скрипта:

| Блок | Назначение |
|---|---|
| `set -euo pipefail` и `umask 077` | Останавливает скрипт при ошибке. Архив и каталог назначения получают права только для владельца |
| Блок настроек | Задаёт каталоги, пути серверных настроек, исключения и защиту ссылок |
| `is_inside`, `is_sqlite`, `deny_reason` | Проверяют вложенность путей, заголовок базы SQLite и запрещённые цели |
| Корневые объекты (`add_root`) | Собирают список сохраняемых путей: www, `PATHS`, внешние цели |
| `process_link` и цикл по глубине | Определяют цели ссылок и решают, что добавить в архив |
| `list_tree` | Обходит каталог. Каталоги из `EXCLUDE_NAMES` остаются пустыми |
| `backup_db` | Делает копию базы через `.backup` и переносит права и дату исходной базы |
| Блок `meta/` | Записывает манифест, список путей и список ссылок |
| `tar -czf` | Упаковывает настоящие файлы и копии баз в один архив |
| Проверка и контрольная сумма | Проверяет архив, переименовывает его и создаёт `.sha256` |
| Ротация | Удаляет архивы и контрольные суммы старше `KEEP_DAYS` дней |

## 9. Исходный код restore_www.sh

Файл: `restore_www.sh`. Этот код проверен на тестовом дереве.

```bash
#!/usr/bin/env bash
# restore_www.sh - безопасное восстановление из архива backup_www.sh
set -euo pipefail
umask 022

# ====== Настройки ======
PRE_RESTORE_DIR="/var/backups/www-restore"   # сюда сохраняются файлы, которые будут перезаписаны
STAGE_BASE="/var/tmp"                        # где создаётся временный каталог распаковки
SHOW_LIMIT=20                                # сколько строк показывать в плане (--verbose: все)
EXTERNAL_DENY_TREES=(/proc /sys /dev /run /boot /bin /sbin /lib /lib32 /lib64 /usr /tmp)
EXTERNAL_DENY_EXACT=(/ /var /etc /home /root /opt /srv /mnt /media)
# =======================

usage() {
    cat <<'EOF'
Использование: restore_www.sh [параметры] АРХИВ

Без --apply скрипт только показывает план. Ничего не записывается.

Параметры:
  --apply               применить восстановление
  --only ГРУППА[,...]   восстановить только указанные группы (www, lighttpd, php, external, ...)
  --include-external    добавить группу external (внешние цели ссылок)
  --target-root КАТАЛОГ восстановить в другой корень вместо /
  --stop-services       остановить lighttpd и php-fpm на время восстановления
  --delete              удалять в назначении то, чего нет в архиве (опасно)
  --yes                 не спрашивать подтверждение
  --keep-stage          не удалять временный каталог распаковки
  --verbose             показывать в плане все строки
  -h, --help            эта справка

По умолчанию восстанавливаются все группы, кроме external.
EOF
}

die()  { echo "ОШИБКА: $*" >&2; exit 1; }
warn() { echo "ПРЕДУПРЕЖДЕНИЕ: $*" >&2; }

is_inside() {
    [ "$2" = "/" ] && return 0
    case "$1" in "$2" | "$2"/*) return 0 ;; esac
    return 1
}

is_sqlite() {
    [ -f "$1" ] && [ ! -L "$1" ] && [ -r "$1" ] || return 1
    LC_ALL=C head -c 15 -- "$1" 2>/dev/null | LC_ALL=C grep -qaF "SQLite format 3"
}

deny_reason() {
    local t="$1" d
    for d in "${EXTERNAL_DENY_EXACT[@]}"; do
        if [ "$t" = "$d" ]; then echo "запрещённый путь"; return 0; fi
    done
    for d in "${EXTERNAL_DENY_TREES[@]}"; do
        if is_inside "$t" "$d"; then echo "системный каталог $d"; return 0; fi
    done
    return 1
}

# ---------- Параметры ----------
APPLY=0; ONLY=""; INCLUDE_EXTERNAL=0; TARGET_ROOT=""; STOP_SERVICES=0
DELETE=0; ASSUME_YES=0; KEEP_STAGE=0; VERBOSE=0; ARCHIVE=""

need_value() { [ "$1" -ge 2 ] || die "Параметру $2 нужно значение"; }

while [ $# -gt 0 ]; do
    case "$1" in
        --apply) APPLY=1 ;;
        --only) need_value "$#" "$1"; ONLY="$2"; shift ;;
        --include-external) INCLUDE_EXTERNAL=1 ;;
        --target-root) need_value "$#" "$1"; TARGET_ROOT="$2"; shift ;;
        --stop-services) STOP_SERVICES=1 ;;
        --delete) DELETE=1 ;;
        --yes) ASSUME_YES=1 ;;
        --keep-stage) KEEP_STAGE=1 ;;
        --verbose) VERBOSE=1 ;;
        -h | --help) usage; exit 0 ;;
        -*) die "Неизвестный параметр: $1" ;;
        *) [ -z "$ARCHIVE" ] || die "Архив указан дважды"; ARCHIVE="$1" ;;
    esac
    shift
done

[ -n "$ARCHIVE" ] || { usage >&2; exit 1; }
[ -f "$ARCHIVE" ] || die "Нет файла $ARCHIVE"

if [ -n "$TARGET_ROOT" ]; then
    case "$TARGET_ROOT" in /*) ;; *) die "--target-root должен быть абсолютным путём" ;; esac
    while [ "${#TARGET_ROOT}" -gt 1 ] && [ "${TARGET_ROOT%/}" != "$TARGET_ROOT" ]; do TARGET_ROOT="${TARGET_ROOT%/}"; done
    [ "$TARGET_ROOT" = "/" ] && TARGET_ROOT=""
fi

IS_ROOT=0
[ "$(id -u)" -eq 0 ] && IS_ROOT=1
if [ "$IS_ROOT" -eq 0 ]; then
    warn "Запуск не от root: владельцы файлов не будут восстановлены."
fi

# ---------- Временный каталог и завершение ----------
STAGE=""
SERVICES_STOPPED=()
SERVICES_RESTARTED=0
on_exit() {
    if [ -n "$STAGE" ] && [ "$KEEP_STAGE" -eq 0 ]; then rm -rf "$STAGE"; fi
    if [ "${#SERVICES_STOPPED[@]}" -gt 0 ] && [ "$SERVICES_RESTARTED" -eq 0 ]; then
        echo "ВНИМАНИЕ: службы остановлены и не запущены: ${SERVICES_STOPPED[*]}" >&2
        echo "Проверьте результат и запустите их вручную: systemctl start ${SERVICES_STOPPED[*]}" >&2
    fi
}
trap on_exit EXIT

# ---------- Проверка архива ----------
SUMFILE="$ARCHIVE.sha256"
if [ -f "$SUMFILE" ]; then
    ( cd "$(dirname -- "$ARCHIVE")" && sha256sum -c --quiet "$(basename -- "$SUMFILE")" ) \
        || die "Контрольная сумма архива не совпала"
    echo "Контрольная сумма: OK"
else
    warn "Нет файла $SUMFILE: контрольная сумма не проверена."
fi

echo "Проверка содержимого архива..."
tar -tvzf "$ARCHIVE" --numeric-owner --quoting-style=c | awk '
function err(msg) { print "  " msg > "/dev/stderr"; bad = 1 }
{
    line = $0
    t = substr(line, 1, 1)
    if (!sub(/^[^ ]+ +[^ ]+ +[^ ]+ +[^ ]+ +[^ ]+ +/, "", line)) { err("не разобрана строка: " $0); next }
    if (!match(line, /^"([^"\\]|\\.)*"/)) { err("не разобрано имя: " $0); next }
    name = substr(line, 2, RLENGTH - 2)
    rest = substr(line, RLENGTH + 1)
    sub(/\/$/, "", name)
    n++; names[n] = name
    if (name !~ /^(rootfs|meta)(\/|$)/) err("имя вне rootfs и meta: " name)
    if (name ~ /(^|\/)\.\.(\/|$)/) err("имя содержит ..: " name)
    if (t == "-" || t == "d") { }
    else if (t == "l") { if (name ~ /^meta/) err("ссылка в meta: " name); links[name] = 1 }
    else if (t == "h") { if (rest !~ /^ link to "rootfs\//) err("жёсткая ссылка вне rootfs: " name) }
    else err("недопустимый тип записи " t ": " name)
}
END {
    for (i = 1; i <= n; i++) {
        s = names[i]
        while (match(s, /\/[^\/]*$/)) {
            s = substr(s, 1, RSTART - 1)
            if (s in links) { err("путь проходит через символическую ссылку: " names[i]); break }
        }
    }
    exit bad
}' || die "Архив повреждён или содержит недопустимые записи. Восстановление отменено."

# ---------- Распаковка в staging ----------
STAGE="$(mktemp -d "$STAGE_BASE/restore_www.XXXXXX")"
chmod 700 "$STAGE"
echo "Распаковка во временный каталог: $STAGE"
if [ "$IS_ROOT" -eq 1 ]; then
    tar -xpzf "$ARCHIVE" -C "$STAGE" --same-owner --no-overwrite-dir
else
    tar -xpzf "$ARCHIVE" -C "$STAGE" --no-same-owner --no-overwrite-dir
fi
[ -f "$STAGE/meta/paths.map" ] && [ ! -L "$STAGE/meta/paths.map" ] || die "В архиве нет meta/paths.map"
[ -d "$STAGE/rootfs" ] || die "В архиве нет каталога rootfs"
if [ -n "$(find "$STAGE/rootfs" \( -name $'*\n*' -o -name $'*\t*' \) -print -quit)" ]; then
    die "В архиве есть имена с табуляцией или переводом строки: не поддерживается"
fi

# ---------- Список корневых объектов ----------
R_GROUP=(); R_PATH=(); R_TYPE=()
declare -A ALL_GROUPS=()
while IFS=$'\t' read -r grp path typ; do
    [ -n "$grp" ] || continue
    [[ "$grp" =~ ^[A-Za-z0-9_-]+$ ]] || die "paths.map: недопустимая группа: $grp"
    case "$path" in /*) ;; *) die "paths.map: путь не абсолютный: $path" ;; esac
    case "$path" in */../* | */.. | *//*) die "paths.map: недопустимый путь: $path" ;; esac
    if reason="$(deny_reason "$path")"; then die "paths.map: путь $path запрещён ($reason)"; fi
    case "$typ" in d) [ -d "$STAGE/rootfs$path" ] && [ ! -L "$STAGE/rootfs$path" ] || die "paths.map: в архиве нет каталога $path" ;;
                   f) [ -f "$STAGE/rootfs$path" ] || [ -L "$STAGE/rootfs$path" ] || die "paths.map: в архиве нет файла $path" ;;
                   *) die "paths.map: недопустимый тип: $typ" ;; esac
    ALL_GROUPS["$grp"]=1
    R_GROUP+=("$grp"); R_PATH+=("$path"); R_TYPE+=("$typ")
done < "$STAGE/meta/paths.map"
[ "${#R_PATH[@]}" -gt 0 ] || die "paths.map пуст"

# ---------- Выбор групп ----------
declare -A SEL=()
if [ -n "$ONLY" ]; then
    IFS=',' read -r -a want <<< "$ONLY"
    for g in "${want[@]}"; do
        [ -n "${ALL_GROUPS[$g]+x}" ] || die "В архиве нет группы: $g (есть: ${!ALL_GROUPS[*]})"
        SEL["$g"]=1
    done
else
    for g in "${!ALL_GROUPS[@]}"; do
        [ "$g" = "external" ] || SEL["$g"]=1
    done
fi
if [ "$INCLUDE_EXTERNAL" -eq 1 ]; then
    [ -n "${ALL_GROUPS[external]+x}" ] || warn "В архиве нет группы external."
    SEL[external]=1
fi

# ---------- Анализ ----------
WORK="$STAGE/.work"
mkdir -p "$WORK"

snapshot() {   # путь, тип корня, режим find (-H или -P)
    {
        if [ "$2" = "d" ]; then
            find "$3" "$1" -mindepth 1 -printf '%P\t%y\t%s\t%Ts\t%l\n' 2>/dev/null || true
        else
            find -P "$1" -maxdepth 0 -printf '%f\t%y\t%s\t%Ts\t%l\n' 2>/dev/null || true
        fi
    } | LC_ALL=C sort
}

dest_of() { echo "$TARGET_ROOT$1"; }

TOTAL_CONFLICTS=0
SEL_IDX=()
echo
echo "=== План восстановления ==="
[ -n "$TARGET_ROOT" ] && echo "Корень назначения: $TARGET_ROOT"
for i in "${!R_PATH[@]}"; do
    [ -n "${SEL[${R_GROUP[$i]}]+x}" ] || continue
    SEL_IDX+=("$i")
    p="${R_PATH[$i]}"; typ="${R_TYPE[$i]}"; grp="${R_GROUP[$i]}"
    S="$STAGE/rootfs$p"; D="$(dest_of "$p")"
    W="$WORK/r$i"
    if [ "$typ" = "d" ]; then
        snapshot "$S" d -H > "$W.src"
        snapshot "$D" d -H > "$W.dst"
    else
        snapshot "$S" f -P > "$W.src"
        snapshot "$D" f -P > "$W.dst"
    fi
    awk -F'\t' -v OFS='\t' '
        FILENAME == ARGV[1] { dtype[$1] = $2; dsize[$1] = $3; dmtime[$1] = $4; dlink[$1] = $5; next }
        {
            p = $1; seen[p] = 1
            if (!(p in dtype)) { print "N", p, $2; next }
            st = "S"
            if ($2 == "d" && dtype[p] == "d") st = "S"
            else if ($2 == "d" || dtype[p] == "d") st = "K"
            else if ($2 != dtype[p]) st = "C"
            else if ($2 == "l") { if ($5 != dlink[p]) st = "C" }
            else if ($3 != dsize[p] || $4 != dmtime[p]) st = "C"
            print st, p, $2
        }
        END { for (p in dtype) if (!(p in seen)) print "X", p, dtype[p] }
    ' "$W.dst" "$W.src" | LC_ALL=C sort -t $'\t' -k2,2 > "$W.cmp"

    n_new=$(awk -F'\t' '$1=="N"' "$W.cmp" | wc -l)
    n_chg=$(awk -F'\t' '$1=="C"' "$W.cmp" | wc -l)
    n_same=$(awk -F'\t' '$1=="S"' "$W.cmp" | wc -l)
    n_extra=$(awk -F'\t' '$1=="X"' "$W.cmp" | wc -l)
    n_conf=$(awk -F'\t' '$1=="K"' "$W.cmp" | wc -l)
    TOTAL_CONFLICTS=$((TOTAL_CONFLICTS + n_conf))

    awk -F'\t' '$1=="N" || $1=="C" { print $2 }' "$W.cmp" > "$W.apply"
    awk -F'\t' '$1=="X" { print $2 "\t" $3 }' "$W.cmp" | awk -F'\t' '
        { if (last != "" && index($1, last "/") == 1) next; print $1; if ($2 == "d") last = $1 }
    ' > "$W.extra"

    label="$grp"; [ "$grp" = "external" ] && label="external, вне www"
    echo
    echo "[$label] $p ($( [ "$typ" = d ] && echo каталог || echo файл ))"
    echo "  новых: $n_new, перезаписывается: $n_chg, без изменений: $n_same, лишних в назначении: $n_extra, конфликтов типов: $n_conf"
    show() {   # статус, заголовок
        local cnt; cnt=$(awk -F'\t' -v s="$1" '$1==s' "$W.cmp" | wc -l)
        [ "$cnt" -gt 0 ] || return 0
        echo "  $2:"
        if [ "$VERBOSE" -eq 1 ]; then
            awk -F'\t' -v s="$1" '$1==s { print "    " $2 }' "$W.cmp"
        else
            awk -F'\t' -v s="$1" -v lim="$SHOW_LIMIT" '$1==s { c++; if (c <= lim) print "    " $2 } END { if (c > lim) print "    ... и ещё " c - lim }' "$W.cmp"
        fi
    }
    show K "КОНФЛИКТЫ ТИПОВ (файл и каталог): применение невозможно"
    show C "Будут перезаписаны"
    if [ "$DELETE" -eq 1 ]; then show X "Будут УДАЛЕНЫ (--delete)"; fi

    # Абсолютные ссылки при восстановлении в другой корень
    if [ -n "$TARGET_ROOT" ] && [ "$typ" = "d" ]; then
        abs=$(find "$S" -type l -lname '/*' -printf '    %P -> %l\n' | head -n "$SHOW_LIMIT")
        [ -z "$abs" ] || { echo "  Абсолютные ссылки ведут на настоящие пути системы, а не в $TARGET_ROOT:"; echo "$abs"; }
    fi
done
[ "${#SEL_IDX[@]}" -gt 0 ] || die "Не выбрано ни одной группы"

echo
if [ "$APPLY" -eq 0 ]; then
    echo "Это пробный запуск: ничего не записано. Для применения добавьте --apply."
    exit 0
fi

# ---------- Применение ----------
[ "$TOTAL_CONFLICTS" -eq 0 ] || die "Есть конфликты типов. Уберите мешающие файлы вручную и повторите."

if [ "$DELETE" -eq 1 ]; then echo "ВНИМАНИЕ: включён --delete. Лишние файлы в назначении будут удалены."; fi
if [ "$ASSUME_YES" -eq 0 ]; then
    read -r -p "Введите yes, чтобы применить восстановление: " ans
    [ "$ans" = "yes" ] || die "Отменено."
fi

SVC_ACTIVE=()
if [ -z "$TARGET_ROOT" ] && command -v systemctl >/dev/null; then
    mapfile -t SVC_ACTIVE < <(systemctl list-units --type=service --state=active --no-legend --plain \
        'lighttpd.service' 'php*-fpm.service' 2>/dev/null | awk '{print $1}')
fi
if [ "${#SVC_ACTIVE[@]}" -gt 0 ]; then
    if [ "$STOP_SERVICES" -eq 1 ]; then
        echo "Остановка служб: ${SVC_ACTIVE[*]}"
        systemctl stop "${SVC_ACTIVE[@]}"
        SERVICES_STOPPED=("${SVC_ACTIVE[@]}")
    else
        die "Работают службы: ${SVC_ACTIVE[*]}. Остановите их или добавьте --stop-services."
    fi
fi

TS="$(date +%Y-%m-%d_%H-%M-%S)"
PRE="$PRE_RESTORE_DIR/pre-restore-$TS"
mkdir -p "$PRE"
chmod 700 "$PRE_RESTORE_DIR" "$PRE" 2>/dev/null || true
echo "Сохранение перезаписываемых файлов: $PRE"

null_list() { tr '\n' '\0' < "$1"; }

for i in "${SEL_IDX[@]}"; do
    p="${R_PATH[$i]}"; typ="${R_TYPE[$i]}"
    S="$STAGE/rootfs$p"; D="$(dest_of "$p")"; W="$WORK/r$i"
    echo "Восстановление: [${R_GROUP[$i]}] $p"

    if [ "$typ" = "d" ]; then
        SB="$S"; DB="$D"; PB="$PRE/rootfs$p"
    else
        SB="$(dirname -- "$S")"; DB="$(dirname -- "$D")"; PB="$PRE/rootfs$(dirname -- "$p")"
    fi
    NEW_ROOT_DIR=0
    if [ "$typ" = "d" ] && [ ! -d "$DB" ]; then NEW_ROOT_DIR=1; fi
    mkdir -p -- "$DB" "$PB"
    if [ "$NEW_ROOT_DIR" -eq 1 ]; then
        chmod --reference="$S" -- "$DB" 2>/dev/null || true
        if [ "$IS_ROOT" -eq 1 ]; then chown --reference="$S" -- "$DB" 2>/dev/null || true; fi
    fi

    # Что перезаписывается: сохраняем в pre-restore
    awk -F'\t' '$1=="C" { print $2 }' "$W.cmp" > "$W.chg"
    if [ -s "$W.chg" ]; then
        null_list "$W.chg" | tar -cf - -C "$DB" --null --no-recursion -T - | tar -xpf - -C "$PB"
    fi
    if [ "$DELETE" -eq 1 ] && [ -s "$W.extra" ]; then
        null_list "$W.extra" | tar -cf - -C "$DB" --null -T - | tar -xpf - -C "$PB"
    fi

    # Базы SQLite: убираем старые -wal, -shm, -journal
    if [ -s "$W.apply" ]; then
        if [ "$typ" = "d" ]; then
            while IFS= read -r -d '' f; do
                rel="${f#"$S"/}"
                is_sqlite "$f" || continue
                grep -qxF -- "$rel" "$W.apply" || continue
                for suf in -wal -shm -journal; do
                    if [ -e "$D/$rel$suf" ] || [ -L "$D/$rel$suf" ]; then
                        mkdir -p -- "$PB/$(dirname -- "$rel")"
                        mv -- "$D/$rel$suf" "$PB/$rel$suf"
                        echo "  Убран старый файл: $rel$suf"
                    fi
                done
            done < <(find "$S" -type f \( -name '*.db' -o -name '*.sqlite' -o -name '*.sqlite3' \) -print0)
        elif is_sqlite "$S"; then
            for suf in -wal -shm -journal; do
                if [ -e "$D$suf" ] || [ -L "$D$suf" ]; then
                    mv -- "$D$suf" "$PB/$(basename -- "$p")$suf"
                    echo "  Убран старый файл: $p$suf"
                fi
            done
        fi
    fi

    # Копирование новых и изменённых объектов
    if [ -s "$W.apply" ]; then
        if [ "$IS_ROOT" -eq 1 ]; then OWN=(--same-owner); else OWN=(--no-same-owner); fi
        null_list "$W.apply" | tar -cf - -C "$SB" --null --no-recursion -T - \
            | tar -xpf - -C "$DB" "${OWN[@]}" --no-overwrite-dir
    fi

    # Удаление лишнего (только с --delete)
    if [ "$DELETE" -eq 1 ] && [ -s "$W.extra" ]; then
        while IFS= read -r rel; do
            rm -rf -- "${D:?}/$rel"
        done < "$W.extra"
    fi
done

# ---------- Запуск служб ----------
if [ "${#SERVICES_STOPPED[@]}" -gt 0 ]; then
    START=()
    for s in "${SERVICES_STOPPED[@]}"; do
        if [ "$s" = "lighttpd.service" ] && command -v lighttpd >/dev/null && [ -f /etc/lighttpd/lighttpd.conf ]; then
            if ! lighttpd -tt -f /etc/lighttpd/lighttpd.conf >/dev/null 2>&1; then
                echo "ВНИМАНИЕ: проверка конфигурации lighttpd не пройдена. lighttpd не запущен." >&2
                echo "Проверьте: lighttpd -tt -f /etc/lighttpd/lighttpd.conf" >&2
                continue
            fi
        fi
        START+=("$s")
    done
    if [ "${#START[@]}" -gt 0 ]; then systemctl start "${START[@]}"; fi
    SERVICES_STOPPED=()
    SERVICES_RESTARTED=1
fi

echo
echo "Готово. Перезаписанные файлы сохранены в $PRE"
```

Описание блоков скрипта:

| Блок | Назначение |
|---|---|
| Блок настроек | Задаёт каталог pre-restore, каталог staging и запрещённые пути |
| Разбор параметров | Читает параметры командной строки |
| Проверка архива (awk) | Отвергает опасные имена, ссылки и типы записей до распаковки |
| Распаковка в staging | Распаковывает архив в новый временный каталог |
| Чтение `paths.map` | Проверяет список корневых объектов и группы |
| Анализ | Сравнивает staging и назначение. Строит списки новых, изменённых и лишних объектов |
| План | Показывает результат и завершает работу без `--apply` |
| Подтверждение и службы | Спрашивает подтверждение. Останавливает службы или отказывается работать |
| Применение | Сохраняет перезаписываемое в pre-restore. Копирует новые и изменённые объекты через `tar` |
| Запуск служб | Проверяет конфигурацию lighttpd и запускает службы |

Примечание: Функции `is_inside`, `is_sqlite`, `deny_reason` и списки `EXTERNAL_DENY_TREES` и `EXTERNAL_DENY_EXACT` повторяются в обоих скриптах намеренно. Каждый скрипт самодостаточен: для установки достаточно скопировать файл. Если вы меняете эти функции или списки, меняйте их в обоих скриптах.

## 10. Настройка копирования

Параметры лежат в начале файла `backup_www.sh`.

| Параметр | Значение по умолчанию | Описание |
|---|---|---|
| `WWW_DIR` | `/var/www` | Каталог сайта. Аргумент 1 имеет приоритет |
| `DEST_DIR` | `/var/backups/www` | Каталог назначения. Аргумент 2 имеет приоритет |
| `KEEP_DAYS` | `30` | Срок хранения в днях. Значение `0` отключает удаление |
| `PATHS` | `lighttpd:/etc/lighttpd`, `php:/etc/php` | Пути серверных настроек в формате `группа:путь` |
| `EXCLUDE_NAMES` | `cache tmp` | Имена каталогов, содержимое которых не копируется |
| `LINK_DEPTH` | `3` | Глубина обработки цепочек ссылок |
| `MAX_EXTERNAL_MB` | `2048` | Максимальный размер одной внешней цели в мегабайтах |
| `EXTERNAL_DENY_TREES` | `/proc /sys /dev /run /boot /bin /sbin /lib /lib32 /lib64 /usr /tmp` | Цели внутри этих каталогов пропускаются |
| `EXTERNAL_DENY_EXACT` | `/ /var /etc /home /root /opt /srv /mnt /media` | Цели с этими путями пропускаются |

Каталоги можно задать двумя способами:

- **В самом скрипте.** Измените значения по умолчанию `WWW_DIR` и `DEST_DIR` в начале скрипта.
- **В командной строке.** Укажите каталоги после имени скрипта: `backup_www.sh /var/www /var/backups/www`.

Аргумент командной строки имеет приоритет над значением в скрипте.

Чтобы сохранить дополнительные пути (например, `.htpasswd` или сертификаты), добавьте строки в `PATHS`:

```bash
PATHS=(
    "lighttpd:/etc/lighttpd"
    "php:/etc/php"
    "certs:/etc/letsencrypt"
)
```

Примечание: Имя группы может содержать только латинские буквы, цифры, `_` и `-`. Имена `www` и `external` заняты.

Примечание: Параметры `KEEP_DAYS`, `PATHS`, `EXCLUDE_NAMES` и параметры защиты ссылок берутся только из скрипта.

## 11. Параметры восстановления

Использование: `restore_www.sh [параметры] АРХИВ`

| Параметр | Описание |
|---|---|
| `--apply` | Применить восстановление. Без него скрипт показывает только план |
| `--only ГРУППА[,ГРУППА]` | Восстановить только указанные группы (`www`, `lighttpd`, `php`, `external` и другие из архива) |
| `--include-external` | Добавить группу `external` (внешние цели ссылок) |
| `--target-root КАТАЛОГ` | Восстановить в другой корень вместо `/` |
| `--stop-services` | Остановить lighttpd и php-fpm на время восстановления и запустить после проверки |
| `--delete` | Удалить в назначении то, чего нет в архиве. Опасный режим |
| `--yes` | Не спрашивать подтверждение |
| `--keep-stage` | Не удалять временный каталог распаковки |
| `--verbose` | Показать в плане все строки |
| `-h`, `--help` | Показать справку |

Настройки в начале файла `restore_www.sh`:

| Параметр | Значение по умолчанию | Описание |
|---|---|---|
| `PRE_RESTORE_DIR` | `/var/backups/www-restore` | Каталог для сохранения перезаписываемых файлов |
| `STAGE_BASE` | `/var/tmp` | Каталог, в котором создаётся временный каталог распаковки |
| `SHOW_LIMIT` | `20` | Число строк списка в плане |
| `EXTERNAL_DENY_TREES`, `EXTERNAL_DENY_EXACT` | как в `backup_www.sh` | Запрещённые пути для записи |

## 12. Требования

| Требование | Значение |
|---|---|
| Операционная система | Debian Linux (или совместимая) |
| Оболочка | Bash 4.4 или новее |
| Пакеты | `sqlite3`, `tar` (GNU), `gzip`, `findutils`, `coreutils`, `gawk` или `mawk` |
| Права | root. Нужны для чтения всех настроек, сохранения владельцев и записи в системные каталоги |
| Свободное место для копирования | Во временном каталоге (по умолчанию `/tmp`) должно быть не меньше суммарного размера всех баз SQLite |
| Свободное место для восстановления | В `STAGE_BASE` должно быть не меньше распакованного размера архива. В `PRE_RESTORE_DIR` должно быть место для перезаписываемых файлов |

Примечание: Скрипт восстановления читает список записей из вывода GNU tar (`tar -tv`). Если формат вывода другой, скрипт отказывается работать с архивом и ничего не восстанавливает.

## 13. Коды выхода

**backup_www.sh**

| Код | Значение |
|---|---|
| 0 | Архив создан, предупреждений нет |
| 1 | Ошибка: нет `sqlite3`, нет каталога www, ошибка `tar` или проверка архива не пройдена |
| 2 | Архив создан, но есть предупреждения (пропущенная ссылка, не скопированная база, изменившиеся файлы) |

**restore_www.sh**

| Код | Значение |
|---|---|
| 0 | План показан или восстановление выполнено |
| 1 | Ошибка или отказ. Восстановление не выполнено или остановлено |

Примечание: Код `2` у `backup_www.sh` означает, что архив пригоден, но вы должны прочитать предупреждения в журнале.

## 14. Ограничения

- Скрипт копирования находит базы SQLite только по расширениям `.db`, `.sqlite`, `.sqlite3` и заголовку файла. Исключение: файл, на который ведёт ссылка из www и который лежит вне www, проверяется по заголовку при любом расширении. Базу с другим расширением внутри www скрипт копирует как обычный файл. Добавьте нужное расширение в команду `case` в цикле обхода.
- Скрипт пропускает зашифрованные базы (например, SQLCipher), потому что в их заголовке нет текста `SQLite format 3`.
- Скрипт не поддерживает пути с табуляцией и переводом строки.
- Скрипт не включает в архив базу, в имени которой есть одинарная кавычка (`'`): ни копией, ни обычным файлом. Скрипт пишет предупреждение, и код выхода равен `2`. Переименуйте такую базу.
- Скрипт ждёт снятия блокировки базы не более 30 секунд. Значение задано в команде `.timeout`.
- Скрипт не сохраняет ACL и расширенные атрибуты.
- Если файл изменился во время копирования, `tar` выдаёт предупреждение. Архив создаётся, код выхода равен `2`.
- Скрипт не обрабатывает ссылки внутри путей из `PATHS`.
- Скрипт восстановления определяет различие файлов по размеру и времени изменения (в секундах). Два файла с одинаковым размером и временем считаются одинаковыми, даже если содержимое различается.
- Скрипт восстановления не меняет права и владельца существующих каталогов и файлов, содержимое которых не изменилось.
- Скрипт восстановления не поддерживает имена с табуляцией и переводом строки.
- При восстановлении в другой корень (`--target-root`) абсолютные ссылки продолжают вести на настоящие пути системы.
- Режим `--delete` удаляет и содержимое каталогов `cache` и `tmp`, потому что в архиве эти каталоги пустые.

## 15. Безопасность

ПРЕДУПРЕЖДЕНИЕ: Не распаковывайте архив командой `tar -xzf архив -C /`. Эта команда перезапишет файлы системы и внешние каталоги без проверки. Используйте только `restore_www.sh` или процедуру из [раздела 24](#24-ручное-восстановление-без-скрипта).

ПРЕДУПРЕЖДЕНИЕ: Не используйте `cp` или `tar` для копирования открытых баз SQLite. Копия может быть повреждена.

ВНИМАНИЕ: Архив содержит все данные сайта, пароли в настройках, закрытые ключи и файлы `.htpasswd`. Права архива `600`, права каталога назначения `700`. Не меняйте их.

ВНИМАНИЕ: Ротация удаляет архивы безвозвратно. Убедитесь, что в каталоге назначения лежат только архивы этого проекта.

ВНИМАНИЕ: Каталог pre-restore содержит копии файлов сервера. Удаляйте старые копии, когда они больше не нужны.

---

# Часть Б. Внедрение

## 16. Перед началом

Соберите такие данные:

| Параметр | Пример | Ваше значение |
|---|---|---|
| Каталог www | `/var/www` | |
| Каталог назначения | `/var/backups/www` | |
| Дополнительные пути (сертификаты, `.htpasswd`) | `/etc/letsencrypt` | |
| Срок хранения (дни) | `30` | |
| Время запуска | `03:00` каждый день | |

Убедитесь, что на сервере у вас есть доступ `sudo`.

## 17. Установка

### 17.1 Установите пакет

```bash
sudo apt update
sudo apt install sqlite3
```

Проверьте установку:

```bash
sqlite3 --version
```

Команда показывает номер версии.

### 17.2 Установите скрипты

1. Создайте каталог для скриптов:

   ```bash
   sudo mkdir -p /opt/backup-www
   ```

2. Создайте файл `backup_www.sh`. Откройте редактор:

   ```bash
   sudo nano /opt/backup-www/backup_www.sh
   ```

3. Вставьте в файл код из [раздела 8](#8-исходный-код-backup_wwwsh). Сохраните файл.
4. Создайте файл `restore_www.sh` так же. Вставьте код из [раздела 9](#9-исходный-код-restore_wwwsh).

   Другой способ: скопируйте готовые файлы в каталог `/opt/backup-www/`.

5. Установите права. Скрипты должен запускать только root:

   ```bash
   sudo chmod 700 /opt/backup-www/backup_www.sh /opt/backup-www/restore_www.sh
   ```

6. Создайте каталог назначения:

   ```bash
   sudo mkdir -p /var/backups/www
   sudo chmod 700 /var/backups/www
   ```

ВНИМАНИЕ: Если вы копировали файлы с компьютера Windows, проверьте окончания строк. Окончания `CRLF` ломают скрипт. Выполните: `sudo apt install dos2unix` и `dos2unix /opt/backup-www/*.sh`.

### 17.3 Задайте каталоги и настройки

Выберите **один** из способов.

**Способ А: каталоги в скрипте.** Откройте скрипт и измените значения по умолчанию:

```bash
sudo nano /opt/backup-www/backup_www.sh
```

```bash
WWW_DIR="${1:-/var/www}"
DEST_DIR="${2:-/var/backups/www}"
KEEP_DAYS=30
```

После этого скрипт можно запускать без аргументов.

**Способ Б: каталоги в командной строке.** Не изменяйте скрипт. Укажите каталоги после имени скрипта:

```bash
sudo /opt/backup-www/backup_www.sh /var/www /var/backups/www
```

Примечание: Если вы используете оба способа, приоритет имеет аргумент командной строки.

Проверьте список `PATHS` в начале скрипта. Если путь не существует (например, PHP не установлен), скрипт пропускает его и выдаёт предупреждение. Удалите ненужную строку, чтобы код выхода был `0`.

## 18. Первый запуск и приёмка

1. Запустите скрипт вручную:

   ```bash
   sudo /opt/backup-www/backup_www.sh
   ```

2. Прочитайте вывод. Убедитесь, что для каждого корневого объекта есть строка `Обработка:`, а для каждой базы SQLite строка `SQLite:`.
3. Убедитесь, что последняя строка содержит текст `Готово:` и путь к архиву.
4. Если есть строки `ПРЕДУПРЕЖДЕНИЕ:`, прочитайте их. Решите, нужно ли менять настройки (раздел 25).
5. Проверьте контрольную сумму:

   ```bash
   cd /var/backups/www
   sudo sha256sum -c backup_www_ГГГГ-ММ-ДД_ЧЧ-ММ-СС.tar.gz.sha256
   ```

   Команда выводит `OK`.
6. Проверьте содержимое архива:

   ```bash
   sudo tar -tzf /var/backups/www/backup_www_ГГГГ-ММ-ДД_ЧЧ-ММ-СС.tar.gz | head -n 50
   ```

7. Убедитесь, что в списке есть `rootfs/var/www/`, `rootfs/etc/lighttpd/` и `meta/paths.map`.
8. Прочитайте список ссылок и манифест:

   ```bash
   mkdir -p /tmp/check
   sudo tar -xzf /var/backups/www/backup_www_ГГГГ-ММ-ДД_ЧЧ-ММ-СС.tar.gz -C /tmp/check meta
   sudo cat /tmp/check/meta/LINKS.txt /tmp/check/meta/MANIFEST.txt
   sudo rm -rf /tmp/check
   ```

   Убедитесь, что все ожидаемые внешние цели имеют статус "внешняя цель сохранена".

Приёмка копирования пройдена, когда все шаги дают правильный результат.

## 19. Расписание

Используйте `cron` пользователя root.

1. Откройте crontab пользователя root:

   ```bash
   sudo crontab -e
   ```

2. Добавьте строку (запуск каждый день в 03:00):

   ```cron
   0 3 * * * /opt/backup-www/backup_www.sh >> /var/log/backup_www.log 2>&1
   ```

3. Создайте файл журнала и задайте права:

   ```bash
   sudo touch /var/log/backup_www.log
   sudo chmod 600 /var/log/backup_www.log
   ```

4. Проверьте запись:

   ```bash
   sudo crontab -l
   ```

Примечание: Если вы используете способ Б из раздела 17.3, добавьте оба каталога после имени скрипта в строке cron.

### Ротация журнала (необязательно)

Создайте файл `/etc/logrotate.d/backup_www`:

```text
/var/log/backup_www.log {
    weekly
    rotate 8
    compress
    missingok
    notifempty
}
```

## 20. Эксплуатация

| Задача | Команда |
|---|---|
| Запустить копирование вручную | `sudo /opt/backup-www/backup_www.sh` |
| Показать архивы | `sudo ls -lh /var/backups/www` |
| Показать журнал | `sudo tail -n 50 /var/log/backup_www.log` |
| Показать содержимое архива | `sudo tar -tzf <архив>` |

Проверяйте журнал раз в неделю. Ищите слова `ОШИБКА` и `ПРЕДУПРЕЖДЕНИЕ`.

Примечание: Код выхода `2` означает, что архив создан, но есть предупреждения. Читайте журнал.

## 21. Проверка восстановления на копии

Выполните эту проверку после установки и после каждого изменения настроек. Она не трогает рабочий сервер.

1. Покажите план восстановления в отдельный каталог:

   ```bash
   sudo /opt/backup-www/restore_www.sh /var/backups/www/backup_www_ГГГГ-ММ-ДД_ЧЧ-ММ-СС.tar.gz \
       --target-root /srv/restore-test --include-external
   ```

2. Прочитайте план. Убедитесь, что скрипт не сообщает об ошибках и конфликтах.
3. Выполните восстановление в тестовый каталог:

   ```bash
   sudo /opt/backup-www/restore_www.sh /var/backups/www/backup_www_ГГГГ-ММ-ДД_ЧЧ-ММ-СС.tar.gz \
       --target-root /srv/restore-test --include-external --apply
   ```

4. Сравните результат с рабочим сайтом:

   ```bash
   sudo diff -rq /var/www /srv/restore-test/var/www
   ```

5. Проверьте целостность одной базы:

   ```bash
   sqlite3 /srv/restore-test/var/www/ПУТЬ/база.db "PRAGMA integrity_check;"
   ```

   Команда выводит `ok`.
6. Удалите тестовый каталог:

   ```bash
   sudo rm -rf /srv/restore-test
   ```

## 22. Восстановление на рабочем сервере

ПРЕДУПРЕЖДЕНИЕ: Восстановление перезаписывает рабочие файлы. Перед началом убедитесь, что вы выбрали правильный архив и группы.

1. Покажите план. Не добавляйте `--apply`:

   ```bash
   sudo /opt/backup-www/restore_www.sh /var/backups/www/backup_www_ГГГГ-ММ-ДД_ЧЧ-ММ-СС.tar.gz
   ```

2. Прочитайте план. Для каждого корневого объекта проверьте числа и списки "Будут перезаписаны".
3. Если нужно восстановить только часть данных, выберите группы:

   ```bash
   sudo /opt/backup-www/restore_www.sh <архив> --only www
   sudo /opt/backup-www/restore_www.sh <архив> --only lighttpd,php
   ```

4. Если нужно восстановить цели ссылок вне www, добавьте `--include-external`. Проверьте в плане пути группы `external`.
5. Если план показывает конфликты типов, переместите мешающие файлы вручную и повторите шаг 1.
6. Примените восстановление. Скрипт спросит подтверждение. Введите `yes`:

   ```bash
   sudo /opt/backup-www/restore_www.sh <архив> --stop-services --apply
   ```

7. Прочитайте последнюю строку. Она содержит путь к каталогу pre-restore.
8. Проверьте сайт в браузере и журнал lighttpd.
9. Если вы использовали `--stop-services` и lighttpd не запустился, выполните проверку конфигурации:

   ```bash
   sudo lighttpd -tt -f /etc/lighttpd/lighttpd.conf
   ```

   Исправьте ошибку и запустите службу: `sudo systemctl start lighttpd`.

Примечание: Если вы восстанавливаете базу SQLite, скрипт убирает старые файлы `-wal`, `-shm` и `-journal` этой базы и сохраняет их в pre-restore.

ВНИМАНИЕ: Не используйте `--delete`, если вы не уверены, что в назначении нет новых данных (например, загруженных файлов), которых нет в архиве. Скрипт сохраняет удаляемое в pre-restore, но восстановить его придётся вручную.

## 23. Откат восстановления

Используйте откат, если после восстановления сайт работает неправильно. Откат возвращает файлы, которые скрипт перезаписал или удалил.

1. Найдите каталог pre-restore:

   ```bash
   sudo ls -d /var/backups/www-restore/pre-restore-*
   ```

2. Посмотрите, какие файлы он содержит:

   ```bash
   sudo find /var/backups/www-restore/pre-restore-ГГГГ-ММ-ДД_ЧЧ-ММ-СС/rootfs \( -type f -o -type l \)
   ```

3. Остановите службы:

   ```bash
   sudo systemctl stop lighttpd
   ```

4. Верните файлы на прежние места:

   ```bash
   PRE=/var/backups/www-restore/pre-restore-ГГГГ-ММ-ДД_ЧЧ-ММ-СС
   sudo bash -c 'cd "$1/rootfs" && find . -mindepth 1 \( -type f -o -type l \) -print0 \
       | tar -cf - --null --no-recursion -T - \
       | tar -xpf - -C / --no-overwrite-dir' _ "$PRE"
   ```

5. Запустите службы:

   ```bash
   sudo systemctl start lighttpd
   ```

ПРЕДУПРЕЖДЕНИЕ: Команда в шаге 4 записывает файлы в их настоящие пути. Выполняйте шаг 2, чтобы увидеть список заранее.

## 24. Ручное восстановление без скрипта

Используйте эту процедуру, если `restore_www.sh` недоступен.

1. Распакуйте архив в новый пустой каталог. Не используйте `-C /`:

   ```bash
   mkdir -p /srv/restore-staging
   sudo tar -xpzf <архив> -C /srv/restore-staging
   ```

2. Прочитайте список путей и ссылок:

   ```bash
   cat /srv/restore-staging/meta/paths.map
   cat /srv/restore-staging/meta/LINKS.txt
   ```

3. Сравните нужный каталог с рабочим:

   ```bash
   sudo diff -rq /srv/restore-staging/rootfs/var/www /var/www
   ```

4. Остановите службы, которые используют восстанавливаемые данные.
5. Скопируйте только нужные файлы с сохранением прав и ссылок:

   ```bash
   sudo cp -a --remove-destination /srv/restore-staging/rootfs/var/www/ФАЙЛ /var/www/ФАЙЛ
   ```

6. Если вы восстанавливаете базу SQLite, сначала удалите рядом лежащие файлы `-wal` и `-shm` этой базы.
7. Запустите службы и удалите каталог `/srv/restore-staging`.

## 25. Неисправности

**backup_www.sh**

| Признак | Причина | Действие |
|---|---|---|
| `Установите sqlite3` | Пакет `sqlite3` не установлен | Выполните [раздел 17.1](#171-установите-пакет) |
| `Нет папки ...` | Неверный путь каталога www | Исправьте `WWW_DIR` |
| `Нет пути /etc/php (пропуск)` | Путь из `PATHS` не существует | Удалите строку из `PATHS` или установите пакет |
| `Недопустимое имя группы в PATHS` | Имя группы содержит недопустимые символы или занято | Исправьте строку в `PATHS` |
| `Ссылка ... пропущена (системный каталог ...)` | Цель ссылки в запрещённом каталоге | Если цель нужна, уберите каталог из `EXTERNAL_DENY_TREES`. Иначе ничего не делайте |
| `Ссылка ... пропущена (размер больше ... МБ)` | Цель слишком большая | Увеличьте `MAX_EXTERNAL_MB` или сохраните цель отдельным способом |
| `Достигнута глубина LINK_DEPTH` | Цепочка ссылок длиннее допустимой | Увеличьте `LINK_DEPTH` |
| `База с кавычкой в имени не поддерживается` | В имени базы есть одинарная кавычка. База не включена в архив | Переименуйте базу и повторите копирование |
| `Не удалось скопировать базу` | База заблокирована более 30 секунд или повреждена | Увеличьте значение `.timeout`. Выполните `PRAGMA integrity_check` для исходной базы |
| `tar: некоторые файлы изменились во время копирования` | Приложение изменяло файлы | Это предупреждение. Запустите копирование в менее нагруженное время |
| `tar завершился с кодом ...` | Ошибка чтения или записи | Проверьте права и свободное место в каталоге назначения |
| `Проверка архива не пройдена` | Архив повреждён при записи | Проверьте диск и свободное место. Повторите запуск |
| Скрипт останавливается: нет места на диске | Временный каталог заполнен | Задайте другой каталог: `TMPDIR=/srv/tmp /opt/backup-www/backup_www.sh` |
| Cron не запускает скрипт | Ошибка пути или прав | Проверьте журнал и выполните `grep CRON /var/log/syslog` |

**restore_www.sh**

| Признак | Причина | Действие |
|---|---|---|
| `Контрольная сумма архива не совпала` | Архив повреждён или изменён | Не используйте архив. Возьмите другой |
| `Нет файла ....sha256: контрольная сумма не проверена` | Файл контрольной суммы не лежит рядом с архивом | Скопируйте файл `.sha256` в тот же каталог |
| `Архив повреждён или содержит недопустимые записи` | Архив не создан скриптом `backup_www.sh` или изменён | Не используйте архив. Строки выше показывают причину |
| `paths.map: путь ... запрещён` | Список путей в архиве содержит запрещённый путь | Не используйте архив |
| `В архиве нет группы: ...` | Неверное имя в `--only` | Используйте имя из списка в сообщении |
| `Есть конфликты типов` | В назначении файл вместо каталога (или наоборот) | Переместите мешающие файлы вручную |
| `Работают службы: ...` | lighttpd или php-fpm работают | Остановите службы или добавьте `--stop-services` |
| `lighttpd не запущен` после восстановления | Проверка конфигурации не пройдена | Выполните `lighttpd -tt -f /etc/lighttpd/lighttpd.conf`, исправьте ошибку |
| `Запуск не от root` | Нет прав root | Запустите через `sudo`. Без root владельцы файлов не восстановятся |

## 26. Удаление

1. Удалите запись cron:

   ```bash
   sudo crontab -e
   ```

2. Удалите скрипты:

   ```bash
   sudo rm -rf /opt/backup-www
   ```

3. Удалите журнал и файл logrotate (если вы их создавали):

   ```bash
   sudo rm -f /var/log/backup_www.log /etc/logrotate.d/backup_www
   ```

ВНИМАНИЕ: Не удаляйте архивы и каталог pre-restore, если они нужны. Удаление скриптов не удаляет архивы в каталоге назначения.

## 27. Чек-лист приёмки

- [ ] Пакет `sqlite3` установлен.
- [ ] Скрипты лежат в `/opt/backup-www` и имеют права `700`.
- [ ] Каталоги заданы (в скрипте или в строке cron).
- [ ] Список `PATHS` соответствует серверу.
- [ ] Каталог назначения имеет права `700`.
- [ ] Первый запуск создал архив и файл контрольной суммы.
- [ ] В архиве есть сайт, настройки lighttpd и PHP, `meta/paths.map`.
- [ ] Список ссылок `LINKS.txt` не содержит неожиданных пропущенных целей.
- [ ] Запись cron активна.
- [ ] Восстановление в тестовый каталог выполнено, сравнение с сайтом прошло.
- [ ] Проверка целостности восстановленной базы выводит `ok`.

## 28. История изменений

| Версия | Дата | Автор | Изменение |
|---|---|---|---|
| 1.0 | 2026-12-09 | Claude (Anthropic) | Первый выпуск: копирование www и настроек сервера, обработка ссылок, безопасное восстановление |
| 1.1 | 2026-12-09 | Claude (Anthropic) | Уточнено поведение при базе с кавычкой в имени. Добавлены примечания о намеренном дублировании функций и о требовании GNU tar |