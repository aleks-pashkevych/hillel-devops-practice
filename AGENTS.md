# Інструкції для ШІ-асистентів у цьому репозиторії

Цей файл читають агенти для коду (перелік сумісних — на https://agents.md). Людям він теж корисний:
коротка пам'ятка, як тут усе влаштовано.

**Ви поповнюєте цей файл самі, від заняття до заняття** (блок «AI у цій темі» наприкінці кожного заняття
підкаже, що додати). На останньому занятті курсу агент працюватиме з репозиторієм, у якому вже є
весь ваш контекст.

## Що це за репозиторій

Навчальний репозиторій курсу DevOps. Автор — початківець, вчиться.

## Правила

1. **Нічого не застосовуй сам.** Пропонуй команду й пояснюй, що вона змінить; запускає людина.
2. **Перевіряй, а не вгадуй.** Після змін — запусти перевірку (`make check`) і покажи вивід.
3. **Жодних секретів у git і в промптах.** Ключі, паролі, токени — ніколи.

## Архітектура

docs/process-review.md — розбір процесу команди

## Відомі пастки
- systemd: після правки юніта — sudo systemctl daemon-reload.
- shop-status: працює від shop, пише лише в /srv/shop/www
(ProtectSystem=strict + ReadWritePaths); логи — journalctl -u shop-status.
- Джерело правди юніта — lessons/04-linux-systemd/ у репозиторії;
у /etc/systemd/system лише копія.
- systemd: після правки юніта — sudo systemctl daemon-reload.
- shop-status: працює від shop, пише лише в /srv/shop/www
(ProtectSystem=strict + ReadWritePaths); логи — journalctl -u shop-status.
- Джерело правди юніта — lessons/04-linux-systemd/ у репозиторії;
у /etc/systemd/system лише копія.

Створюючи PR з форку, GitHub за замовчуванням пропонує base-репозиторій nitrotol/hillel-devops-
practice. Для ДЗ змініть base на свій форк: PR — усередині вашого репозиторію. Якщо випадково
відкрили PR у репозиторій курсу — просто закрийте його.
## Git
When working with version control, follow these rules strictly:

* **Branching Strategy:** Never commit directly to `main` or `master`. Always create a dedicated branch for each homework or feature using prefixes like `homework/lesson-01`, `feature/add-auth`, or `fix/typo`.
* **Commit Messages:** Write clear, concise commit messages in English following the Conventional Commits format (`feat:`, `fix:`, `docs:`, `chore:`). Keep commits atomic (one logical change per commit).
* **Repository Hygiene:** Always run `git status` and `git diff` before staging files. Never commit `.env` files, API keys, credentials, or dependency folders (`node_modules/`, `.venv/`).

