# Kubernetes home assignment

My solution for the multi-tier app exercise: nginx front-end + PostgreSQL 15 back-end on a
local cluster, all as YAML under `manifests/`. Built and tested on minikube (Hyper-V driver).

Note: `nginxdemos/hello` doesn't actually talk to Postgres, it just shows a demo page. The DB
env vars I inject into it don't do anything, it's only there to show the ConfigMap and Secret
references are wired up right, which is what the assignment asks for.

## What's in here

```
manifests/
  namespace.yaml             # webapp namespace (Task 1)
  configmap.yaml             # app-config: DB_HOST, DB_PORT, DB_NAME, APP_ENV (Task 2)
  secret.yaml                # db-credentials: user + password (Task 3)
  postgres-statefulset.yaml  # postgres StatefulSet, PVC, probes (Task 4)
  postgres-service.yaml      # postgres-svc, ClusterIP, internal only (Task 5)
  webapp-deployment.yaml     # webapp Deployment, 2 replicas, probes, rolling update (Task 6)
  webapp-service.yaml        # webapp-svc, NodePort (Task 7)
  bonus/                     # optional: HPA, NetworkPolicy, PDB
EXPLANATION.md               # answers to the 5 questions
proof/                       # screenshot + kubectl output
```

## Running it

```bash
minikube start
kubectl get nodes     # wait for Ready
```

Apply in order (namespace first, then config/secret, then the workloads):

```bash
kubectl apply -f manifests/namespace.yaml
kubectl apply -f manifests/configmap.yaml
kubectl apply -f manifests/secret.yaml
kubectl apply -f manifests/postgres-statefulset.yaml
kubectl apply -f manifests/postgres-service.yaml
kubectl apply -f manifests/webapp-deployment.yaml
kubectl apply -f manifests/webapp-service.yaml
```

`kubectl apply -f manifests/` does the whole folder at once and also works, I just like
applying in order so it's clear what's happening.

## Checking it worked

```bash
kubectl get all -n webapp
kubectl get pvc -n webapp
```

Expect `postgres-0` at 1/1, two `webapp-*` pods at 1/1, PVC `Bound`.

To actually prove the DB keeps its data: write a row, delete the pod, and the StatefulSet
brings it back with the same PVC so the row is still there.

```bash
kubectl exec -it postgres-0 -n webapp -- \
  psql -U appuser -d appdb -c "CREATE TABLE t (id int); INSERT INTO t VALUES (1);"
kubectl delete pod postgres-0 -n webapp
kubectl wait --for=condition=ready pod/postgres-0 -n webapp --timeout=120s
kubectl exec -it postgres-0 -n webapp -- psql -U appuser -d appdb -c "SELECT * FROM t;"
```

## Opening the app

NodePort is pinned to 30080.

```bash
minikube service webapp-svc -n webapp        # opens the browser
minikube service webapp-svc -n webapp --url  # or just the URL
```

On the Docker driver the node port isn't directly routable, so use `minikube service` (it sets
up a tunnel). On a VM driver like Hyper-V, `http://<minikube ip>:30080` works directly, that's
how I got the screenshot. Proof is in `proof/`: the screenshot, the full kubectl output
(everything Running, PVC Bound, env vars injected, HTTP 200, persistence test), and the raw HTML.

## Bonus tasks

In `manifests/bonus/`. I left them out of the main apply because two of them need extra cluster
features and I didn't want the core deploy to break on a plain minikube.

```bash
# HPA (2-5 replicas on CPU). needs metrics-server or it shows <unknown>
minikube addons enable metrics-server
kubectl apply -f manifests/bonus/hpa.yaml

# PodDisruptionBudget, works as-is
kubectl apply -f manifests/bonus/poddisruptionbudget.yaml

# NetworkPolicy: only webapp can reach postgres. default minikube CNI doesn't
# enforce policies, so:  minikube start --cni=calico
kubectl apply -f manifests/bonus/networkpolicy.yaml
```

I skipped the Ingress bonus on purpose: it says to replace the NodePort, but Task 7 requires
the NodePort, so swapping it would conflict with a required task.

## Cleaning up

```bash
kubectl delete namespace webapp   # deletes everything including the PVC
minikube stop                     # or minikube delete
```

## Decisions / assumptions

- DB name `appdb`, user `appuser`, kept in one place (ConfigMap drives `POSTGRES_DB`) so the
  app and DB can't drift apart.
- The password in `secret.yaml` is a dummy dev value, wouldn't be in git for real (see
  EXPLANATION.md Q2).
- `PGDATA` is a subdir of the mount on purpose. Mount straight at `/var/lib/postgresql/data`
  and initdb refuses to run because of `lost+found`. Took me a bit to figure that out.
- NodePort hardcoded to 30080 so the URL stays stable instead of random.
