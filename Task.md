Уровень 1: основы и поведение синхронизации

1. Drift и selfHeal
Задеплойте nginx, затем руками измените реплики или образ через kubectl edit/kubectl scale. Посмотрите, как Argo откатывает изменения. Потом выключите selfHeal и повторите: приложение станет OutOfSync, но не откатится. Добавьте ignoreDifferences для поля spec.replicas и подключите HPA, чтобы понять, зачем это нужно.

2. Prune и orphaned resources
Удалите манифест из репозитория при prune: true и prune: false. Затем включите orphanedResources в проекте и посмотрите, как Argo показывает ресурсы, о которых он не знает.

3. Sync waves и hooks
Соберите приложение из Namespace, ConfigMap, Job миграции БД и Deployment. Расставьте argocd.argoproj.io/sync-wave и используйте PreSync/PostSync хуки. Намеренно уроните Job и посмотрите, что произойдёт с синхронизацией.

Уровень 2: паттерны организации

4. App of Apps
Один корневой Application, который создаёт остальные. Попробуйте бутстрап всего кластера одной командой kubectl apply.

5. ApplicationSet с разными генераторами

list: dev/stage/prod с разными values.
git directories: каждая папка в репо автоматически становится приложением.
pull request generator: на каждый PR поднимается превью-окружение, закрыли PR, окружение удалилось.

6. Мультикластер
Поднимите второй кластер (kind или k3d), добавьте его через argocd cluster add и раскатайте одно приложение на оба кластера через ApplicationSet с clusters генератором.

Уровень 3: безопасность и мульти-тенантность

7. Проекты и RBAC
Создайте два AppProject (team-a, team-b) с ограничением по namespace, репозиториям и kinds ресурсов (например, запретить ClusterRole). Заведите локального пользователя с ролью, которая видит только свой проект. Попробуйте обойти ограничения и посмотрите на ошибки.

8. Секреты без хранения в Git
Реализуйте один из подходов: Sealed Secrets, External Secrets Operator, SOPS + KSOPS или Vault + argocd-vault-plugin. Сравните, где удобнее и что происходит при ротации.

9. SSO
Подключите Dex или внешний OIDC (Keycloak) и свяжите группы с ролями Argo CD.

Уровень 4: продвинутая доставка

10. Progressive delivery с Argo Rollouts
Canary с анализом метрик из Prometheus: если ошибки растут, автоматический откат. Затем blue/green с ручным промоушеном.

11. Image Updater / полный GitOps-цикл
CI собирает образ и пушит в реестр, Argo CD Image Updater или Renovate обновляет тег в Git, Argo выкатывает. Заодно разберите, чем это лучше, чем пуш из CI через kubectl.

12. Helm и Kustomize в одном
Приложение с несколькими источниками (sources): чарт из одного репо, values из другого. Затем Kustomize-оверлеи для окружений. Сравните, как это выглядит в диффах.

Уровень 5: операции и «боевые» сценарии

13. Платформа через Argo
Разверните через ApplicationSet весь платформенный стек: ingress-controller, cert-manager, monitoring, Chaos Mesh, Pyroscope. Хороший тест того, как Argo справляется с CRD и порядком установки (sync waves, SkipDryRunOnMissingResource).

14. Disaster recovery
Удалите весь кластер (или namespace argocd), поднимите заново и восстановите всё из Git одним бутстрапом. Это лучшая проверка, действительно ли у вас GitOps. Заодно потренируйтесь с argocd admin export/import.

15. Сломать и починить
Устройте себе аварии и найдите причину только по UI, логам и событиям:

опечатка в манифесте;
удалён CRD, от которого зависят ресурсы;
застрявший finalizer при удалении приложения;
ComparisonError из-за недоступного репозитория (как ваша текущая ошибка);
бесконечный OutOfSync из-за полей, которые мутирует контроллер или webhook.

16. Мониторинг самого Argo CD
Включите метрики, соберите дашборд Grafana и алерты: приложение OutOfSync дольше 15 минут, Degraded, ошибки синхронизации. Добавьте notifications в Telegram или Slack.