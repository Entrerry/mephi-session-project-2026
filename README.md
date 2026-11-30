# Курсовой проект: Администрирование РЕД ОС 8.0.3 (НИЯУ МИФИ 2026)

* **Студент (номер зачётной книжки):** `М265200`
* **Имя хоста:** `mephi-2026.domain.local`
* **ОС:** РЕД ОС 8.0.3 (Standard Server Minimal)

## Сводная таблица выполнения заданий и артефактов

| Раздел | Выполненные настройки | Подтверждающие файлы |
| :--- | :--- | :--- |
| **1. Сеть и хост** | Настроено имя хоста `mephi-2026.domain.local`, проверена доступность внешней сети. | `ping.out`, `history.out` |
| **2. Управление ПО** | Обновлена система через `dnf`, установлены `nginx` и `libcap-ng-utils`, пакет `tcpdump` загружен в `/tmp` и установлен через `rpm`. | `dnf.out`, `history.out` |
| **3. Файловые системы** | Второй диск `/dev/sdb` размечен в GPT, отформатирован в `ext4` с меткой `MEPHI_WEB` и смонтирован в `/mephi-web` через `/etc/fstab`. | `fstab`, `stat.out` |
| **4. Сервисы** | Веб-сервер `nginx` запущен и добавлен в автозагрузку `systemd`. | `journalctl.out` |
| **5. Управление доступом** | Созданы группы `devs` и `curators` (GID `4444`), пользователи `user1`–`user3` (UID `5501`–`5503`) и `curator`, `curator2`. Настроены права и Default ACL на `/data/mephi-2026`. Выданы Linux Capabilities (`cap_net_raw,cap_net_admin=eip`) для `/usr/sbin/tcpdump`. Включен SELinux (`Enforcing`), назначен контекст `httpd_sys_content_t` на `/mephi-web`. | `stat.out`, `getcap.out`, `getenforce.out`, `passwd`, `group` |
| **6. Аутентификация** | Кураторам назначена оболочка `/sbin/nologin`, установлен срок действия пароля `90` дней и минимальная длина `12` символов. | `passwd`, `shadow`, `pwquality.conf` |
| **7. Тестирование** | Создан `/mephi-web/index.html` с текстом `Hello from Student: М265200`, проверен ответ веб-сервера и наследование ACL. | `curl.out`, `mephi-screenshot.png` |
