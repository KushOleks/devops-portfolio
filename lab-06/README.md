# Лабораторна №6 — деплой Wishlist на PaaS

Виконано 6 основних завдань і 5 бонусних перевірок.
[Повний звіт із рішеннями, командами й цифрами — DEPLOY.md](https://github.com/KushOleks/withlist-api/blob/main/DEPLOY.md).

GitHub-акаунти: **KushOleks** — автор PR та ініціатор delivery; **Porchuk** —
reviews і production approvals. Дані staging/prod налаштовані в окремих ресурсах
акаунтів учасників. ookioy для цієї лабораторної не потрібен.

## Працюючі середовища

| Середовище | UI | API |
| --- | --- | --- |
| staging | https://wishlist-ui-staging-kusholeks.onrender.com | https://wishlist-api-staging-kusholeks.onrender.com |
| production | https://wishlist-ui-prod-kusholeks.onrender.com | https://wishlist-api-prod-kusholeks.onrender.com |

Поточний SHA: API `/version`, UI `/version.json`. Render Free може засинати,
тому перший запит після паузи потребує холодного старту.

## Основні завдання

1. **Сервіси даних.** Окремі Neon-проєкти wishlist-staging/wishlist-prod і дві Redis
   Upstash; Postgres `sslmode=require`, Redis `rediss://`. Секрети не потрапили до
   Git, образів чи звіту. [Ролі та TLS](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/database-roles.json).
2. **Міграції з нуля.** Початкова порожня ревізія виправлена. Є
   [помилка до](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/migrations-before.txt),
   [успіх після і список таблиць](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/migrations-after.txt),
   [фінальний schema check](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/schema-final-check.txt).
   DDL при старті прибране; перехід старої локальної БД через перевірений baseline,
   backup, stamp 097b917cc3f3 і upgrade head описаний у DEPLOY.md.
3. **API staging/prod.** GHCR sha-образи, окремі БД/Redis/ключі/CORS, PORT і /health.
   Реальні HTTPS CRUD-запити та браузерний UI перевірені.
4. **UI staging/prod.** Один образ із runtime API URL і PORT, nginx template,
   SPA fallback, no-store для конфігурації й revision. [Код UI](https://github.com/KushOleks/wishlist-ui/blob/main/DEPLOY.md).
5. **Доставка.** CI main → staging migration → deploy → smoke → approval Porchuk →
   production migration → той самий sha-образ. Prevent self-review і без admin bypass.
   Відкати проведені без downgrade; [історія з SHA, approvals і skipped steps](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/delivery-history.json).
6. **Експлуатація.** [Prod backup відновлено](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/backup-restore.json)
   в окремий PostgreSQL: count/latest id/created_at чотирьох таблиць збіглися;
   0,565 с на готовому сервері. Виявлену несумісність pg_attver і точне перетворення
   копії SQL описано, початковий dump збережено приватно.
   [Redis outage/recovery](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/redis-outage.json):
   шість HTTP 200 проб, той самий started_at, потім повернення healthy.
   Бюджет: 1 worker × (3 pool + 2 overflow) × 1 копія = 5; при перекритті двох
   копій до 10, плюс 1 direct-сесія міграції. Це менше навіть мінімальних 105
   доступних прямих з'єднань Neon 0,25 CU; фактичний max_connections при вимірі — 901.

## Бонуси

- **Один UI-образ:** JavaScript не перебудовується між staging/prod; URL API
  підставляється при запуску контейнера.
- **Expand/contract:** A додає notes і двобічний trigger, B переходить на notes,
  C прибирає стару SQL description. JSON description збережений. Реально перевірено
  A→попередній, B→A→B, C→B з читанням і створенням записів без downgrade.
- **Ролі:** міграції працюють owner, API — wishlist_app з DML без CREATE TABLE.
- **Smoke:** ключові staging endpoint-и перевіряються до production gate.
- **Пулер:** API використовує pooled Neon URL, міграції й dump — direct TLS URL.

[Доступність під час змін](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/availability-summary.json):
49/49 проб у семи контрольованих production-інтервалах успішні. Повний журнал
також містить 5 окремих мережевих/нічних помилок і прогалини під час пауз Mac.
Вибірковий моніторинг не є гарантією безперервного uptime; помилки не приховано.
Тимчасовий probe зупинений, staging Redis відновлений.

## Де показати на GitHub

- [Повний DEPLOY.md](https://github.com/KushOleks/withlist-api/blob/main/DEPLOY.md).
- [API delivery](https://github.com/KushOleks/withlist-api/actions/workflows/deploy.yml)
  та [UI delivery](https://github.com/KushOleks/wishlist-ui/actions/workflows/deploy.yml).
- [Перша API доставка](https://github.com/KushOleks/withlist-api/actions/runs/46735431450)
  і [UI доставка](https://github.com/KushOleks/wishlist-ui/actions/runs/46826099677).
- [Contract C](https://github.com/KushOleks/withlist-api/actions/runs/46825860996)
  і [rollback C→B](https://github.com/KushOleks/withlist-api/actions/runs/46826467028).
- [Усі докази](https://github.com/KushOleks/withlist-api/tree/main/docs/deploy-assets),
  [staging UI](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/staging-ui.jpg),
  [production UI](https://github.com/KushOleks/withlist-api/blob/main/docs/deploy-assets/production-ui.jpg).
