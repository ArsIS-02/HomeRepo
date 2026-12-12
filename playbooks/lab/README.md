# Плейбуки «ЛАБ»

Готовые плейбуки для ежедневной работы с домашней лабораторией. Проверены на
РЕД ОС 8.0.3 (x86_64 и aarch64), 9 хостов. Импорт в панель:

```bash
homerepo playbook import playbooks/lab/*.yml
```

| Файл | Что делает | Режим |
|---|---|---|
| `lab-facts.yml` | Сводка по хостам: ОС, ядро, RAM, аптайм, количество доступных обновлений, заполнение дисков | read-only |
| `lab-security-updates.yml` | Считает обновления безопасности (`dnf updateinfo list security`) на каждом хосте | read-only |
| `lab-disk-usage.yml` | Находит разделы с заполнением ≥ 75 % (порог — переменная `threshold`) | read-only |
| `lab-timezone.yml` | Гарантирует таймзону Asia/Yekaterinburg и включённую NTP-синхронизацию | идемпотентный |
| `lab-services.yml` | Статус ключевых служб: wazuh-agent, fluent-bit, auditd, node_exporter, homerepo-agent, periphery, sshd, firewalld | read-only |
| `lab-listeners.yml` | Какие TCP-порты слушает каждый хост (карта сетевой поверхности) | read-only |
| `lab-sudo-audit.yml` | Кто имеет sudo: члены wheel и записи sudoers.d | read-only |
| `lab-cleanup-report.yml` | Где сколько места зря: journald, кэш dnf, /tmp, число старых ядер | read-only |
| `lab-fluent-bit.yml` | Унификация сбора логов: fluent-bit с эталонным конфигом на контейнерные хосты | идемпотентный |
| `lab-cert-expiry.yml` | Сертификаты с истекающим сроком (< 30 дней) на всех хостах (через `sudo -n`, без ложных срабатываний на правах) | read-only |
| `lab-selinux.yml` | Режим SELinux и число отказов (AVC denied) за последние сутки | read-only |
| `lab-connectivity.yml` | Связность с ключевыми сервисами: Graylog API, Wazuh manager, FreeIPA LDAP, HomeRepo | read-only |
| `lab-containers.yml` | Состояние rootful-контейнеров podman: всего/работает/остановлены (через `sudo -n`) | read-only |
| `lab-portainer-agent.yml` | Разворачивает portainer-agent (tcp/9001, `label=disable` для SELinux, автозапуск) | идемпотентный, точечный (`--limit`) |

Особенности:

- Вызовы `dnf` обёрнуты в `timeout 120`: при зависшем репозитории задача
  завершится и отдаст 0, а не повесит весь запуск.
- `serial: 4` — не более четырёх хостов одновременно, чтобы не упираться в
  блокировку rpm на маленьких устройствах.
