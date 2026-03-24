# Домашнее задание: Базовые объекты K8S

## Задание 1. Создать Pod с именем hello-world

Создал манифест [pod-hello-world.yaml](pod-hello-world.yaml) с образом `echoserver:2.2`.

```bash
kubectl apply -f pod-hello-world.yaml
```

Подключился к поду через port-forward и проверил ответ:

```bash
kubectl port-forward pod/hello-world 8080:8080 &
curl http://localhost:8080
```

![hello-world curl](screenshots/hello-world-curl.png)

---

## Задание 2. Создать Service и подключить его к Pod

Создал манифест пода [pod-netology-web.yaml](pod-netology-web.yaml) и сервиса [svc-netology.yaml](svc-netology.yaml).

```bash
kubectl apply -f pod-netology-web.yaml -f svc-netology.yaml
```

Оба пода работают:

```bash
kubectl get pods
```

![get pods](screenshots/get-pods.png)

Подключился к сервису через port-forward и проверил:

```bash
kubectl port-forward svc/netology-svc 8080:80 &
curl http://localhost:8080
```

![netology-svc curl](screenshots/netology-svc-curl.png)
