# lighthouse-role

Роль для развёртывания веб-интерфейса LightHouse для ClickHouse поверх веб-сервера Nginx.

## Зависимости
Роль самостоятельно устанавливает и настраивает пакеты `nginx` и `git`.

## Переменные роли

### Defaults (`defaults/main.yml`)
| Переменная | Значение по умолчанию | Описание |
|---|---|---|
| `lighthouse_vcs` | `"https://github.com/VKCOM/lighthouse.git"` | Git-репозиторий LightHouse |
| `lighthouse_version` | `"master"` | Ветка или тег репозитория |
| `lighthouse_dir` | `"/var/www/lighthouse"` | Директория размещения файлов сайта |

### Vars (`vars/main.yml`)
| Переменная | Значение | Описание |
|---|---|---|
| `lighthouse_nginx_conf` | `"/etc/nginx/conf.d/lighthouse.conf"` | Путь к конфигу виртуального хоста Nginx |
| `lighthouse_listen_port` | `80` | Порт веб-сервера |

## Пример использования

```yaml
- hosts: lighthouse
  roles:
    - role: lighthouse-role