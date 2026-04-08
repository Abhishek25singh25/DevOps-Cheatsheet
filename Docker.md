# Docker – Cheat Sheet  

---

# What is Docker  

Docker is a **containerization platform** used to package applications with all dependencies.  

---

# Why Docker  

* Consistent environment  
* Lightweight containers  
* Easy deployment  
* Faster scaling  

---

# Image vs Container  

Image → blueprint  
Container → running instance  

---

# Basic Commands  

docker --version → check version  
docker pull image → download image  
docker run image → run container  
docker ps → running containers  
docker ps -a → all containers  
docker stop id → stop container  
docker rm id → remove container  

---

# Images  

docker images → list images  
docker rmi image → remove image  

---

# Dockerfile  

Used to create custom images  

Example:  
FROM ubuntu  
RUN apt update  
CMD ["echo", "Hello"]  

---

# Build Image  

docker build -t myimage .  

---

# Volumes  

Used for data persistence  

docker volume create  
docker run -v  

---

# Ports  

Expose container to outside  

docker run -p 8080:80  

---

# Docker Compose  

Used to run multi-container apps  

docker-compose up  
docker-compose down  

---

# Networking  

Containers communicate using networks  

docker network ls  

---

# Key Concepts  

Container → isolated environment  
Image → base template  
Volume → storage  
Port → access  

---

# Advantages  

* Fast deployment  
* Portable  
* Lightweight  
* Scalable  

---

# Key Points to Remember  

Docker = containerization  
Images build containers  
Use Dockerfile for automation  
Volumes store data  