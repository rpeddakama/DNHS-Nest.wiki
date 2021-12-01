# Deployment Guide

Below are instructions for deploying this application on either a self hosted solution, or a cloud VPS.

**Requirements**: A GNU/Linux Distro, in this guide I will be using Ubuntu 20.04 on DigitalOcean.

1. Clone the current repository onto the remote machine with `git clone https://github.com/rpeddakama/Tri-2-CSA-Project/`
2. Install Java: `sudo apt-get update && sudo apt-get -y install default-jdk`, verify installation with `java -version`
3. Install Maven: `sudo apt-get update && sudo apt-get -y install maven`, verify installation with `mvn -version`
4. Install Nginx: `sudo apt-get update && sudo apt-get -y install nginx`, verify installation by viewing `/etc/nginx/`
5. Build the SpringBoot Application using `mvn package`, the .jar file will be generated in the `target/` directory
6. Run the jar file in the background using `nohup java -jar <your_app_name>-<your_app_version>.jar > log.txt 2>&1 &`
7. Create a new Nginx site config to reverse proxy `localhost:8080` to port `80`.
8. Restart Nginx, and verify the site is working by visiting: `<VPS Public IP>:80`