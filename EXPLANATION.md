# Written questions

## 1. Why a StatefulSet for Postgres and not a Deployment?

A database needs a stable identity and its own disk. StatefulSet gives the pod a fixed name
(`postgres-0`) and a PVC that stays with it across restarts.

With a Deployment sharing one volume, if it scales or does a rolling update you can get two
Postgres processes writing to the same data dir, which leads to lock errors or corruption. Works
fine with 1 replica until something reschedules.

## 2. ConfigMap vs Secret, why not credentials in a ConfigMap?

ConfigMap is for normal config, Secret is for sensitive stuff. A ConfigMap is plain text in etcd
so anyone who can read it sees the password, and it can't be encrypted at rest like a Secret.

Worth saying: base64 isn't encryption, just encoding. A Secret on its own isn't really "secure"
either, the real protection is etcd encryption, RBAC, and not putting the real values in git.
In production these would come from Vault, not a secret.yaml in the repo like mine.

## 3. 2 replicas, customer sees brief errors after a new image. How to prevent it?

Mainly a readiness probe, so traffic only hits a pod once it's actually ready, plus
`maxUnavailable: 0` and `maxSurge: 1` so a new pod comes up before an old one goes down. Both are
in `webapp-deployment.yaml`.

## 4. What happens when the app hits postgres-svc:5432?

The pod looks up `postgres-svc` in CoreDNS, which returns the Service's ClusterIP (a virtual IP).
The pod connects to it, and kube-proxy's iptables rules forward that to a real Postgres pod. The
app only ever uses the name, so pods can change without it caring. No nodePort, so it's internal only.

## 5. Pod stuck in CrashLoopBackOff, how to diagnose?

```bash
kubectl get pods -n webapp              # restart count
kubectl describe pod <pod> -n webapp    # exit code, events
kubectl logs <pod> -n webapp --previous # logs from the crashed container
```

`--previous` is the one I check first, plain `logs` shows the new container and you miss the
crash. Usual culprits: exit 137 is OOMKilled (raise memory), ImagePullBackOff is a bad image
name, a stack trace is usually config (wrong DB host, missing env var), and a failing probe means
the app starts too slow and gets killed early.
