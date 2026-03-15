![alt text](lab3.png)

# Kubernetes Lab 3 – Dev & Staging Environments

## Repository Structure

The repository is structured as follows:

```
1. dev-environment.yaml
2. staging-environment.yaml
3. README.md
4. screenshots/
   - dev.png
   - staging.png
   - port-forward.png
```

---

## Lab Goal

Create two environments in Kubernetes:

- dev namespace
- staging namespace

Each environment contains:

- backend pod
- frontend pod
- backend service

Then verify that everything is running and access the application using port-forward.

---

## Check pods and services in dev namespace

Command:

```bash
kubectl get pods,svc -n dev
```

Output:

![alt text](1.png)

---

## Check pods and services in staging namespace

Command:

```bash
kubectl get pods,svc -n staging
```

Output:

![alt text](2.png)

---

## Access the app using port-forward

Command:

```bash
kubectl port-forward pod/frontend-pod 8082:80 -n dev
```

Output:

![alt text](3.png)

---

App Running:

![alt text](image.png)
