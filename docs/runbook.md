## Сервіси


|Сервіс|Юніт|Користувач / група|Де логи|Примітки|
|-|-|-|-|-|
|`nginx`|/usr/lib/systemd/system/nginx.service|root     nginx: master process /usr/sbin/nginx -g daemon on; master_process on;|www-data nginx: worker process|www-data nginx: worker process|
|`shop-status`|/etc/systemd/system/shop-status.service|shop / shopdev|www-data/www-data|`journalctl|grep shop-status`|

## Алгоритм діагностики, коли сервіс не працює

1.  Перевірити стан самого сервіса;
2.  Проаналізувати логи сервіса на причину помилки;
3.  Перевірити мережу, доступність портів та налаштування брандмаузера;
4.  Перевірити наявняить вільного місця на диску та у системі;
5.  Перезапустити сервіс та перевірити знову;

## Інциденти

### Інцидент 1: процес убито (SIGKILL)

- **Симптом:**  systemctl status shop-status видає Active: failed
- \**Діагностика (реальний вивід `systemctl status` / `journalctl`):

```text
alex@devops:~/DevOps/hillel-devops-practice/docs$ sudo systemctl status shop-status.service
○ shop-status.service - shop status writer
     Loaded: loaded (/etc/systemd/system/shop-status.service; enabled; preset: enabled)
     Active: inactive (dead) since Sun 2026-12-27 10:56:04 EET; 11s ago
   Duration: 1min 4.979s
 Invocation: 73f536a4657647a9a7e071ec9c20b51f
    Process: 2709 ExecStart=/usr/local/bin/shop-status (code=exited, status=0/SUCCESS)
   Main PID: 2709 (code=exited, status=0/SUCCESS)
   Mem peak: 2.9M
        CPU: 113ms

Dec 27 10:54:59 devops systemd[1]: Started shop-status.service - shop status writer.
Dec 27 10:54:59 devops shop-status[2709]: shop-status: старт (user=shop, pid=2709, root=/srv/shop/www, interval=30s)
Dec 27 10:54:59 devops shop-status[2709]: shop-status: оновлено /srv/shop/www/status.json (2026-12-27T08:54:59Z, user=shop, pid=2709)
Dec 27 10:55:29 devops shop-status[2709]: shop-status: оновлено /srv/shop/www/status.json (2026-12-27T08:55:29Z, user=shop, pid=2709)
Dec 27 10:55:59 devops shop-status[2709]: shop-status: оновлено /srv/shop/www/status.json (2026-12-27T08:55:59Z, user=shop, pid=2709)
Dec 27 10:56:04 devops shop-status[2709]: shop-status: отримано сигнал завершення, виходжу коректно (код 0)
Dec 27 10:56:04 devops systemd[1]: Stopping shop-status.service - shop status writer...
Dec 27 10:56:04 devops shop-status[2709]: Terminated                 wait $!
Dec 27 10:56:04 devops systemd[1]: shop-status.service: Deactivated successfully.
Dec 27 10:56:04 devops systemd[1]: Stopped shop-status.service - shop status writer
**Причина (хто підняв сервіс і чому):** user зупинив сервіс
**Виправлення:** запустити сервіс
```
### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** TODO
- **Діагностика (реальний вивід `systemctl status` / `journalctl` з `203/EXEC`):**

```
.


**Причина:** невірно вказан шлях ReadWritePaths=/srv/shop/www/shopdev
**Виправлення:** виправити шлях ReadWritePaths=/srv/shop/www
```
### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом (що бачить користувач сайту і `systemctl status`):** TODO
- **Діагностика (реальний вивід `journalctl`, `namei -l`, `sudo -u shop test -w`
  ):**

```text

**Причина:** втрата прива виконання читання або запису для користувача
**Виправлення та як не допустити знову:** повернути право на запис, читання або виконування
```
Dec 24 13:22:38 devops shop-status\[10265]: shop-status: старт (user=shop,
pid=10265, root=/srv/shop/www-broken, interval=30s) Dec 24 13:22:38 devops
shop-status\[10265]: shop-status: каталог /srv/shop/www-broken не існує Dec 24
13:22:38 devops systemd\[1]: shop-status.service: Main process exited,
code=exited, status=1/FAILURE Dec 24 13:22:38 devops systemd\[1]:
shop-status.service: Failed with result 'exit-code'. Dec 24 13:22:40 devops
systemd\[1]: shop-status.service: Scheduled restart job, restart counter is at
6.


