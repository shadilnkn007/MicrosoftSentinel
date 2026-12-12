# AZ-500: Security Monitoring, Microsoft Defender for Cloud & Microsoft Sentinel

## Lab Overview

In this lab, you will learn how to automate security workflows using Microsoft Defender for Cloud and Microsoft Sentinel.

You will perform three practical exercises:

1. **Practical 1:** Configure workflow automation in Microsoft Defender for Cloud.
2. **Practical 2:** Connect Azure Activity to Microsoft Sentinel.
3. **Practical 3:** Create an analytics rule to detect Azure resource creation and configure a Sentinel automation rule.

### Learning Objectives

By the end of this lab, you should be able to:

- Configure workflow automation in Microsoft Defender for Cloud.
- Understand the role of Azure Logic Apps in security automation.
- Connect Azure Activity logs to Microsoft Sentinel.
- Understand how Microsoft Sentinel data connectors work.
- Query Azure Activity data using KQL.
- Create a scheduled analytics rule.
- Understand the difference between alerts and incidents.
- Configure automation rules to manage Sentinel incidents.
- Automatically assign incidents, change their status and add tags.

---

# Prerequisites

Before starting, make sure you have:

| Requirement | Details |
|---|---|
| Azure Subscription | Active Azure subscription |
| Permissions | Contributor access to create resources; additional permissions may be needed for Defender and Sentinel configuration |
| Azure Resource Group | One resource group for the lab |
| Email Account | An email account for the Defender for Cloud notification exercise |
| Microsoft Defender for Cloud | Accessible through Azure Portal |
| Microsoft Sentinel | Will be configured during this lab |

### Important permissions

For the practical exercises, you may need:

- Contributor or equivalent permissions to create Azure resources.
- Security Admin or Owner permissions for relevant Defender for Cloud workflow configuration.
- Logic App Contributor permissions to create and modify Logic Apps.
- Owner permission at the subscription scope for the Azure Activity connector's Azure Policy assignment.
- Appropriate Microsoft Sentinel permissions to create analytics and automation rules.

Your instructor or Azure administrator may need to grant additional permissions depending on the subscription configuration.

---

# Resource Naming Convention

Use the following names throughout the lab.

| Resource | Name |
|---|---|
| Resource Group | `rg-az500-sentinel-lab` |
| Logic App | `la-defender-alert-email` |
| Log Analytics Workspace | `law-az500-sentinel` |
| Microsoft Sentinel | Enabled on `law-az500-sentinel` |
| Analytics Rule | `Detect-Azure-Resource-Creation` |
| Automation Rule | `AR-High-Severity-Incident` |

**Region:** Use a region supported by the selected services. Prefer using the same region for the resource group resources and Log Analytics Workspace where practical.

---

# PRACTICAL 1: Configure Workflow Automation in Microsoft Defender for Cloud

## 1.1 Understanding Workflow Automation

Microsoft Defender for Cloud continuously monitors Azure resources and identifies security issues.

For example:

- A security alert is generated.
- A VM has a security recommendation.
- A compliance assessment changes its status.

Normally, an administrator needs to review these events and take appropriate action.

Workflow automation allows us to automate certain actions whenever a selected event occurs.

### How does it work?

We will implement the following scenario:

**Scenario:** Whenever Microsoft Defender for Cloud generates a security alert, automatically send an email notification to the administrator.

The workflow will look like this:

1. Defender for Cloud generates a security alert.
2. Workflow automation identifies the alert.
3. A Logic App is triggered.
4. The Logic App sends an email notification.
5. The administrator receives the notification and investigates the alert.

### What is Azure Logic Apps?

Azure Logic Apps is a cloud-based workflow automation service.

It allows us to connect different services and execute actions without writing traditional application code.

Examples:

- Send an email.
- Send a Teams notification.
- Create a support ticket.
- Trigger an approval workflow.
- Execute an automated response.

In this practical, we will use Logic Apps to send an email.

## 1.2 Create an Azure Logic App

**Step 1: Open Azure Portal**

1. Navigate to https://portal.azure.com.
2. Search for `Logic Apps`.
3. Select Logic Apps.
4. Select Create.

**Step 2: Configure the Logic App**

Choose the following configuration:

| Setting | Value |
|---|---|
| Subscription | Your Azure subscription |
| Resource Group | `rg-az500-sentinel-lab` |
| Logic App Name | `la-defender-alert-email` |
| Region | Select a supported region |
| Plan Type | Consumption |

Select Review + Create and then Create.

Wait for the deployment to complete.

**Step 3: Open Logic App Designer**

1. Open the newly created Logic App.
2. Select Logic App Designer.
3. Choose Blank Logic App.

You will now see the workflow designer.

## 1.3 Configure the Defender for Cloud Trigger

The trigger defines when the workflow should start.

1. Select Add a trigger.
2. Search for `Microsoft Defender for Cloud`.
3. Select the supported trigger:

   `When a Defender for Cloud Alert is created or triggered`

4. Configure the connection if requested.
5. Sign in or authorize the connection as required.

**Important:** Do not select the legacy trigger named `When a response to a Microsoft Defender for Cloud alert is triggered`.

The current alert trigger is the one to use for this exercise.

The trigger allows the Logic App to receive information about a Defender for Cloud security alert.

## 1.4 Add the Email Action

Now we need to configure what happens when an alert is generated.

1. Select New Step.
2. Search for `Office 365 Outlook`.
3. Select `Send an email (V2)`.
4. Sign in using an account that can send emails through this connector.
5. Configure the following:

| Field | Configuration |
|---|---|
| To | Your email address |
| Subject | Defender for Cloud - Security Alert |
| Body | Include security alert information |

For the email body, use dynamic content from the trigger wherever available.

Example email body:

**Microsoft Defender for Cloud Security Alert**

A new security alert has been generated.

Alert Name: [Alert name from dynamic content]

Severity: [Severity from dynamic content]

Description: [Alert description from dynamic content]

Please investigate the alert in Microsoft Defender for Cloud.

6. Select Save.

Your Logic App is now configured.

## 1.5 Configure Workflow Automation in Defender for Cloud

We have created the Logic App, but Defender for Cloud does not yet know when to execute it.

We need to connect the two services.

**Step 1: Open Microsoft Defender for Cloud**

1. Navigate to Azure Portal.
2. Search for Microsoft Defender for Cloud.
3. Open the service.
4. Navigate to Workflow automation.

**Step 2: Create Workflow Automation**

1. Select Add workflow automation.
2. Configure the following:

| Setting | Value |
|---|---|
| Name | `WA-Defender-Security-Alert` |
| Description | Send an email when a security alert is generated |
| Trigger | Security alert created or triggered |
| Action | Select the Logic App created earlier |

You can also configure conditions to restrict the workflow to alerts of a particular severity.

For this exercise, you may choose High severity to avoid unnecessary notifications.

3. Select the Logic App `la-defender-alert-email`.
4. Save the workflow automation.

If your Logic App does not appear in the selection list, check that:
- It is deployed in a supported scope.
- It has the supported Defender for Cloud alert trigger.
- The required permissions are available.
- You have refreshed the workflow automation page.

## 1.6 Test the Workflow

You need a real Defender for Cloud alert that matches the configured trigger conditions.

Use an existing suitable alert in your subscription or a supported test alert scenario.

1. Open Microsoft Defender for Cloud.
2. Navigate to Security alerts.
3. Open an alert that matches your workflow conditions.
4. Check whether the automation is triggered.
5. Open your Logic App.
6. Navigate to Run History.
7. Check whether the workflow executed successfully.
8. Verify whether you received the email.

You can also use the supported manual Trigger logic app option from an alert page to test the Logic App independently.

**Expected Result:**

When an eligible Defender for Cloud alert is generated, the Logic App should execute and send an email notification.

### Important Learning Points

- Defender for Cloud identifies security issues.
- Workflow automation determines which events should trigger a workflow.
- Logic Apps performs the actual automated actions.
- Workflow automation can respond to security alerts, recommendations and regulatory compliance assessment events.
- Logic Apps can be reused for multiple security automation scenarios.

---

# PRACTICAL 2: Connect Azure Activity to Microsoft Sentinel

## 2.1 Understanding Microsoft Sentinel

Microsoft Sentinel is Microsoft's cloud-native SIEM and SOAR solution.

SIEM stands for Security Information and Event Management.

SOAR stands for Security Orchestration, Automation and Response.

Organizations use Sentinel to:

- Collect security logs from different sources.
- Monitor activities across Azure environments.
- Detect suspicious activities.
- Generate security alerts and incidents.
- Investigate security incidents.
- Automate security responses.

### What are Data Connectors?

Microsoft Sentinel uses data connectors to collect information from different services.

Examples:

| Data Source | Information Collected |
|---|---|
| Azure Activity | Subscription-level activities |
| Microsoft Entra ID | Sign-in and audit activities |
| Microsoft Defender for Cloud | Security alerts |
| Azure Firewall | Firewall logs |
| Microsoft Defender for Endpoint | Endpoint security events |

In this practical, we will connect Azure Activity to Microsoft Sentinel.

### What is Azure Activity?

Azure Activity provides information about operations performed on Azure resources.

Examples:

- Creating a virtual machine.
- Deleting a storage account.
- Creating a resource group.
- Updating a network security group.
- Changing resource configurations.
- Modifying role assignments.

These activities are useful for identifying who performed an operation, what operation was performed, and whether it succeeded or failed.

## 2.2 Create a Log Analytics Workspace

Microsoft Sentinel uses a Log Analytics Workspace as its underlying data platform.

**Step 1: Open Azure Portal**

1. Search for Log Analytics Workspaces.
2. Select Create.

**Step 2: Configure the Workspace**

| Setting | Value |
|---|---|
| Subscription | Your Azure subscription |
| Resource Group | `rg-az500-sentinel-lab` |
| Name | `law-az500-sentinel` |
| Region | Select an appropriate region |

3. Select Review + Create.
4. Select Create.

Wait for deployment to complete.

## 2.3 Enable Microsoft Sentinel

1. Search for Microsoft Sentinel in Azure Portal.
2. Open Microsoft Sentinel.
3. Select Create or Add.
4. Select the Log Analytics Workspace:

   `law-az500-sentinel`

5. Select Add.

Microsoft Sentinel is now enabled on the workspace.

**Important:** You do not need to create a separate Sentinel workspace. Sentinel is enabled on an existing Log Analytics Workspace.

## 2.4 Install the Azure Activity Solution

Microsoft Sentinel provides packaged solutions through Content Hub.

These solutions may include:
- Data connectors.
- Analytics rule templates.
- Workbooks.
- Hunting queries.

We need to install the Azure Activity solution.

1. Open Microsoft Sentinel.
2. Navigate to Content Hub.
3. Search for `Azure Activity`.
4. Open the Azure Activity solution.
5. Select Install.
6. Wait for installation to complete.

## 2.5 Configure the Azure Activity Data Connector

Now we need to configure the actual data collection.

1. Open Microsoft Sentinel.
2. Navigate to Configuration → Data connectors.
3. Search for `Azure Activity`.
4. Select the Azure Activity data connector.
5. Open the connector page.

You should see the instructions for connecting Azure Activity.

**Step 1: Launch Azure Policy Assignment Wizard**

Select:

`Launch Azure Policy Assignment Wizard`

This wizard helps configure Azure Activity log collection at the subscription scope.

**Step 2: Configure the Basics Tab**

Configure:

| Setting | Value |
|---|---|
| Scope | Your Azure subscription |
| Resource Group | Leave as appropriate for the subscription-level assignment |

The subscription scope determines which subscription's activity logs are collected.

**Step 3: Configure Parameters**

1. Open the Parameters tab.
2. Find Primary Log Analytics Workspace.
3. Select:

   `law-az500-sentinel`

4. Verify that this is the workspace where Microsoft Sentinel is enabled.

**Step 4: Review and Create**

1. Select Review + Create.
2. Verify the configuration.
3. Select Create.

Wait for the policy assignment to complete.

The Azure Activity connector is now configured.

**Note:** Creating the policy assignment requires suitable permissions at the subscription scope. If the wizard reports insufficient permissions, request the required access from your Azure administrator.

## 2.6 Generate Azure Activity Data

We need to perform some Azure operations so that Sentinel has data to collect.

For this practical, perform the following activities:

1. Create a new storage account inside `rg-az500-sentinel-lab`.
2. Add a tag to the storage account.
3. Update a resource configuration if required.

These operations generate Azure Activity records.

Allow some time for the data to be collected and ingested.

## 2.7 Verify Azure Activity Data in Sentinel

1. Open Microsoft Sentinel.
2. Navigate to Logs.
3. Execute the following KQL query.

**Query 1: View Recent Azure Activities**

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| project TimeGenerated,
          Caller,
          OperationNameValue,
          ActivityStatusValue,
          ResourceGroup,
          ResourceId
| order by TimeGenerated desc
```

This query displays:
- When the activity occurred.
- Who performed the operation.
- Which operation was performed.
- Whether the operation succeeded or failed.
- Which resource group was affected.

**Query 2: View Successful Azure Operations**

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| where ActivityStatusValue =~ "Succeeded"
| project TimeGenerated,
          Caller,
          OperationNameValue,
          ResourceGroup,
          ResourceId
| order by TimeGenerated desc
```

**Query 3: View Failed Azure Operations**

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| where ActivityStatusValue =~ "Failed"
| project TimeGenerated,
          Caller,
          OperationNameValue,
          ResourceGroup,
          ResourceId
| order by TimeGenerated desc
```

### Expected Result

You should be able to see the Azure operations performed in your subscription.

**Important Learning Points**

- Microsoft Sentinel uses Log Analytics Workspace for its data.
- Data connectors collect information from different sources.
- Azure Activity provides subscription-level activity information.
- KQL is used to query the collected data.
- Connecting a data source and creating a detection rule are two separate activities.

---

# PRACTICAL 3: Create an Analytics Rule to Detect Azure Resource Creation

## 3.1 Understanding Analytics Rules

Now that Azure Activity data is available in Sentinel, we need to identify specific activities that might be important from a security perspective.

This is where Analytics Rules are used.

Analytics rules analyze collected data and identify patterns or conditions that might indicate suspicious activities.

For example:

- Repeated failed login attempts.
- Creation of a new administrator account.
- Unexpected resource creation.
- Suspicious network activities.
- Unusual access to cloud resources.

### How do Analytics Rules Work?

1. Data is collected from a data connector.
2. An analytics rule executes a KQL query.
3. The query searches for matching activities.
4. If the configured detection conditions are satisfied, Sentinel generates an alert.
5. An incident can be created from that alert.

### What is the difference between an Alert and an Incident?

| Alert | Incident |
|---|---|
| Represents a detected security event | Represents an investigation case |
| Generated by a detection rule | Can contain one or more related alerts |
| Provides evidence of suspicious activity | Used to investigate and manage the security issue |
| Can be generated without incident creation if configured that way | Used by analysts to track investigation and response |

For this practical, we will create a rule that detects successful Azure resource write operations.

**Scenario:** The security administrator wants to identify when Azure resources are created or modified.

## 3.2 Create the KQL Detection Query

1. Open Microsoft Sentinel.
2. Navigate to Logs.
3. Select the `AzureActivity` table.
4. Execute the following query.

**Query: Detect Successful Azure Resource Write Operations**

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| where OperationNameValue has "write"
| where ActivityStatusValue =~ "Succeeded"
| project TimeGenerated,
          Caller,
          OperationNameValue,
          ResourceGroup,
          ResourceId
| order by TimeGenerated desc
```

### Understanding the Query

| KQL Statement | Purpose |
|---|---|
| `AzureActivity` | Reads Azure Activity records |
| `TimeGenerated > ago(1h)` | Searches the last one hour |
| `OperationNameValue has "write"` | Identifies write operations |
| `ActivityStatusValue =~ "Succeeded"` | Filters successful operations |
| `project` | Selects the columns to display |
| `order by` | Sorts the results |

**Important:** A successful write operation can represent either resource creation or modification. It does not exclusively indicate creation. This is a demonstration detection rule.

For a more focused detection, you can filter for particular resource operations, such as virtual machine creation or storage account creation.

### Optional: Filter by Resource Group

If you want to restrict the query to the lab resource group, use:

```kusto
AzureActivity
| where TimeGenerated > ago(1h)
| where ResourceGroup =~ "rg-az500-sentinel-lab"
| where OperationNameValue has "write"
| where ActivityStatusValue =~ "Succeeded"
| project TimeGenerated,
          Caller,
          OperationNameValue,
          ResourceGroup,
          ResourceId
| order by TimeGenerated desc
```

This makes the demonstration easier because students can focus on activities generated inside the lab resource group.

## 3.3 Create the Scheduled Analytics Rule

Now we will convert the KQL query into an Analytics Rule.

**Step 1: Open Analytics**

1. Open Microsoft Sentinel.
2. Navigate to Analytics.
3. Select Create.
4. Select Scheduled query rule.

**Step 2: Configure General Information**

Use the following settings:

| Setting | Value |
|---|---|
| Name | `Detect-Azure-Resource-Creation` |
| Description | Detect successful Azure resource write operations |
| Severity | High |
| Status | Enabled |

Select Next.

**Step 3: Configure Rule Logic**

Paste the KQL query created earlier.

Configure the scheduling options:

| Setting | Value |
|---|---|
| Run query every | 5 minutes |
| Lookup data from the last | 1 hour |
| Start running | Automatically |

Configure the alert threshold:

- Generate an alert when the number of query results is greater than 0.

For this introductory exercise, use the default event grouping configuration or group all matching events into a single alert.

**Note:** This is a demonstration configuration. A one-hour lookback with a five-minute execution interval can detect the same activity repeatedly. Production rules should use appropriate scheduling, suppression, grouping and filtering to avoid duplicate alerts.

**Step 4: Configure Incident Settings**

Enable incident creation.

This ensures that alerts generated by the rule can be converted into Sentinel incidents.

For this practical, keep the default incident grouping settings.

**Step 5: Configure Automated Response**

For now, leave the automated response section unchanged.

We will configure the automation rule separately in the next section.

**Step 6: Review and Create**

1. Review the configuration.
2. Select Create.

Your analytics rule is now enabled.

## 3.4 Test the Analytics Rule

We need to generate a new Azure resource operation.

1. Open Azure Portal.
2. Navigate to `rg-az500-sentinel-lab`.
3. Create a new storage account or another supported Azure resource.
4. Complete the deployment.
5. Return to Microsoft Sentinel.
6. Open Logs and verify that the Azure Activity event is available.
7. Wait for the scheduled analytics rule to execute.
8. Navigate to Incidents.

You should see an incident generated from the matching alert if the query returns matching records and incident creation is enabled.

**Important:** Analytics rules execute according to their configured schedule. They do not necessarily generate an incident immediately after a resource is created. Data ingestion and scheduled query execution introduce some delay.

### Expected Result

The analytics rule should identify successful Azure write operations and generate an alert and incident.

**Important Learning Points**

- Analytics rules use KQL queries.
- Scheduled analytics rules execute queries periodically.
- Alert severity helps prioritize security events.
- Incident creation is a separate configuration.
- Sentinel incidents provide a central location for investigation and response.

---

# PRACTICAL 4: Create a Sentinel Automation Rule

## 4.1 What is Automation in Microsoft Sentinel?

Microsoft Sentinel is not only used to detect security threats. It also helps security administrators manage the incidents generated by those detections.

Imagine an organization generates 50 security incidents every day.

A security administrator would need to:
- Review every incident.
- Assign it to the appropriate person.
- Update its status.
- Add relevant classification tags.
- Track the investigation.

Doing these activities manually can consume significant time.

Microsoft Sentinel Automation Rules help automate these incident management activities.

### What is an Automation Rule?

An automation rule defines what should happen when a particular incident or alert is created or updated.

For example:

Whenever a High-severity incident is created:

1. Change its status to Active.
2. Assign it to the security administrator.
3. Add a tag called `Priority-Incident`.

These actions can happen automatically without the administrator manually editing the incident.

### Automation Rules vs Playbooks

| Automation Rule | Playbook |
|---|---|
| Native Microsoft Sentinel functionality | Built using Azure Logic Apps |
| Used for incident management | Used for more complex workflows |
| Assign incident owners | Send emails and notifications |
| Change incident status | Integrate with external services |
| Add tags and comments | Execute multi-step workflows |
| Does not require a Logic App for basic actions | Requires a Logic App |

For this exercise, we will use only Automation Rules. We will not create a playbook.

## 4.2 Create an Automation Rule

**Scenario:** Whenever a High-severity incident is created, automatically assign it to the security administrator and mark it as a priority incident.

**Step 1: Open Microsoft Sentinel**

1. Open Microsoft Sentinel.
2. Navigate to Configuration → Automation in the Azure portal experience.

   In the Microsoft Defender portal experience, navigate to Microsoft Sentinel → Configuration → Automation.

3. Select Create.
4. Select Automation rule.

**Step 2: Configure General Details**

Enter:

| Setting | Value |
|---|---|
| Name | `AR-High-Severity-Incident` |
| Description | Automatically manage High-severity incidents |
| Trigger | When incident is created |

The trigger tells Sentinel when to execute the automation rule.

For this practical, we want the rule to execute whenever a new incident is generated.

**Step 3: Configure Conditions**

Add the following condition:

| Condition | Value |
|---|---|
| Incident Severity | High |

This ensures that the automation applies only to High-severity incidents.

Other incidents will not be affected by this rule.

**Step 4: Configure Actions**

Add the following actions.

**Action 1: Change Status**

- Select Change status.
- Choose Active.

This changes the incident status from New to Active.

**Action 2: Assign Owner**

- Select Assign owner.
- Choose the security administrator or your own account if you are performing this lab individually.

This ensures that the incident is assigned to a responsible person.

**Action 3: Add Tag**

- Select Add tag.
- Enter:

  `Priority-Incident`

This helps administrators identify and filter important incidents.

**Step 5: Save the Automation Rule**

1. Review the conditions.
2. Review the actions.
3. Ensure the automation rule is enabled.
4. Save the rule.

Your Sentinel automation rule is now configured.

## 4.3 Test the Automation Rule

We will use the analytics rule created in Practical 3.

**Step 1: Ensure the Analytics Rule Generates High-Severity Incidents**

1. Open Microsoft Sentinel.
2. Navigate to Analytics.
3. Open `Detect-Azure-Resource-Creation`.
4. Ensure the severity is set to High.
5. Ensure incident creation is enabled.
6. Save any changes.

**Step 2: Generate a New Azure Activity Event**

1. Open Azure Portal.
2. Navigate to your lab resource group.
3. Create another Azure resource or perform a successful write operation.
4. Wait for the activity to be ingested.

**Step 3: Verify the Incident**

1. Open Microsoft Sentinel.
2. Navigate to Incidents.
3. Open the newly generated incident.

Verify the following:

| Expected Action | Verification |
|---|---|
| Incident created | A new incident should be visible |
| Status changed | Status should be Active |
| Owner assigned | Security administrator should be assigned |
| Tag added | `Priority-Incident` should be visible |

If the actions are not reflected, verify that the automation rule is enabled, that its trigger and conditions match the incident, and that the assigned user is valid.

### Expected Result

A new High-severity incident should automatically be assigned to the configured administrator, marked Active and tagged as a priority incident.

## 4.4 Important Learning Points

- Automation rules reduce manual incident management work.
- Automation rules can be triggered when incidents are created or updated, or when alerts are created.
- Conditions determine which incidents should be processed.
- Actions define what Sentinel should do.
- Automation rules can manage incidents without requiring Logic Apps.
- Playbooks are useful when more complex automation is required, but they are not necessary for this exercise.

---

# Lab Summary

You have now completed the following exercises:

| Practical | Implementation | Completed |
|---|---|---|
| 1 | Defender for Cloud Workflow Automation | [ ] |
| 2 | Connect Azure Activity to Microsoft Sentinel | [ ] |
| 3 | Create Analytics Rule to Detect Azure Resource Creation | [ ] |
| 4 | Create Sentinel Automation Rule | [ ] |

## Overall Architecture

The following summarizes what you implemented:

```text
             MICROSOFT DEFENDER FOR CLOUD
                          |
                          |
                  Security Alert
                          |
                          v
                  Workflow Automation
                          |
                          v
                     Logic App
                          |
                          v
                   Email Notification


                 AZURE SUBSCRIPTION
                          |
                          |
                    Azure Activity
                          |
                          v
                   Data Connector
                          |
                          v
               LOG ANALYTICS WORKSPACE
                          |
                          v
                 MICROSOFT SENTINEL
                          |
                          v
                  Analytics Rule
                          |
                          v
                       Alert
                          |
                          v
                      Incident
                          |
                          v
                   Automation Rule
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
          Assign       Change       Add Tag
           Owner        Status
```

# Cleanup Instructions

After completing the lab, clean up the resources to avoid unnecessary Azure charges.

### 1. Defender for Cloud

- Open Microsoft Defender for Cloud.
- Navigate to Workflow automation.
- Disable or delete `WA-Defender-Security-Alert` if no longer required.

### 2. Logic App

- Open `la-defender-alert-email`.
- Disable or delete the Logic App if no longer required.
- Review and remove unused connections where appropriate.

### 3. Microsoft Sentinel

- Disable or delete the analytics rule `Detect-Azure-Resource-Creation`.
- Disable or delete the automation rule `AR-High-Severity-Incident`.
- Remove the Azure Activity policy assignment if you no longer require subscription activity logs in this workspace.

### 4. Lab Resources

- Delete the test storage accounts or other resources created during the exercises.
- Delete the Log Analytics Workspace only if it is not being reused for other labs.
- Delete the resource group if it contains only resources created for this exercise.

**Important:** Deleting a Log Analytics Workspace removes its stored log data. Make sure you do not delete a workspace being used by other training exercises.

---

# Additional Learning Resources

1. Microsoft Defender for Cloud – Workflow Automation:
   https://learn.microsoft.com/en-us/azure/defender-for-cloud/workflow-automations

2. Microsoft Sentinel – Onboard to Sentinel:
   https://learn.microsoft.com/en-us/azure/sentinel/quickstart-onboard

3. Microsoft Sentinel – Create Scheduled Analytics Rules:
   https://learn.microsoft.com/en-us/azure/sentinel/detect-threats-custom

4. Microsoft Sentinel – Automation Rules:
   https://learn.microsoft.com/en-us/azure/sentinel/create-manage-use-automation-rules

5. Microsoft Sentinel – Automate Threat Response:
   https://learn.microsoft.com/en-us/azure/sentinel/automate-incident-handling-with-automation-rules

---

**End of Lab**

You have successfully implemented basic security monitoring, threat detection and incident management automation using Microsoft Defender for Cloud and Microsoft Sentinel.
