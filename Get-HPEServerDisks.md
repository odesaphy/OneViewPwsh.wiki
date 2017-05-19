## Description
Retrieve disk info on Synergy compute modules (by server name, by enclosure+bay id or for all servers in an enclosure) :
* Id
* Model
* InterfaceType
* MediaType
* SN#
* CapacityGB
* FW
* Health
* State
* Location
* Controller

**Note** : only internal disks within the compute modules

## Syntax

`Get-HPEServerDisks -Name <String> [-ApplianceConnection <Object>] [<CommonParameters>]`

`Get-HPEServerDisks -Enclosure <String> [-BayId <Int32>] [-All] [-ApplianceConnection <Object>] [<CommonParameters>]`

## Examples
```
-------------------------- EXAMPLE 1 --------------------------
PS C:\>Get-HPEServerDisks -Name "CZJ00007T1, bay 8"
```
Get internal disks for server "CZJ00007T1, bay 8"

```
-------------------------- EXAMPLE 2 -------------------------- 
Get-HPEServerDisks -Enclosure CZJ00007T1 -BayId 8
```
Get internal disks for server in bay# 8 in the enclosure CZJ00007T1 
```
-------------------------- EXAMPLE 3 -------------------------- 
Get-HPEServerDisks -Enclosure CZJ00007T1 -All`
```
Get internal disks for all servers in the enclosure CZJ00007T1 
