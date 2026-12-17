# springboot-crud-k8s

Run &amp; Deploy Spring Boot CRUD Application With MySQL on K8S

1. Build the project to create JAR file.
```bash
mvn clean install
```

2. Start the Minikube to spin-up a single node Kafka cluster.
```bash
minikube start --driver=vfkit
```

3.1 Build docker file to create docker image. This will store it in Docker's image store locally.
```bash
docker build -t springboot-crud-k8s:1.0 .
```

3.2 Then load the image into Minikube's container runtime. The docker image must exist in Docker's Image store to load
it to Minikube.
```bash
minikube image load springboot-crud-k8s:1.0
```

3.3 Applying configMap and Secrets to kubernetes cluster.
```bash
kubectl apply -f mysql-configMap.yaml
kubectl apply -f mysql-secrets.yaml
```

To encrypt the password `root` using base64 format 
```bash
echo -n "root" | base64 
```

4.1 Run db-deployment.yaml to apply deployment and service objects to kubernetes cluster.
```bash
kubectl apply -f db-deployment.yaml
```

4.2 Check the pods created are in running state.
```bash
kubectl get pods -o wide
```

4.3 Verify the MySQL database is running, then get the current MySQL pod name from its labels.

Open another terminal and login to the pod. Enter password root when prompted.
```bash
MYSQL_POD=$(kubectl get pods -l app=mysql,tier=database -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it "$MYSQL_POD" -- /bin/bash
mysql -h mysql -u root -p
```

Execute the below commands manually to validate the `javatechie` database created.
```mysql
show databases;
use javatechie;
show tables;
```

5.1 Run app-deployment.yaml to apply deployment and service objects to kubernetes cluster.
```bash
kubectl apply -f app-deployment.yaml
```

5.2 Check the pods created are in running state.
```bash
kubectl get pods -o wide
```

6. Find node port and node ip to form URL.
```bash
NODE_IP=$(minikube ip)
NODE_PORT=$(kubectl get svc springboot-crud-svc -o jsonpath='{.spec.ports[0].nodePort}')
```
Print the URL:
```bash
echo http://${NODE_IP}:${NODE_PORT}/orders
```

### Endpoints:

POST /orders
```bash
curl -i --request POST "http://${NODE_IP}:${NODE_PORT}/orders" \
  --header 'Content-Type: application/json' \
  --data-raw '{
    "name": "Computer",
    "qty": 10,
    "price": 10000.00
  }'
```

GET /orders
```bash
curl --request GET "http://${NODE_IP}:${NODE_PORT}/orders" 
```

GET /orders/{order_id}
```bash
curl --request GET "http://${NODE_IP}:${NODE_PORT}/orders/1" 
```


7. Run the minikube's dashboard.
```bash
minikube dashboard
```

8. Stop the Minikube.
```bash
minikube stop
```
