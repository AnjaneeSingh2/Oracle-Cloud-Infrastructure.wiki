## 💰 How to Create a Budget in Oracle Cloud Infrastructure (OCI)

This guide provides a step-by-step walkthrough for setting up Budgets and Cost Alerts in Oracle Cloud Infrastructure (OCI) to monitor cloud spending and avoid unexpected charges.

### 📌 Prerequisites

Before you begin, ensure you have the required IAM permissions in your tenancy:

* 🔑 `usage-budgets` inspect/read/use permissions (e.g., `allow group BillingAdmins to manage usage-budgets in tenancy`).

## 🚀 Step-by-Step Guide

Step 1- Open the Navigation Menu (☰) in the top-left corner and scroll down to Billing & Cost Management 💳.
Click on Budgets 📊.

<img width="959" height="455" alt="image" src="https://github.com/user-attachments/assets/ea8e7519-7558-4299-aeeb-a5a9a3b61e00" />

Step 2- Select the Compartment where you want to create or apply the budget.
Click the blue Create Budget button ➕.

<img width="959" height="498" alt="image" src="https://github.com/user-attachments/assets/4d1629e9-4a7b-4e47-85de-eb7168303e73" />

Step 3- Configure Budget Details

* 📝 **Name**: Provide a clear name (e.g., prod-monthly-budget).
* 📄 **Description**: (Optional) Describe the purpose or owner of this budget.
* 🎯 **Target Type**: Choose **Compartment **or **Cost Tracking Tag**.
* 📁 **Target Compartment**: Select the specific compartment to monitor.
* 🔄 **Processing Period**: Choose **Monthly** (resets on the 1st of each month).
* 💵 **Monthly Budget Amount**: Enter your spending limit in your local currency (e.g., 100).

<img width="959" height="377" alt="image" src="https://github.com/user-attachments/assets/74b693b5-0141-4c05-bcdf-d7d8b46c6f93" />
<img width="942" height="234" alt="image" src="https://github.com/user-attachments/assets/740ebf1e-ece1-4432-92b1-da64f95f38b2" />

Step 4- Set threshold rules to notify your team before you exceed your budget limit:

* ⚠️ **Threshold Type**: Select **Percentage of budget** or **Absolute amount**.

* 📈 **Metric**:
   * **Actual Spend**: Triggers when spending reaches the threshold.
   * **Forecast Spend**: Triggers when projected spending is predicted to reach the threshold.

* 📊 **Threshold Percentage**: Set your preferred triggers (e.g., `80% for warnings`, `100% for critical alerts`).
* 📧 **Email Recipients**: Enter comma-separated email addresses (e.g., `devops-alerts@example.com`).
* 💬 **Email Message**: Custom message included in the alert email.

<img width="941" height="316" alt="image" src="https://github.com/user-attachments/assets/e7a1b4c7-201f-464e-8ddd-97835f487c82" />
<img width="946" height="337" alt="image" src="https://github.com/user-attachments/assets/38368724-eec1-4e47-89a3-16c8ff8f3472" />
<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/64ebaf1a-bdef-4058-b03a-746a0f1604f1" />
<img width="959" height="479" alt="image" src="https://github.com/user-attachments/assets/bdac64a7-525c-4c85-ae1b-34343389fd25" />
<img width="763" height="424" alt="image" src="https://github.com/user-attachments/assets/41af3adc-5f81-43d9-a177-3ce6048fcc68" />

### 💡 Best Practices

* 🔔 **Set Multiple Thresholds**: Configure an early warning alert at **50% or 80% (Forecasted)** and a **critical alert at 100% (Actual)**.
* 🏷️ **Use Cost Tracking Tags**: For multi-project compartments, target budgets by **Tags** rather than compartment boundaries.
* 🤖 **Automate Notifications**: Route notification emails to an **OCI Notification Topic** linked to a Slack/Teams webhook or PagerDuty.
