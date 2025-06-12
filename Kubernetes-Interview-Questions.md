## What is a Pod in Kubernetes?
A Pod is the smallest deployable unit in Kubernetes
It’s considered the smallest because it can contain one or more containers
Containers inside a Pod share networking and storage resources.
In Docker we run container by using docker run command and provide all specifications.
Whereas we provide all specifications in pod.yaml in kubernetes.

Here’s a simple Pod definition YAML file:
```YAML
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: nginx-container
    image: nginx:1.21
    ports:
    - containerPort: 80
```

equivalent command for above pod.yaml in docker is 

`docker run -d nginx:1.4.2 --name nginx -p 8080`

`Kubectl create -f pod.yaml -- Create pod`

`Kubectl delete pod nginx`

## What is the purpose of kubectl?

Kubectl is the primary CLI tool for managing Kubernetes resources and interacting with the cluster. Here are a few common kubectl commands you should be familiar with:

`kubectl get pods 		         # list all Pods`

`kubectl get pods -o wide                 # list all Pods with all details`

`kubectl get services 			 # list all Services`

`kubectl logs <pod-name> 	  	 # view logs of a Pod`

`Kubectl get nodes                        # list all Nodes`

`kubectl exec -it <pod-name> – /bin/sh # open a shell inside a Pod`

What is a Deployment in Kubernetes?

A Deployment in Kubernetes acts as wrapper on top of pod that manages the lifecycle of Pods. It ensures that the desired number of replicas are up and running and provides features like rolling updates, rollbacks, and self-healing. 

Here’s how a simple Deployment definition YAML file looks like: 

```YAML
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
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
        image: nginx:1.21
        ports:
        - containerPort: 80
```
As we submitted deployment yaml manifest. kubernetes will implement autoscaling using replica set. It will always ensure three replicas on the controller as we given replica set as 3 in manifest file.

Controllers in kubernetes always ensure that desired state in manifest file is there in kubernetes cluster.


How to verify applications and issues in applications or debug pods?

`Kubectl describe pod nginx (print all information of the pod)`

`Kubectl logs nginx (pod name)`


Difference between replica set and deployment?

Replica set is a kubernetes controller that implements the autohealing feature by maintaining desired state in deployment yaml file. When deployment is created automatically replicaset is created which is responsible for tracking this controller behaviour in kubernetes.

What is ideal pod size or ideal pod count?

It depends on upon the number of concurrent users or number of requests and number of  users.




