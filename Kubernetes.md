# Kubernetes – Cheat Sheet  

---

# What is Kubernetes  

Kubernetes is a **container orchestration platform** used to manage and scale containerized applications.  

---

# Why Kubernetes  

* Automates deployment  
* Handles scaling  
* Self-healing  
* Load balancing  

---

# Cluster  

Cluster = group of machines  

* Control Plane  
* Worker Nodes  

---

# Control Plane  

API Server → entry point  
Scheduler → assigns Pods  
Controller Manager → maintains state  

---

# Worker Node  

Kubelet → communicates with master  
Container Runtime → runs containers  
Kube-proxy → networking  

---

# Pod  

Smallest unit in Kubernetes  

* Contains one or more containers  

---

# Deployment  

Manages Pods  

* Scaling  
* Updates  

---

# Service  

Exposes Pods  

* Stable IP  
* Load balancing  

---

# Types of Service  

ClusterIP → internal  
NodePort → external access  
LoadBalancer → cloud access  

---

# Ingress  

Manages external HTTP/HTTPS traffic  

---

# Scaling  

Manual → kubectl scale  
Auto → HPA  

---

# ConfigMap  

Stores non-sensitive data  

---

# Secret  

Stores sensitive data  

---

# Namespace  

Used to organize resources  

---

# kubectl Commands  

kubectl get pods  
kubectl get svc  
kubectl apply -f file.yaml  
kubectl delete -f file.yaml  

---

# YAML Structure  

apiVersion  
kind  
metadata  
spec  

---

# Key Points to Remember  

Pod → smallest unit  
Deployment → manages Pods  
Service → exposes app  
Ingress → external routing  
Kubernetes automates everything  