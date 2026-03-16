## ⭐ Story: Why We Need Ingress

Imagine you have an application running in Kubernetes with **3 pods**.

* Pod 1 → Frontend application (Angular)
* Pod 2 → Backend API (Java)
* Pod 3 → Admin dashboard

Pods run inside the Kubernetes cluster, but **users on the internet cannot access them directly**. To make them accessible, we create **Services**.

If we expose each service using **type: LoadBalancer**, the cloud provider (like AWS) will automatically create a **separate AWS Load Balancer** for each service.

This means:

* Frontend Service → AWS Load Balancer created
* Backend Service → AWS Load Balancer created
* Admin Service → AWS Load Balancer created

Now you end up with **3 AWS Load Balancers**.

AWS Load Balancers are **expensive**, so if your application has many services, the cost increases quickly. Managing many load balancers also becomes difficult.

To solve this problem, Kubernetes uses **Ingress**.

![demo](../assets/demo025.png)

## ⭐ What is Kubernetes Ingress?

Ingress is a Kubernetes object used to manage external access to services inside a cluster, usually through HTTP or HTTPS. Instead of creating a separate load balancer for every service, Ingress provides a single entry point that routes traffic to multiple services based on rules such as URL path or domain name.

In simple words, Ingress acts like a smart traffic controller that decides which request goes to which service inside the Kubernetes cluster.

### ⚡Job of Ingress 

Ingress acts as a traffic routing layer inside the Kubernetes cluster. It receives requests from the external Load Balancer and forwards them to the correct service based on defined routing rules.

![demo](../assets/demo026.png)

### ⚡ How Ingress Knows Which Pod to Send the Request

Ingress does not send traffic directly to Pods. Instead, it sends traffic to a Service, and the Service automatically forwards the request to the correct Pod. Ingress decides which Service to send the request to by checking routing rules such as the URL path.

When a client sends a request like /frontend or /backend, the Ingress controller reads the path rule defined in the Ingress configuration and forwards the request to the corresponding Service. That Service then selects the correct Pods using labels.

| URL Path    | Routed Service   | Pods          |
| ----------- | ---------------- | ------------- |
| `/frontend` | frontend-service | frontend pods |
| `/backend`  | backend-service  | backend pods  |

![demo](../assets/demo027.png)

## ⭐ Path-Based Routing in Ingress

Path-based routing in Kubernetes Ingress means routing incoming requests to different services based on the URL path. When a client sends a request, the Ingress controller checks the path in the URL and forwards the request to the corresponding service inside the cluster.

This allows multiple applications to run under one domain and one load balancer, while the Ingress decides which service should handle the request depending on the path.

Example idea:

* `/frontend` → frontend service

* `/backend` → backend service

So the path determines which service and pod will receive the request.

| Request URL          | Routed Service   | Application Pod |
| -------------------- | ---------------- | --------------- |
| `myapp.com/frontend` | frontend-service | frontend pods   |
| `myapp.com/backend`  | backend-service  | backend pods    |


```yml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /frontend
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
      - path: /backend
        pathType: Prefix
        backend:
          service:
            name: backend-service
            port:
              number: 80
```

### ⚡ PathType - `prefix`

```yml
pathType: Prefix
```

| Request URL       | Match Result   |
| ----------------- | -------------- |
| `/frontend`       | Matches        |
| `/frontend/app`   | Matches        |
| `/frontend/login` | Matches        |
| `/backend`        | Does NOT match |


### ⚡ PathType - `exact`

| Request URL     | Match Result   |
| --------------- | -------------- |
| `/frontend`     | Matches        |
| `/frontend/`    | Does NOT match |
| `/frontend/app` | Does NOT match |

## ⭐ Host-Based Routing in Ingress

Host-based routing in Kubernetes Ingress means routing traffic based on the domain name (host) instead of the URL path. The Ingress controller checks the host header in the request and forwards the request to the appropriate service.

This allows multiple applications to run on the same Kubernetes cluster and same load balancer, but each application can be accessed using a different domain name.

For example, different domains can point to different services:

* `frontend.myapp.com` → frontend service

* `api.myapp.com` → backend service

* `admin.myapp.com` → admin service

So the domain name determines which service receives the request.

## ⭐ Default Backend in Ingress

In Kubernetes Ingress, the default backend is the service that handles requests when no routing rule matches the incoming request. If a client sends a request with a path or host that is not defined in the Ingress rules, the request is automatically forwarded to the default backend.

In simple terms, the default backend acts as a fallback service for all unmatched requests.

For example, if the Ingress rules only define `/frontend` and `/backend`, but the user requests `/admin`, Kubernetes will send that request to the default backend.

## ⭐ Ingress Using NGINX

In Kubernetes, **Ingress itself only defines routing rules**, but it does not actually process or route the traffic. For the rules to work, Kubernetes needs a component called an **Ingress Controller**. One of the most commonly used controllers is the **NGINX Ingress Controller**.

NGINX is a high-performance web server and reverse proxy. When used as an **Ingress Controller**, it reads the Ingress rules and performs the actual routing of incoming traffic to the correct services inside the Kubernetes cluster.

So when we say **“Ingress is NGINX”**, it usually means **the Ingress rules are implemented using the NGINX Ingress Controller**.

## ⭐ Ingress Controller

An Ingress Controller is a component in Kubernetes that implements the rules defined in an Ingress resource and actually routes incoming traffic to the correct services inside the cluster. The Ingress object itself only contains routing rules (like host or path rules), but it cannot process traffic. The Ingress Controller reads those rules and configures a proxy or load balancer to handle the traffic.

### ⚡Where the Ingress Controller is Located

The Ingress Controller is not part of the Kubernetes control plane and it does not come from the kube-controller-manager. It runs as a normal application inside the Kubernetes cluster, usually deployed as Pods in the worker nodes.

It watches the Kubernetes API server for Ingress resources and then configures a proxy (like NGINX) to route traffic based on those rules.

So the Ingress Controller is not a built-in control plane component. It is an additional component installed in the cluster.

![demo](../assets/demo028.png)

## ⭐ Creating an NGINX Ingress Controller in a Kubernetes Cluster

```sh
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

### ⚡ Router from `http` to `https`

```yml
metadata: 
    app: app-ingress
    annotations: 
        nginx.ingress.kubernetes.io/ssl-redirect: "true"
```