## Overview

>_**Extending an instance configuration refers to vertically scaling a virtual machine by increasing its compute resources, such as CPU (OCPUs) and memory, to improve performance and handle higher workloads.**_

> * Vertical scaling is achieved by **changing the instance shape** (for standalone VMs), or
> * By **creating a new instance configuration with higher CPU/memory** and using it to replace existing instances (for instance pools), **because instance configurations themselves are immutable.**

## Why do we need to extend instance configuration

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

Careful planning ensures **a safe, cost-effective, and performance‑optimized scaling process.**

## Steps to Extend Instance configuration

Step 1- First, stop the instance by selecting the Actions option, and clicking Stop.
