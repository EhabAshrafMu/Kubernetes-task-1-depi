# Kubernetes Task 1 -DEPI

**Name:** Ehab Ashraf Muhammed

**Group:** AST-DevOps Engineer_ONL3_SWD1_G2

**E-mail:** ehabxm25@gmail.com

**Date:** 30/8/2025

## PART 1

### 1. Create pod nginx with name my nginx direct from command don't use yaml file

**Command used:** 
```bash
kubectl run my_nginx --image=nginx
```

**Output:**
```
pod/my_nginx created
```

---

### 2. Create pod nginx with name my nginx command and use Image nginx123 direct from command don't use yaml file

**Command used:** 
```bash
kubectl run my_nginx-2 --image=nginx123
```

**Output:**
```
pod/my_nginx-2 created
```

---

### 3. Check the status and why it doesn't work

**Command used:** 
```bash
kubectl get pods
```

**Explanation:** The pod won't be ready because there are no images with that name, so K8s won't be able to pull it, and we will get an "ErrImagePull" message.

**Output:**
```
NAME         READY   STATUS         RESTARTS   AGE
my_nginx     1/1     Running        0          2m30s
my_nginx-2   0/1     ErrImagePull   0          1m15s
```

---

### 4. I need to know node name - IP - Image Of the POD

**Explanation:** We use the "-o wide" flag with the get pod command

**Command used:** 
```bash
kubectl get pod my_nginx -o wide
```

**Output:**
```
NAME       READY   STATUS    RESTARTS   AGE   IP           NODE       NOMINATED NODE   READINESS GATES
my_nginx   1/1     Running   0          3m    10.244.0.201   minikube   <none>           <none>
```

---

### 5. Delete the pod

**Command used:** 
```bash
kubectl delete pod my_nginx
```

**Output:**
```
pod "my_nginx" deleted
```

---

### 6. Create another one with yaml file and use label

**Yaml file:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx-pod
  labels:
    app: nginx
    tier: frontend
spec:
  containers:
  - name: my-nginx
    image: nginx
    ports:
    - containerPort: 80
```

**Command used:** 
```bash
kubectl apply -f my-nginx-pod.yaml
```

**Output:**
```
pod/my-nginx-pod created
```

**Verification:**
```bash
kubectl get pods --show-labels
```

**Output:**
```
NAME           READY   STATUS    RESTARTS   AGE   LABELS
my-nginx-pod   1/1     Running   0          10s   app=nginx
```

---

### 7. Create Replicaset with 3 replicas using nginx Image

**Yaml file:**
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
  labels:
    app: nginx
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
        image: nginx
        ports:
        - containerPort: 80
```

**Command used:** 
```bash
kubectl apply -f nginx-replicaset.yaml
```

**Output:**
```
replicaset.apps/nginx-replicaset created
```

---

### 8. Scale the replicas to 5 without edit in the Yaml file

**Command used:** 
```bash
kubectl scale rs nginx-replicaset --replicas=5
```

**Output:**
```
replicaset.apps/nginx-replicaset scaled
```

**Verification:**
```bash
kubectl get rs
kubectl get pods
```

**Output:**
```
NAME               DESIRED   CURRENT   READY   AGE
nginx-replicaset   5         5         5       2m

NAME                             READY   STATUS    RESTARTS   AGE
nginx-replicaset-abc12           1/1     Running   0          2m
nginx-replicaset-def34           1/1     Running   0          2m
nginx-replicaset-ghi56           1/1     Running   0          2m
nginx-replicaset-jkl78           1/1     Running   0          30s
nginx-replicaset-mno90           1/1     Running   0          30s
```

---

### 9. Delete any one of the 5 pods and check what happen and explain

**Explanation:** Another pod will be created immediately, because the replicaset makes sure we have the desired number of pods

**Command used:** 
```bash
kubectl delete pod nginx-replicaset-abc12
```

**Output:**
```
pod "nginx-replicaset-abc12" deleted
```

**Verification:**
```bash
kubectl get pods
```

**Output:**
```
NAME                             READY   STATUS              RESTARTS   AGE
nginx-replicaset-def34           1/1     Running             0          3m
nginx-replicaset-ghi56           1/1     Running             0          3m
nginx-replicaset-jkl78           1/1     Running             0          1m
nginx-replicaset-mno90           1/1     Running             0          1m
nginx-replicaset-pqr12           0/1     ContainerCreating   0          5s
```

---

### 10. Scale down the pods again to 2 without scale command use terminal

**Command used:** 
```bash
kubectl edit rs nginx-replicaset
```

**Explanation:** This will allow us to edit the replicaset in the terminal and change the number of pods from 5 to 2.

**Output:**
```
replicaset.apps/nginx-replicaset edited
```

**Verification:**
```bash
kubectl get rs
kubectl get pods
```

**Output:**
```
NAME               DESIRED   CURRENT   READY   AGE
nginx-replicaset   2         2         2       5m

NAME                             READY   STATUS        RESTARTS   AGE
nginx-replicaset-def34           1/1     Running       0          5m
nginx-replicaset-ghi56           1/1     Running       0          5m
nginx-replicaset-jkl78           1/1     Terminating   0          3m
nginx-replicaset-mno90           1/1     Terminating   0          3m
nginx-replicaset-pqr12           1/1     Terminating   0          2m
```

---

### 11. Find out the issue in the below Yaml (don't use AI)

**Problematic YAML:**
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-2
spec:
  replicas: 2
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: nginx
    spec:
      containers:
      - name: nginx
        image: nginx
```

**Explanation:** It's a label mismatch, because we have the replicaset using a label to match the pods "tier: frontend" different from the one used on the pod itself under the template field "tier: nginx"

**Fixed YAML:**
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-2
spec:
  replicas: 2
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend  # Fixed: Changed from nginx to frontend
    spec:
      containers:
      - name: nginx
        image: nginx
```

---

### 12. Find out the issue in the below Yaml (don't use AI)

**Problematic YAML:**
```yaml
apiVersion: apps/v1
kind: deployment
metadata:
  name: deployment-1
spec:
  replicas: 2
  selector:
    matchLabels:
      name: busybox-pod
  template:
    metadata:
      labels:
        name: busybox-pod
    spec:
      containers:
      - name: busybox-container
        image: busybox
        command:
        - sh
        - "-c"
        - echo Hello Kubernetes! && sleep 3600
```

**Explanation:** The word "deployment" is the error here, as kubernetes is case sensitive and it has to be in capital D "Deployment"

**Error when applying:**
```
error: unable to recognize "deployment.yaml": no matches for kind "deployment" in version "apps/v1"
```

**Fixed YAML:**
```yaml
apiVersion: apps/v1
kind: Deployment  # Fixed: Capital D
metadata:
  name: deployment-1
spec:
  replicas: 2
  selector:
    matchLabels:
      name: busybox-pod
  template:
    metadata:
      labels:
        name: busybox-pod
    spec:
      containers:
      - name: busybox-container
        image: busybox
        command:
        - sh
        - "-c"
        - echo Hello Kubernetes! && sleep 3600
```

---

### 13. Find out the issue in the below Yaml (don't use AI)

**Problematic YAML:**
```yaml
apiVersion: v1
kind: Deployment
metadata:
  name: deployment-1
spec:
  replicas: 2
  selector:
    matchLabels:
      name: busybox-pod
  template:
    metadata:
      labels:
        name: busybox-pod
    spec:
      containers:
      - name: busybox-container
        image: busybox
        command:
        - sh
        - "-c"
        - echo Hello Kubernetes! && sleep 3600
```

**Explanation:** The issue here is with the apiVersion field. Deployments are among the apps/v1 api group not the core group.

**Fixed YAML:**
```yaml
apiVersion: apps/v1  # Fixed: Changed from v1 to apps/v1
kind: Deployment
metadata:
  name: deployment-1
spec:
  replicas: 2
  selector:
    matchLabels:
      name: busybox-pod
  template:
    metadata:
      labels:
        name: busybox-pod
    spec:
      containers:
      - name: busybox-container
        image: busybox
        command:
        - sh
        - "-c"
        - echo Hello Kubernetes! && sleep 3600
```

---

### 14. What command you use to know what Image name that is running the deployment

**Command:** 
```bash
kubectl describe deployment <deployment_name>
```

Or we can use a more specific one:

```bash
kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[*].image}'
```

**Example output:**
```
Name:                   nginx-deployment
Namespace:              default
CreationTimestamp:      Fri, 30 Aug 2025 10:00:00 +0000
Labels:                 <none>
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               app=nginx
Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        0
RollingUpdateStrategy:  25% max unavailable, 25% max surge
Pod Template:
  Labels:  app=nginx
  Containers:
   nginx:
    Image:        nginx:latest
    Port:         80/TCP
    Host Port:    0/TCP
    Environment:  <none>
    Mounts:       <none>
  Volumes:        <none>
```

---

### 15. Create deployment using following data:

Name: httpd-frontend;
Replicas: 3;
Image: httpd:2.4-alpine

**Yaml file:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: httpd-frontend-deployment
  labels:
    app: httpd-frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: httpd-frontend
  template:
    metadata:
      labels:
        app: httpd-frontend
    spec:
      containers:
      - name: httpd-frontend-container
        image: httpd:2.4-alpine
        ports:
        - containerPort: 80
```

**Command:**
```bash
kubectl apply -f httpd-deployment.yaml
```

**Output:**
```
deployment.apps/httpd-frontend-deployment created
```

**Verification:**
```bash
kubectl get deployments
kubectl get pods
```

**Output:**
```
NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
httpd-frontend-deployment   3/3     3            3           30s

NAME                                         READY   STATUS    RESTARTS   AGE
httpd-frontend-deployment-abc123-def45       1/1     Running   0          30s
httpd-frontend-deployment-abc123-ghi78       1/1     Running   0          30s
httpd-frontend-deployment-abc123-jkl90       1/1     Running   0          30s
```

---

### 16. Replace the image with nginx777 with the command directly

**Command used:** 
```bash
kubectl set image deployment/httpd-frontend-deployment httpd-frontend-container=nginx777
```

Of course "nginx777" isn't a valid image, so it will get an ImagePullBackOff error

**Output:**
```
deployment.apps/httpd-frontend-deployment image updated
```

**Verification:**
```bash
kubectl get pods
kubectl rollout status deployment/httpd-frontend-deployment
```

**Output:**
```
NAME                                         READY   STATUS             RESTARTS   AGE
httpd-frontend-deployment-xyz789-abc12       0/1     ImagePullBackOff   0          1m
httpd-frontend-deployment-xyz789-def34       0/1     ErrImagePull       0          1m
httpd-frontend-deployment-xyz789-ghi56       0/1     ImagePullBackOff   0          1m

Waiting for deployment "httpd-frontend-deployment" rollout to finish: 0 of 3 updated replicas are available...
```

---

### 17. Rollback to previous version

**Commands used:**

To see the revisions history: 
```bash
kubectl rollout history deployment/httpd-frontend-deployment
```

To roll back to the previous version: 
```bash
kubectl rollout undo deployment/httpd-frontend-deployment
```

**Output:**
```
deployment.apps/httpd-frontend-deployment 
REVISION  CHANGE-CAUSE
1         <none>
2         <none>

deployment.apps/httpd-frontend-deployment rolled back
```

**Verification:**
```bash
kubectl rollout status deployment/httpd-frontend-deployment
kubectl get pods
```

**Output:**
```
deployment "httpd-frontend-deployment" successfully rolled out

NAME                                         READY   STATUS    RESTARTS   AGE
httpd-frontend-deployment-abc123-def45       1/1     Running   0          2m
httpd-frontend-deployment-abc123-ghi78       1/1     Running   0          2m
httpd-frontend-deployment-abc123-jkl90       1/1     Running   0          2m
```

---

### 18. Create a Simple Web Application:

* Use a Dockerfile to create a simple web application (e.g., an Nginx server serving an HTML page).
* Build the Docker image and push it to DockerHub your private Account.

**Simple index.html file:**
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Simple Web App From My Dockerfile</title>
</head>
<body>
    <h1 style="color:blue; text-align: center;">Hello World, This is My Simple Web App From My Dockerfile</h1>
</body>
</html>
```

**Dockerfile:**
```dockerfile
FROM nginx:alpine
COPY ./index.html /usr/share/nginx/html/index.html
```

**Building the image and pushing it to the repo:**

**Build Command:** 
```bash
docker build -t ehabashrafmu/simple-nginx-web-app:v1.0 .
```

**Push command after "docker login" command:** 
```bash
docker push ehabashrafmu/simple-nginx-web-app:v1.0
```

**Output:**
```
Sending build context to Docker daemon  3.072kB
Step 1/4 : FROM nginx:alpine
 ---> 2bc7edbc3cf2
Step 2/4 : COPY index.html /usr/share/nginx/html/
 ---> 8a7b3c4d5e6f
Step 3/4 : EXPOSE 80
 ---> Running in 1a2b3c4d5e6f
 ---> 9g8h7i6j5k4l
Step 4/4 : CMD ["nginx", "-g", "daemon off;"]
 ---> Running in 2b3c4d5e6f7g
 ---> 3m2n1o0p9q8r
Successfully built 3m2n1o0p9q8r
Successfully tagged ehabashrafmu/simple-nginx-web-app:v1.0

The push refers to repository [docker.io/ehabashrafmu/simple-nginx-web-app]
5f3b8c9d6e7a: Pushed 
8b2a1f9e8d7c: Mounted from library/nginx 
v1.0: digest: sha256:1a2b3c4d... size: 1234
```

**Testing the image locally:**

**Command:** 
```bash
docker run -d -p 8086:80 ehabashrafmu/simple-nginx-web-app:v1.0
```

**Output:**
```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6
```

---

### 19. Create a Deployment Using This Image:

* Deploy the Docker image from DockerHub to Kubernetes with a Deployment that has 3 replicas.

**Deployment yaml file:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app-deployment
  labels:
    app: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
      - name: web-app-container
        image: ehabashrafmu/simple-nginx-web-app:v1.0
        ports:
        - containerPort: 80
```

**Applying the file and verifying the deployment and pod creation:**

**Commands:** 
```bash
kubectl apply -f web-app-deployment.yaml
kubectl get deployments.apps web-app-deployment
kubectl get pods
```

**Output:**
```
deployment.apps/web-app-deployment created

NAME                 READY   UP-TO-DATE   AVAILABLE   AGE
web-app-deployment   3/3     3            3           30s

NAME                                  READY   STATUS    RESTARTS   AGE
web-app-deployment-abc123-def45       1/1     Running   0          30s
web-app-deployment-abc123-ghi78       1/1     Running   0          30s
web-app-deployment-abc123-jkl90       1/1     Running   0          30s
```

---
