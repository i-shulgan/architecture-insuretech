# Task2 — Horizontal Pod Autoscaler по памяти

В каталоге находятся:

- `deployment.yaml` — тестовое приложение, одна начальная реплика, порт `8080`, `requests.memory` и `limits.memory` по `30Mi`;
- `service.yaml` — `NodePort` Service: порт сервиса `80`, `targetPort: http` (порт `8080` контейнера); внешний `nodePort` кластер назначает сам из диапазона 30000–32767, поэтому в манифесте он не фиксируется;
- `hpa.yaml` — HPA по memory utilization с целью `80%`, диапазон от 1 до 10 реплик;
- `locustfile.py` — сценарий нагрузки: случайное ожидание 1–5 секунд и `GET /`;
- `locust-test.yaml` — воспроизводимый in-cluster запуск Locust 2.46.3 с тем же сценарием;
- `hpa-scaling-evidence.log` — реальные логи чистого прогона, показывающие переход с одной pod-реплики на две.

## Воспроизведение

```bash
minikube start
minikube addons enable metrics-server

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml

kubectl rollout status deployment/scaletestapp
```

После появления метрик нагрузочный тест можно запустить внутри кластера. Job задаёт
верхнюю границу 1 500 пользователей, скорость их запуска 5 пользователей в секунду и
длительность теста 160 секунд. Граница намеренно выше достижимой: за 160 секунд при
скорости 5 польз./сек нагрузка доходит до ~800 одновременных пользователей, то есть
профилем теста является сам плавный рост (ramp-up), а не выход на плато. Этого
достаточно, чтобы HPA среагировал:

```bash
kubectl apply -f locust-test.yaml
kubectl logs -f job/scaletestapp-locust
```

Для необязательного ручного доступа к Service с хоста можно запустить в отдельном
терминале `minikube service scaletestapp --url`. На macOS команда может удерживать
foreground tunnel; для in-cluster Job она не нужна.

Состояние масштабирования проверяется командами:

```bash
kubectl get hpa scaletestapp
kubectl get pods -l app.kubernetes.io/name=scaletestapp
kubectl top pods -l app.kubernetes.io/name=scaletestapp
kubectl describe hpa scaletestapp
```

Для повторного запуска Job его нужно удалить, а затем создать снова:

```bash
kubectl delete job scaletestapp-locust
kubectl apply -f locust-test.yaml
```

В приложенных логах Locust обращался к `http://scaletestapp` внутри Minikube. Это исключило нестабильность локального tunnel на macOS. В ConfigMap встроен тот же сценарий, что и в `locustfile.py`: случайное ожидание 1–5 секунд и `GET /`.

## `replicas: 1` и повторный apply

Поле `replicas: 1` в `deployment.yaml` задаёт начальное количество реплик и оставлено
намеренно. Но после того как HPA увеличил число реплик, повторный
`kubectl apply -f deployment.yaml` вернёт `spec.replicas` к единице, и поды
будут удалены до следующего пересчёта HPA (обычно 15–30 секунд). HPA не «владеет» полем
`replicas` в манифесте и не защищает его от перезаписи.

Поэтому порядок такой:

- первый запуск — применять `deployment.yaml` как есть;
- при последующих изменениях Deployment под нагрузкой — применять без сброса реплик:
  `kubectl apply -f deployment.yaml --server-side` не спасает, поле всё равно принадлежит
  манифесту, поэтому либо убрать `replicas` из манифеста после первичной проверки (тогда
  начальным значением станет 1 по умолчанию и конфликта не будет), либо править Deployment
  точечно через `kubectl set image` / `kubectl patch`, не затрагивая `replicas`.

В эксплуатации это стандартная развилка: держать `replicas` в манифесте и мириться с
кратковременным сбросом либо отдать поле автоскейлеру и не описывать его в Git.

## Анализ результатов

- **Память зависит от нагрузки, поэтому метрика применима.** Потребление одной реплики
  выросло с 16Mi на холостом ходу (54% от request) до 29Mi под нагрузкой (99%). HPA
  отработал предсказуемо: `SuccessfulRescale` с причиной `memory resource utilization
  above target`, 1 → 2 реплики.
- **Запас до OOM мал при лимите 30Mi.** Цель 80% от 30Mi — это 24Mi при лимите контейнера
  30Mi, то есть между порогом масштабирования и OOMKill остаётся около 6Mi. Снизить
  `requests` нельзя: на холостом ходу приложение уже занимает 16Mi, и HPA начал бы
  масштабировать простаивающий Deployment. При фиксированном лимите `30Mi` узкий зазор
  неизбежен и является свойством этой конфигурации памяти, а не ошибкой настройки.
- **HPA по памяти закрывает не весь сценарий отказа.** После добавления реплики средняя
  утилизация упала до 76%, но не потому, что горячий под освободил память: он остался
  на 28Mi, а среднее снизила новая реплика с 16Mi. Новые соединения уходят на новый
  под, поэтому масштабирование предотвращает дальнейший рост потребления, но не
  разгружает уже переполненную реплику. Для сценария «поды перезагружаются из-за
  нехватки памяти» horizontal scaling нужен вместе с корректным лимитом или устранением
  утечки: сам по себе HPA не возвращает память работающему поду.
- **Scale-down в логе отсутствует намеренно.** `scaleDown.stabilizationWindowSeconds: 300`
  удерживает реплики пять минут после спада нагрузки, чтобы автоскейлер не «дрожал» на
  коротких пиках, — прогон завершается раньше этого окна.

## Запуск на arm64

Официальный образ приложения с digest `sha256:eff20ae3...` опубликован только для
`linux/amd64`, поэтому на `amd64`-узлах `deployment.yaml` применяется без дополнительных
действий.

Для локального прогона на `arm64` тот же образ загружается с `--platform linux/amd64`,
импортируется в Minikube под локальным tag и запускается под эмуляцией:

```bash
docker pull --platform linux/amd64 ghcr.io/yandex-practicum/scaletestapp@sha256:eff20ae3ae2d596375f9ed6d612a78d149a35a66cd2907ea90d7175ca918c993
docker tag ghcr.io/yandex-practicum/scaletestapp@sha256:eff20ae3ae2d596375f9ed6d612a78d149a35a66cd2907ea90d7175ca918c993 scaletestapp-amd64:task2-test
minikube image load scaletestapp-amd64:task2-test --daemon
kubectl set image deployment/scaletestapp scaletestapp=scaletestapp-amd64:task2-test
kubectl rollout status deployment/scaletestapp
```

Проверка provenance локального tag:

```bash
docker image inspect scaletestapp-amd64:task2-test --format '{{json .RepoDigests}} {{.Architecture}} {{.Id}}'
```

Результат прогона показывает исходный официальный RepoDigest и архитектуру `amd64`:

```text
["ghcr.io/yandex-practicum/scaletestapp@sha256:eff20ae3ae2d596375f9ed6d612a78d149a35a66cd2907ea90d7175ca918c993"] amd64 sha256:fdd68d1d1d533815cbccaa681cbbbecd8179f6bf0351dd8ab87461423764f5c1
```

Это изменение применяется только к live Deployment и не изменяет сдаваемый манифест. Вернуться к нему можно так:

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/scaletestapp
```

Объект масштабирования — pod-реплики Deployment тестового приложения `scaletestapp`. СУБД в этом стенде не развёрнута: приложение хранилища не использует.
