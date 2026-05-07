## Overview

>_**Extending an instance configuration refers to vertically scaling a virtual machine by increasing its compute resources, such as CPU (OCPUs) and memory, to improve performance and handle higher workloads.**_

> * Vertical scaling is achieved by **changing the instance shape** (for standalone VMs), or
> * By **creating a new instance configuration with higher CPU/memory** and using it to replace existing instances (for instance pools), **because instance configurations themselves are immutable.**

## 📈 Why do we need to extend instance configuration

We extend an instance configuration to:

* Improve performance
* Handle higher workloads
* Support growth and scalability
* Maintain consistency and reliability
* Meet business and operational requirements

> In simple terms:

> **Extending an instance configuration ensures the VM has enough power to do its job efficiently as demands increase.**

### Summary
Before extending an instance configuration, always consider:

* Immutability
* Downtime
* Cost
* Limits
* Application compatibility
* Data persistence

🛡️ Careful planning ensures **a safe, cost-effective, and performance‑optimized scaling process.**

## Steps to Extend Instance configuration

Step 1- First, stop the instance by selecting the Actions option, and clicking Stop.

<img width="956" height="500" alt="image" src="https://github.com/user-attachments/assets/173a8f22-bd59-4a0b-a1f0-84b0a1080ce3" />
<img width="767" height="436" alt="image" src="https://github.com/user-attachments/assets/e0da5d36-8402-431e-8f0e-baae1a227b14" />
<img width="959" height="475" alt="image" src="https://github.com/user-attachments/assets/7677bbc8-5dab-40ae-8392-456fb5f6f95b" />

Step 2- From the Actions menu, click More Options and select Edit.

<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/e2149448-7c21-40e8-aa93-1b529cf88b81" />

Step 3- After editing the instance, we can make needful changes. For Example- We can change the shape, number of OCPUs and the Amount of Memory.

<img width="766" height="427" alt="image" src="https://github.com/user-attachments/assets/d73f783e-23a5-44ab-9064-413f22d7adc8" />
<img width="467" height="263" alt="image" src="https://github.com/user-attachments/assets/f738db66-61f2-45ac-9256-aba290a34f2c" />


