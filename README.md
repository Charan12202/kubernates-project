# Minikube Kubernetes Cluster Deployment

## Main Components

### Deployments

The Kubernetes cluster contains 2 Deployments:

1. **MongoDB Deployment**
   - Runs a MongoDB container using `mongo:5.0`
   - Exposes port `27017`
   - Uses `mongo-secret` for the MongoDB username and password

2. **WebApp Deployment**
   - Runs the web application container
   - Uses `nanajanashia/k8s-demo-app:v1.0`
   - Exposes port `3000`
   - Retrieves MongoDB credentials from `mongo-secret`
   - Retrieves the MongoDB connection URL from `mongo-config`

### Services

The cluster contains 2 Services:

1. **MongoDB Service (`mongo-service`)**
   - Type: `ClusterIP`
   - Exposes MongoDB on port `27017`
   - Allows the WebApp to communicate with MongoDB internally within the cluster

2. **WebApp Service (`webapp-service`)**
   - Type: `NodePort`
   - Exposes the WebApp on port `30000`
   - Allows external access to the WebApp

### Supporting Components

- **`mongo-secret`** — Stores MongoDB authentication credentials.
- **`mongo-config`** — Stores the MongoDB connection URL.

### Architecture

```text
                    Minikube Cluster
                          |
             +------------+------------+
             |                         |
      WebApp Deployment          MongoDB Deployment
             |                         |
         WebApp Pod                MongoDB Pod
          :3000                      :27017
             |                         |
     webapp-service              mongo-service
       NodePort                    ClusterIP
        :30000                      :27017
             |
             v
       External Client