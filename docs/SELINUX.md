# SELinux на хостах лаборатории: унификация в Enforcing

Дата внедрения: 12.12.2026. Документ описывает процедуру перевода Pi-хостов РЕД ОС в режим Enforcing, найденные проблемы и их решения, а также порядок отката.

## Итоговое состояние

| Хост | Режим | Зафиксировано в /etc/selinux/config | Особенности |
|-|-|-|-|
| redos-raspi (.149) | Enforcing | да | drop-in'ы таймаутов для wazuh-agent и httpd |
| wazuh-homelab (.37) | Enforcing | да | drop-in таймаута wazuh-agent |
| redosrp16 (.55) | Enforcing | да | wazuh-стек на /mnt/wazuh-ssd, fluent-bit quadlet |
| homeserver (.56) | Enforcing | да | диск Transcend 4 ТБ монтируется с context= |

## Процедура перевода (Pi, aarch64, РЕД ОС)

На Pi нет grubby, загрузочная строка — `/boot/cmdline.txt` (одна строка!). Схема одинакова для всех четырёх хостов (общий образ, PARTUUID совпадает).

```bash
# 1. Бэкапы
sudo cp /boot/cmdline.txt /boot/cmdline.txt.bak-selinux0
sudo cp /etc/selinux/config /etc/selinux/config.bak

# 2. Убрать отключение SELinux из загрузочной строки
sudo sed -i 's/ selinux=0//' /boot/cmdline.txt

# 3. Первая загрузка — в permissive с перемаркировкой
sudo sed -i 's/^SELINUX=.*/SELINUX=permissive/' /etc/selinux/config
sudo touch /.autorelabel
sudo reboot
```

Перемаркировка занимает ~6–18 минут (два ребута: relabel → обычная загрузка). После поднятия:

```bash
getenforce                     # Permissive
ls /.autorelabel               # файла нет — relabel отработал
sudo systemctl --failed        # ничего не должно быть
sudo ausearch -m avc -ts boot | grep -c denied   # в permissive фиксируем отказы

# 4. Если всё чисто — enforcing
sudo setenforce 1
sudo sed -i 's/^SELINUX=permissive/SELINUX=enforcing/' /etc/selinux/config
```

### Откат

- Рантайм: `sudo setenforce 0` (мгновенно, до перезагрузки).
- Перманентно: вернуть `selinux=0` из бэкапа — раздел /boot в FAT32, правится даже с Windows:

```
# на любом ПК: скопировать cmdline.txt.bak-selinux0 поверх cmdline.txt
```

## Грабли и решения

### 1. Большие ext4-диски и /.autorelabel (homeserver)

Диск Transcend 4 ТБ (ext4, 2,9 ТБ данных) примонтирован в /home/user/Transcend. Первая попытка relabel «зависла» на 2,5+ часа: restorecon честно пошёл перемаркировывать миллионы файлов на USB-HDD.

**Решение:** перед relabel закомментировать строку диска в /etc/fstab, после перевода в enforcing вернуть её с опцией контекста монтирования — метки выставляются ядром на лету, без обхода файлов:

```
UUID=f4be419b-... /home/user/Transcend ext4 nofail,context="system_u:object_r:samba_share_t:s0" 0 0
```

`samba_share_t` даёт smbd полный доступ к шаре в Enforcing. Для NTFS/exFAT это единственный вариант (xattrs там нет), для ext4 — самый быстрый.

### 2. Контейнерные данные на отдельном SSD (redosrp16)

Wazuh-стек живёт на /mnt/wazuh-ssd, созданном при выключенном SELinux — файлы остались `unlabeled_t`, autorelabel этот раздел не покрыл. Отказы wazuh-db/remoted/opensearch.

**Решение:**

```bash
sudo semanage fcontext -a -t container_file_t "/mnt/wazuh-ssd(/.*)?"
sudo restorecon -R /mnt/wazuh-ssd
```

Та же картина на homeserver с NetAlertX: bind-монтирование /var/lib/netalertx_data осталось в `var_lib_t`, PHP в контейнере не мог прочитать /data/config/app.conf («Permission denied», 502 через Caddy). Лечится так же:

```bash
sudo semanage fcontext -a -t container_file_t "/var/lib/netalertx_data(/.*)?"
sudo restorecon -R /var/lib/netalertx_data
sudo podman restart netalertx
```

### 3. nginx → upstream (redosrp16)

HomeRepo проксируется nginx'ом на 127.0.0.1:8090 — в Enforcing соединения httpd_t наружу запрещены (502 Bad Gateway).

**Решение:** `sudo setsebool -P httpd_can_network_connect=1`

### 4. fluent-bit в контейнере (redosrp16)

Контейнер описан quadlet'ом `/etc/containers/systemd/fluent-bit.container` (НЕ руками `podman run`). В Enforcing fluent-bit внутри контейнера не мог читать логи хоста.

**Решение:** добавить в секцию `[Container]` строку `SecurityLabelDisable=true` (аналог `podman run --security-opt label=disable`, как на эталонном homelab), затем:

```bash
sudo systemctl daemon-reload
sudo systemctl restart fluent-bit
```

### 5. Таймауты systemd после relabel (все Pi)

Первая загрузка после relabel медленная: httpd сегфолтился при старте, wazuh-agent и jenkins не влезали в таймаут systemd.

**Решение — drop-in'ы:**

```bash
# /etc/systemd/system/wazuh-agent.service.d/timeout.conf
[Service]
TimeoutStartSec=300

# /etc/systemd/system/httpd.service.d/restart.conf
[Service]
Restart=on-failure
TimeoutStartSec=300

# /etc/systemd/system/jenkins.service.d/timeout.conf
[Service]
TimeoutStartSec=900
Restart=on-failure
```

После создания: `sudo systemctl daemon-reload`.

### 6. Косметический AVC: php-fpm net_admin (redosrp16)

php-fpm раз в ~10 секунд дёргает `net_admin` (проверка интерфейсов в статусе) — `avc: denied { net_admin } for comm="php-fpm"`. На работу не влияет, в логах шумит. При желании глушится локальным модулем политики.

## Диагностика AVC

ausearch на redosrp16 теряет записи (auditctl -s: lost>0) — полная картина в /var/log/messages (audisp-syslog дублирует туда):

```bash
sudo grep -i 'avc:.*denied' /var/log/messages | tail
sudo ausearch -m avc -ts recent 2>/dev/null | grep denied
```

dontaudit-правила на время разбора выключаются `sudo semodule -DB`, возвращаются `sudo semodule -B`.

## Проверка wazuh-агентов после перевода

```bash
# на redosrp16 (менеджер)
sudo podman exec wazuh.manager /var/ossec/bin/agent_control -l
```

Внимание при проверке портов внутри контейнера: в /proc/net/tcp порты в hex, 1514 = `05EA` (не 0596!).
