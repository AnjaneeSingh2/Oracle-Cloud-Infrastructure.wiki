## 📌 Overview

Both **Session Persistence** and **IP Hash** are designed to achieve **client-to-backend affinity**—ensuring requests from the same user or source are consistently routed to the same backend server. However, their underlying identification mechanisms, packet inspection depths, and load distribution characteristics differ significantly.

```
                  ┌── 🍪 Session Persistence (Cookie-based Layer 7 affinity)
Client Request ───┼
                  └── 🌐 IP Hash (Client IP Hashing / Layer 4-7 routing)
```

### 🍪 1. What is Session Persistence?

**Session Persistence (also known as Sticky Sessions)** is an application-level load balancing feature that maintains a sticky client-to-server connection mapping across multiple HTTP requests.
It typically relies on a **cookie-based mechanism** where the load balancer inserts or tracks an HTTP cookie to recognize returning clients.

🔄 Request Flow Example

```
                               🌐 CLIENT
                                     │
                         1️⃣ Initial Request (No Cookie)
                                     │
                                     ▼
                        ⚖️ OCI PUBLIC LOAD BALANCER
                                     │
                         2️⃣ Selects Server 1 & Sets Cookie
                                     │
                                     ▼
                           🖥️ BACKEND SERVER 1
                      (Stores Session State Locally)

       ─────────────────────────────────────────────────────────────────

                     3️⃣ Subsequent Requests (Includes Cookie)
                                     │
                                     ▼
                        ⚖️ OCI PUBLIC LOAD BALANCER
                                     │
                         4️⃣ Reads Cookie ➔ Routes to Server 1
                                     │
                                     ▼
                           🖥️ BACKEND SERVER 1
```

### 💡 Real-World Use Case: Stateful Banking Application

Imagine a user logs into an online banking portal where session data is cached in the local memory of the application server:

1. **First Request**: User logs in **➔** Load Balancer forwards request to **Server 1 ➔** Local session state created on **Server 1**.
2. **Without Persistence**: Subsequent request goes to **Server 2 ➔** **Server 2** does not have local session state **➔** User is unexpectedly logged out.
3. **With Persistence**: Subsequent requests carry the persistence cookie **➔** Load Balancer consistently targets **Server 1 ➔** Seamless user session.

## 🌐 2. What is IP Hash?

**IP Hash** is an algorithmic load balancing method where the load balancer takes the incoming client’s IP address, processes it through a mathematical hash function, and maps the resulting value deterministically to a specific backend server.

📐 Mathematical Routing Concept

`Client IP Address` ──▶ `[ Hash Function ]` ──▶ `Target Backend Server`

🔄 Request Flow Example

```
                         📍 Client IP: 10.0.1.22
                                   │
                                   ▼
                       ⚖️ OCI PUBLIC LOAD BALANCER
                                   │
                         🧮 Hash(10.0.1.22)
                                   │
                                   ▼
                         🖥️ BACKEND SERVER 2

Subsequent Requests from 10.0.1.22 ──▶ Always Hash to ──▶ 🖥️ BACKEND SERVER 2
```
🔑 **Key Difference**: IP Hash works strictly using packet header IP attributes—it does not inject, modify, or read HTTP cookies.

### ⚠️ 3. Critical Limitation of IP Hash: The Corporate NAT/Proxy Problem

The biggest operational drawback of IP Hash occurs when multiple distinct users access your cloud application through a single corporate Gateway, Proxy server, or NAT (Network Address Translation) device.

```
 👤 User A ──┐
 👤 User B ──┼──▶ 🛡️ Corporate NAT / Proxy ──▶ 📍 Single IP: 203.0.113.5
 👤 User C ──┤                                          │
 👤 User D ──┘                                          ▼
                                            ⚖️ OCI LOAD BALANCER
                                                        │
                                           🧮 Hash(203.0.113.5)
                                                        │
                                                        ▼
                                             🔥 BACKEND SERVER 1 
                                            (Overloaded Target)
```

### 🚨 What Happens Here?

* The Load Balancer only sees the public source IP of the **NAT Gateway** `(203.0.113.5)`, not the private IPs of individual users.
* All users behind that corporate gateway generate the **exact same hash value**.
* **Result**: Hundreds or thousands of users get funneled onto **Server 1**, creating a massive traffic bottleneck while other backend servers sit idle!

### ⚔️ 4. Head-to-Head Comparison

<img width="653" height="401" alt="image" src="https://github.com/user-attachments/assets/4324b280-1b06-4bb8-8edd-4a846c0283c0" />

### 💡 5. Quick Memory Tricks

```
🍪 Session Persistence ➔ Cookie / Session Based ➔ Follows the Browser User
🌐 IP Hash             ➔ Client IP Based         ➔ Follows the Network Source
```

### 🎙️ **Interview Flashcard: Session Persistence vs. IP Hash**

---

#### ❓ **Question**
> **What is the primary difference between Session Persistence and IP Hash in Load Balancing?**

---

#### 💬 **Recommended Answer**

> "Both mechanisms provide client affinity, but they operate differently:
> 
> * **Session Persistence** is a Layer 7 sticky-session feature that uses **HTTP cookies** to maintain a client-to-server relationship. It tracks individual user sessions regardless of their network location, making it ideal for stateful web applications.
> * **IP Hash** is an algorithmic routing method that computes a hash value directly from the **client's IP address** to select a backend server. It requires no cookies, but its major limitation is **uneven load distribution** when multiple users access the application from behind a shared corporate NAT or proxy gateway."

---

#### 💡 **Key Takeaways for Quick Recall**

| Metric | 🍪 **Session Persistence** | 🌐 **IP Hash** |
| :--- | :--- | :--- |
| **Identifier** | HTTP Cookie (Layer 7) | Client IP Address (Layer 4/7) |
| **NAT/Proxy Impact** | 🟢 Minimal (Tracks individual users) | 🔴 High (Lumps users behind same IP together) |
| **Best Used For** | Stateful web apps (e.g., shopping carts, login sessions) | Stateless apps or non-HTTP workloads |