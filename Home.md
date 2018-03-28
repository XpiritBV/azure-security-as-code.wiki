![Azure Security as Code](./img/logo.png "Azure Security as Code")
Azure Security as Code is a set of scripts to define your azure security governance as code and avoid manual settings of permissions and avoiding configuration drift.

This library is created in a modular fashion where each module will deliver the functionality for security governance of a specific Azure resource type

## Table of Contents ##
[Getting Started](./GettingStarted.md)  
[Resource Groups](./ResourceGroups.md)  
[Security Groups](./SecurityGroups.md)  
[Azure SQL Servers and Databases](./SQLServer.md)  
[Keyvault](./Keyvault.md)  

# Sponsored by

Our big thanks and gratefulness go out to our sponsors !

|    |   |    |
|---:|---:|---:|
| ![Maersk](./img/maersklogo.png) | ![Tiger Team @ Maersk](./img/tigers.png) | ![Xpirit](./img/xpirit.png) |


### Future Azure resource types on backlog
* Azure Datalake
* Others

If you have preferences on other resource types let us known in the issues.


# Quickstart

### Prerequisites
* install yaml module needed to generate yaml outputs
```powershell
Install-Module powershell-yaml
```

* Login with Azure CLI and select your subscription

```powershell
az login
```
* import powershell script

```powershell
. .\resourcegroups-module.ps1
```

* Run 1 resource group or all

```powershell
Get-Asac-AllResourceGroups
```

