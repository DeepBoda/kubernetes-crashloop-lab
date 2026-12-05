# kubernetes-crashloop-lab

Broken Deployments for a local kind cluster. Four ways to get a pod into CrashLoopBackOff and three ways to get ImagePullBackOff, plus what `kubectl` actually printed for each one in `output/`.

Tested on Kubernetes v1.37 with kind, 29 Sep 2026.

## Run it

```
kind create cluster --config kind-config.yaml
kubectl apply -f manifests/00-namespace.yaml
kubectl apply -f manifests/01a-crashloop-missing-env.yaml
kubectl get pods -n breakfix -w
```

Apply one manifest at a time, or all of them and compare. Delete the cluster when you're done:

```
kind delete cluster --name breakfix
```

## What breaks

| Manifest | What's wrong | Last State |
| --- | --- | --- |
| 01a-crashloop-missing-env | `DATABASE_URL` is not set, the app exits | Error, exit 1 |
| 01b-crashloop-wrong-command | the command doesn't exist in the image | StartError, exit 128 |
| 01c-crashloop-liveness | liveness probe on the wrong port, kubelet kills a healthy nginx | Completed, exit 0 |
| 01d-crashloop-exit-zero | a one-off task written as a Deployment | Completed, exit 0 |
| 03a-image-bad-tag | `nginx:1.99.99` doesn't exist | `not found` |
| 03b-image-private | private image, no imagePullSecret | `403 Forbidden` |
| 03c-image-unreachable | registry host the node can't resolve | `lookup ... on <dns>:53` |

01c and 01d look the same in Last State. Only Events tell them apart: the liveness one has `failed liveness probe, will be restarted`, the other has only `Back-off restarting failed container`.

## The first commands I run

```
# how every pod last died (keep the quotes, zsh reads [0] as a glob)
kubectl get pods -n breakfix -o 'custom-columns=NAME:.metadata.name,LAST:.status.containerStatuses[0].lastState.terminated.reason,EXIT:.status.containerStatuses[0].lastState.terminated.exitCode'

kubectl describe pod <pod> -n breakfix
kubectl logs <pod> -n breakfix
kubectl logs <pod> -n breakfix --previous
kubectl get events -n breakfix --sort-by=.lastTimestamp
```

Right after a crash, `--previous` gave me `unable to retrieve container logs` while plain `logs` worked. About 20 seconds later, once the pod was in back-off, `--previous` worked too.

## More

This is the lab behind my free [Kubernetes break-fix sampler](https://deepboda.in/shop/kubernetes-break-fix-free), which turns these into two flowcharts and adds the 14 kubectl commands I use. The write-up is at [deepboda.in/writing/crashloop-says-running](https://deepboda.in/writing/crashloop-says-running).
