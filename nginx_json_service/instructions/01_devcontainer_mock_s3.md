# **Local Kubernetes Experiment: Nginx as "Mock S3"**

This guide sets up a portable Kubernetes environment inside a VS Code Dev Container. It creates a local cluster using k3d, and deploys an Nginx service that serves local JSON files, effectively mocking an S3 bucket for development.

## **1\. Project Structure**

Create the following file structure in your project root:

.  
├── .devcontainer/  
│   ├── devcontainer.json  
│   └── Dockerfile          \<-- New file for mirror fix  
└── k8s/  
    └── nginx-s3.yaml

## **2\. Configuration Files**

### **A. The Dockerfile (.devcontainer/Dockerfile)**

We use a Dockerfile instead of just the image to swap the slow default Ubuntu mirrors for faster ones (e.g., US mirrors) before installing tools.

FROM \[mcr.microsoft.com/devcontainers/base:ubuntu-22.04\](https://mcr.microsoft.com/devcontainers/base:ubuntu-22.04)

\# Replace slow default archive with US mirror (or use your country code like 'de.', 'uk.')  
RUN sed \-i 's/\[archive.ubuntu.com/us.archive.ubuntu.com/g\](https://archive.ubuntu.com/us.archive.ubuntu.com/g)' /etc/apt/sources.list \\  
    && sed \-i 's/\[security.ubuntu.com/us.archive.ubuntu.com/g\](https://security.ubuntu.com/us.archive.ubuntu.com/g)' /etc/apt/sources.list

\# Optional: Run an update to ensure new sources work  
RUN apt-get update

### **B. The Dev Container (.devcontainer/devcontainer.json)**

Update this to point to the Dockerfile instead of the image directly.

{  
  "name": "K8s S3 Experiment",  
  "build": {  
    "dockerfile": "Dockerfile"  
  },  
  "features": {  
    // 1\. Enable Docker (required for k3d)  
    "ghcr.io/devcontainers/features/docker-in-docker:2": {},  
    // 2\. Install kubectl and Helm  
    "ghcr.io/devcontainers/features/kubectl-helm-minikube:1": {  
      "version": "latest",  
      "minikube": "none"  
    }  
  },  
  // 3\. Script to install k3d (lightweight kubernetes)  
  "postCreateCommand": "curl \-s \[https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh\](https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh) | bash",  
  "customizations": {  
    "vscode": {  
      "extensions": \[  
        "ms-kubernetes-tools.vscode-kubernetes-tools",  
        "redhat.vscode-yaml"  
      \]  
    }  
  }  
}

### **C. The Kubernetes Manifest (k8s/nginx-s3.yaml)**

This creates the deployment. It includes the mock data hardcoded directly into the ConfigMap.

apiVersion: v1  
kind: ConfigMap  
metadata:  
  name: s3-bucket-data  
  labels:  
    app: mock-s3  
data:  
  users.json: |  
    \[  
      { "id": 101, "name": "Alice Dev", "role": "admin" },  
      { "id": 102, "name": "Bob OPs", "role": "user" }  
    \]

\---  
apiVersion: apps/v1  
kind: Deployment  
metadata:  
  name: mock-s3  
spec:  
  replicas: 1  
  selector:  
    matchLabels:  
      app: mock-s3  
  template:  
    metadata:  
      labels:  
        app: mock-s3  
    spec:  
      containers:  
      \- name: nginx  
        image: nginx:alpine  
        ports:  
        \- containerPort: 80  
        volumeMounts:  
        \# Mount the ConfigMap as a volume  
        \- name: bucket-volume  
          mountPath: /usr/share/nginx/html  
      volumes:  
      \- name: bucket-volume  
        configMap:  
          name: s3-bucket-data

\---  
apiVersion: v1  
kind: Service  
metadata:  
  name: mock-s3-service  
spec:  
  selector:  
    app: mock-s3  
  ports:  
    \- protocol: TCP  
      port: 80  
      targetPort: 80

## **3\. How to Run**

1. **Open in Container:** Open this folder in VS Code. Press F1 and select **Dev Containers: Reopen in Container** (or **Rebuild Container** if you are already in one).  
2. **Open Terminal:** Once the container loads, open the integrated terminal (Ctrl \+ \~).

### **Step 1: Initialize the Cluster**

Create a lightweight cluster named lab.

k3d cluster create lab

### **Step 2: Deploy Infrastructure & Data**

Apply the YAML file (which now contains both the Nginx setup and the JSON data).

kubectl apply \-f k8s/nginx-s3.yaml

### **Step 3: Verify**

Check if the pod is running:

kubectl get pods

## **4\. Testing**

### **Internal Test (Pod-to-Pod)**

Simulate an application inside the cluster trying to fetch the file.

kubectl run curl-test \--image=curlimages/curl \-i \--tty \--rm \--restart=Never \-- http://mock-s3-service/users.json

### **External Test (Browser)**

**Important:** Do not close the terminal after running the command below.

1. Run the port-forward with the address flag (this ensures VS Code can pick it up):  
   kubectl port-forward \--address 0.0.0.0 svc/mock-s3-service 8080:80

2. **Manually Forward the Port (Crucial Step):**  
   * **The Issue:** VS Code often fails to auto-detect kubectl port forwards.  
   * **The Fix:** You must tell VS Code to tunnel the port manually.  
   * Go to the **Ports** tab (bottom panel, near Terminal).  
   * Click the **Add Port** button.  
   * Type 8080 and press Enter.  
   * You should now see localhost:8080 under "Forwarded Address".  
3. Open your browser to: [http://localhost:8080/users.json](https://www.google.com/search?q=http://localhost:8080/users.json)

## **5\. Cleanup**

To delete the cluster and free up resources:

k3d cluster delete lab  
