# chapter06 (6.3以降)

Podへのアクセスを助ける Service

## 環境準備 

Serviceは単体で作成しても動かないので Service に接続する Deployment を先に作成する

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps/hello-server created

$ k get pod --namespace default
NAME                            READY   STATUS    RESTARTS   AGE
hello-server-6cc6b44795-7rjkw   1/1     Running   0          9s
hello-server-6cc6b44795-l2d7g   1/1     Running   0          9s
hello-server-6cc6b44795-zdkss   1/1     Running   0          9s
```

Serviceの作成

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service.yaml --namespace default
service/hello-server-service created
```

get で確認できるので作成されたかどうかを確認

```console
$ k get service hello-server-service --namespace default
NAME                   TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)    AGE
hello-server-service   ClusterIP   10.96.7.144   <none>        8080/TCP   42s
```

作成できてるっぽい。port-forward して疎通確認してみる

```console
$ k port-forward svc/hello-server-service 8080:8080
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080
```

別ターミナルから

```console
$ curl localhost:8080
Hello, world!
```

hello-server-service との疎通が確認できた

## Service の Type

Sevice にはいくつかの Type があり、それらの違いを体感していく

### ClusterIP

クラスタ内部のIPアドレスだけで Service を公開する。基本的にクラスタの内部からしか通信できない（外部との通信に Ingress とかがでてくるみたい）

実際に試してみる

```console
$ k get service hello-server-service --namespace default
NAME                   TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)    AGE
hello-server-service   ClusterIP   10.96.7.144   <none>        8080/TCP   5m53s
```

CLUSTER-IP を使って内部から curl で疎通を確認する

```console
$ k run curl --image curlimages/curl --rm --stdin --tty --restart=Never --command -- curl 10.96.7.144:8080
Hello, world!pod "curl" deleted from default namespace
```

別の内部の pod から curl で疎通がとれることを確認できた。

ここで一回掃除する

```console
$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps "hello-server" deleted from default namespace

$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service.yaml --namespace default
service "hello-server-service" deleted from default namespace
```

### NodePort

NodePort を利用するとクラスタ外からもアクセス可能になる（= port forward が不要になる）

Docker Desktop を使っていると kind の設定が必要らしいが、ArchLinux 環境の素の docker でやってるのでそのへんはスルー

NodePort の Service を作成する（サンプルマニュフェストがあるのでそれをそのまま利用）

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service-nodeport.yaml --namespace default
service/hello-server-external created
```

Deployment の作成

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps/hello-server created
```

ここで、書籍の指示だと Deployment -> Service の順番の作成が正しかったことに気づく。
ひとまず Service が作成されているか確認。

```console
$ k get service hello-server-external --namespace default
NAME                    TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
hello-server-external   NodePort   10.96.206.67   <none>        8080:30599/TCP   2m47s
```

Service の作成はちゃんとされていそう。

疎通確認に必要な Node の IP を取得する（もしかして localhost ?）

```console
$ k get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="Internal IP")].address}'

```

何も出ない。と思ったら `Internal IP` ではなく `InternalIP` だった模様。また localhost ではなかった

```console
$ k get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'
172.19.0.2
```

このIPに対して疎通確認

```console
$ curl 172.19.0.2:30599
Hello, world!
```

- NodePort は Node に対して Port を紐づけるので port-forward 無しでアクセスできるのは便利
- ただ Node 依存なため、 Node に何か障害が発生した場合は疎通できなくなるので本番には不向き（ ClusterIP や LoadBarancer がよい）

ここで一旦掃除する

```console
$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps "hello-server" deleted from default namespace

$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service-nodeport.yaml --namespace default
service "hello-server-external" deleted from default namespace
```

### Service を利用した DNS


k8s は Service 用の DNS レコードを自動で作成してくれる

```
<Service名>.<Namespace名>.svc.cluster.local
```

試してみる。まずは Deployment と Service を用意する

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service.yaml --namespace default
service/hello-server-service created

$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps/hello-server created
```

kubectl run で疎通確認をしてみる

```console
$ k --namespace default run curl --image curlimages/curl --rm --stdin --tty --restart=Never --command -- curl hello-server-service.default.svc.cluster.local:8080
Hello, world!pod "curl" deleted from default namespace
```

確かにDNS経由で疎通が取れることが確認できた

最後に掃除する

```console
$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service.yaml --namespace default
service "hello-server-service" deleted from default namespace

$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps "hello-server" deleted from default namespace
```

### Service を壊してみる

事前準備

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service-nodeport.yaml --namespace default
service/hello-server-external created

$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps/hello-server created
```

node の ip アドレスを確認

```console
$ k get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'
172.19.0.2
```

疎通の確認

```console
$ curl 172.19.0.2:30599
Hello, world!
```

壊すためのマニュフェストをapplyしてみる

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service-destruction.yaml --namespace default
service/hello-server-external configured
```

この状態で疎通を確認する

```console
$ curl 172.19.0.2:30599
curl: (7) Failed to connect to 172.19.0.2:30599 after 0 ms: Could not connect to server
```

疎通ができなくなっている。
原因切り分けのために各リソースを見ていく

pod一覧。これは正常に動いていそう

```console
$ k get pod --namespace default
NAME                            READY   STATUS    RESTARTS   AGE
hello-server-6cc6b44795-4276n   1/1     Running   0          89m
hello-server-6cc6b44795-7k2mk   1/1     Running   0          89m
hello-server-6cc6b44795-b9ks6   1/1     Running   0          89m

```

続いて Deployment。こちらも正常に動いているようにみえる

```console
$ k get deployment --namespace default
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
hello-server   3/3     3            3           89m

```

Service をみてみる。こちらも特にエラーなどは出ていなさそうに見える

```console
$ k get service --namespace default
NAME                    TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)          AGE
hello-server-external   NodePort    10.96.6.78   <none>        8080:30599/TCP   90m
kubernetes              ClusterIP   10.96.0.1    <none>        443/TCP          7d4h
```

ここで以下の順番で確認をしていく

1. Pod 内からアプリケーションの接続確認を行う
2. クラスタ内かつ別 Pod から接続確認を行う
3. クラスタ内かつ別 Pod から Service 経由で接続確認を行う

### Pod 内からアプリケーションの接続確認を行う

デバッグ用のコンテナを起動する。

まずは pod 一覧を出して、適当な pod を選ぶ

```console
$ k get pod --namespace default
NAME                            READY   STATUS    RESTARTS   AGE
hello-server-6cc6b44795-4276n   1/1     Running   0          93m
hello-server-6cc6b44795-7k2mk   1/1     Running   0          93m
hello-server-6cc6b44795-b9ks6   1/1     Running   0          93m
```

`hello-server-6cc6b44795-4276n` を使ってみる。

```console
$ k --namespace default debug --stdin --tty hello-server-6cc6b44795-4276n --image curlimages/curl --target=hello-server -- sh
Targeting container "hello-server". If you don't see processes from this container it may be because the container runtime doesn't support this feature.
Defaulting debug container name to debugger-wzw49.
All commands and output from this session will be recorded in container logs, including credentials and sensitive information passed through the command prompt.
If you don't see a command prompt, try pressing enter.
~ $ curl localhost:8080
Hello, world!~ $
```

デバッグコンテナからの疎通は問題なくできていそう。Podの問題ではなさそうということになる。


### クラスタ内かつ別 Pod から接続確認を行う

クラスタ内に新規に起動した Pod からの接続を試す。

まずは適当な Pod の IP アドレスを確認する

```console
$ k get pods -o custom-columns=NAME:metadata.name,IP:.status.podIP
NAME                            IP
hello-server-6cc6b44795-4276n   10.244.0.68
hello-server-6cc6b44795-7k2mk   10.244.0.69
hello-server-6cc6b44795-b9ks6   10.244.0.67
```

次に新規作成 pod からの接続確認を `kubectl run` で行う

```console
$ k --namespace default run curl --image curlimages/curl --rm --stdin --tty --restart=Never --command -- curl 10.244.0.68:8080
Hello, world!pod "curl" deleted from default namespace
```

`hello-server-6cc6b44795-4276n` にアクセスを試みたが、特に問題なさそうに見える。

### クラスタ内かつ別 Pod から Service 経由で接続確認を行う

Service の情報を確認する

```console
$ k get svc -o custom-columns=NAME:.metadata.name,IP:.spec.clusterIP
NAME                    IP
hello-server-external   10.96.6.78
kubernetes              10.96.0.1
```

Service の IP アドレス `10.96.6.78` を利用してアプリケーションにアクセスをしてみる

```console
$ k --namespace default run curl --image curlimages/curl --rm --stdin --tty --restart=Never --command -- curl 10.96.6.78:8080
curl: (7) Failed to connect to 10.96.6.78:8080 after 0 ms: Could not connect to server
pod "curl" deleted from default namespace
pod default/curl terminated (Error)
```

疎通に失敗。このあたりに原因がありそう。
describe で詳細を見てみる

```console
$ k describe service hello-server-external --namespace default
Name:                     hello-server-external
Namespace:                default
Labels:                   <none>
Annotations:              <none>
Selector:                 app=hello-serve
Type:                     NodePort
IP Family Policy:         SingleStack
IP Families:              IPv4
IP:                       10.96.6.78
IPs:                      10.96.6.78
Port:                     <unset>  8080/TCP
TargetPort:               8080/TCP
NodePort:                 <unset>  30599/TCP
Endpoints:
Session Affinity:         None
External Traffic Policy:  Cluster
Internal Traffic Policy:  Cluster
Events:                   <none>
```

- Events が空
- Selector が `hello-server` ではなく `hello-serve` になっているのが原因？

diff で適用前ファイルとの差分を見てみる

```console
$ k diff --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service-nodeport.yaml --namespace default
```

`hello-serve` が原因で間違いなさそう

```diff
diff -u -N /tmp/LIVE-2552324097/v1.Service.default.hello-server-external /tmp/MERGED-1716857567/v1.Service.default.hello-server-external
--- /tmp/LIVE-2552324097/v1.Service.default.hello-server-external       2026-11-15 22:10:26.162857906 +0900
+++ /tmp/MERGED-1716857567/v1.Service.default.hello-server-external     2026-11-15 22:10:26.163857978 +0900
@@ -24,7 +24,7 @@
     protocol: TCP
     targetPort: 8080
   selector:
-    app: hello-serve
+    app: hello-server
   sessionAffinity: None
   type: NodePort
 status:
```

もともと利用していたマニュフェストを apply する

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service-nodeport.yaml --namespace default
service/hello-server-external configured
```

node の ip `172.19.0.2` で再び疎通がとれるようになった

```console
$ curl 172.19.0.2:30599
Hello, world!%       
```


最後にクラスタごと削除してお掃除と書籍に記載があるが、そんなクラスタはない

```console
$ k delete cluster -n kind-nodeport
error: the server doesn't have a resource type "cluster"
```

書籍に記載のある消えている cluster をみると、おそらく macos で Docker Desktop を使っている場合に必要だった cluster っぽく、多分それ以外の環境だと不要な作業っぽい。

ただ今回の検証で使ったものは無い方がようさそうなので Service, Deployment は削除しておく

```console
$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/service-nodeport.yaml --namespace default
service "hello-server-external" deleted from default namespace

$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps "hello-server" deleted from default namespace
``
