# AdfsFarmNode

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **FederationServiceName** | Key | String | Specifies the DNS name of the federation service. ||
| **CertificateThumbprint** | Write | String | Specifies the value of the certificate thumbprint of the certificate that should be used in the SSL binding of the Default Web Site in IIS. This value should match the thumbprint of a valid certificate in the Local Computer certificate store. ||
| **Credential** | Required | PSCredential | Specifies a PSCredential object that must have domain administrator privileges. ||
| **GroupServiceAccountIdentifier** | Write | String | Specifies the Group Managed Service Account under which the Active Directory Federation Services (AD FS) service runs. ||
| **OverwriteConfiguration** | Write | Boolean | This parameter must be used to remove an existing AD FS configuration database and overwrite it with a new database. ||
| **PrimaryComputerName** | Write | String | Specifies the name of the primary in a farm. The cmdlet adds the computer to the farm that has the primary that you specify. ||
| **PrimaryComputerPort** | Write | Sint32 | Specifies the primary computer port. The computer uses the HTTP port that you specify to connect with the primary computer in order to synchronize configuration settings. Specify a value of 80 for this parameter, or specify an alternate value if the HTTP port on the primary computer is not 80. If this parameter is not specified, a default port value of 80 is assumed. ||
| **ServiceAccountCredential** | Write | PSCredential | Specifies the Active Directory account under which the AD FS service runs. All nodes in the farm must use the same service account. ||
| **SQLConnectionString** | Write | String | Specifies the SQL Server database that will store the AD FS configuration settings. If not specified, AD FS uses Windows Internal Database to store configuration settings. ||
| **Ensure** | Write | String | Specifies whether the ADFS Farm Node should be present or absent. Default value is 'Present'. |Present, Absent|

## Description

The AdfsFarmNode DSC resource manages an additional node in a pre-existing Active Directory Federation Service
 server farm.

## Requirements

- The `SQLConnectionString` parameter should be the same as was specified for the ADFS Farm.
- The `ServiceAccountCredential` or `GroupServiceAccountIdentifier` should be the same as was specified for the
ADFS farm.

## Examples

### Example 1

This configuration will ...

```powershell
Configuration AdfsFarmNode_ServiceAccount_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $ServiceAccountCredential,

        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $DomainAdminCredential
    )

    Import-DscResource -ModuleName AdfsDsc

    Node localhost
    {
        WindowsFeature InstallAdfs
        {
            Name   = 'ADFS-Federation'
        }

        AdfsFarmNode ADFS02
        {
            FederationServiceName    = 'sts.contoso.com'
            CertificateThumbprint    = '933D8ACDD49CEF529EB159504C4095575E3496BB'
            ServiceAccountCredential = $ServiceAccountCredential
            Credential               = $DomainAdminCredential
            PrimaryComputerName      = 'ADFS01'
        }
    }
}
```

### Example 2

This configuration will ...

```powershell
Configuration AdfsFarmNode_gMSA_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $DomainAdminCredential
    )

    Import-DscResource -ModuleName AdfsDsc

    Node localhost
    {
        WindowsFeature InstallAdfs
        {
            Name = 'ADFS-Federation'
        }

        AdfsFarmNode ADFS02
        {
            FederationServiceName         = 'sts.contoso.com'
            CertificateThumbprint         = '933D8ACDD49CEF529EB159504C4095575E3496BB'
            GroupServiceAccountIdentifier = 'contoso\adfs-gmsa$'
            Credential                    = $DomainAdminCredential
            PrimaryComputerName           = 'ADFS01'
        }
    }
}
```

### Example 3

This configuration will ...

```powershell
Configuration AdfsFarmNode_gMSA-SQL_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $DomainAdminCredential
    )

    Import-DscResource -ModuleName AdfsDsc

    Node localhost
    {
        WindowsFeature InstallAdfs
        {
            Name = 'ADFS-Federation'
        }

        AdfsFarmNode ADFS02
        {
            FederationServiceName         = 'sts.contoso.com'
            CertificateThumbprint         = '933D8ACDD49CEF529EB159504C4095575E3496BB'
            GroupServiceAccountIdentifier = 'contoso\adfs-gmsa$'
            SQLConnectionString           = 'Data Source=SQL01;Integrated Security=True'
            Credential                    = $DomainAdminCredential
            PrimaryComputerName           = 'ADFS01'
        }
    }
}
```

