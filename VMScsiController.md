# VMScsiController

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **VMName** | Key | String | Specifies the name of the virtual machine whose SCSI controller is to be manipulated. | |
| **ControllerNumber** | Key | UInt32 | Specifies the number of the SCSI controller to be set. If not specified, it defaults to 0. | `0`, `1`, `2`, `3` |
| **Ensure** | Write | String | Specifies if the SCSI controller should exist or not. If not specified, it defaults to `Present`. | `Present`, `Absent` |
| **RestartIfNeeded** | Write | Boolean | If set to `$true` then shutdowns and restarts are allowed for the VM when needed for property changes. If not specified, it defaults to `$false`. | |

## Description

Manages the SCSI controllers attached to a Hyper-V virtual machine.

When removing a controller, all the disks still connected to the controller
will be detached.

## Requirements

* The Hyper-V Role has to be installed on the machine.
* The Hyper-V PowerShell module has to be installed on the machine.


