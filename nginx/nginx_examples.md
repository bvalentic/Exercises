# nginx Exercises
(all code written for bash)

## I. Basic nginx Configuration Examples

1. Simple Static Web Server
```
server {
    listen 80;
    server_name example.com;
    
    root /usr/share/nginx/html;
    index index.html;
    
    location / {
        try_files $uri $uri/ =404;
    }
}
```
2. Reverse Proxy to Backend Service
```
server {
    listen 80;
    server_name api.example.com;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```
3. Multiple Route Proxying (like API Gateway)
```
server {
    listen 80;
    server_name example.com;
    
    # Static files served directly
    location /static/ {
        root /var/www;
    }
    
    # API requests go to one service
    location /api/ {
        proxy_pass http://localhost:3000;
    }
    
    # Admin panel goes to another service
    location /admin/ {
        proxy_pass http://localhost:4000;
    }
}
```
4. Load Balancing
```
upstream backend_servers {
    server backend1.example.com;
    server backend2.example.com;
    server backend3.example.com;
}

server {
    listen 80;
    
    location / {
        proxy_pass http://backend_servers;
    }
}
```
## II. Hands-On Console Exercises

1. Serve Custom HTML
```
# Create a directory for your content
mkdir -p ~/nginx-test/html
cd ~/nginx-test

# Create a simple HTML file
cat > html/index.html << 'EOF'
<!DOCTYPE html>
<html>
<head><title>My nginx Test</title></head>
<body>
    <h1>Hello from nginx!</h1>
    <p>This is being served from a custom directory.</p>
</body>
</html>
EOF

# Run nginx with volume mount
docker run -d -p 8080:80 \
  -v $(pwd)/html:/usr/share/nginx/html:ro \
  --name my-nginx \
  nginx

# Visit http://localhost:8080 in your browser
# Or test with: curl http://localhost:8080
```
2. Custom nginx Configuration (Reverse Proxy)
```
# First, run a simple backend service
docker run -d -p 3000:80 \
  --name backend \
  nginx:alpine

# Create custom nginx config
mkdir -p ~/nginx-test/conf
cat > ~/nginx-test/conf/default.conf << 'EOF'
server {
    listen 80;
    
    location / {
        proxy_pass http://host.docker.internal:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF

# Run nginx with custom config
docker run -d -p 8080:80 \
  -v $(pwd)/conf/default.conf:/etc/nginx/conf.d/default.conf:ro \
  --name nginx-proxy \
  nginx

# Test it: curl http://localhost:8080
```
3. Multiple Services with Path-Based Routing
```
# First, run a simple backend service
docker run -d -p 3000:80 \
  --name backend \
  nginx:alpine

# Create custom nginx config
mkdir -p ~/nginx-test/conf
cat > ~/nginx-test/conf/default.conf << 'EOF'
server {
    listen 80;
    
    location / {
        proxy_pass http://host.docker.internal:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
EOF

# Run nginx with custom config
docker run -d -p 8080:80 \
  -v $(pwd)/conf/default.conf:/etc/nginx/conf.d/default.conf:ro \
  --name nginx-proxy \
  nginx

# Test it: curl http://localhost:8080
```
4. Inspecting and Reloading Config
```
# Check if your config is valid
docker exec my-nginx nginx -t

# View the current config
docker exec my-nginx cat /etc/nginx/nginx.conf

# Reload nginx without downtime (after config changes)
docker exec my-nginx nginx -s reload

# View access logs
docker exec my-nginx cat /var/log/nginx/access.log

# View error logs
docker exec my-nginx cat /var/log/nginx/error.log

# Follow logs in real-time
docker logs -f my-nginx
```
5. Cleanup Commands
```
# Stop and remove all containers
docker stop my-nginx backend service1 service2 nginx-proxy nginx-router
docker rm my-nginx backend service1 service2 nginx-proxy nginx-router
```

