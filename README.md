# Mastering-GCP
This repository covers the all important stuff that i should know as an ai engineer.
# What Does "Instance" Mean in Cloud Computing?

## Beginner-Friendly Explanation

### 🔹 What is an Instance?

An **instance** is simply **a computer running in the cloud**.

Think of it like this:

| Your Laptop | Cloud Instance |
|------------|---------------|
| Physical computer | Virtual computer |
| Uses your electricity | Uses Google’s data center |
| In your room | In the cloud |
| You control it | You control it |

👉 **An instance = one virtual computer on the cloud**

---

## 🔹 What is a VM Instance?

**VM** stands for **Virtual Machine**.

A **VM instance** means:
- A virtual computer
- Running on cloud servers
- That you can start, stop, and configure

You can:
- Install software
- Run applications
- Host websites
- Run backend APIs

---

## 🔹 What is an e2-micro VM Instance?

Let’s break it down:

### 1️⃣ e2
- Machine family
- Designed to be low-cost

### 2️⃣ micro
- Very small machine size
- Low CPU and RAM
- Suitable for learning and testing

### 3️⃣ VM instance
- The actual virtual computer

👉 **e2-micro VM instance = a small, low-cost virtual computer**

---

## 🔹 Explanation of the Free Tier Text

### ✅ 1 non-preemptible e2-micro VM instance per month
- You get one small virtual computer for free
- **Non-preemptible** means Google will not suddenly stop it

---

### ✅ US Regions (Oregon, Iowa, South Carolina)
- Your instance must be created in these regions
- Creating it elsewhere may cause charges

---

### ✅ 30 GB-months Standard Persistent Disk
- 30 GB of storage included
- Like a hard disk attached to the VM
- Stores OS, files, and applications

---

### ✅ 1 GB Outbound Data Transfer per Month
- You can send 1 GB of data from your VM to the internet for free
- Example: website traffic or API responses
- Beyond this limit, charges apply

---

### ✅ Instance Limit Is Based on Time, Not Count
- Free usage is based on total running hours per month
- You get about **720 hours per month**

#### Examples:
- 1 instance running 24/7 → Free
- 2 instances running 12 hours/day → Free
- 3 instances running all month → Charged

---

### ❌ GPUs and TPUs Not Included
- Adding GPUs or TPUs is **always charged**
- Not covered under the Free Tier

---

## 🔹 One-Line Summary

> An **instance** is a virtual computer in the cloud that you can use like a real computer, and Google provides one small instance for free every month for learning and testing.

