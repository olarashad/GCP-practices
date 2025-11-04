# ☁️ GCP Lab 3.3 – GCR, Cloud Functions, Cloud Run & App Engine Practice  

This lab demonstrates how to work with **Google Cloud Registry (GCR)**, **Cloud Functions**, **Cloud Run**, and **App Engine** to deploy and manage containerized and serverless applications on GCP.  


---

## Step 1 – Configure Docker & gcloud for GCR  
- Configured `gcloud` authentication and linked Docker with GCR.  
- Verified GCR login and active project setup.  
![step1](images/lab3.3/docker1.png)
![step2](images/lab3.3/gauth.png)


---

## Step 2 – Push Nginx Image to GCR  
- Tagged and pushed the **Nginx image** to **Google Container Registry (GCR)**.  
![step3](images/lab3.3/builddocker1.png)
![step4](images/lab3.3/pushdocker1.png)
![step5](images/lab3.3/gcr.png)

---

## Step 3 – Pull the Image into GKE / VM  
- Pulled the private image on a **Compute Engine VM**.  
- Attached a **Service Account** with proper **IAM roles** (e.g., `roles/storage.objectViewer`).  
![step6](images/lab3.3/vm.png)
![step7](images/lab3.3/pulldocker1.png)
![step8](images/lab3.3/nginx1.png)

---

## Step 4 – Create Cloud Function (Triggered by GCS)  
- Created a **Cloud Function** that triggers when a file is uploaded to a **Cloud Storage bucket**.  
- Function logs file name and size to Cloud Logging.  
![step9](images/lab3.3/bucket.png)
![step10](images/lab3.3/func.png)  
![step11](images/lab3.3/deployfunc.png)
![step12](images/lab3.3/testfunc.png)
---

## Step 5 – Deploy Pre-Built Image on Cloud Run  
- Deployed a **pre-built Docker image** from **GCR** to **Cloud Run**.  
- Verified that the service URL is publicly accessible.  
![step13](images/lab3.3/service2.png)
![step14](images/lab3.3/nginx2.png)

---

## Step 6 – Build & Run Sample App on Cloud Run  
- Built a simple containerized app and deployed it using `gcloud run deploy`.  
- Confirmed the deployment through Cloud Console and tested the endpoint.  
![step15](images/lab3.3/app.png)
![step16](images/lab3.3/docker2.png)
![step17](images/lab3.3/test2.png)

---

## Step 7 – Deploy the App on App Engine  
- Deployed it using `gcloud app deploy` and accessed via default App Engine URL.  
![step18](images/lab3.3/appeng.png)
![step19](images/lab3.3/test3.png)

---

## Summary  
- Configured and authenticated **Docker & gcloud** for **GCR**.  
- Stored and pulled **private Docker images** securely.  
- Deployed serverless functions with **Cloud Functions** and apps using **Cloud Run** & **App Engine**.  
- Practiced end-to-end container lifecycle and automation across multiple GCP services.  

---

👩‍💻 *Lab completed by:* **Ola Rashad**  
📅 *Lab:* GCP Lab 3.3 – GCR, Cloud Functions, Cloud Run & App Engine
