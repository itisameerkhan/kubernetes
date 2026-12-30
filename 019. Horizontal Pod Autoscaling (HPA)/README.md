# Horizontal Pod Autoscaling (HPA)

![dmeo](https://miro.medium.com/v2/resize:fit:2000/format:webp/1*t8wn3xcLUEIB73bOrKJD5A.png)

In Kubernetes, Horizontal Pod Autoscaling (HPA) automatically increases or decreases the number of Pods based on application usage, such as CPU or memory usage. When traffic increases, it adds more Pods to handle the load. When traffic decreases, it removes extra Pods. This helps keep the application running smoothly while saving resources and costs.

HPA is a Kubernetes resource, just like Deployment, Service, or ConfigMap. We create it using a YAML file and apply it to a namespace in the cluster using `kubectl apply`. Once created, Kubernetes automatically monitors the selected Deployment and increases or decreases the number of Pod replicas based on the metrics we configure, such as CPU or memory usage.

### ⚡ How HPA Works: The Basics

HPA works in a continuous loop, which means it regularly monitors application performance and adjusts the number of Pod replicas when needed. It is one of the controllers in a Kubernetes cluster. At regular intervals, HPA checks the CPU and memory usage of Pods. These metrics are usually collected by the **Metrics Server**, a lightweight component that runs across the cluster and provides CPU and memory usage information. HPA compares the current usage with the target values defined in its configuration. Based on the difference between the current usage and the target usage, HPA decides whether to increase the number of Pods, decrease them, or keep the number unchanged.

![de](https://miro.medium.com/v2/resize:fit:1100/format:webp/0*0kIWv6jF2Yk6L2sn.png)

### ⚡ Metrics Server 

Metrics Server is a Kubernetes component that collects CPU and memory usage information from Kubelets running on each Node. It gathers resource usage metrics from containers and Pods and makes them available through the Kubernetes Metrics API. These metrics are usually collected every 15 seconds and can also be viewed using the `kubectl top` command.

Metrics Server provides these metrics to Kubernetes autoscaling tools such as Horizontal Pod Autoscaler (HPA) and Vertical Pod Autoscaler (VPA). HPA uses the metrics to decide whether to increase or decrease the number of Pods based on resource usage. Metrics Server is mainly designed for autoscaling and is not a replacement for full monitoring tools like Prometheus.

---

Let’s start with the more traditional form of autoscaling using CPU metrics. Suppose you have a 

Deployment with pods configured as follows:

```yml
apiVersion: apps/v1
kind: Deployment 
metadata: 
  name: stayeasy-deployment
  labels:
    app: stayeasy-deployment-label
spec: 
  replicas: 2
  selector:
    matchLabels:
      app: stayeasy-deployment-label
  template:
    metadata:
      labels:
        app: stayeasy-deployment-label
    spec: 
      containers:
        - name: stayeasy-container
          image: itisameerkhan/stayeasy:v3
          ports: 
            - containerPort: 8080
          resources:
            requests:
              cpu: 25m
            limits:
              cpu: 100m

--- 

apiVersion: v1
kind: Service 
metadata:
  name: stayeasy-nodeport 
spec: 
  type: NodePort 
  selector: 
    app: stayeasy-deployment-label
  ports:
    - protocol: TCP 
      port: 80
      targetPort: 8080
      nodePort: 30003
```


Let's assume the target average CPU utilization is 50%. Since each Pod has a CPU limit of 100 millicores (m), the target CPU usage is 50m per Pod. Imagine your Deployment is running five Pods with a total CPU usage of 240m. This means each Pod uses an average of 48m, which is 48% CPU utilization. Since this is below the 50% target, HPA does not need to make any changes.

Now, imagine traffic increases and the total CPU usage rises to 350m. This means each Pod uses an average of 70m, which is 70% CPU utilization. Since this is higher than the 50% target, HPA responds by increasing the number of Pods, potentially adding two more Pods to distribute the workload and bring the average CPU utilization closer to the target.

---

### ⚡ To implement this behaviour, you can define a Horizontal Pod Autoscaler using a Kubernetes manifest like the one below:

> [!IMPORTANT]
> First, create and deploy a Deployment that manages the Pods. Then create the HPA and connect it to the Deployment using `scaleTargetRef`. HPA will monitor CPU usage and automatically increase or decrease the number of Pods based on the configured target utilization.


```yml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: stayeasy-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment 
    name: stayeasy-deployment 
  minReplicas: 2
  maxReplicas: 10
  metrics: 
    - type: Resource 
      resource: 
        name: cpu
        target: 
          type: Utilization 
          averageUtilization: 50
```
####  **In This HPA Manifest**

- `scaleTargetRef` specifies which Deployment HPA should monitor and scale. Here, it targets `stayeasy-deployment`.

- `minReplicas: 2` means the Deployment will always maintain at least 2 Pods. `maxReplicas: 10` means HPA cannot scale beyond 10 Pods.

- `metrics` defines what HPA monitors. Here, `resource.name: cpu` tells HPA to monitor CPU usage.

- `averageUtilization: 50` means HPA aims to maintain average CPU utilization at 50% of the CPU request.

## **Understanding Your CPU Values**

 EasyStay Deployment has a CPU request of `25m` and a CPU limit of `100m`.

HPA uses the **CPU request**, not the CPU limit, for its calculation.

$$
25m \times 50\% = 12.5m
$$

So, HPA targets an average CPU usage of **12.5m per Pod**. If average usage increases, HPA may add Pods. If it decreases, HPA may remove Pods, but never below 2.

## **How HPA Calculates Pods**

Kubernetes uses this formula:

$$
DesiredReplicas =
\left\lceil
CurrentReplicas \times
\frac{CurrentUtilization}{TargetUtilization}
\right\rceil
$$


**Example:** Suppose you have 5 Pods, each using 20m CPU.

CPU utilization = (20m / 25m) × 100 = 80%.

$$
DesiredReplicas =
\left\lceil 5 \times \frac{80}{50} \right\rceil
= 8
$$

HPA calculates that approximately **8 Pods** are needed instead of 5.

When traffic decreases, HPA can reduce the number of Pods, respecting the minimum and maximum replica limits.

**Remember:** HPA automatically increases or decreases Pods based on resource usage, helping applications handle traffic spikes while saving resources during low traffic. Actual scaling also depends on HPA's stabilization and scaling policies.

---