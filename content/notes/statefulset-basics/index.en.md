---
title: "StatefulSet (1): The Basics"
date: 2026-12-06T03:00:00+08:00
tags: ["Kubernetes", "StatefulSet"]
description: "StatefulSet is the built-in Kubernetes resource for long-running services that need a stable identity and persistent storage. This note covers its three guarantees, how it differs from a Deployment, and what to watch out for."
TocOpen: true
---

**A StatefulSet is the built-in Kubernetes resource for long-running services that need a stable identity and persistent storage.** Typical examples are databases, Kafka, ZooKeeper and etcd.

Like Deployment, DaemonSet and Job, it is a built-in workload resource (`apiVersion: apps/v1`) managed by the StatefulSet controller inside kube-controller-manager. **It is not a CRD.** For contrast, Kueue's `ClusterQueue` and `Workload`, or LeaderWorkerSet, are CRDs that you install separately.

## Why StatefulSet

Pods in a Deployment are interchangeable: their names are random, a recreated Pod is a brand-new identity, and they usually carry no data of their own. That suits stateless web and API services.

Databases are different. Each replica has its own data and its own role (primary or replica, for example), so they are not interchangeable. After a Pod is recreated it has to be "the same member" and get "the same data" back. StatefulSet is designed for exactly that.

## Three guarantees

![StatefulSet stable state: each Pod keeps its own name, DNS name and PVC](stable-state-en.svg)

*`web-0.nginx` in the diagram is shorthand for the full DNS name `web-0.nginx.default.svc.cluster.local`. Icons from the [Kubernetes Icons Set](https://github.com/kubernetes/community/tree/master/icons) (CC BY 4.0).*

### Stable network identity

Pods get fixed, ordinal names such as `web-0`, `web-1` and `web-2` instead of random suffixes. Together with a headless Service, each Pod also gets its own stable DNS name, for example `web-0.nginx.default.svc.cluster.local` (the pattern is `<pod name>.<service name>.<namespace>.svc.cluster.local`).

### Stable persistent storage

`volumeClaimTemplates` gives every Pod its own PVC (`data-web-0`, …). When a Pod is recreated, it reattaches the same PVC.

> **What is a PVC?**
>
> A PVC (PersistentVolumeClaim) is a Pod's request for storage, such as "10Gi, read-write".
>
> The actual storage is a **PV** (PersistentVolume): a cloud disk, an NFS share or a disk on a node. Once a PVC is created, Kubernetes binds it to a matching PV, or provisions a new PV automatically if a StorageClass is set.
>
> Think of the PVC as a claim ticket and the PV as the disk you actually get: the Pod only holds the ticket and does not need to know where the disk lives.
>
> A PVC's lifecycle is separate from the Pod's. Delete and recreate the Pod and the PVC, with its data, is still there, so the new Pod picks up the old data.
>
> StatefulSet names each PVC `<template name>-<pod name>`. With a template called `data` and a StatefulSet called `web`, you get `data-web-0`, `data-web-1`, …

### Ordered rollout and scale-down

By default Pods are created in order (0 → 1 → 2): the next one starts only after the previous one is Running and Ready. Scale-down goes the other way, starting from the highest ordinal. This makes "start the primary first, then the replicas" easy.

## Compared with Deployment

| | Deployment | StatefulSet |
|---|---|---|
| Pod names | Random | Fixed ordinals (`web-0`, `web-1`, …) |
| Network identity | Load-balanced through a Service; no stable per-Pod DNS | Stable DNS name per Pod |
| Storage | Usually one shared PVC, or none | One PVC per Pod |
| Create / scale-down order | All at once | Ordered by default |
| Good for | Stateless web / API services | Databases, message queues, coordination services |

## Pod management policy

Set with `spec.podManagementPolicy`. It only affects the order of **creation and scale-down**, not rolling updates.

### OrderedReady

The default. One Pod at a time: the next Pod is created only when the previous one is Running and Ready. On scale-down, Pods are removed from the highest ordinal, and the next one is deleted only after the previous one has fully terminated.

### Parallel

All Pods are created and deleted at the same time, without waiting for each other to become Ready. Use it for services that need stable identity and storage but have no start-up ordering between replicas; scaling is much faster.

## A minimal example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  clusterIP: None          # headless Service: gives each Pod its own DNS name
  selector:
    app: nginx
  ports:
    - port: 80
      name: web
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: nginx       # points at the headless Service above
  replicas: 3              # creates web-0, web-1, web-2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
              name: web
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:    # one PVC per Pod: data-web-0, data-web-1, …
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 1Gi
```

After applying it, `kubectl get pods -l app=nginx` shows `web-0`, `web-1` and `web-2` appearing in order, and `kubectl get pvc` shows a `data-web-N` for each.

## Things to watch out for

- **Deleting a StatefulSet does not delete its PVCs by default.** This protects your data, but remember to clean them up yourself. You can change this with `spec.persistentVolumeClaimRetentionPolicy`.
- **You need a headless Service** (`clusterIP: None`), named in `serviceName`, for each Pod to get a stable DNS name.
- **Deleting a StatefulSet does not guarantee an ordered shutdown of its Pods.** If your service needs one, scale `replicas` to 0 first, then delete the StatefulSet.

## Next

Part 2 will cover how Kueue handles StatefulSets.
