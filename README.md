# Azure Cost Governance & Budget Alert Automation (Logic Apps)
Overview

This project demonstrates how I implemented cloud cost governance in Azure by scoping resources into a dedicated resource group, enforcing a monthly budget, and automating email alerts using Azure Monitor, Action Groups, and Logic Apps.

The goal was to prevent surprise cloud bills and reduce manual cost monitoring.

Architecture

# Azure Budget (Resource Group)
→ Budget Threshold Alert
→ Action Group
→ Logic App (HTTP Trigger)
→ Email Notification

# Tools Used

Azure Resource Groups & Tags

Azure Cost Management + Budgets

Azure Monitor (Alerts & Action Groups)

Azure Logic Apps (automation)

Log Analytics / Microsoft Sentinel (validation)

# What I Built

Created a dedicated resource group to track cost by workload

Applied tags (Owner, Environment, CostCenter) for accountability

Configured a monthly budget with multiple thresholds

Built a Logic App that sends an email each time a spending threshold is reached

Connected the budget alert to the Logic App using an Action Group webhook

Validated alert delivery through Logic App run history and email notifications

Key Learnings

Azure budgets provide soft limits and visibility, not hard stops

Action Groups convert alerts into automated workflows

Logic Apps remove manual monitoring by triggering notifications automatically

Effective cost governance requires organization + alerting + automation


# Screenshot
creating security groups base on location
<img width="960" height="540" alt="creating reouces group" src="https://github.com/user-attachments/assets/33626c83-c8f0-4d16-a648-48b85b30ef89" />

creating budget rules for Governance department
<img width="960" height="540" alt="creating a budget for Governance resource group" src="https://github.com/user-attachments/assets/7a61972b-4eaf-42c4-8c67-3db30ab30743" />


<img width="960" height="540" alt="Screenshot 2025-12-26 041223" src="https://github.com/user-attachments/assets/1a199dfc-c850-43db-981e-e3ef918e52bb" />

<img width="960" height="540" alt="Screenshot 2025-12-26 040705" src="https://github.com/user-attachments/assets/74ed5f1d-76c9-4217-aa1e-a45b3171c735" />

<img width="960" height="540" alt="Screenshot 2025-12-26 040158" src="https://github.com/user-attachments/assets/04e42842-3324-482e-82ab-b9e6c301d171" />

<img width="960" height="540" alt="Screenshot 2025-12-26 013831" src="https://github.com/user-attachments/assets/037e5db7-84aa-4ea0-8081-8aeca6eaf2be" />

<img width="960" height="540" alt="onboarding a new device and setting up security controls and system hardening" src="https://github.com/user-attachments/assets/b3871734-76a5-47d8-9d17-8613bf2e0b8c" />
<img width="960" height="540" alt="implementing device hardening" src="https://github.com/user-attachments/assets/5dbc4188-5a19-4515-bcfd-808c0e1cd7d1" />

<img width="960" height="540" alt="creating reouces group" src="https://github.com/user-attachments/assets/6a002274-1a3d-479f-bfaa-d01e92df6f9f" />

created automated task to send alerts to stakeholders when cost reaches a certain threshold
<img width="960" height="540" alt="creating a montly task" src="https://github.com/user-attachments/assets/636e6310-8b1e-4a28-a9ce-aa32edf3c527" />

<img width="960" height="540" alt="creating a budget for Governance resource group" src="https://github.com/user-attachments/assets/8b064830-7ca1-406d-8252-9a65c5db3631" />

<img width="960" height="540" alt="cost analysis" src="https://github.com/user-attachments/assets/a4d52530-ca9e-49ac-a013-e18b60fd424f" />
































# Interview Talking Point

“I implemented Azure cost governance by scoping resources into a resource group, applying a monthly budget, and automating threshold-based email alerts using Action Groups and Logic Apps to prevent unexpected cloud spending.”

Real-World Scenario & Interview Story

While building hands-on Azure security labs, I realized that many cloud environments don’t fail due to attacks, but due to lack of cost visibility and governance. In real organizations, unexpected cloud spend often becomes a security and operational risk.

To address this, I designed this lab to simulate an enterprise scenario where cloud costs must be monitored proactively without manual checks. I scoped all resources into a single resource group, enforced tagging standards for accountability, and configured a monthly budget with multiple alert thresholds.

Instead of relying on portal checks, I automated the response using Action Groups and a Logic App. Each time a spending threshold was reached, the Logic App was triggered via webhook and immediately sent an email notification. I validated the automation by reviewing Logic App run history and confirming alert delivery.

This project demonstrates how cloud security, operations, and financial governance intersect, and how automation can reduce risk, improve visibility, and support scalable cloud environments.

Author

Emmanuel Embabato
LinkedIn: https://linkedin.com/in/emmanuel-embabato

GitHub: https://github.com/emmanuelemababto/emmanuelembabato
