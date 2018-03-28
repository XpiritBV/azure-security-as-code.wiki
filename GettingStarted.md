# Getting Started #

The Azure Security as Code (ASAC) modules are built with a combination of Powershell and the Azure CLI. Powershell is merely used to do the orchestration and script logic. All commands fired against Azure are done with the Azure CLI.

We chose this approach because the Azure CLI is both Cross-Platform and highly maintained by Microsoft. The powershell cmdlets are not always up-to-date and this can lead to unexpected problems.

We have built the Powershell in such a way so that it can run on Powershell Core. This enables you to run al scripts on Linux, Mac and Windows. 
For your convenience we also created a Docker Container that has the Azure CLI and Powershell Core installed. 

## Running the scriptson your local PC ##

To run the scripts on your local PC you need to perform the following steps

* install yaml module needed to generate yaml outputs

```powershell
Install-Module powershell-yaml
```

* Login with Azure CLI and select your subscription

```powershell
az login
az account set --subscription <name or id>
```
* import powershell script / install powershell module

```powershell
. .\resourcegroups-module.ps1
```

## Run the scripts in the Docker container ##

To run the scripts in the Docker container pull down the Docker container from Docker Hub 

```
docker pull xpiritbv/powershell-azurecli
```

You can then run the Docker container and map your files using a volume mapping

```
docker run -ti -v ${pwd}:/usr/app xpiritbv/powershell-azurecli

pwsh -c Install-Module powershell-yaml -f
```  

or running on Windows with Native Linux Containers 

```
docker run -ti -v ${pwd}:/usr/app --platform linux xpiritbv/powershell-azurecli

pwsh -c Install-Module powershell-yaml -f
```  

or build the Docker container including the yaml powershell module by using the provided Docker file

```
cd Docker
docker build -t asaccontainer .
```

