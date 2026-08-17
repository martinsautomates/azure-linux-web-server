# Project Screenshots

This document contains screenshots demonstrating the deployment, configuration, security, and testing of the Azure Linux Web Server project.

---

## 1. Resource Group

The Azure Resource Group contains the resources used throughout this project.

**Resource Group:** `rg-cloud-project`

<img width="1919" height="1074" alt="Screenshot 2026-08-17 063115" src="https://github.com/user-attachments/assets/aecfab3c-3547-43a8-acf2-eea8c929cf3a" />

---

## 2. Virtual Network

The project uses an Azure Virtual Network to provide the private network environment for the virtual machine.

**Virtual Network:** `vnet-cloud-project`  
**Address Space:** `10.0.0.0/16`

<img width="1919" height="1079" alt="Screenshot 2026-08-17 063310" src="https://github.com/user-attachments/assets/947b020a-e5f3-4956-9879-d6628d780693" />

---

## 3. Subnet

A subnet was created within the virtual network for the web server.

**Subnet:** `web-subnet`  
**Address Range:** `10.0.1.0/24`

<img width="1917" height="1079" alt="Screenshot 2026-08-17 063344" src="https://github.com/user-attachments/assets/edc14b08-eb83-47c5-8160-f1f3358224f9" />

---

## 4. Network Security Group

A Network Security Group (NSG) was used to control inbound traffic to the web server.

The following inbound rules were configured:

| Priority | Name | Port | Protocol | Source | Action |
|----------|------|------|----------|--------|--------|
| 100 | Allow-SSH | 22 | TCP | My IP | Allow |
| 110 | Allow-HTTP | 80 | TCP | Any | Allow |
| 120 | Allow-HTTPS | 443 | TCP | Any | Allow |

<img width="1919" height="1079" alt="Screenshot 2026-08-17 063419" src="https://github.com/user-attachments/assets/02d78559-a8e5-49a6-88ee-e49f8a04aaec" />

---

## 5. Virtual Machine

An Ubuntu Linux virtual machine was deployed inside the web subnet.

**VM:** `web-server-vm`  
**Operating System:** Ubuntu Linux  
**Role:** Web Server

<img width="1919" height="1079" alt="Screenshot 2026-08-17 063645" src="https://github.com/user-attachments/assets/6b3543c5-d330-461e-8fdf-b00e44795b08" />

---

## 6. SSH Connection

SSH was used to securely connect to the Linux virtual machine for administration and configuration.

```bash
ssh azureuser@<public-ip>
