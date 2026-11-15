# chapter06

## ReplicaSet と Deployment 

### ReplicaSet を作ってみる

ReplicaSet = Pod を複数起動するもの

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/replicaset.yaml --namespace default 
replicaset.apps/httpserver created
```

[~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/replicaset.yaml](https://github.com/aoi1/bbf-kubernetes/blob/c8cdcb9f555d0a5a607a4271da259d2a66ad1361/chapter-06/replicaset.yaml)

確かに pod が `spec.replicas` で指定されている3起動している

```
$ k get pod --namespace default 
NAME               READY   STATUS    RESTARTS   AGE
httpserver-9kfx5   1/1     Running   0          48s
httpserver-j5f7v   1/1     Running   0          48s
httpserver-sxgql   1/1     Running   0          48s
```

ReplicaSet としての情報も見ることができる

```console
$ k get replicasets --namespace default 
NAME         DESIRED   CURRENT   READY   AGE
httpserver   3         3         3       3m49s
```

delete でお掃除

```console
$ k delete replicasets httpserver --namespace default 
replicaset.apps "httpserver" deleted from default namespace

$ k get replicasets --namespace default              
No resources found in default namespace.
```

### Deployment 

Deployment = ReplicaSet を複数紐づけるもの。これによって無停止で ReplicaSet の更新が可能に（やりやすく）なる

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment.yaml --namespace default 
deployment.apps/nginx-deployment created
```

[~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment.yaml](https://github.com/aoi1/bbf-kubernetes/blob/c8cdcb9f555d0a5a607a4271da259d2a66ad1361/chapter-06/deployment.yaml)

Deployment の情報を確認

```console
$ k get deployments --namespace default 
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           79s
```

Pod の情報をみる。 `spec.replicas` で指定されている 3 起動している

```
$ k get pod --namespace default 
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-595dff4799-4dxjf   1/1     Running   0          119s
nginx-deployment-595dff4799-j52q2   1/1     Running   0          119s
nginx-deployment-595dff4799-m58jk   1/1     Running   0          119s
```

Deployment を更新してみる。

サンプルのマニュフェストをコピーして nginx のバージョンを変更する

```console
$ cp ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment.yaml .
'/home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment.yaml' -> './deployment.yaml'

$ nvim deployment.yaml 
```

差分

```diff
$ diff -u ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment.yaml deployment.yaml 
--- /home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment.yaml	2026-11-08 15:14:55.766573555 +0900
+++ deployment.yaml	2026-11-11 10:19:49.227769193 +0900
@@ -16,7 +16,7 @@
     spec:
       containers:
       - name: nginx
-        image: nginx:1.24.0
+        image: nginx:1.25.3
         ports:
         - containerPort: 80
```

apply

```console
$ k apply --filename deployment.yaml 
deployment.apps/nginx-deployment configured
```

ReplicaSet が新しく作られている

```console
$ k get replicasets --namespace default
NAME                          DESIRED   CURRENT   READY   AGE
nginx-deployment-595dff4799   0         0         0       6m20s
nginx-deployment-789bf7b8fc   3         3         3       54s
```

実際にイメージが新しくなっていることも確認

```
$ k get deployments nginx-deployment -o=jsonpath='{.spec.template.spec.containers[0].image}'
nginx:1.25.3
```

Deployment の詳細情報を確認

```console
$ k describe deployments nginx-deployment 
Name:                   nginx-deployment
Namespace:              default
CreationTimestamp:      Wed, 11 Nov 2026 10:15:52 +0900
Labels:                 app=nginx
Annotations:            deployment.kubernetes.io/revision: 2
Selector:               app=nginx
Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=nginx
  Containers:
   nginx:
    Image:         nginx:1.25.3
    Port:          80/TCP
    Host Port:     0/TCP
    Environment:   <none>
    Mounts:        <none>
  Volumes:         <none>
  Node-Selectors:  <none>
  Tolerations:     <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    NewReplicaSetAvailable
OldReplicaSets:  nginx-deployment-595dff4799 (0/0 replicas created)
NewReplicaSet:   nginx-deployment-789bf7b8fc (3/3 replicas created)
Events:
  Type    Reason             Age    From                   Message
  ----    ------             ----   ----                   -------
  Normal  ScalingReplicaSet  9m11s  deployment-controller  Scaled up replica set nginx-deployment-595dff4799 to 3
  Normal  ScalingReplicaSet  3m45s  deployment-controller  Scaled up replica set nginx-deployment-789bf7b8fc to 1
  Normal  ScalingReplicaSet  3m45s  deployment-controller  Scaled down replica set nginx-deployment-595dff4799 to 2 from 3
  Normal  ScalingReplicaSet  3m44s  deployment-controller  Scaled up replica set nginx-deployment-789bf7b8fc to 2 from 1
  Normal  ScalingReplicaSet  3m44s  deployment-controller  Scaled down replica set nginx-deployment-595dff4799 to 1 from 2
  Normal  ScalingReplicaSet  3m43s  deployment-controller  Scaled up replica set nginx-deployment-789bf7b8fc to 3 from 2
  Normal  ScalingReplicaSet  3m42s  deployment-controller  Scaled down replica set nginx-deployment-595dff4799 to 0 from 1
```

- StrategyType は更新の方法を指定するもの
- RollingUpdateStrategy はRollingUpdate 時の挙動を指定するもの

StrategyType を Resource にしてみる。と言ってもサンプルのYAMLが用意されていたためそれを使う

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-recreate.yaml --namespace default
deployment.apps/nginx-deployment configured
```

pod が作成されていることを確認

```console
$ k get pod --namespace default
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-58556b4d6b-6w88g   1/1     Running   0          17s
nginx-deployment-58556b4d6b-77fg4   1/1     Running   0          17s
nginx-deployment-58556b4d6b-7tw5c   1/1     Running   0          17s
nginx-deployment-58556b4d6b-fnrws   1/1     Running   0          17s
nginx-deployment-58556b4d6b-gwqxs   1/1     Running   0          17s
nginx-deployment-58556b4d6b-m4qhj   1/1     Running   0          17s
nginx-deployment-58556b4d6b-pjs54   1/1     Running   0          17s
nginx-deployment-58556b4d6b-v8cdd   1/1     Running   0          17s
nginx-deployment-58556b4d6b-wjv2d   1/1     Running   0          17s
nginx-deployment-58556b4d6b-zprpz   1/1     Running   0          17s
```

recreate してみる。サンプルマニュフェストをコピーして編集する

```console
$ cp ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-recreate.yaml .
'/home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-recreate.yaml' -> './deployment-recreate.yaml'

$ nvim deployment-recreate.yaml
```

差分

```diff
$ diff -u ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-recreate.yaml deployment-recreate.yaml
--- /home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-recreate.yaml    2026-11-08 15:14:55.766573555 +0900
+++ deployment-recreate.yaml    2026-11-15 17:16:43.325958898 +0900
@@ -18,7 +18,7 @@
     spec:
       containers:
       - name: nginx
-        image: nginx:1.24.0
+        image: nginx:1.25.3
         ports:
         - containerPort: 80
         lifecycle:
```

apply してみる

```console
$ k apply --filename deployment-recreate.yaml --namespace default
deployment.apps/nginx-deployment configured
```

watch の様子

![demo.gif](demo.gif)


recreate 時の挙動メモ

- Recreate は同時にすべてのPodを再生成するので、更新が完了する速度は早い
- ただし、一時的にすべてのPodが同時に削除されるため、アプリケーションの停止が発生する


一旦掃除する

```console
$ k delete --filename deployment-recreate.yaml --namespace default
deployment.apps "nginx-deployment" deleted from default namespace
```

---


今度は Rolling Update をやってみる。サンプルコードを使って apply 

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-rollingupdate.yaml --namespace default
deployment.apps/nginx-deployment created

$ k get pod --namespace default
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-58556b4d6b-5tlvb   1/1     Running   0          31s
nginx-deployment-58556b4d6b-6cjzx   1/1     Running   0          31s
nginx-deployment-58556b4d6b-72nmn   1/1     Running   0          31s
nginx-deployment-58556b4d6b-7dqvq   1/1     Running   0          31s
nginx-deployment-58556b4d6b-bcb8t   1/1     Running   0          31s
nginx-deployment-58556b4d6b-d8j54   1/1     Running   0          31s
nginx-deployment-58556b4d6b-j7526   1/1     Running   0          31s
nginx-deployment-58556b4d6b-p9xhr   1/1     Running   0          31s
nginx-deployment-58556b4d6b-png7g   1/1     Running   0          31s
nginx-deployment-58556b4d6b-sbz27   1/1     Running   0          31s
```

max surge が 100% になっていることを確認

```console
$ k get deployments nginx-deployment -o=jsonpath='{.spec.strategy}'
{"rollingUpdate":{"maxSurge":"100%","maxUnavailable":"25%"},"type":"RollingUpdate"}
```

image タグの更新を行い、Rolling Updateを試す

```console
$ cp ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-rollingupdate.yaml .
'/home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-rollingupdate.yaml' -> './deployment-rollingupdate.yaml'

$ nvim deployment-rollingupdate.yaml
```

差分


```diff
$ diff -u  ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-rollingupdate.yaml deployment-rollingupdate.yaml
--- /home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-rollingupdate.yaml       2026-11-08 15:14:55.766573555 +0900
+++ deployment-rollingupdate.yaml       2026-11-15 17:27:43.550209465 +0900
@@ -21,7 +21,7 @@
     spec:
       containers:
       - name: nginx
-        image: nginx:1.24.0
+        image: nginx:1.25.3
         ports:
         - containerPort: 80
         lifecycle:
```

apply 

```console
$ k apply --filename deployment-rollingupdate.yaml
deployment.apps/nginx-deployment configured
```

pod入れ替えの様子

![demo2.gif](demo2.gif)

- 途中Podの数が倍になっている
- max surge 100% は Pod の更新が一番早い
- ただし、必要なリソースが倍になるので使う場合はリソースキャパシティやコストに注意


最後に掃除しておく

```console
$ k delete --filename deployment-rollingupdate.yaml --namespace default
deployment.apps "nginx-deployment" deleted from default namespace
```
