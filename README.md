# Todo в Kubernetes через Helm

В учебном кластере используется namespace `m-parkhomenko-2304` и класс хранилища `local-path`.

```bash
export KUBECONFIG="$HOME/Загрузки/Telegram Desktop/students (2).yaml"
kubectl get storageclass local-path
```

Образ приложения указан в `helm/todo/values.yaml`. Если публикуешь образ под другим тегом, передай `--set-string app.image=АДРЕС_ОБРАЗА` при установке.

```bash
docker build -t ghcr.io/fortyclock/todo-app:1.0 .
docker push ghcr.io/fortyclock/todo-app:1.0
```

При первой установке создай namespace и Secret, если их ещё нет. Для существующей базы используй её текущий пароль.

```bash
kubectl create namespace m-parkhomenko-2304
read -rsp 'Пароль PostgreSQL: ' db_password; echo
printf '%s' "$db_password" | kubectl -n m-parkhomenko-2304 create secret generic postgres-secret --from-file=password=/dev/stdin
unset db_password
```

```bash
helm upgrade --install todo ./helm/todo -n m-parkhomenko-2304 --wait --set app.replicas=1
kubectl -n m-parkhomenko-2304 get pods,pvc
kubectl -n m-parkhomenko-2304 logs deployment/todo --tail=5
kubectl -n m-parkhomenko-2304 attach -it deployment/todo
```

В меню добавь тестовую задачу пунктом `1`. После пересоздания пода базы проверь, что она осталась в PostgreSQL.

```bash
kubectl -n m-parkhomenko-2304 delete pod postgres-0
kubectl -n m-parkhomenko-2304 rollout status statefulset/postgres
kubectl -n m-parkhomenko-2304 exec postgres-0 -- psql -U todo_user -d todo_db -c 'SELECT id, title, done FROM tasks ORDER BY id;'
```
