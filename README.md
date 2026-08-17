# Azure Linux Web Server

## Project Overview

This project demonstrates the deployment and securing of a Linux web server
on Microsoft Azure.

The project was built from scratch to gain practical experience with Azure
networking, virtual machines, network security, Linux administration,
web servers, DNS, and HTTPS.

## Architecture
The infrastructure consists of:

- Azure Resource Group
- Azure Virtual Network
- Subnet
- Network Security Group
- Public IP
- Network Interface
- Ubuntu Linux Virtual Machine
- Nginx Web Server
- DuckDNS hostname
- Let's Encrypt TLS certificate

## Architecture Diagram

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/9113e63f-7948-4136-ad79-0500c41fcb80" />

## Architecture

Internet
    |
Public IP
    |
Network Security Group
    |
Web Subnet
    |
Ubuntu VM
    |
Nginx
    |
HTTPS Website

## Network Configuration

### Virtual Network

- Name: `vnet-cloud-project`
- Address space: `10.0.0.0/16`

### Subnet
- Name: `web-subnet`
- Address range: `10.0.1.0/24`

### Network Security Group

The NSG controls inbound traffic to the web server.

| Priority | Service | Port | Source | Action |
|----------|---------|------|--------|--------|
| 100 | SSH | 22 | My IP | Allow |
| 110 | HTTP | 80 | Any | Allow |
| 120 | HTTPS | 443 | Any | Allow |

SSH access was restricted to my IP address while HTTP and HTTPS
were exposed for the web server.

## Virtual Machine

- OS: Ubuntu Server
- Role: Web server
- Access: SSH
- Web server: Nginx

## Nginx

Nginx was installed on the Ubuntu VM and configured to serve a custom HTML page.

The website was tested locally using:

```bash
curl http://localhost
```

Nginx was also verified to be listening on TCP port 80.

## DNS

A DuckDNS hostname was configured:

`martinsazure.duckdns.org`

The hostname points to the Azure VM's public IP address.

## HTTPS

HTTPS was configured using:

- Certbot
- Let's Encrypt
- Nginx

A TLS certificate was successfully issued for:

`martinsazure.duckdns.org`

HTTP traffic was configured to redirect to HTTPS.

## Testing

The following tests were performed:

- SSH connection to the VM
- Nginx service status
- Local HTTP request using curl
- Port 80 connectivity
- NSG HTTP rule testing
- DNS resolution
- HTTPS connectivity
- TLS certificate validation
- HTTP to HTTPS redirection

## What I Learned

Through this project I gained practical experience with:

- Azure Virtual Networks
- Subnetting
- Private and public IP addresses
- Network Security Groups
- Inbound security rules
- TCP ports
- SSH
- Linux administration
- Nginx
- DNS
- TLS/HTTPS
- Let's Encrypt
- Certbot
- Cloud networking troubleshooting

## Challenges and Troubleshooting

One issue encountered during the project was that the website initially 
could not be accessed through the public IP.

I tested Nginx locally using:

```bash
curl http://localhost
```

This confirmed that Nginx was working.

I then checked that Nginx was listening on:

`0.0.0.0:80`

I also checked the Ubuntu firewall and confirmed that UFW was inactive.

The issue was eventually traced through the Azure networking configuration,
including the NSG and public access path.

I also deliberately removed the HTTP NSG rule and observed that the website
stopped responding, demonstrating how NSGs control inbound traffic.

## Future Improvements

- Add a backend server in a separate subnet
- Implement private communication between application tiers
- Add Azure Storage
- Add Azure Firewall
- Add monitoring and logging
- Implement a load balancer
- Improve security using private endpoints
