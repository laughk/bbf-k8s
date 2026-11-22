# 6.4 ConfigMap

## 基本的な動作確認

サンプルのマニュフェストをapply

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-env.yaml --namespace default
deployment.apps/hello-server created
configmap/hello-server-configmap created
```

[~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-env.yaml](https://github.com/aoi1/bbf-kubernetes/blob/c8cdcb9f555d0a5a607a4271da259d2a66ad1361/chapter-06/configmap/hello-server-env.yaml)


リソースが作成されていることを確認

```console
$ k get deployments,configmap --namespace default
NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/hello-server   1/1     1            1           2m7s

NAME                               DATA   AGE
configmap/hello-server-configmap   1      2m7s
configmap/kube-root-ca.crt         1      13d
```

port-forward で疎通確認

```console
$ k port-forward deployments/hello-server 8081:8081 --namespace default
Forwarding from 127.0.0.1:8081 -> 8081
Handling connection for 8081> 8081
```

別のターミナルから curl を実行

```console
$ curl localhost:8081
Hello, world! Let's learn Kubernetes! 
```

ConfigMap の設定 PORT を変更してみる

```console
$ mkdir configmap
mkdir: created directory 'configmap'

$ cp ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-env.yaml configmap/.
'/home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-env.yaml' -> 'configmap/./hello-server-env.yaml'

$ nvim configmap/hello-server-env.yaml
```

diff

```diff
$ diff -u ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-env.yaml configmap/hello-server-env.yaml
--- /home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-env.yaml     2026-11-08 15:14:55.766573555 +0900
+++ configmap/hello-server-env.yaml     2026-11-22 15:53:03.681365175 +0900
@@ -30,4 +30,4 @@
 metadata:
   name: hello-server-configmap
 data:
-  PORT: "8081"
+  PORT: "5555"
```

ConfigMapの変更を rollout で適用。再起動しないと反映されないので

```console
$ k rollout restart deployment/hello-server --namespace default
deployment.apps/hello-server restarted
```

再び port-forward で疎通を確認する

```console
$ k port-forward deployments/hello-server 5555:5555 --namespace default
Forwarding from 127.0.0.1:5555 -> 5555
Forwarding from [::1]:5555 -> 5555

```

別ターミナルで curl

```console
$ curl localhost:5555
curl: (52) Empty reply from server
```

失敗した。 port-forward しているターミナルにはエラーが出力されてし port-forward がとまった

```console
Handling connection for 5555
E1122 16:03:13.702245   37340 portforward.go:549] "An error occurred forwarding" err="error forwarding port 5555 to pod 95bd9a95decfea23cd2df5bac66bebadc965860814b387de67de2cd9985843dd, uid : failed to execute portforward in network namespace \"/var/run/netns/cni-6591560c-7f1c-a3ef-db2d-5ffc6522f421\": failed to connect to localhost:5555 inside namespace \"95bd9a95decfea23cd2df5bac66bebadc965860814b387de67de2cd9985843dd\", IPv4: dial tcp4 127.0.0.1:5555: connect: connection refused IPv6 dial tcp6 [::1]:5555: connect: connection refused " localPort=5555 remotePort=5555
error: lost connection to pod

```

ここで、マニュフェストの変更を apply していないことに気づいたので apply から rollout を実行

```console
$ k apply --filename ./configmap/hello-server-env.yaml --namespace default
deployment.apps/hello-server unchanged
configmap/hello-server-configmap configured

$ k rollout restart deployment/hello-server --namespace default
deployment.apps/hello-server restarted
```

改めて port-forward 

```console
$ k port-forward deployments/hello-server 5555:5555 --namespace default
Forwarding from 127.0.0.1:5555 -> 5555
Forwarding from [::1]:5555 -> 5555

```

今度は curl による疎通確認は成功

```console
$ curl localhost:5555
Hello, world! Let's learn Kubernetes!%      
```

port-forward しているターミナルには次のメッセージが追加された

```console
Handling connection for 5555
```

ConfigMap の動作確認はここで一旦おわり。掃除する

```console
$ k delete --filename ./configmap/hello-server-env.yaml --namespace default
deployment.apps "hello-server" deleted from default namespace
configmap "hello-server-configmap" deleted from default namespace
```

## ボリュームを利用する

サンプルマニュフェストを apply 

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-volume.yaml --namespace default
deployment.apps/hello-server created
configmap/hello-server-configmap created
```

リソース作成の確認

```console
$ k describe configmaps hello-server-configmap --namespace default
Name:         hello-server-configmap
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
myconfig.txt:
----
I am hungry.


BinaryData
====

Events:  <none>
```

port forward で動作を確認

```console
$ k port-forward deployments/hello-server 8080:8080
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080

```

別ターミナルから curl 

```console
$ curl localhost:8080
I am hungry.
```

ConfigMap の `myconfig.txt` の内容になっている。

動作確認ができたのでここで掃除

```config
$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-volume.yaml --namespace default
deployment.apps "hello-server" deleted from default namespace
configmap "hello-server-configmap" deleted from default namespace
```

## ConfigMap をつかってアプリケーションを壊してみる

再びオリジナルの `hello-server-env.yaml` を apply

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-env.yaml --namespace default
deployment.apps/hello-server created
configmap/hello-server-configmap created

$ k get pod --namespace default
NAME                            READY   STATUS    RESTARTS   AGE
hello-server-66b94d84cb-9t9qx   1/1     Running   0          46s
```

port-forward で動作確認

```console
$ k port-forward deployments/hello-server 8081:8081
Forwarding from 127.0.0.1:8081 -> 8081
Forwarding from [::1]:8081 -> 8081

Handling connection for 8081
```

curl実行側

```console
$ curl localhost:8081
Hello, world! Let's learn Kubernetes!
```

次に新しいマニュフェストを apply してみる

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-destruction.yaml --namespace default
deployment.apps/hello-server configured
configmap/hello-server-configmap unchanged
```

書籍では「 port-forward を実行したままだと思うので」とあるが、Ctrl+C で終了してしまったので再び実行

```console
$ k port-forward deployments/hello-server 8081:8081
error: unable to forward port because pod is not running. Current status=Pending
```

するとそもそも port-forward できない。 pod の状況をみてみる

```console
$ k get pod --namespace default
NAME                           READY   STATUS                       RESTARTS   AGE
hello-server-67588987f-v4vh4   0/1     CreateContainerConfigError   0          2m6s
```

`CreateContainerConfigError` が出て READY 数が 0 になっている。（ここで書籍の内容と一緒になったのでこのまま進める）

さらに詳細を見る。

```console
$ k describe pod --namespace default
Name:             hello-server-67588987f-v4vh4
Namespace:        default
Priority:         0
Service Account:  default
Node:             kind-control-plane/172.19.0.2
Start Time:       Sun, 22 Nov 2026 16:25:56 +0900
Labels:           app=hello-server
                  pod-template-hash=67588987f
Annotations:      <none>
Status:           Pending
IP:               10.244.0.12
IPs:
  IP:           10.244.0.12
Controlled By:  ReplicaSet/hello-server-67588987f
Containers:
  hello-server:
    Container ID:
    Image:          blux2/hello-server:1.4
    Image ID:
    Port:           <none>
    Host Port:      <none>
    State:          Waiting
      Reason:       CreateContainerConfigError
    Ready:          False
    Restart Count:  0
    Environment:
      PORT:  <set to the key 'PORT' of config map 'hello-server-configmap'>  Optional: false
      HOST:  <set to the key 'HOST' of config map 'hello-server-configmap'>  Optional: false
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-slmtf (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       False
  ContainersReady             False
  PodScheduled                True
Volumes:
  kube-api-access-slmtf:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type     Reason     Age                   From               Message
  ----     ------     ----                  ----               -------
  Normal   Scheduled  3m26s                 default-scheduler  Successfully assigned default/hello-server-67588987f-v4vh4 to kind-control-plane
  Warning  Failed     71s (x12 over 3m25s)  kubelet            spec.containers{hello-server}: Error: couldn't find key HOST in ConfigMap default/hello-server-configmap
  Normal   Pulled     59s (x13 over 3m25s)  kubelet            spec.containers{hello-server}: Container image "blux2/hello-server:1.4" already present on machine
```

> ```
> Error: couldn't find key HOST in ConfigMap default/hello-server-configmap
> ```

ConfigMap に `HOST` というキーが見つけられないと出ている。

マニュフェスト側を見てみる。

[ ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-destruction.yaml](https://github.com/aoi1/bbf-kubernetes/blob/c8cdcb9f555d0a5a607a4271da259d2a66ad1361/chapter-06/configmap/hello-server-destruction.yaml)

- `hello-server` 側をみると `HOST` を参照しようとしている
    - https://github.com/aoi1/bbf-kubernetes/blob/c8cdcb9f555d0a5a607a4271da259d2a66ad1361/chapter-06/configmap/hello-server-destruction.yaml#L31-L35
- 一方で ConfigMap 側をみると `POST` 以外に `data` はない
    - https://github.com/aoi1/bbf-kubernetes/blob/c8cdcb9f555d0a5a607a4271da259d2a66ad1361/chapter-06/configmap/hello-server-destruction.yaml#L41-L42

このあたりの確認は kubectl でもできる

```console
$ k get deployments hello-server --output yaml --namespace default
apiVersion: apps/v1
kind: Deployment

-- -- snip -- --

      containers:
      - env:
        - name: PORT
          valueFrom:
            configMapKeyRef:
              key: PORT
              name: hello-server-configmap
        - name: HOST
          valueFrom:
            configMapKeyRef:
              key: HOST
              name: hello-server-configmap

-- -- snip -- --

$ k get configmaps hello-server-configmap --output yaml --namespace default
apiVersion: v1
data:
  PORT: "8081"
kind: ConfigMap
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"v1","data":{"PORT":"8081"},"kind":"ConfigMap","metadata":{"annotations":{},"name":"hello-server-configmap","namespace":"default"}}
  creationTimestamp: "2026-11-22T07:23:18Z"
  name: hello-server-configmap
  namespace: default
  resourceVersion: "685648"
  uid: 78578e90-8d03-4a3b-a8c9-956550311b54
```

ということで、Error の原因 HOST の設定ミスということになる。

ただ、 Deployment で Rolling Update を利用していればアプリケーションが接続不能になることは防ぐはず。 [^1]

[^1]: [MEMO-02.md](./MEMO-2.md)

Deployment のマニュフェストをみてみる

```yaml
$ k get deployments hello-server --output yaml --namespace default
apiVersion: apps/v1
kind: Deployment

-- -- snip -- -- 

  strategy:
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 25%
    type: RollingUpdate

-- -- snip -- -- 
```

https://github.com/aoi1/bbf-kubernetes/blob/c8cdcb9f555d0a5a607a4271da259d2a66ad1361/chapter-06/configmap/hello-server-destruction.yaml#L12

`maxSurge` が 0 になっている。この場合、Rolling Update でも正常に動作するPodが残らずに Pod の入れ替えが発生する。

設定を修正

```console
$ cp ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-destruction.yaml configmap/.
'/home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-destruction.yaml' -> 'configmap/./hello-server-destruction.yaml'

$ nvim configmap/hello-server-destruction.yaml
```

```diff
$ diff -u /home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-destruction.yaml configmap/hello-server-destruction.yaml
--- /home/kei/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/configmap/hello-server-destruction.yaml     2026-11-08 15:14:55.766511212 +0900
+++ configmap/hello-server-destruction.yaml     2026-11-22 16:50:48.739852529 +0900
@@ -40,3 +40,4 @@
   name: hello-server-configmap
 data:
   PORT: "8081"
+  HOST: "localhost"

```

適用

```console
$ k apply --filename ./configmap/hello-server-destruction.yaml --namespace default
deployment.apps/hello-server unchanged
configmap/hello-server-configmap configured
```

Pod の状況を確認。起動していそう

```console
$ k get pod --namespace default
NAME                           READY   STATUS    RESTARTS   AGE
hello-server-67588987f-v4vh4   1/1     Running   0          26m
```

再び port-forward で疎通確認

```console
$ k port-forward deployments/hello-server 8081:8081 --namespace default
Forwarding from 127.0.0.1:8081 -> 8081
Forwarding from [::1]:8081 -> 8081

Handling connection for 8081
```

別ターミナル

```console
$ curl localhost:8081
Hello, world! Let's learn Kubernetes!% 
```

