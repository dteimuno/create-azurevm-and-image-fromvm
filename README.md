

# Azure VM Deployment and Image Gallery Project

## 📌 Overview

This project demonstrates how to provision a Linux virtual machine (VM) on Microsoft Azure using the Azure CLI, automatically install the Apache web server, open HTTP access, and create a **specialized Shared Image Gallery (SIG)** for distributing the VM image across multiple regions.
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/f5c44354-77ec-42e6-80ed-ab08156faa0d" />

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/eb6429a5-d98f-43a9-8d22-85f55e302b50" />


---

## 🛠 Technologies & Tools

* **Microsoft Azure**
* **Azure CLI**
* **Ubuntu 24.04 LTS**
* **Apache HTTP Server**
* **Azure Shared Image Gallery (SIG)**

---

## 🚀 Steps Implemented

### 1️⃣ Login to Azure

Authenticate to Azure from the CLI.

```bash
az login
```

---

### 2️⃣ Create a Resource Group

Provision a resource group in the `East US 2` region.

```bash
az group create -l eastus2 -n dtmgroup
```

---

### 3️⃣ Set Variables

Define environment variables for reusability.

```bash
vmname="myVM"
username="azureuser"
resourcegroup="dtmgroup"
region="eastus2"
```

---

### 4️⃣ List Available VM Images

View available images for deployment.

```bash
az vm image list --all
# Or filter by region
az vm image list -l $region
```

---

### 5️⃣ Select Image

Set the desired VM image URN.

```bash
image="Canonical:ubuntu-24_04-lts:server:latest"
```

---

### 6️⃣ Create VM with Apache Installation Script

Deploy a VM and execute a **custom-data script** (`script.sh`) to install Apache automatically.

```bash
az vm create \
    --resource-group $resourcegroup \
    --name $vmname \
    --image $image \
    --public-ip-sku Standard \
    --admin-username $username \
    --custom-data ./script.sh
```

---

### 7️⃣ Open Port 80 for HTTP Access

Enable inbound HTTP traffic to the VM.

```bash
az vm open-port \
    --resource-group $resourcegroup \
    --name $vmname \
    --port 80 \
    --priority 100
```

---

### 8️⃣ Create Specialized Image Gallery

Set up a Shared Image Gallery for centralized image management.

```bash
az sig create --resource-group $resourcegroup --gallery-name myGallery
```

---

### 9️⃣ Get VM Instance ID

Retrieve the VM’s instance ID for image creation.

```bash
az vm get-instance-view -g $resourcegroup -n MyVm --query id
```

---

### 🔟 Create Image Definition

Define a **Trusted Launch** Linux image in the SIG.

```bash
az sig image-definition create \
  --resource-group "$resourcegroup" \
  --gallery-name myGallery \
  --gallery-image-definition myImageDefinitionTL2 \
  --publisher myPublisher \
  --offer myOfferTL \
  --sku mySkuTL \
  --os-type Linux \
  --hyper-v-generation V2 \
  --location eastus2 \
  --features SecurityType=TrustedLaunch
```

---

### 1️⃣1️⃣ Create Image Version

Publish the VM image to multiple regions with replication.

```bash
az sig image-version create \
  --resource-group $resourcegroup \
  --gallery-name myGallery \
  --gallery-image-definition myImageDefinition \
  --gallery-image-version 1.0.0 \
  --target-regions "eastus2" "southcentralus=1" "eastus=1=standard_zrs" \
  --replica-count 2 \
  --virtual-machine "/subscriptions/<Subscription ID>/resourceGroups/MyResourceGroup/providers/Microsoft.Compute/virtualMachines/myVM"
```

---

## 📂 File Structure

```
.
├── script.sh        # Apache installation script
└── README.md        # Project documentation
```

---

## 🎯 Outcome

* Successfully deployed an **Ubuntu VM** with Apache installed.
* Opened **HTTP port 80** for web access.
* Created and published a **Trusted Launch image** in an Azure Shared Image Gallery.
* Distributed the image across **multiple Azure regions** with replication.

---

If you want, I can now also create a **README.md file** from this so you can directly include it in your project folder. Would you like me to prepare that?
