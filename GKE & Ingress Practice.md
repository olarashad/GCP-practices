# 🌤️ GCP Lab 3.1 – GKE & Ingress Practice

This lab demonstrates how to deploy and expose an Nginx application on **Google Kubernetes Engine (GKE)** using both Standard and Autopilot clusters.

---

## Step 1 – Create a Private GKE Cluster
- Created a **Private GKE Cluster** with private nodes (no public IPs).
![step1](images/lab3.1/my-cluster1.png)
![step2](images/lab3.1/my-cluster2.png)

---

## Step 2 – Deploy Nginx
- Deployed an Nginx pod using the latest Docker Hub image.  
![step3](images/lab3.1/deployment.png)

---

## Step 3 – Expose Nginx with LoadBalancer Service
- Exposed the deployment using a **LoadBalancer** service type.  
![step4](images/lab3.1/service.png)
![step5](images/lab3.1/nginx1.png)

---

## Step 6 – View Container Logs (kubectl)
- Checked pod logs using `kubectl logs`.  
![step6](images/lab3.1/logs.png)

---

## Step 7 – View Logs in Cloud Logging
- Opened **Google Cloud Logging** to confirm pod logs are centralized.  
![step7](images/lab3.1/logs1.png)

---

## Step 8 – (Bonus) HTTP Load Balancer via Ingress
- Created a GCE Ingress resource for the Nginx service.
- Verified public access through the Ingress external IP.  
![step8](images/lab3.1/ingress0.png)
![step9](images/lab3.1/ingress1.png)
![step10](images/lab3.1/nginx2.png)

---

## Step 9 – Create an Autopilot GKE Cluster
- Created a **Public Autopilot Cluster** in region `us-central1`.  
- Enabled **Control Plane Authorized Networks** and added local IP (`/32`).  
![step11](images/lab3.1/autopilot-cluster.png)

---

## Step 10 – Connect from Local Machine
- Installed `gke-gcloud-auth-plugin`  
- Connected using `kubectl` and verified access.  
![step12](images/lab3.1/connection.png)

---

## Summary
- Deployed and exposed Nginx on both Standard and Autopilot GKE clusters.  
- Practiced load balancing, logging, and access control features on GCP.  
- All configurations verified via both **kubectl** and **GCP Console**.

---

👩‍💻 *Lab completed by:* **Ola Rashad**  
📅 *Lab:* GCP Lab 3.1 – GKE Cluster Management  
