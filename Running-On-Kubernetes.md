# Objectives
Diligent comes with a helm chart that allows us to run the Boss and Minion components on Kubernetes. 
In this page we will discuss how to do that.

# Overview
To run Diligent on K8s you need to go through the  following high level steps: 
1. Setup the K8s cluster: To run Diligent on K8s you will need a running K8s cluster. We assume you have one in place.
2. Prerequisite tools: You will need kubectl and helm.
3. Container images for Boss and Minion: You need to build and push the container images for Boss and Minion to a container registry from which you K8s cluster can pull them.
The details of building the container images are covered in the [Production Installation Page](Production-Installation).
4. Package the Helm chart: You will need to package the Helm chart for Diligent so that you can use it with Helm.
5. Install the chart: Installing the chart will deploy Diligent on the K8s cluster.
6. Use Diligent: You will need to run the Shell locally use the Diligent cluster you deployed on K8s.

# Packaging The Helm Chart
To package the helm charts, clone the Diligent repo, then:
```
cd diligent/helm-chart
```
```
helm package diligent
   Successfully packaged chart and saved it to: /Users/kaustav.c/ZLocal/CodeRepos/diligent/helm-chart/diligent-0.1.0.tgz
```

This will package the chart into a tgz file. In this case it is called ``diligent-0.1.0.tgz``.

# Install The Chart
To install the chart we need to provide a ``values.yaml`` file. Among other things, this provides the image details for Boss and Minion and the number of Minion instances:
```
$ cat diligent-values.yaml
boss:
  image:
    repo: <place-url-here>
    tag: latest
    pullPolicy: Always

minion:
  replicas: 3
  image:
    repo: <place-url-here>
    tag: latest
    pullPolicy: Always

prometheus:
  deployRbac: true
```

With the above ``diligent-values.yaml`` file in place, we install the chart as follows:

```
$ helm install d ./diligent-0.1.0.tgz -f ./diligent-values.yaml
NAME: d
LAST DEPLOYED: Wed Sep 21 11:48:42 2022
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None
```

You should see the following pods start running:
```
$ kubectl get po
NAME                          READY   STATUS    RESTARTS   AGE
d-diligent-boss-2st55         1/1     Running   0          115s
d-diligent-grafana-7rxqp      1/1     Running   0          115s
d-diligent-minion-0           1/1     Running   0          115s
d-diligent-minion-1           1/1     Running   0          90s
d-diligent-minion-2           1/1     Running   0          85s
d-diligent-prometheus-ml9dx   1/1     Running   0          115s
```

You should also see the following services:

```
kubectl get svc
NAME                    TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
d-diligent-boss         ClusterIP   10.52.9.244    <none>        5710/TCP   3m4s
d-diligent-grafana      ClusterIP   10.52.3.217    <none>        3000/TCP   3m5s
d-diligent-minion       ClusterIP   None           <none>        5711/TCP   3m5s
d-diligent-prometheus   ClusterIP   10.52.13.205   <none>        9090/TCP   3m5s
```

From the Shell we need to be able to reach the Boss and Prometheus services.
To access Boss and Prometheus services from a Shell running outside K8s, you will likely have to change these services to NodePort or LoadBalancer type.
In addition you may also have to whitelist ports to access these services.

# Use Diligent
Once Diligent is running on K8s, and we can reach the Boss and Prometheus services, we can start the Shell and start using Diligent as usual.
