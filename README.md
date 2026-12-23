# Todo в Kubernetes

## Первая установка

```bash
export KUBECONFIG="$HOME/Загрузки/Telegram Desktop/students (2).yaml"
kubectl create namespace m-parkhomenko-2304
openssl rand -hex 24 | tr -d '\n' | kubectl -n m-parkhomenko-2304 create secret generic postgres-secret --from-file=password=/dev/stdin
```

## Установка и обновление

```bash
helm upgrade --install todo ./helm/todo -n m-parkhomenko-2304 --wait
kubectl -n m-parkhomenko-2304 logs deployment/todo --tail=5
kubectl -n m-parkhomenko-2304 attach -it deployment/todo
```
