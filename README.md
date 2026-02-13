# Microsoft Entra Users & Groups + Azure RBAC (Scopes & Inheritance)

This repository supports my lab walkthrough on managing identities in Microsoft Entra ID and granting access to Azure resources using Azure RBAC.  
📺 Watch the lab video on YouTube: https://youtu.be/HxdB70a84iI

---

## 🔍 Lab Overview

In this lab, you’ll learn how to:
- Create and configure Microsoft Entra ID users (cloud identities)
- Invite external guest (B2B) users
- Create security groups and manage membership
- Assign Azure RBAC roles at different scopes (Subscription / Resource Group / Resource)
- Understand and validate scope inheritance and effective access

This lab is foundational for Azure administrators preparing for AZ-104 and for anyone implementing least-privilege access in Azure.

---

## 🧪 Lab Scenario

Your organization is setting up a pre-production environment. You are responsible for:
- Onboarding internal lab users (IT Lab Admins)
- Inviting an external guest user (B2B collaboration)
- Organizing identities into a security group
- Granting the group least-privilege access to Azure resources using RBAC scopes and inheritance

---

## 🛠️ Key Tasks

### ✅ Task 1: Create and Configure Users (Entra ID)
- View existing users (User type / Identities columns)
- Create a cloud user (example: `az104-user1`) and populate profile fields (job title, department)
- Invite an external guest user (B2B) with a custom welcome message

### ✅ Task 2: Create Groups and Add Members
- Create a Security group (example: `IT Lab Administrators`)
- Assign yourself as the group owner
- Add the internal user and the guest user as members
- (Optional) Discuss static vs dynamic membership rules (tenant licensing may apply)

### ✅ Task 3: Assign Azure RBAC Roles by Scope
- Create a Resource Group (example: `rg-az104-rbac`)
- Assign a built-in role (Reader / Contributor) to the group at Resource Group scope
- Assign a role at Resource scope (ex: Storage Account scope) to show the difference between RG vs Resource assignments
- Explain role assignment inheritance (parent scope → child scope)

### ✅ Task 4: Validate Access and Inheritance
- Verify role assignments from the Role assignments pane
- Confirm that group membership grants access
- Discuss common access blockers (Policy, Locks, scope mistakes)

---

## 📁 Files (Optional to Add)
- `lab-guide.md`: Full step-by-step instructions
- `scripts/`: Optional CLI/PowerShell examples for automation
- `screenshots/`: Screenshots from the Azure Portal / Entra admin center for reference

---

## 🔗 Learn More
- Microsoft Entra ID Overview: https://learn.microsoft.com/en-us/entra/fundamentals/what-is-entra
- Manage users in Entra ID: https://learn.microsoft.com/en-us/entra/identity/users/users-create-new
- Azure RBAC Overview: https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
- Understand RBAC scopes: https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview

---

## 🧵 Tags
`#Azure` `#MicrosoftEntraID` `#AzureRBAC` `#IdentityManagement` `#AZ104` `#AzureLabs`
