Please have the prerequisites below complete prior to the training, so that you can fully participate in the hands-on labs!

# Azure environment

1. Azure Subscription with Owner role assignment

    You need your own Azure Subscription to deploy MLZ and build additional resources such as Virtual Machines and Storage accounts. Any subscription you have an owner role assignment on will work, however there may be some limitations depending on what environment you have or choose to use:

    - AIRS Government subscription is best as it typically provides enough credit for a landing zone and it is in AzureGov just like most of our customers.
    - AIRS Commercial subscription works as well as it typically provides enough credit for a landing zone, however you may not experience some of the limitations our customers run into in AzureGov.
    - MSDN subscription is workable however you may run out of credit fairly quickly because of the Azure Firewall and other more expensive services part of MLZ.

    [Azure Internal Accounts and Subscriptions (AIRS)](https://microsoft.sharepoint.com/teams/TechWebFed/User%20Guides/FedAIRS%20Guide/Azure%20Internal%20Accounts%20-%20Generic%20Instructions.pdf)

2. Azure Active Directory Tenant

    While you can deploy MLZ to a subscription attached to the Microsoft Azure AD tenant, you will only have reader access to the tenant. Some of the features we will explore, especially as part of the identity and security sessions, require Global Administrator permissions on the tenant. See the "Azure Government Custom Tenants" section on page 13 of the [AIRS Document](https://microsoft.sharepoint.com/teams/TechWebFed/User%20Guides/FedAIRS%20Guide/Azure%20Internal%20Accounts%20-%20Generic%20Instructions.pdf) to get your own Azure AD tenant.

# Coding environment

We will make heavy use of Infrastructure as Code during the hands-on lab and deploy ARM & Bicep templates and run PowerShell scripts. Please have the tools below installed on your local machine so as to make it as easy as possible to do so.

1. [Visual Studio Code](https://code.visualstudio.com/download)
2. [PowerShell Core](https://github.com/powershell/powershell#get-powershell)
3. Azure PowerShell: `Install-Module AZ`
4. Visual Studio Code Extensions:
    - PowerShell
    - Azure Resource Manager Tools
5. [Git client](https://git-scm.com/downloads)