# AdfsRelyingPartyTrust

## Parameters

| Parameter | Properties | Description | Allowed Values |
| --- | --- | --- | --- |
| **Name** | Key - String | Specifies the friendly name of this relying party trust. ||
| **Additional AuthenticationRules** | Write - String | Specifies the additional authorization rules to require additional authentication based on user, device and location attributes after the completion of the first step of authentication. Note: These rules must only be configured after there is at least one authentication provider enabled for additional authentication. ||
| **AdditionalWSFed Endpoint** | Write - String[] | Specifies an array of alternate return addresses for the application. This is typically used when the application wants to indicate to AD FS what the return URL should be on successful token generation. AD FS requires that all acceptable URLs are entered as trusted information by the administrator. ||
| **AutoUpdateEnabled** | Write - Boolean | Indicates whether changes to the federation metadata by the MetadataURL parameter apply automatically to the configuration of the trust relationship. If this parameter has a value of True, partner claims, certificates, and endpoints are updated automatically. ||
| **ClaimAccepted** | Write - String[] | Specifies an array of claims that this relying party accepts. ||
| **ClaimsProviderName** | Write - String[] | Specifies the name of the claim provider. ||
| **Delegation AuthorizationRules** | Write - String | Specifies the delegation authorization rules for issuing claims to this relying party. ||
| **Enabled** | Write - Boolean | Indicates whether the relying party trust is enabled. ||
| **EnableJWT** | Write - Boolean | Indicates whether the JSON Web Token (JWT) format should be used to issue a token on a WS-Federation request. By default, SAML tokens are issued over WS-Federation. ||
| **EncryptClaims** | Write - Boolean | Indicates whether the claims that are sent to the relying party are encrypted. ||
| **EncryptedNameId Required** | Write - Boolean | Indicates whether the relying party requires that the NameID claim be encrypted. ||
| **Encryption Certificate RevocationCheck** | Write - String | Specifies the type of validation that should occur for the encryption certificate it is used for encrypting claims to the relying party. |None, CheckEndCert, CheckEndCertCacheOnly, CheckChain, CheckChainCacheOnly, CheckChainExcludingRoot, CheckChainExcludingRootCacheOnly|
| **Identifier** | Write - String[] | Specifies the unique identifiers for this relying party trust. No other trust can use an identifier from this list. Uniform Resource Identifiers (URIs) are often used as unique identifiers for a relying party trust, but you can use any string of characters. ||
| **Impersonation AuthorizationRules** | Write - String | Specifies the impersonation authorization rules for issuing claims to this relying party. ||
| **Issuance AuthorizationRules** | Write - String | Specifies the issuance authorization rules for issuing claims to this relying party. ||
| **IssuanceTransform Rules** | Write - String | Specifies the issuance transform rules for issuing claims to this relying party. ||
| **MetadataUrl** | Write - String | Specifies a URL at which the federation metadata for this relying party trust is available. ||
| **MonitoringEnabled** | Write - Boolean | Indicates whether periodic monitoring of this relying party federation metadata is enabled. The MetadataUrl parameter specifies the URL of the relying party federation metadata. ||
| **NotBeforeSkew** | Write - Sint32 | Specifies the skew, as in integer, for the time stamp that marks the beginning of the validity period. ||
| **Notes** | Write - String | Specifies notes for this relying party trust. ||
| **ProtocolProfile** | Write - String | Specifies which protocol profiles the relying party supports. |SAML, WsFederation, WsFed-SAML|
| **SamlResponse Signature** | Write - String | Specifies the response signature or signatures that the relying party expects. |AssertionOnly, MessageAndAssertion, MessageOnly|
| **SignatureAlgorithm** | Write - String | Specifies the signature algorithm that the relying party uses for signing and verification. |http://www.w3.org/2000/09/xmldsig#rsa-sha1, http://www.w3.org/2001/04/xmldsig-more#rsa-sha256|
| **SignedSamlRequests Required** | Write - Boolean | Indicates whether the Federation Service requires signed SAML protocol requests from the relying party. If you specify a value of True, the Federation Service rejects unsigned SAML protocol requests. ||
| **SigningCertificate RevocationCheck** | Write - String | Specifies the type of certificate validation that occur when signatures on requests from the relying party are verified. |None, CheckEndCert, CheckEndCertCacheOnly, CheckChain, CheckChainCacheOnly, CheckChainExcludingRoot, CheckChainExcludingRootCacheOnly|
| **TokenLifetime** | Write - Sint32 | Specifies the duration, in minutes, for which the claims that are issued to the relying party are valid. ||
| **WSFedEndpoint** | Write - String | Specifies the WS-Federation Passive URL for this relying party. ||
| **Ensure** | Write - String | Specifies whether to remove or add the relying party trust. |Present, Absent|

## Description

The AdfsRelyingPartyTrust DSC resource manages the relying party trusts of the Federation Service.

## Examples

### Example 1

This configuration will add a relying party trust named Fabrikam for federation using the federation metadata
document published at the specified URL.

```powershell
Configuration AdfsRelyingPartyTrust_Metadata_Config
{

    Import-DscResource -Module AdfsDsc

    Node localhost
    {
        AdfsRelyingPartyTrust OwaInternal
        {
            Name        = 'Fabrikam'
            MetadataURL = 'https://fabrikam.com/federationmetadata/2007-06/federationmetadata.xml'
        }
    }
}
```

### Example 2

This configuration will ...

```powershell
Configuration AdfsRelyingPartyTrust_OWA_Config
{

    Import-DscResource -Module AdfsDsc

    Node localhost
    {
        AdfsRelyingPartyTrust OwaInternal
        {
            Name                       = 'Outlook Web App'
            Enabled                    = $true
            Notes                      = 'This is a trust for https://mail.fabrikam.com/owa'
            WSFedEndpoint              = 'https://mail.fabrikam.com/owa'
            Identifier                 = 'https://mail.fabrikam.com/owa'
            IssuanceTransformRules     = $node.IssuanceTransformRules
            IssuanceAuthorizationRules = $node.IssuanceAuthorizationRules
        }
    }
}

$ConfigurationData = @{
    AllNodes = @(
        @{
            NodeName = 'localhost'
            IssuanceAuthorizationRules = @'
@RuleTemplate = "AllowAllAuthzRule"
 => issue(Type = "http://schemas.microsoft.com/authorization/claims/permit", Value = "true");
'@
            IssuanceTransformRules     = @'
@RuleName = "ActiveDirectoryUserSID"
c:[Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname", Issuer == "AD AUTHORITY"]

=> issue(store = "Active Directory", types = ("http://schemas.microsoft.com/ws/2008/06/identity/claims/primarysid"), query = ";objectSID;{0}", param = c.Value);

@RuleName = "ActiveDirectoryGroupSID"
c:[Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname", Issuer == "AD AUTHORITY"]

=> issue(store = "Active Directory", types = ("http://schemas.microsoft.com/ws/2008/06/identity/claims/groupsid"), query = ";tokenGroups(SID);{0}", param = c.Value);

@RuleName = "ActiveDirectoryUPN"
c:[Type == "http://schemas.microsoft.com/ws/2008/06/identity/claims/windowsaccountname", Issuer == "AD AUTHORITY"]

=> issue(store = "Active Directory", types = ("http://schemas.xmlsoap.org/ws/2005/05/identity/claims/upn"), query = ";userPrincipalName;{0}", param = c.Value);
'@
        }
    )
}
```

