## Сервіси


|Сервіс|Юніт|Користувач / група|Де логи|Примітки|
|-|-|-|-|-|
|`nginx`|/usr/lib/systemd/system/nginx.service|root     nginx: master process /usr/sbin/nginx -g daemon on; master_process on;|www-data nginx: worker process|www-data nginx: worker process|access.log  access.log.1  access.log.2.gz  access.log.3.gz  error.log  error.log.1  error.log.2.gz  error.log.3.gz|конфіг сайту: `/etc/nginx/sites-available/shop`|
|`shop-status`|/etc/systemd/system/shop-status.service|root/root|www-data/www-data|`journalctl|grep shop-status`|||скрипт `/usr/local/bin/shop-status` (оновлюємо вручну з репозиторію)|

## Алгоритм діагностики, коли сервіс не працює

TODO: запишіть своїми словами 6 кроків діагностики сервісу systemd (з розділу 4
конспекту).

## Інциденти

### Інцидент 1: процес убито (SIGKILL)

- **Симптом:** TODO
- **Діагностика (реальний вивід `systemctl status` / `journalctl`):**

```text
TODO
**Причина (хто підняв сервіс і чому):** TODO
**Виправлення:** TODO
```
### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** TODO
- **Діагностика (реальний вивід `systemctl status` / `journalctl` з `203/EXEC`):**

```text
TODO
**Причина:** TODO
**Виправлення:** TODO
```
### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом (що бачить користувач сайту і `systemctl status`):** TODO
- **Діагностика (реальний вивід `journalctl`, `namei -l`, `sudo -u shop test -w`
  ):**

```text
TODO
**Причина:** TODO
**Виправлення та як не допустити знову:** TODOіз порівнянням systemd-analyze security shop-status до і після додаткових обмежень. -->
  ```

