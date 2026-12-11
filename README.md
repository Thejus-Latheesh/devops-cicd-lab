# Docker, Jenkins & Prometheus CI/CD Lab

A CI/CD pipeline on an Ubuntu EC2 instance. A push to GitHub makes Jenkins rebuild and redeploy an Apache website in Docker, and Prometheus monitors it.

## Tools
AWS EC2, Ubuntu, Docker, Jenkins, Apache, Prometheus, Node Exporter, Apache Exporter, GitHub

## How it works
1. Code is pushed to GitHub.
2. A Jenkins Freestyle job polls the repository every 2 minutes.
3. Jenkins builds a new image, replaces the container and runs an HTTP check.
4. Prometheus collects server, Apache and Jenkins metrics.
5. An alert fires if Apache is down for 1 minute.

## Ports
- 80: website
- 8080: Jenkins
- 9090: Prometheus

## Screenshots
![Website](website.png)
![Jenkins build](jenkins-build.png)
![Prometheus targets](targets.png)
![Alert firing](alert.png)
