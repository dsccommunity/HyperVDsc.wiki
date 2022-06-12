# Vhd

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | The desired VHD file name. | |
| **Path** | Key | String | he desired Path where the VHD will be created. | |
| **ParentPath** | Write | String | Parent VHD file path, for differencing disk. | |
| **MaximumSizeBytes** | Write | UInt64 | Maximum size of VHD to be created. | |
| **Generation** | Write | String | Virtual disk format. The default value is `Vhd`. | `Vhd`, `Vhdx` |
| **Ensure** | Write | String | Specifies if the virtual disk should be present (if not it will be created) or absent (if present it will be removed). Default value is `Present`. | `Present`, `Absent` |
| **ID** | Read | String | Returns the virtual disk identifier. | |
| **Type** | Write | String | The type of virtual disk. The default value is `Dynamic`. | `Dynamic`, `Fixed`, `Differencing` |
| **FileSizeBytes** | Read | UInt64 | Returns the current size of the virtual disk. | |
| **IsAttached** | Read | Boolean | Returns if the virtual disk is attached to a VM. | |

## Description

Manages VHDs in a Hyper-V host.

## Requirements

* The Hyper-V Role has to be installed on the machine.
* The Hyper-V PowerShell module has to be installed on the machine.


