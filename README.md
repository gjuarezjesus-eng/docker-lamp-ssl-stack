# Dockerized LAMP Stack with Automated SSL

## Overview
This repository contains a production-ready **LAMP Stack (Linux, Nginx, MySQL, PHP)** configuration using Docker Compose. It is designed for high availability and security, featuring automated SSL certificate management via Certbot (Let's Encrypt).

## Architecture
- **Web Server:** Nginx (configured as a reverse proxy).
- **Backend:** PHP 8.2-FPM.
- **Database:** MySQL 8.0.
- **Security:** Automated SSL/TLS certificates renewal using Certbot.

## Key Features
- 🔒 **Secure by Default:** Pre-configured for HTTPS traffic (Port 443).
- 🐳 **Containerized:** Full isolation using Docker services.
- 🔄 **Persistent Storage:** Volumes configured for MySQL data and Certbot certificates.
- ⚡ **Performance:** Nginx configured to efficiently handle static assets and proxy PHP requests.

## Deployment
1. Clone the repository.
2. Ensure Docker and Docker Compose are installed.
3. Run the following command:
   ```bash
   docker-compose up -d
