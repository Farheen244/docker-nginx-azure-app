# Docker Nginx Azure App

A simple static web application served by Nginx inside a Docker container, ready to deploy to Azure App Service or Azure Container Instances.

## Files
- `Dockerfile` - builds an image from `nginx:alpine` and copies the web page into the Nginx document root.
- `index.html` - the static web page served by Nginx.

## Run locally
```bash
docker build -t docker-nginx-azure-app .
docker run -d -p 8080:80 --name nginx-app docker-nginx-azure-app
```
Then open http://localhost:8080 in a browser.

## Deploy to Azure (overview)
1. Push the image to Azure Container Registry.
2. Create an Azure App Service (Web App for Containers) or Azure Container Instance using that image.
3. Set the exposed port to 80.
