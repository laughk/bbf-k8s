# chapter06 (6.2.3以降)

Deploymentを壊してみる

## 環境準備

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server.yaml --namespace default
deployment.apps/hello-server created

$ k get pod --namespace default
NAME                            READY   STATUS    RESTARTS   AGE
hello-server-6cc6b44795-5zwhh   1/1     Running   0          9s
hello-server-6cc6b44795-nxx4s   1/1     Running   0          9s
hello-server-6cc6b44795-vmv98   1/1     Running   0          9s
```

まず pod を一つ消してみる

```console
$ k delete pod hello-server-6cc6b44795-5zwhh
pod "hello-server-6cc6b44795-5zwhh" deleted from default namespace

$ k get pod --namespace default
NAME                            READY   STATUS    RESTARTS   AGE
hello-server-6cc6b44795-2ldgk   1/1     Running   0          2s
hello-server-6cc6b44795-nxx4s   1/1     Running   0          62s
hello-server-6cc6b44795-vmv98   1/1     Running   0          62s
```

すぐに新しい pod が作成される（AGEが違う）

## RollingUpdate してみる

hello-server に port forward

```console
$ k port-forward deployments/hello-server 8080:8080
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080```
```

疎通確認

```console
$ curl localhost:8080
Hello, world!%  
```

マニュフェストの適用による RollingUpdate 

```console
$ k apply --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server-rollingupdate.yaml --namespace default
deployment.apps/hello-server configured

$ k get pod --namespace default
NAME                            READY   STATUS              RESTARTS   AGE
hello-server-6cc6b44795-2ldgk   1/1     Running             0          3m
hello-server-6cc6b44795-nxx4s   1/1     Running             0          4m
hello-server-6cc6b44795-vmv98   1/1     Running             0          4m
hello-server-6fb85ff748-l4dxm   0/1     ContainerCreating   0          2s
```

pod が一つ増えているが、 Running ではなく `ContainerCreating` で止まっている。
この状態で疎通確認をしてみる

```console
$ curl localhost:8080
Hello, world!
```

問題なく通る

Deployment のステータスをみてみる

```console
$ k get deployments hello-server --namespace default
NAME           READY   UP-TO-DATE   AVAILABLE   AGE
hello-server   3/3     1            3           6m3s
```

UP-TO-DATE が 1 となっている。新規Podは正常に作成完了しない限り、古いPodを削除することができないという状況になっている。

ReplicaSet のステータスを見てみる

```console
$ k get replicaset --namespace default
NAME                      DESIRED   CURRENT   READY   AGE
hello-server-6cc6b44795   3         3         3       8m12s
hello-server-6fb85ff748   1         1         0       4m14s
```

2つ存在している。

## RollingUpdate を直してみる

describe で `ContainerCreating` で止まっている pod の詳細をみてみる

```console
$ k describe pod hello-server-6fb85ff748-l4dxm --namespace default
Name:             hello-server-6fb85ff748-l4dxm
Namespace:        default
Priority:         0
Service Account:  default
Node:             kind-control-plane/172.19.0.2
Start Time:       Sun, 15 Nov 2026 17:52:01 +0900
Labels:           app=hello-server
                  pod-template-hash=6fb85ff748
Annotations:      <none>
Status:           Pending
IP:               10.244.0.52
IPs:
  IP:           10.244.0.52
Controlled By:  ReplicaSet/hello-server-6fb85ff748
Containers:
  hello-server:
    Container ID:
    Image:          blux2/hello-server:1.3
    Image ID:
    Port:           8080/TCP
    Host Port:      0/TCP
    State:          Waiting
      Reason:       ImagePullBackOff
    Ready:          False
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-ctbcl (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True
  Initialized                 True
  Ready                       False
  ContainersReady             False
  PodScheduled                True
Volumes:
  kube-api-access-ctbcl:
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
  Type     Reason     Age                  From               Message
  ----     ------     ----                 ----               -------
  Normal   Scheduled  12m                  default-scheduler  Successfully assigned default/hello-server-6fb85ff748-l4dxm to kind-control-plane
  Normal   Pulling    10m (x4 over 12m)    kubelet            spec.containers{hello-server}: Pulling image "blux2/hello-server:1.3"
  Warning  Failed     10m (x4 over 12m)    kubelet            spec.containers{hello-server}: Failed to pull image "blux2/hello-server:1.3": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/blux2/hello-server:1.3": failed to resolve reference "docker.io/blux2/hello-server:1.3": docker.io/blux2/hello-server:1.3: not found
  Warning  Failed     10m (x4 over 12m)    kubelet            spec.containers{hello-server}: Error: ErrImagePull
  Warning  Failed     10m (x6 over 11m)    kubelet            spec.containers{hello-server}: Error: ImagePullBackOff
  Normal   BackOff    118s (x42 over 11m)  kubelet            spec.containers{hello-server}: Back-off pulling image "blux2/hello-server:1.3"
```

> ```
> docker.io/blux2/hello-server:1.3: not found
> ```

docker image が not found なため、存在しないタグを指定してる可能性が高い。
今回は edit で編集


```console
$ k edit deployment hello-server --namespace default
deployment.apps/hello-server edited
```

- `blux2/hello-server` のタグを `1.3` から `1.2` へ変更

pod, ReplicaSet の状況を見る

```console
$ k get pod,replicaset --namespace default
NAME                                READY   STATUS    RESTARTS   AGE
pod/hello-server-5d6fd6dbb9-jp9vf   1/1     Running   0          69s
pod/hello-server-5d6fd6dbb9-t2xh8   1/1     Running   0          61s
pod/hello-server-5d6fd6dbb9-x65fn   1/1     Running   0          62s

NAME                                      DESIRED   CURRENT   READY   AGE
replicaset.apps/hello-server-5d6fd6dbb9   3         3         3       69s
replicaset.apps/hello-server-6cc6b44795   0         0         0       19m
replicaset.apps/hello-server-6fb85ff748   0         0         0       15m
```

STATUS が running の pod のみになり、 RollingUpdate は完了。

再度 port-forward して疎通を確認（切れていなかったが、書籍の指示に従い一旦停止して再実行）

```console
$ k port-forward deployments/hello-server 8080:8080
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080
Handling connection for 8080
Handling connection for 8080
^C

$ k port-forward deployments/hello-server 8080:8080
Forwarding from 127.0.0.1:8080 -> 8080
Forwarding from [::1]:8080 -> 8080
Handling connection for 8080
```

別ターミナルから確認

```console
$ curl localhost:8080
Hello, world! Let's learn Kubernetes!%
```

## 最後に掃除

```console
$ k delete --filename ~/ghq/github.com/aoi1/bbf-kubernetes/chapter-06/deployment-hello-server-rollingupdate.yaml --namespace default
deployment.apps "hello-server" deleted from default namespace
```
