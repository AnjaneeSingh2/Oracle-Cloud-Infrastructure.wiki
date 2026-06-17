## 🧪 Configuring Network Connectivity for Two-Way Communication

### 🎯 Objective

The aim of this lab is to configure **two-way (bi-directional) network communication** between:
* A **Jump Server (jump-server)** in a Public Subnet
* An **Application Server (app-server)** in a Private Subnet within the same OCI Virtual Cloud Network (VCN)

### 🏗️ Architecture Summary

In a secure cloud setup, sensitive workloads (like applications or databases) are placed inside a **Private Subnet** to prevent direct exposure to the internet.
To safely access these internal systems, a **Jump Server** is deployed in a **Public Subnet**.

### 🔑 Access Flow:
* Connect to Jump Server using its Public IP
* From the Jump Server, connect to the Private Server using its Private IP

This ensures that the private resources remain protected while still accessible for administration.

## 📘 Core Concept: Jump Server
A Jump Server is a **secure, internet-facing VM** that acts as a bridge to access private resources.

✅ Purpose
* Serves as the **only entry point** to internal servers

✅ Functionality
* Users first login to the Jump Server
* Then connect internally to the Application Server

✅ Security Advantage
* Reduces exposure by keeping private systems off the internet
* We need to open security ports (like Port 22 for SSH) for one public instance rather than all your internal servers.

### ✅ Prerequisites
Before proceeding, ensure:
* OCI account is active
* A VCN with:
  * Public Subnet
  * Private Subnet
* Internet Gateway configured
* SSH Key pair available







