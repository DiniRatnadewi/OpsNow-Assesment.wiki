# Onboarding
This section contains some steps that you should take after signing up on OpsNow.

## Step 1. Create an organization
OpsNow facilitates the management of cost data and savings for each organization. Once an organization is established, you can invite members to oversee its data. To get started, input the organization's name on the 'Create an Organization' screen and then click the Continue button.

## Step 2. Connect to Cloud Accounts
After completing an organization creation, you need to connect your cloud account. This step aims to load your data into OpsNow.

Actually, you can skip this step and proceed later from Cloud Account Menu. However, you won't have any data visible in OpsNow if you choose to skip this step. As a suggestion, please connect your account first.

Each cloud account has different way to connect.

### * AWS accounts
AWS has 2 types of accounts, it consists of a Master account and Member account. Master accounts have responsible paying costs within the organization, while member accounts are sub-accounts under the AWS organization.
1. To connect your AWS account, choose between Master Account or Member Account.
2. Log in into the AWS console with the account you wish to connect to OpsNow.
3. Press the “Add an Account” button, you will be connected to your console. When the process of creation in the console is completed, you are allowed to confirm the account information in the list

### * Azure Subscriptions
Before connect an Azure Subscriptions, you should know the type of account you want to connect. OpsNow supports the registration of Web Direct and EA (Enterprise Agreement).
For Web Direct registration, you will require the Tenant name, Tenant ID, Application ID, and Client Secret information. After providing this information, click the 'Get Subscription' button to retrieve subscription details. At this stage, you can select the subscriptions for OpsNow to query.
For EA registration, the information required and the order of entry are nearly identical to Web Direct. However, you will also need the Enrollment Number and Primary Key.
Detailed registration instructions can be found in the Step by Step process.

_**Attention**_
> In OpsNow, you can register Azure subscriptions using a tenant key. If you manage subscriptions for different organizations but use the same tenant key for registration, you might register duplicate tenant keys. However, when attempting to register subscriptions with the same tenant key, previously registered subscriptions will appear in the list but cannot be selected or registered again

### * GPC Projects
To connect your GCP project, you will need the BigQuery table (optional) and key file. If you're unsure how to input this information, click on Step by Step to view a detailed connection guide and follow the instructions provided.

_**Attention**_

> To use cost-related menus, you must register the name of the BigQuery table containing the billing data for the desired project and the project to which the BigQuery table belongs. Once the BigQuery table is entered, you can register additional projects without re-entering the BigQuery table name, and data retrieval will remain functional.

***
