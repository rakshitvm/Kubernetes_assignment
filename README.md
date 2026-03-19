# Java Web Application Deployment with Docker and Kubernetes

## Project Overview

This project shows how to run a simple **Java web application** using
**Docker** and **Kubernetes**.

The application is built using **Maven**, packaged as a **WAR file**,
placed inside a **Tomcat container**, and then deployed to a
**Kubernetes cluster**.

This project helps beginners understand how modern applications are
deployed using containers.

------------------------------------------------------------------------

## Technologies Used

-   Java (Servlet)
-   Maven
-   Apache Tomcat
-   Docker
-   Kubernetes
-   Minikube
-   kubectl

------------------------------------------------------------------------

## Project Structure

    k8s_project_new/
    │
    ├── pom.xml
    ├── Dockerfile
    ├── deployment.yaml
    ├── service.yaml
    ├── README.md
    │
    └── src/
        └── main/
            ├── java/com/sap/docker/MainServlet.java
            └── webapp/WEB-INF/web.xml

------------------------------------------------------------------------

## Prerequisites

Make sure these tools are installed:

-   Java JDK
-   Maven
-   Docker
-   Minikube
-   kubectl

Check installation:

    java -version
    mvn -version
    docker --version
    kubectl version --client
    minikube version

------------------------------------------------------------------------

# How to Run the Project

## 1. Clone the Repository

    git clone <your-repository-url>
    cd k8s_project_new

------------------------------------------------------------------------

## 2. Build the Application

This will create the **WAR file**.

    mvn clean package

The WAR file will be created inside:

    target/

------------------------------------------------------------------------

## 3. Build the Docker Image

    docker build -t java-k8s-app .

Check if the image was created:

    docker images

------------------------------------------------------------------------

## 4. Test the Docker Container

Run the container:

    docker run -p 8080:8080 java-k8s-app

Open browser:

    http://localhost:8080

------------------------------------------------------------------------

## 5. Start Minikube

    minikube start

Allow Docker to use Minikube environment:

    eval $(minikube docker-env)

Rebuild the image inside Minikube:

    docker build -t java-k8s-app .

------------------------------------------------------------------------

## 6. Deploy the Application to Kubernetes

Run the deployment file:

    kubectl apply -f deployment.yaml

Check pods:

    kubectl get pods

------------------------------------------------------------------------

## 7. Create the Kubernetes Service

    kubectl apply -f service.yaml

Check the service:

    kubectl get svc

------------------------------------------------------------------------

## 8. Access the Application

Run:

    minikube service java-app-service

Or get the Minikube IP:

    minikube ip

Then open:

    http://<minikube-ip>:30007

------------------------------------------------------------------------

## Useful Kubernetes Commands

Check pods:

    kubectl get pods

Check deployments:

    kubectl get deployments

Check services:

    kubectl get svc

View logs:

    kubectl logs <pod-name>

Delete resources:

    kubectl delete -f deployment.yaml
    kubectl delete -f service.yaml

------------------------------------------------------------------------

## Result

The Java web application will run inside Docker containers managed by
Kubernetes and will be accessible from the browser.

------------------------------------------------------------------------

## Author

Created as a learning project to understand **Docker and Kubernetes
deployment**.
