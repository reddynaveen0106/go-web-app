# Go Web Application

This is a simple website written in Golang. It uses the `net/http` package to serve HTTP requests.

## Running the server

To run the server, execute:

```bash
go run main.go
```

The server will start on port 8080. You can access it at:

http://localhost:8080/courses

## Website Preview

![Website](static/images/golang-website.png)

## Docker

Build the Docker image:

```bash
docker build -t go-web-app:v1 .
```

Run the container:

```bash
docker run -d --name go-web-app -p 8080:8080 go-web-app:v1
```

## Kubernetes

Kubernetes deployment manifests are available in the `k8s/manifests/` directory.

## Helm

The Helm chart is available in the `helm/go-web-app-chart/` directory.
