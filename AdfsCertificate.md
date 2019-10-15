# AdfsCertificate

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **CertificateType** | Key | String | Specifies the certificate type (that is, how the Federation Service uses the certificate). |Service-Communications, Token-Decrypting, Token-Signing|
| **Thumbprint** | Required | String | Specifies the thumbprint of the certificate to use. ||

## Description

The AdfsCertificate Dsc resource manages certificate that AD FS uses to sign, decrypt, or secure
communications.

## Examples

### Example 1

This configuration will ...

```powershell
Configuration AdfsCertificate_Config
{
    Import-DscResource -ModuleName AdfsDsc

    Node localhost
    {
        AdfsCertificate Certificates
        {
            CertificateType = 'Token-Signing'
            Thumbprint      = 'cb779e674ae6921682d01d055a4315c786160a7b'
        }
    }
}
```

