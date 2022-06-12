# VMHyperV

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | The desired name of the VM. | |
| **VhdPath** | Required | String | The desired VHD associated with the VM. | |
| **SwitchName** | Write | StringArray[] | Virtual switch(es) associated with the VM. Multiple NICs can now be assigned. | |
| **State** | Write | String | State of the VM. | `Running`, `Paused`, `Off` |
| **Path** | Write | String | Folder where the VM data will be stored. | |
| **Generation** | Write | UInt32 | Virtual machine's generation. Generation 2 virtual machines **only** support VHDX files. The default value is `1`. | |
| **StartupMemory** | Write | UInt64 | Startup RAM for the VM. If neither MinimumMemory nor MaximumMemory is specified, dynamic memory will be disabled. | |
| **MinimumMemory** | Write | UInt64 | Minimum RAM for the VM. Setting this property enables dynamic memory, with the exception; If MinimumMemory, MaximumMemory and StartupMemory is equal, dynamic memory will be disabled. | |
| **MaximumMemory** | Write | UInt64 | Maximum RAM for the VM. Setting this property enables dynamic memory, with the exception; If MinimumMemory, MaximumMemory and StartupMemory is equal, dynamic memory will be disabled. | |
| **MACAddress** | Write | StringArray[] | MAC address(es) of the VM NICs. Multiple MAC addresses can now be assigned. | |
| **ProcessorCount** | Write | UInt32 | Processor count for the VM. | |
| **WaitForIP** | Write | Boolean | If specified, waits for the VM to get valid IP address. | |
| **RestartIfNeeded** | Write | Boolean | If specified, will shutdown and restart the VM as needed for property changes. | |
| **Ensure** | Write | String | Specifies if the VM should be Present (created) or Absent (removed). The default value is `Present`. | `Present`, `Absent` |
| **Notes** | Write | String | Notes about the VM. | |
| **SecureBoot** | Write | Boolean | Specifies if Secure Boot should be enabled for Generation 2 virtual machines. **Only supports generation 2 virtual machines**. Default value is `$true`. | |
| **EnableGuestService** | Write | Boolean | Enable Guest Service Interface for the VM. The default value is `$false`. | |
| **AutomaticCheckpointsEnabled** | Write | Boolean | Enable AutomaticCheckpoints for the VM. | |
| **ID** | Read | String | Returns the unique ID for the VM. | |
| **Status** | Read | String | Returns the current status of the VM. | |
| **CPUUsage** | Read | UInt32 | Returns the current CPU usage of the VM. | |
| **MemoryAssigned** | Read | UInt64 | Returns the current memory assigned to the VM. | |
| **Uptime** | Read | String | Returns the uptime of the VM. | |
| **CreationTime** | Read | DateTime | Returns the creation time of the VM. | |
| **HasDynamicMemory** | Read | Boolean | Returns `$true` if the VM has dynamic memory enabled. | |
| **NetworkAdapters** | Read | StringArray[] | Returns the IP addresses of the virtual machine's network adapters. | |

## Description

Manages VMs in a Hyper-V host.

The following properties **cannot** be changed after VM creation:

* VhdPath
* Path
* Generation

## Requirements

* The Hyper-V Role has to be installed on the machine.
* The Hyper-V PowerShell module has to be installed on the machine.


