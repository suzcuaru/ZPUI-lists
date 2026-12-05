# ZPUI-lists

Публичное зеркало серверных списков ZPUI (выгрузка `core -lists-export`).

| Файл | Формат |
|---|---|
| `exclusions.json` | `{"version": N, "items": ["host", ...]}` - системный skip-лист |
| `dns-providers.json` | `{"version": N, "items": [{id,name,ipv4,ipv6,doh,blocked,reason}, ...]}` - DNS-провайдеры |
| `autoselect.json` | `{"version": N, "data": {...}}` - серверные конфиги автоподбора |

Используется:
- клиентом ZPUI как fallback-источник списков (`internal/app/app_lists_fallback.go`);
- `tools/update-lists.ps1` при сборке (свежий skip-лист в дистрибутив).

URL: `https://raw.githubusercontent.com/suzcuaru/ZPUI-lists/main/<файл>`.
Обновление - ручное: `core -lists-export` на сервере -> push в этот репозиторий.
