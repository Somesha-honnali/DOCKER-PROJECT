# Custom Nginx Docker Project

## Description
A simple Docker project demonstrating custom HTML content served through nginx container with volume mounting.

## What I Built
- Custom HTML page with personal information
- Nginx container with volume mount
- Accessible on localhost:8081

## Skills Demonstrated
- Docker containerization
- Volume mounting
- Web server configuration
- Basic HTML

## How to Run
```bash
docker run -d -p 8081:80 -v $(pwd):/usr/share/nginx/html nginx
```

## Technologies Used
- Docker
- Nginx
- HTML

---
**Author:** Somesha Honnali  
**Purpose:** DevOps Learning Portfolio
