# VMNetworkAdapter

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Id** | Key | String | Unique string for identifying the resource instance. | |
| **Name** | Required | String | Name of the network adapter as it appears either in the management OS or attached to a VM. | |
| **SwitchName** | Required | String | Virtual Switch name to connect to. | |
| **VMName** | Required | String | Name of the VM to attach to. If you want to attach new VM Network adapter to the management OS, set this property to 'ManagementOS'. | |
| **MacAddress** | Write | String | Use this to specify a Static MAC Address. If this parameter is not specified, dynamic MAC Address will be set. | |
| **NetworkSetting** | Write | NetworkSettings | Network Settings of the network adapter. If this parameter is not supplied, DHCP will be used. | |
| **VlanId** | Write | String | Use this to specify a Vlan id on the Network Adapter. | |
| **Ensure** | Write | String | Ensures that the VM Network Adapter is Present or Absent. The default value is `Present`. | `Present`, `Absent` |
| **DynamicMacAddress** | Read | Boolean | Returns `$true` if the network adapter uses a dynamic MAC address. | |

### NetworkSettings

#### Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **IpAddress** | Write | String | IpAddress to give the network adapter. Only used if not Dhcp. Required if not Dhcp. | |
| **Subnet** | Write | String | Subnet to give the network adapter. Only used if not Dhcp. Required if not Dhcp. | |
| **DefaultGateway** | Write | String | DefaultGateway to give the network adapter. Only used if not Dhcp. | |
| **DnsServer** | Write | String | DNS server to give the network adapter. Only used if not Dhcp. | |

## Description

Manages VM network adapters attached to a Hyper-V virtual machine or the
management OS.

## Requirements

* The Hyper-V Role has to be installed on the machine.
* The Hyper-V PowerShell module has to be installed on the machine.


