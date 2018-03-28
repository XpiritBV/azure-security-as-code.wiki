# Resource Group Module #

## Introduction ##
The resource group module allows you to download the RBAC security of a Resource group in a YAML file and applying the RBAC security, defined in the YAML file back to Azure.

This enables you to manage a large number of resource groups

## Getting started with the Module ##

To get started using the module, import the module or reference the powershell script

```powershell
install-module Asac-Resourcegroups
or
. ./ResourceGroup-Module.ps1
```

## Methods ##

| Method | Description |
| ------ | ----------- |
| Get-Asac-AllResourceGroups | Generates YML files for all resource groups in your subscription |
| Get-Asac-ResourceGroup | Generates a YML file for the assigned resource group |
| Process-Asac-ResourceGroup | Applies the YML file of the chose resource group |

## YAML Description ##

```yaml
resourcegroup: rgpexample
rbac:
- userPrincipal: user@domain.com
  principalId: c6612889-c35b-4055-b256-2df990a09739
  role: Reader
- userPrincipal: groupname
  principalId: ee13164d-d262-412d-a8a3-66dd9c2b9e79
  role: Reader
- userPrincipal: SPNname
  principalId: ee13164d-d262-412d-a8a3-66dd9c2b9e79
  role: Contributor
```

When the YML is donwloaded, it downloads name and principalID. When creating new role assignments, add a name or principaID. When principalID is filled in, this will be used, otherwise the name is used to find the associated principalID.

When you remove a userprincipal from the YML file, it will also be removed from the RBAC of the resource group.

## Known Issues ##

## Examples ##

```powershell
Get-Asac-AllResourceGroups -outputpath ./subscriptionname/
```

This will generate a structure like
* subscriptionname
    * rg
        * rg.rgpexample.yml
        * rg.rgpexample2.yml

```powershell
Get-Asac-ResourceGroup -resourcegroupname rgpexample -outputpath ./subscriptionname
```

```powershell
Process-Asac-ResourceGroup -resourcegroupname rgpexample -basepath ./subscriptionname
```

This will look for the folder structure and find the file rg/rg.rgpexample.yml
