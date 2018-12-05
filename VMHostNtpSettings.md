# VMHostNtpSettings

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Server** | Key | string | Name of the Server we are trying to connect to. The Server can be a vCenter or ESXi. ||
| **Name** | Key | string | Name of the VMHost to configure. ||
| **Credential** | Mandatory | PSCredential | Credentials needed for connection to the specified Server. ||
| **NtpServer** | Optional | string[] | List of domain name or IP address of the desired NTP Servers. ||
| **NtpServicePolicy** | Optional | ServicePolicy | Desired Policy of the VMHost 'ntpd' service activation. |Unset, On, Off, Automatic|

## Description

The resource is used to configure NTP Server property and the Service Policy of the 'ntpd' Service.