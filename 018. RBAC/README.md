## ⭐ RBAC in Kubernetes

RBAC stands for Role-Based Access Control. It is a security mechanism used in Kubernetes to control who can access the Kubernetes API and what actions they are allowed to perform. RBAC ensures that users, applications, or services only have the permissions they need and nothing more.

In Kubernetes, every operation such as creating pods, deleting deployments, or viewing services goes through the API server. RBAC policies define which users or service accounts are allowed to perform these actions.

### ⚡ Why RBAC is Needed

Kubernetes clusters are usually used by multiple users, teams, and applications. Without access control, anyone could modify or delete important resources in the cluster. RBAC helps protect the cluster by restricting access based on roles.

RBAC helps to:

* Control who can access cluster resources

* Limit actions like create, update, delete, or view
* Improve cluster security
* Follow the principle of least privilege

```yml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role 
metadata:
    name: tester-role
    namespace: default
rules: 
    - apiGroups: [""]
      resources: ["pods"]
      verbs: ["get","list"]
```

| Verb             | Meaning                          |
| ---------------- | -------------------------------- |
| get              | Read a single resource           |
| list             | List all resources               |
| watch            | Watch changes to resources       |
| create           | Create a resource                |
| update           | Update a resource                |
| patch            | Modify part of a resource        |
| delete           | Delete a resource                |
| deletecollection | Delete multiple resources        |
| exec             | Execute command inside container |
| proxy            | Access resource via proxy        |


