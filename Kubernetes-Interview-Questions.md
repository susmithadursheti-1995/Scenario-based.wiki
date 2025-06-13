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

What is a Kubernetes Service, and why is it needed?

A Service in Kubernetes exposes a group of Pods and allows communication between and to them. 

Since Pods are ephemeral when pod gets down, their IPs can change, meaning the application talking to the Pods must also change the IP address. Services, therefore, provide a stable network endpoint with a fixed IP address.

A simple Service YAML definition:

```YAML
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

The above Service forwards traffic to Pods that have the label app: my-app

Labels are any key-value pairs that are used to identify that pod. The pod gets its label through the [deployment ](https://www.geeksforgeeks.org/kubernetes-deployments/)which is like a blueprint for the pod before the pod is created. The Selector matches the label. Labels and selectors are required, to make connections between deployment, pods, and services.

What service types are available at Kubernetes Services?

Kubernetes provides four main types of Services, each serving a different networking purpose:

ClusterIP (default): Allows for internal communication of Pods. Only accessible from within the cluster.

NodePort: NodePort service in Kubernetes is a service that is used to expose the application to the internet from where the end-users can access it. If you create a NodePort Service Kubernetes will assign the port within the range of (30000-32767). The application can be accessed by end-users using the node's IP address.

LoadBalancer: LoadBalancer service type provides external network access to a set of pods by utilizing an external load balancer. This load balancer distributes traffic across multiple pods, ensuring high availability and scalability. When configured, the cloud provider automatically provisions and manages a load balancer for the service, creating a unique, publicly accessible IP address. 

ExternalName: Maps a Kubernetes Service to an external hostname. 

What is the role of ConfigMaps and secrets in Kubernetes?
ConfigMaps stores non-sensitive configuration data, while secrets stores sensitive data like API keys and passwords.

Using secrets allows you to avoid putting secret information into your application code. In contrast, ConfigMaps will enable you to make your applications more configurable, as these values can be easily edited, and you don’t need to persist them in your application code.

Example ConfigMap YAML definition:

```YAML
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-config
data:
  database_url: "postgres://db.example.com"
```

Example secret YAML definition (with base64 encoded data):

```YAML
apiVersion: v1
kind: Secret
metadata:
  name: my-secret
type: Opaque
data:
  password: cGFzc3dvcmQ=  # "password" encoded in Base64
```

What are Namespaces in Kubernetes?

A Namespace is a virtual cluster within a Kubernetes cluster. It helps to organize workloads in multi-tenant environments by isolating resources within a cluster.

Below, you can find a short code snippet that shows how to create a Namespace using kubectl and how to create and fetch Pods in that Namespace:

create a namespace called “dev”

kubectl create namespace dev

or

```YAML
kind: Namespace
apiVersion: v1
metadata:
  name: dev
  labels:
    name: dev
```
kubectl apply -f dev.yaml

create a Pod in that namespace

kubectl run nginx --image=nginx --namespace=dev

get Pods in that namespace

kubectl get pods --namespace=dev

What are Labels and Selectors in Kubernetes?

Labels are key/value pairs attached to objects (e.g. Pods). They help to organize Kubernetes objects. Selectors filter resources based on Labels. 

Here is an example Pod that has the labels environment: production and app: nginx:

```YAML
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
  labels:
    environment: production
    app: nginx
spec:
  containers:
  - name: nginx-container
    image: nginx:1.21
    ports:
    - containerPort: 80
```

You could now use the following label selector to fetch all Pods that have the label environment: pod assigned:


kubectl get pods -l environment=production

What are Persistent Volumes (PVs) and Persistent Volume Claims (PVCs)?

Persistent Volumes (PVs) provide storage that persists beyond Pod lifecycles. The PV is a storage piece in the cluster that has been provisioned by a cluster administrator or dynamically provisioned using Storage Classes.

A Persistent Volume Claim (PVC) is a request for storage by a user. 

Here’s an example PV and PVC YAML definition: 

```YAML
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: "/mnt/data"
```
```YAML
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

What is Kubernetes networking, and how does it work?

Kubernetes networking allows for communication between Pods, Services, and external clients. It follows a flat networking structure, meaning that, by default, all Pods can communicate with each other.  

Key networking concepts in Kubernetes include:

Pod-to-pod communication: Each Pod gets a unique IP assigned and can communicate within the cluster.

Service-to-pod communication: Services provide a stable network endpoint for a group of Pods, as Pods are ephemeral. Each pod gets a new IP assigned every time it is created.

Ingress controllers: Manage external HTTP/HTTPS traffic.

Network policies: Define rules to restrict or allow communication between Pods.

What is Role-Based Access Control (RBAC) in Kubernetes?

RBAC is a security mechanism that restricts users and services based on their permissions. It consists of:

Roles and ClusterRoles: Define the actions allowed on resources.
RoleBindings and ClusterRoleBindings: Assign roles to users or service accounts.
The following YAML shows an example role that only allows read-only access to Pods:

```YAML
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
```

This pod-reader role can now be bound to a user using RoleBinding:

```YAML
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
subjects:
  - kind: User
    name: dummy
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

How does Kubernetes autoscaling work?

Kubernetes provides three types of autoscaling to optimize resource usage:

Horizontal Pod Autoscaler (HPA): Adjusts the number of Pods based on CPU usage, memory usage, or custom metrics.
Vertical Pod Autoscaler (VPA): Adjusts the CPU and memory requests for individual Pods.
Cluster Autoscaler: Adjusts the number of worker nodes in the cluster based on resource needs.
You can create an HPA using kubectl:


`kubectl autoscale deployment nginx --cpu-percent=50 --min=1 --max=10`

The above command creates an HPA for a Deployment with the name nginx and tries to keep the average CPU utilization across all Pods at 50%, with a minimum number of replicas at 1 and a maximum number of replicas at 10.

How do you debug Kubernetes Pods?

When Pods fail, Kubernetes provides multiple ways to debug it:

Use kubectl logs to check container logs for errors.
Use kubectl describe pod to inspect events and recent state changes.
Use kubectl exec to open an interactive shell and investigate from inside the container.
Use kubectl get pods --field-selector=status.phase=Failed to list all failing Pods.

get logs of a specific Pod

`kubectl get logs <pod-name>`

describe the Pod and check events

`kubectl describe pod <pod-name>`

open an interactive shell inside the Pod

`kubectl exec -it <pod-name> – /bin/sh`

check all failing pods

`kubectl get pods --field-selector=status.phase=Failed`

How do you perform rolling updates and rollbacks in Kubernetes?

Kubernetes Deployments support rolling updates to avoid downtime. You can perform a rolling update by editing a Deployment or explicitly setting its image to a new version using:


`kubectl set image deployment/my-deployment nginx=nginx:1.21`

You can then check the Deployment status:

`kubectl rollout status deployment my-deployment`

If you want to roll back to the previous version, you can run:

`kubectl rollout undo deployment my-deployment`

What is an Ingress in Kubernetes, and how does it work?

An Ingress is an API object that manages external HTTP/HTTPS access to Services inside a Kubernetes cluster.  It allows routing requests based on hostname and paths, acting as a reverse proxy for multiple applications.

Example Ingress YAML definition:


```YAML
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
spec:
  rules:
    - host: my-app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-service
                port:
                  number: 80
```

How does Kubernetes handle resource limits and requests?

Kubernetes allows you to set resource requests and limits for Pods to ensure fair allocation and avoid the overuse of cluster resources.

Requests are the minimum amount of CPU and memory a Pod needs. They are permanently assigned to a Pod.
Limits are the maximum a Pod can use. They are not assigned to the Pod, but if it requires more resources, it can grow until the limit is reached.
Example YAML Pod definition that sets resource requests and limits:

```YAML
apiVersion: v1
kind: Pod
metadata:
  name: resource-limited-pod
spec:
  containers:
    - name: my-container
      image: nginx
      resources:
        requests:
          memory: "256Mi"
          cpu: "250m"
        limits:
          memory: "512Mi"
          cpu: "500m"
```

What happens if a Pod resource needs to grow beyond the assigned limits?

If a Pod’s memory consumption exceeds its assigned memory limit, Kubernetes immediately kills the container with an out of memory (OOM) error. The container restarts if a restart policy is defined.

Unlike memory, if a Pod exceeds its assigned CPU limit, it is not killed. Instead, Kubernetes throttles CPU usage, causing the application to slow down.

What are StatefulSets, and how do they differ from Deployments?

A StatefulSet is used for stateful applications that require stable network identities, persistent storage, and ordered deployment. Unlike Deployments, StatefulSets ensure that:

Pods have stable and unique network identities, where Pods are named like pod-0, pod-1 etc.
Pods are created, updated, and deleted in order.
Each Pod retains persistent storage across restarts. Persistent storage is defined as part of the StatefulSet YAML definition.

What is a service mesh, and why is it used in Kubernetes?

A service mesh manages service-to-service communication, providing:

Traffic management (load balancing, canary deployments).
Security (mTLS encryption between services).
Observability (tracing, metrics, logging)
All these features are included in the infrastructure layer, so no code changes are required. 

Popular Kubernetes service mesh solutions include: Istio, Linkerd and Consul.

How can you secure a Kubernetes cluster?

Follow the 4C security model to secure a Kubernetes cluster:

Cloud provider security: Use IAM roles and firewall rules.
Cluster security: Enable RBAC, audit logs, and API server security.
Container security: Scan images and use non-root users.
Code security: Implement secrets management and use network policies.

What are Taints and Tolerations in Kubernetes?

Taints and Tolerations control where Pods run:

Taints: Mark nodes to reject Pods.
Tolerations: Allow Pods to ignore certain Taints.
Here’s an example for tainting a node only to accept specific workloads:


kubectl taint nodes node1 key1=value1:NoSchedule

This means no Pod can be scheduled on node1 until it has the required Toleration.

A Toleration is added in the PodSpec section like the following:

```YAML
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    env: test
spec:
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
  tolerations:
  - key: "key1"
    operator: "Equal"
    value: “value1”
    effect: "NoSchedule"
```

The Pod would be allowed to be scheduled on node1.

Name three typical Pod error causes and how they can be fixed.
Pods can get stuck in Pending, CrashLoopBackOff, or ImagePullBackOff states:

Pod stuck in Pending: Check node availability and resource limits. You can check the events of the Pod for further information.
CrashLoopBackOff: Investigate app logs and check misconfigurations.
ImagePullBackOff: Ensure the correct image name and pull credentials. Again, investigate the Pod's events for further information.
You can check the events of the Pod using the describe command:


kubectl describe pod <pod-name>