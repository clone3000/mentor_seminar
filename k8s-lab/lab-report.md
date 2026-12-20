# Отчёт по лабораторной работе № 1
## «Развёртывание приложения в Kubernetes»

**Студент:** ____________________
**Группа:** ____________________
**Дата:** ____________________

---

## Задание 1. Кластер

- NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   23m   v1.37.0
- 1

## Задание 2. Pod

- kubectl run calc-pod --image=calc-app:v1 --image-pull-policy=Never --port=5000
- {"result":42.0}
- Pod удалился и не восстановился

## Задание 3. Deployment

- NAME                            READY   STATUS    RESTARTS   AGE
pod/calc-app-6f4d77fd67-h845f   1/1     Running   0          42s
pod/calc-app-6f4d77fd67-lvkbs   1/1     Running   0          42s
pod/calc-app-6f4d77fd67-wwqlv   1/1     Running   0          42s

NAME                       READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/calc-app   3/3     3            3           42s

NAME                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/calc-app-6f4d77fd67   3         3         3       42s
- calc-app: Deployment; 6f4d77fd67: ReplicaSet; wwqlv: хеш Pods. 
- REVISION  CHANGE-CAUSE
2         <none>
3         <none>?

## Задание 4. Service

- Endpoints: 10.244.0.14:5000,10.244.0.13:5000,10.244.0.15:5000
- Чем вы объясняете, что DNS-имя `calc-app.demo` работает изнутри кластера?

## Задание 5. Scaling

- 10.244.0.14:5000,10.244.0.13:5000,10.244.0.15:5000 + 2 more...
- В чём разница между `kubectl scale` и правкой YAML + apply?
  Какой способ выбрали бы для production?

## Задание 6. Self-healing

- Опишите, что вы наблюдали после удаления пода (со скриншотом `-w`):
- calc-app-6f4d77fd67-2mlkg ушёл в Terminating, а ReplicaSet создал новый под calc-app-6f4d77fd67-sg654
- Что изменилось в колонке RESTARTS у crash-demo? Что такое CrashLoopBackOff?
- crash-demo в статусе RunContainerError. RESTARTS 2 (7s ago) - колонка RESTARTS растёт, kubelet перезапускает упавший контейнер по restartPolicy - Always
- Кто восстанавливает под, а кто — контейнер? (ответ одной фразой)

## Вывод

2–3 предложения: что такое desired state и почему Kubernetes называют
декларативной системой.

---

**Самооценка по чек-листу** (`tasks/07-review.md`): ___ из 12 команд
выполнены без подглядывания.
