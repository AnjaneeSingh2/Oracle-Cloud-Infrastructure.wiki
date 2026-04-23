## Why is CPU Performance Monitoring & Alerting Needed ?

**1. Prevent Application Performance Degradation**
When CPU usage is consistently high:
* Applications respond slowly
* APIs time out
* User experience degrades

CPU monitoring helps detect:
* Continuous high CPU consumption
* Sudden spikes caused by traffic surges or faulty code

✅ Alerting ensures teams take action **before performance degrades further.**

**2. Early Detection of Abnormal Behavior**

Unexpected CPU spikes may indicate:
* Misconfigured applications
* Infinite loops or runaway processes
* Sudden traffic bursts
* Background jobs or cron tasks gone wrong

By setting alarms in OCI Monitoring:
* You get notified instantly
* Issues are resolved quickly, limiting impact

✅ Reduces downtime and operational risk.

**3. Avoid Instance Overload & Crashes**

While CPU exhaustion may not always crash an instance directly, it can:
* Block critical processes
* Cause service starvation
* Lead to cascading failures in dependent systems

CPU alerts allow:
* Restarting services
* Traffic throttling
* Scaling resources

✅ Prevents system instability.

_``CPU performance monitoring and alerting in OCI is needed to proactively prevent performance issues, detect anomalies, support scaling decisions, optimize costs, and ensure application reliability.
``_

## Steps to create performance monitoring and CPU alerts
Step 1- Navigate to the burger menu, select the Compute option, then click on Instances. After that, select the available instance
<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/3a574081-a9ea-40bc-9c66-0432f185bdd8" />

Step 2- Inside the instance go to monitoring tab
<img width="958" height="473" alt="image" src="https://github.com/user-attachments/assets/c8c507df-f3ed-453f-a5a6-f3f7bd7311f2" />

Step 3- Under the Monitoring tab, click on the three dots in the CPU Utilization section and select the option to create an alarm on this query.
<img width="913" height="479" alt="image" src="https://github.com/user-attachments/assets/bab2517a-8623-4dbf-a993-c4a03e02e39f" />

Step 4- While creating the alarm in OCI, enter the alarm name, add a brief summary, and verify the metric description to ensure it matches the selected CPU utilization metric.

<img width="953" height="484" alt="image" src="https://github.com/user-attachments/assets/179883c6-0bfc-40dd-8379-135053528a42" />
<img width="890" height="277" alt="image" src="https://github.com/user-attachments/assets/eab63d23-671c-44cf-99d0-958530c49c14" />
<img width="956" height="475" alt="image" src="https://github.com/user-attachments/assets/d7db9e47-b7e9-41f2-b7ca-076e0805c053" />

Step 5- Select the appropriate notification topic to specify who should receive the alert when the alarm is triggered. Once selected, click Save Alarm to finalize and create the alarm.

<img width="943" height="344" alt="image" src="https://github.com/user-attachments/assets/58abef05-fa57-47aa-b61f-f36fc8c09bd7" />
<img width="956" height="482" alt="image" src="https://github.com/user-attachments/assets/4c7b8225-347d-41d7-97ba-894092fa57a1" />
<img width="959" height="446" alt="image" src="https://github.com/user-attachments/assets/63acfeea-568a-4722-8f6d-7f46f65fc7a0" />
<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/870a9224-8fca-48e8-b9a9-26bb87bc7d89" />
<img width="957" height="467" alt="image" src="https://github.com/user-attachments/assets/d38bcdc6-580b-468e-8ece-6d7091f997a1" />
