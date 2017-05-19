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
`Get-HPEServerDisks -Name "CZJ00007T1, bay 8"`

`Get-HPEServerDisks -Enclosure CZJ00007T1 -BayId 8`

`Get-HPEServerDisks -Enclosure CZJ00007T1 -All`

