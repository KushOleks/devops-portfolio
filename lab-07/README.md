# Лабораторна №7 — Оркестрація контейнерів

Виконано **6 основних завдань та 5 бонусів (+6 балів)**.

Wishlist перенесено з PaaS у локальний k3d Kubernetes: PostgreSQL та Redis тепер усередині кластера.
Хмарні ресурси лабораторної №6 не використовуються цим середовищем.

[Повний звіт, рішення, команди та цифри — K8S.md](https://github.com/KushOleks/withlist-api/blob/main/K8S.md).
[Маніфести](https://github.com/KushOleks/withlist-api/tree/main/k8s),
[скрипти](https://github.com/KushOleks/withlist-api/tree/main/scripts/k8s),
[сирі докази](https://github.com/KushOleks/withlist-api/tree/main/docs/k8s-assets).

## Запуск на Mac

```bash
cd /Users/mac/Documents/DevOps/lab-04/withlist-api
make k8s-up
export KUBECONFIG="$PWD/.local/k8s/kubeconfig"
kubectl get nodes -o wide
kubectl -n wishlist get pods,svc,ingress,pvc
```

UI: `http://wishlist.localhost:8080`; API: `http://api.wishlist.localhost:8080`.
Якщо `*.localhost` не резолвиться, додати обидва імені до `/etc/hosts` як `127.0.0.1`.
Порт 8080 має бути вільним; старий UI Compose лабораторної №5 на час роботи кластера зупинений.

Видалити весь навчальний кластер і його локальні дані: `make k8s-down`.
Збереження даних після видалення pod не означає їх збереження після видалення всього кластера.

## Основні завдання

1. **Кластер як код.** k3d 5.9.0, закріплений k3s v1.33.6-k3s1, один server і два agents,
   порт 8080 на load balancer, namespace wishlist. Повне видалення й повторний запуск — **136 с**, включно з установленням Argo Core. `make k8s-up` створює весь застосунок;
   `make k8s-down` видаляє кластер. Окремий kubeconfig не змінює глобальний context.
2. **Дані.** PostgreSQL 18.1 StatefulSet, PVC та headless Service; Redis без постійного сховища.
   Secret генерується приватно з випадковими значеннями, не зберігається в Git.
   Реальний wishlist пережив видалення postgres-0. PV лежить на agent-0 у local-path:
   тому PostgreSQL не може просто переїхати з даними на іншу ноду.
3. **Застосунок.** API/UI Deployments та Services, API від двох копій, GHCR SHA-образи.
   ConfigMap/Secret, Traefik, дві localhost-адреси, SPA fallback. Readiness перевіряє PostgreSQL,
   liveness — процес через /version. Redis не впливає на readiness. Requests/limits обґрунтовані
   реальними `kubectl top` та peak RSS Alembic. UI працює в третьому середовищі без rebuild.
4. **Міграції.** Job із тим самим API образом перед apply Deployment; при Failed старі копії
   залишаються. Контрольний старий образ не знав нової ревізії Alembic — Job впав, SHA API не змінився.
   Для Argo CD порядок забезпечує PreSync hook.
5. **CI.** На PR — kubeconform strict, тимчасовий тринодовий кластер у runner, міграція,
   rollout і smoke через Ingress. Обидві Kubernetes перевірки required для main.
   [Навмисно неправильний replicas — червоний CI](https://github.com/KushOleks/withlist-api/actions/runs/48082471716),
   [виправлений варіант — зелений CI](https://github.com/KushOleks/withlist-api/actions/runs/48099541858).
6. **Експлуатація.** Виконані SHA update, rollout undo, видалення API pod, Redis outage,
   зупинка PostgreSQL agent не менше шести хвилин і OOM-контроль. Для кожного збережені HTTP-коди.

## Бонуси

- **GitOps:** Argo CD Core, обмежений AppProject, PreSync міграція. Pipeline перевіряє
  опублікований GHCR образ і комітить SHA в окрему гілку. Після PR, CI, review та merge
  Argo забирає main вихідним з'єднанням — Mac не потребує публічного вхідного доступу.
- **Оновлення без помилок:** preStop 10 с, grace period 45 с, maxSurge=1/maxUnavailable=0.
  15 187 запитів, 0 помилок. Без grace — 66 HTTP 502 із 12 325 запитів; обидва журнали збережені.
- **NetworkPolicy:** PostgreSQL/Redis доступні лише API та migration Job. Сторонньому pod
  TCP-з’єднання відхилені, з API в той самий момент підключення успішні.
- **HPA:** CPU target 70%, від 2 до 4 копій під навантаженням, після зняття — автоматично до 2.
- **PDB і drain:** minAvailable=1. На час ізольованого drain підготовлено 3 API копії;
  на цільовій server-ноді була реальна API-копія. 3114 запитів, 0 помилок.
  PostgreSQL, Traefik і CoreDNS були на інших нодах; це не доказ HA усіх компонентів кластера.

## Виміряні результати

| Перевірка | Запитів | Неуспішних |
|---|---:|---:|
| Rolling update | 15 187 | 0 |
| Rollback | 6260 | 0 |
| Видалення API pod | 520 | 0 |
| Redis недоступний | 532 | 0 |
| Занизький memory limit | 443 | 0 — старі копії зберегли доступність |
| Ізольований drain | 3114 | 0 |
| Видалення PostgreSQL pod | 796 | 70 |
| Відмова agent із PostgreSQL | 6601 | 5369 |

PostgreSQL — одна копія з локальним томом, тому його недоступність означає простій;
помилки не приховані. У першому drain було 9 HTTP 502 у хвості попереднього контрольного rollout;
його журнал теж залишено, але він не зарахований як успішний API drain.

**Акаунти:** KushOleks — реалізація, локальні перевірки й PR; Porchuk — review після зеленого CI.
Індивідуальний локальний запуск Porchuk не заявляється.

## GitOps і фінальний стан

- [Реалізація PR №17](https://github.com/KushOleks/withlist-api/pull/17).
- [Proposal workflow](https://github.com/KushOleks/withlist-api/actions/runs/48101060800)
  створив commit від github-actions[bot]; [PR №18](https://github.com/KushOleks/withlist-api/pull/18)
  схвалено Porchuk і злитий після зеленого CI.
- Argo CD автоматично розгорнув API `sha-0b12a4919d9f12a0b4694fcafae75debff187849`.
  [Фінальний стан](https://github.com/KushOleks/withlist-api/blob/main/docs/k8s-assets/final-state.json):
  Synced/Healthy, API/Redis healthy, реальний wishlist читається з кластерної PostgreSQL.
- Після ручного undo показано справжній drift: Git бажав новий SHA, живий API працював на попередньому.
  Auto-sync відновлений, Git-версія повернулася. Для постійного rollback потрібен PR із попереднім SHA.
- Kubernetes-only коміти не запускають хмарний PaaS deploy: staging/production jobs пропускаються.

Для демонстраційних даних після порожнього up: `make k8s-demo`.
VS Code workspace на Mac: `/Users/mac/Documents/DevOps/lab-04/Lab-07.code-workspace`.

