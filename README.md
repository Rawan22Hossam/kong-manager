# Local Kong Gateway & Kong Manager Setup (Windows Docker)

This guide walks you through setting up Kong Gateway with the free **Kong Manager Open Source (OSS)** dashboard locally on Windows using Docker Desktop.

---

## Prerequisites
* **Docker Desktop** must be installed on your machine.
* Make sure Docker Desktop is open and the engine status icon in the bottom-left corner is **solid green** ("Engine Running").

---

## Step-by-Step Setup

### Step 1: Clean Up Previous Containers
If you have a stopped or partially configured container using the same name, remove it first by running this in your Command Prompt (`cmd`) or PowerShell:

```cmd
docker rm -f kong-manager-oss
```

### Step 2: Launch Kong Gateway and Kong Manager
Run the following single command to download the latest Kong image and start the gateway in database-less (declarative) mode with the Manager GUI enabled:

**DOS**
```cmd
docker run -d --name kong-manager-oss -p 8000:8000 -p 8001:8001 -p 8002:8002 -e "KONG_DATABASE=off" -e "KONG_PROXY_ACCESS_LOG=/dev/stdout" -e "KONG_ADMIN_ACCESS_LOG=/dev/stdout" -e "KONG_PROXY_ERROR_LOG=/dev/stderr" -e "KONG_ADMIN_ERROR_LOG=/dev/stderr" -e "KONG_ADMIN_LISTEN=0.0.0.0:8001, 0.0.0.0:8444 ssl" -e "KONG_ADMIN_GUI_LISTEN=0.0.0.0:8002, 0.0.0.0:8445 ssl" -e "KONG_ADMIN_GUI_URL=http://localhost:8002" kong:latest
```

---

## Verifying the Setup
Once the command runs successfully, you can access your local environment via these URLs:

* 📊 **Kong Manager GUI:** [http://localhost:8002](http://localhost:8002)
* ⚙️ **Kong Admin API:** [http://localhost:8001](http://localhost:8001)
* 🌐 **Kong Proxy Traffic:** [http://localhost:8000](http://localhost:8000)

---

## Learning & Development Resources
For official deep dives, structured learning modules, and step-by-step training paths to advance your Kong development skills, use the official academy resource below:

* 🎓 **Kong Official Academy Course Content:**  
  [Kong Learning Journey - Course Details](https://education.konghq.com/learning-journey-progression/5c07e618-9f78-46a3-9403-5a0d24fab73c/17/32472889/content-details/59106)