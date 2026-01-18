# Lab 37 — Managed Identities in Practice: VM, Application, Microsoft Graph, and Storage (PowerShell)

## Purpose of This Lab

This lab exists to explain, in plain language and full sentences, how managed identities are used in a realistic Azure scenario that involves:

- A Virtual Machine
- An application running on that Virtual Machine

- Microsoft Entra ID

- Microsoft Graph

- An Azure Storage account

The goal is not to rush to the code.  
The goal is to understand **who is acting**, **as whom**, and **why each command exists**.

When the explanation is clear, the PowerShell commands stop feeling arbitrary and start feeling obvious.

---

## Scenario (Fully Named, Fully Connected)

We are going to build the following story.

There is a company called **Northwind Research**.

Northwind Research runs a Virtual Machine named **DataCollectorVM01**.

On this VM, there is a PowerShell-based application called **InventoryCollector**.

The InventoryCollector application does two things:

1. It calls **Microsoft Graph** to read basic information about the currently signed-in identity.
2. It writes collected data files into an Azure Storage account.

Northwind Research does not allow secrets, passwords, shared keys, or certificates inside VMs.

They require the application to authenticate using **managed identities only**.

---

## Resources Used in This Lab

All resources are placed in the same resource group for clarity.

- Resource Group: `RG-Lab37`

- Virtual Machine: `DataCollectorVM01`

- User-Assigned Managed Identity: `uami-inventory`

- Storage Account: `nwdatastore01`

- Application (logical): `InventoryCollector`

- Subscription: `<your-subscription-id>`

---

## High-Level Design (Plain Language)

Before we write any PowerShell, here is what must be true for this scenario to work:

- The application cannot authenticate by itself.
- The VM must authenticate **on behalf of** an identity.
- That identity must be recognized by Microsoft Entra ID.
- Microsoft Graph must trust the token presented to it.
- Azure Storage must allow the identity to write blob data.

Each of those requirements maps to a specific Azure concept and a specific PowerShell command.

---

## Step 1 — Create the User-Assigned Managed Identity

We start by creating a user-assigned managed identity named `uami-inventory`.

This identity represents **who the application will be**, from Azure’s point of view.

```powershell
New-AzUserAssignedIdentity `
  -ResourceGroupName RG-Lab37 `
  -Name uami-inventory `
  -Location eastus
After this step:

The identity exists as an Azure resource.

A corresponding service principal exists in Microsoft Entra ID.

The identity has an immutable object ID.

The identity has no permissions and is not in use yet.

At this point, we have created an identity, but nothing is using it.

Step 2 — Attach the Identity to the Virtual Machine
Next, we allow the VM DataCollectorVM01 to authenticate as uami-inventory.

This step establishes a trust relationship between the VM and the identity.


Set-AzVM `
  -ResourceGroupName RG-Lab37 `
  -Name DataCollectorVM01 `
  -AssignIdentity `
  -UserAssignedIdentityId "/subscriptions/<subid>/resourceGroups/RG-Lab37/providers/Microsoft.ManagedIdentity/userAssignedIdentities/uami-inventory"
After this step:

Azure allows the VM to request access tokens.

Tokens issued to the VM can represent uami-inventory.

The InventoryCollector application can rely on the VM’s identity context.

The VM can now say, truthfully:
“I am acting as uami-inventory.”

Step 3 — Understand the Application’s Perspective
This is not a PowerShell command, but it is critical to understanding the system.

Inside the VM:

The InventoryCollector application does not know about secrets.

It does not store credentials.

It simply asks the Azure Instance Metadata Service for a token.

Azure handles the authentication process behind the scenes.

The application receives a token that represents:

The identity uami-inventory

Issued by Microsoft Entra ID

Valid for Microsoft Graph or Azure Storage

Step 4 — Retrieve the Identity’s Object ID for RBAC
Azure RBAC does not work with identity names.

It works with object IDs from Microsoft Entra ID.

We retrieve the object ID of uami-inventory.


$identity = Get-AzUserAssignedIdentity `
  -ResourceGroupName RG-Lab37 `
  -Name uami-inventory

$principalId = $identity.PrincipalId
This object ID is what Azure uses internally to evaluate access.

Step 5 — Grant the Identity Access to Azure Storage
The InventoryCollector application needs to write files to blob storage.

We grant the managed identity permission to do that using Azure RBAC.


New-AzRoleAssignment `
  -ObjectId $principalId `
  -RoleDefinitionName "Storage Blob Data Contributor" `
  -Scope "/subscriptions/<subid>/resourceGroups/RG-Lab37/providers/Microsoft.Storage/storageAccounts/nwdatastore01"
After this step:

Azure Storage recognizes uami-inventory.

Blob write operations are permitted.

Authorization is enforced by Azure Resource Manager.

This is the step where access is actually granted.

Step 6 — Microsoft Graph Access (Conceptual)
If the InventoryCollector application calls Microsoft Graph, the flow is similar:

The VM requests a token for Microsoft Graph.

Microsoft Entra ID issues a token representing uami-inventory.

Microsoft Graph validates the token.

Microsoft Graph returns data allowed by the token’s permissions.

The important connection is this:

Microsoft Graph does not know about the VM.
Microsoft Graph only knows about the identity in the token.

Final Mental Model (Plain Talk)
Here is the entire system in one sentence:

The VM hosts the application, the application relies on the VM’s managed identity, Microsoft Entra ID issues tokens for that identity, Microsoft Graph and Azure Storage trust those tokens, and Azure RBAC determines what the identity is allowed to do.

If you understand that sentence, the PowerShell commands line up naturally.

Why This Lab Matters
This lab ties together:

User-assigned managed identities

Virtual Machines

Applications

Microsoft Entra ID

Microsoft Graph

Azure Storage

Azure RBAC

It shows how they cooperate without secrets and without shortcuts.

This is the mental model the exam assumes you have.