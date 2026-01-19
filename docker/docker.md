# docker Exercises

## 🐳 Quick Docker Refresher Exercises

These are short, practical drills that cover the essentials of running containers, images, and volumes.

### 1. **Hello World Container**
- Run the simplest container to confirm Docker is working:
  ```bash
  docker run hello-world
  ```
- This pulls the `hello-world` image (if not already present) and runs it.  
👉 Exercise: Try running it twice — notice the difference between pulling and reusing cached images.

---

### 2. **Run an Interactive Container**
- Start a temporary Ubuntu container and open a shell:
  ```bash
  docker run -it ubuntu bash
  ```
- Inside, run:
  ```bash
  ls /
  echo "Hello from inside Docker!"
  ```
👉 Exercise: Exit with `exit` and notice the container stops. Then check with:
```bash
docker ps -a
```

---

### 3. **Detached Mode & Port Mapping**
- Run an Nginx web server in the background:
  ```bash
  docker run -d -p 8080:80 nginx
  ```
- Visit `http://localhost:8080` in your browser.  
👉 Exercise: Stop it with:
```bash
docker stop <container_id>
```

---

### 4. **Container Lifecycle**
- Start a container, stop it, restart it:
  ```bash
  docker run -d --name mytest nginx
  docker stop mytest
  docker start mytest
  docker rm -f mytest
  ```
👉 Exercise: Observe how `docker ps` vs `docker ps -a` shows running vs all containers.

---

### 5. **Volumes & Persistence**
- Run a container with a mounted volume:
  ```bash
  docker run -it -v $(pwd)/data:/data ubuntu bash
  ```
- Inside, create a file:
  ```bash
  echo "persistent data" > /data/test.txt
  ```
👉 Exercise: Exit, then check your local `data` folder — the file persists even after the container is gone.

---

### 6. **Build Your Own Image**
- Create a simple `Dockerfile`:
  ```dockerfile
  FROM ubuntu
  RUN apt-get update && apt-get install -y cowsay
  CMD ["cowsay", "Docker is fun!"]
  ```
- Build and run:
  ```bash
  docker build -t cowsay-demo .
  docker run cowsay-demo
  ```
👉 Exercise: Modify the message in the `CMD` and rebuild to see how images layer.

---

## 🔄 Suggested Practice Flow
1. Run → Stop → Restart → Remove containers.  
2. Map ports and test services.  
3. Use volumes to persist data.  
4. Build a custom image.  

---

## 🐳 Docker Weekend Workout Plan

Think of it like a gym routine, but for your container skills. Each “session” is short (10–20 minutes), so you can chip away at it on weekends without feeling overwhelmed.

---

### **Day 1: Warm‑Up — Getting Comfortable**
- **Hello World**  
  Run `docker run hello-world` to confirm Docker is installed and working.  
- **Interactive Ubuntu**  
  Start a shell inside a container:  
  ```bash
  docker run -it ubuntu bash
  ```
  Explore the filesystem, run a few commands, then exit.  
👉 Goal: Get used to starting/stopping containers.

---

### **Day 2: Cardio — Container Lifecycle**
- **Detached Mode**  
  Run Nginx in the background:  
  ```bash
  docker run -d -p 8080:80 nginx
  ```
  Visit `http://localhost:8080`.  
- **Lifecycle Practice**  
  Stop, restart, and remove the container:  
  ```bash
  docker stop <id>
  docker start <id>
  docker rm -f <id>
  ```
👉 Goal: Understand container states and how to manage them.

---

### **Day 3: Strength Training — Volumes & Persistence**
- **Mount a Volume**  
  ```bash
  docker run -it -v $(pwd)/data:/data ubuntu bash
  ```
- Inside, create a file in `/data`. Exit and check your local folder.  
👉 Goal: See how data persists outside container lifetimes.

---

### **Day 4: Flexibility — Custom Images**
- **Write a Dockerfile**  
  ```dockerfile
  FROM ubuntu
  RUN apt-get update && apt-get install -y cowsay
  CMD ["cowsay", "Docker is fun!"]
  ```
- Build and run:  
  ```bash
  docker build -t cowsay-demo .
  docker run cowsay-demo
  ```
👉 Goal: Learn how to bake your own images.

---

### **Day 5: Endurance — Combining Concepts**
- Run a container with:
  - **Custom name** (`--name myapp`)  
  - **Port mapping** (`-p 5000:5000`)  
  - **Volume mount** (`-v $(pwd)/logs:/logs`)  
👉 Goal: Practice combining flags to control behavior.

---

### **Day 6: Cool‑Down — Cleanup & Review**
- List all containers and images:  
  ```bash
  docker ps -a
  docker images
  ```
- Remove unused ones:  
  ```bash
  docker system prune
  ```
👉 Goal: Keep your Docker environment tidy.

---

## 🗓️ Suggested Weekend Flow
- **Weekend 1:** Days 1–2 (basics + lifecycle)  
- **Weekend 2:** Days 3–4 (volumes + images)  
- **Weekend 3:** Days 5–6 (combination + cleanup)  

Each weekend builds on the last, so by the end you’ll have a solid rhythm with containers, images, volumes, and lifecycle management.

---

