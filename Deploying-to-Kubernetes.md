# Deploying to Kubernetes

Ziel: Deploy ein Container image im Kubernetes locally (auf eigenem PC).

Dieser wiki Eintrag ist basiert auf dieser Tutorial: https://www.baeldung.com/spring-boot-minikube

## Vorraussetzungen

1. minikube installieren: https://minikube.sigs.k8s.io/docs/start/linux/
2. kubectl installieren: https://kubernetes.io/docs/tasks/tools/install-kubectl/
3. Virtual Box installieren: https://www.virtualbox.org/wiki/Downloads
4. mvn installieren: https://maven.apache.org/install.html

minikube ist ein tool um ein lokales Kubernetes Cluster zu starten. kubectl ist ein tool um Befehle an kubernetes clustern zu geben oder ein kubernetes cluster zu steuern. Kubernetes kann mit unterschiedlichen Backends laufen aber der default is virtualbox. Deswegen müssen wir auch virtualbox installieren. Minikube kann sowohl auf linux als auch windows ausgeführt werden.

Wenn alle required software installiert sind, ein lokales Kubernetes Cluster starten mit:

```bash
minikube start
```

Wenn das erfolgreich ist, prüfe das alles okay ist und kubectl kann mit dem cluster kommunizieren:

```bash
kubectl cluster-info
```

## Build docker image

minikube teilt automatisch deine home ordner im minikube vm. Wo genau is hier beschrieben: https://v1-12.docs.kubernetes.io/docs/setup/minikube/#mounted-host-folders.

Wir wollen ein demo app bauen.

1. Lokal in deinem home ordner, den git repo für den tutorials clonen:

```
git clone https://github.com/eugenp/tutorials.git
```

2. Wechsle zu dem demo-backend Ordner und build the application:

```
cd tutorials/spring-cloud/spring-cloud-kubernetes/demo-backend
mvn package spring-boot:repackage
```

3. SSH into kubernetes vm and build the container image:

```
minikube ssh
cd /hosthome/pokgak/git/cloud-computing/tutorials/spring-cloud/spring-cloud-kubernetes/demo-backend
docker build --file=Dockerfile --tag=demo-backend:latest --rm=true .
```

## Erste deployment

Ein Deployment in Kubernetes ist eine Beschreibung wie ein Container Image ausgeführt werden soll (anzahl von container, ports, env variable)

```
kubectl run demo-backend --image=demo-backend:latest \
  --port=8080 --image-pull-policy Never
```

Check if successful:
```bash
kubectl get deployments
# get pod id
kubectl get pods
kubectl logs <pod id>
```
Create a service for our backend:

```
kubectl expose deployment demo-backend --type=NodePort
```

Test using local browser:

```
minikube service demo-frontend
```

We will see a message from the backend.

Clean up:

```
kubectl delete service demo-backend
kubectl delete deployment demo-backend
```

## Using configuration data to deploy

Backend configuration:

```yaml
kind: Service
apiVersion: v1
metadata:
  name: demo-backend
spec:
  selector:
    app: demo-backend
  ports:
  - protocol: TCP
    port: 8080
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-backend
spec:
  selector:
    matchLabels:
      app: demo-backend
  replicas: 3
  template:
    metadata:
      labels:
        app: demo-backend
    spec:
      containers:
        - name: demo-backend
          image: demo-backend:latest
          imagePullPolicy: Never
          ports:
            - containerPort: 8080
```

Frontend configuration:

```yaml
kind: Service
apiVersion: v1
metadata:
  name: demo-frontend
spec:
  selector:
    app: demo-frontend
  ports:
  - protocol: TCP
    port: 8081
    nodePort: 30001
  type: NodePort
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-frontend
spec:
  selector:
    matchLabels:
      app: demo-frontend
  replicas: 3
  template:
    metadata:
      labels:
        app: demo-frontend
    spec:
      containers:
        - name: demo-frontend
          image: demo-frontend:latest
          imagePullPolicy: Never
          ports:
            - containerPort: 8081
```

We defined the deployment and service of each frontend and backend. To deploy this simply run this command:

```
kubectl create -f backend-deployment.yaml
kubectl create -f frontend-deployment.yaml
```

To confirm the services are running:

```
kubectl get services
minikube service demo-frontend
```