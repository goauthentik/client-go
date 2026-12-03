# ModelRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**PropertyMappings** | Pointer to **[]string** |  | [optional] 
**PropertyMappingsGroup** | Pointer to **[]string** | Property mappings used for group creation/updating. | [optional] 
**DelegatedSubject** | **string** |  | 
**Credentials** | **map[string]map[string]interface{}** |  | 
**Scopes** | Pointer to **string** |  | [optional] 
**ExcludeUsersServiceAccount** | Pointer to **bool** |  | [optional] 
**FilterGroup** | Pointer to **NullableString** |  | [optional] 
**UserDeleteAction** | Pointer to [**OutgoingSyncDeleteAction**](OutgoingSyncDeleteAction.md) |  | [optional] 
**GroupDeleteAction** | Pointer to [**OutgoingSyncDeleteAction**](OutgoingSyncDeleteAction.md) |  | [optional] 
**DefaultGroupEmailDomain** | **string** |  | 
**SyncPageSize** | Pointer to **int32** | Controls the number of objects synced in a single task | [optional] 
**SyncPageTimeout** | Pointer to **string** | Timeout for synchronization of a single page | [optional] 
**DryRun** | Pointer to **bool** | When enabled, provider will not modify or create objects in the remote system. | [optional] 
**DiscoveryEnabled** | Pointer to **bool** | When enabled, authentik will attempt to discover existing resources in the remote system. | [optional] 
**AuthenticationFlow** | Pointer to **NullableString** | Flow used for authentication when the associated application is accessed by an un-authenticated user. | [optional] 
**AuthorizationFlow** | **string** | Flow used when authorizing this provider. | 
**InvalidationFlow** | **string** | Flow used ending the session from a provider. | 
**BaseDn** | Pointer to **string** | DN under which objects are accessible. | [optional] 
**Certificate** | Pointer to **NullableString** |  | [optional] 
**TlsServerName** | Pointer to **string** |  | [optional] 
**UidStartNumber** | Pointer to **int32** | The start for uidNumbers, this number is added to the user.pk to make sure that the numbers aren&#39;t too low for POSIX users. Default is 2000 to ensure that we don&#39;t collide with local users uidNumber | [optional] 
**GidStartNumber** | Pointer to **int32** | The start for gidNumbers, this number is added to a number generated from the group.pk to make sure that the numbers aren&#39;t too low for POSIX groups. Default is 4000 to ensure that we don&#39;t collide with local groups or users primary groups gidNumber | [optional] 
**SearchMode** | Pointer to [**LDAPAPIAccessMode**](LDAPAPIAccessMode.md) |  | [optional] 
**BindMode** | Pointer to [**LDAPAPIAccessMode**](LDAPAPIAccessMode.md) |  | [optional] 
**MfaSupport** | Pointer to **bool** | When enabled, code-based multi-factor authentication can be used by appending a semicolon and the TOTP code to the password. This should only be enabled if all users that will bind to this provider have a TOTP device configured, as otherwise a password may incorrectly be rejected if it contains a semicolon. | [optional] 
**ClientId** | **string** |  | 
**ClientSecret** | **string** |  | 
**TenantId** | **string** |  | 
**ClientType** | Pointer to [**ClientTypeEnum**](ClientTypeEnum.md) | Confidential clients are capable of maintaining the confidentiality of their credentials. Public clients are incapable | [optional] 
**GrantTypes** | Pointer to [**[]GrantTypeEnum**](GrantTypeEnum.md) |  | [optional] 
**AccessCodeValidity** | Pointer to **string** | Access codes not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**AccessTokenValidity** | Pointer to **string** | Tokens not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**RefreshTokenValidity** | Pointer to **string** | Tokens not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**RefreshTokenThreshold** | Pointer to **string** | When refreshing a token, if the refresh token is valid for less than this duration, it will be renewed. When set to seconds&#x3D;0, token will always be renewed. (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**RefreshTokenRevokeFamilyOnReuse** | Pointer to **bool** | When a refresh token which has already been rotated is used again, revoke all refresh and access tokens issued from the same authorization. Reuse indicates that the token may have been stolen. | [optional] 
**RefreshTokenReuseGracePeriod** | Pointer to **string** | Allow the most recently rotated refresh token to be used again for this duration without revoking its family, for clients which retry or send concurrent refresh requests. Only applies when revoking the family on reuse is enabled. (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**IncludeClaimsInIdToken** | Pointer to **bool** | Include User claims from scopes in the id_token, for applications that don&#39;t access the userinfo endpoint. | [optional] 
**SigningKey** | **string** | Key used to sign the SSF Events. | 
**EncryptionKey** | Pointer to **NullableString** | Key used to encrypt the tokens. When set, tokens will be encrypted and returned as JWEs. | [optional] 
**RedirectUris** | [**[]RedirectURIRequest**](RedirectURIRequest.md) |  | 
**LogoutUri** | Pointer to **string** |  | [optional] 
**LogoutMethod** | Pointer to [**SAMLLogoutMethods**](SAMLLogoutMethods.md) | Method to use for logout. Front-channel iframe loads all logout URLs simultaneously in hidden iframes. Front-channel native uses your active browser tab to send post requests and redirect to providers. Back-channel sends logout requests directly from the server without user interaction (requires POST SLS binding). | [optional] 
**SubMode** | Pointer to [**SubModeEnum**](SubModeEnum.md) | Configure what data should be used as unique User Identifier. For most cases, the default should be fine. | [optional] 
**IssuerMode** | Pointer to [**IssuerModeEnum**](IssuerModeEnum.md) | Configure how the issuer field of the ID Token should be filled. | [optional] 
**JwtFederationSources** | Pointer to **[]string** |  | [optional] 
**JwtFederationProviders** | Pointer to **[]int32** | OAuth2 providers which can exchange their JWTs for a SAML Response of this provider via token exchange. | [optional] 
**InternalHost** | Pointer to **string** |  | [optional] 
**ExternalHost** | **string** |  | 
**InternalHostSslValidation** | Pointer to **bool** | Validate SSL Certificates of upstream servers | [optional] 
**SkipPathRegex** | Pointer to **string** | Regular expressions for which authentication is not required. Each new line is interpreted as a new Regular Expression. | [optional] 
**BasicAuthEnabled** | Pointer to **bool** | Set a custom HTTP-Basic Authentication header based on values from authentik. | [optional] 
**BasicAuthPasswordAttribute** | Pointer to **string** | User/Group Attribute used for the password part of the HTTP-Basic Header. | [optional] 
**BasicAuthUserAttribute** | Pointer to **string** | User/Group Attribute used for the user part of the HTTP-Basic Header. If not set, the user&#39;s Email address is used. | [optional] 
**Mode** | Pointer to [**ProxyMode**](ProxyMode.md) | Enable support for forwardAuth in traefik and nginx auth_request. Exclusive with internal_host. | [optional] 
**InterceptHeaderAuth** | Pointer to **bool** | When enabled, this provider will intercept the authorization header and authenticate requests based on its value. | [optional] 
**CookieDomain** | Pointer to **string** |  | [optional] 
**Settings** | Pointer to **map[string]map[string]interface{}** |  | [optional] 
**AccessGroup** | Pointer to **NullableString** | Only devices in this access group can be accessed through this provider. When left empty, every device the user has access to can be accessed. | [optional] 
**MaximumConnections** | Pointer to **int32** | Maximum concurrent connections to a single device. Can be set to -1 to disable the limit. | [optional] 
**AuthMode** | Pointer to [**SCIMAuthenticationModeEnum**](SCIMAuthenticationModeEnum.md) |  | [optional] 
**ConnectionExpiry** | Pointer to **string** | Determines how long a session lasts. Default of 0 means that the sessions lasts until the browser is closed. (Format: hours&#x3D;-1;minutes&#x3D;-2;seconds&#x3D;-3) | [optional] 
**DeleteTokenOnDisconnect** | Pointer to **bool** | When set to true, connection tokens will be deleted upon disconnect. | [optional] 
**ClientNetworks** | Pointer to **string** | List of CIDRs (comma-separated) that clients can connect from. A more specific CIDR will match before a looser one. Clients connecting from a non-specified CIDR will be dropped. | [optional] 
**SharedSecret** | Pointer to **string** | Shared secret between clients and server to hash packets. | [optional] 
**AcsUrl** | **string** |  | 
**SlsUrl** | Pointer to **string** | Single Logout Service URL where the logout response should be sent. | [optional] 
**Audience** | Pointer to **string** | Value of the audience restriction field of the assertion. When left empty, no audience restriction will be added. | [optional] 
**IssuerOverride** | Pointer to **string** | Also known as EntityID. Providing a value overrides the default issuer generated by authentik. | [optional] 
**AssertionValidNotBefore** | Pointer to **string** | Assertion valid not before current time + this value (Format: hours&#x3D;-1;minutes&#x3D;-2;seconds&#x3D;-3). | [optional] 
**AssertionValidNotOnOrAfter** | Pointer to **string** | Assertion not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**SessionValidNotOnOrAfter** | Pointer to **string** | Session not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**NameIdMapping** | Pointer to **NullableString** | Configure how the NameID value will be created. When left empty, the NameIDPolicy of the incoming request will be considered | [optional] 
**AuthnContextClassRefMapping** | Pointer to **NullableString** | Configure how the AuthnContextClassRef value will be created. When left empty, the AuthnContextClassRef will be set based on which authentication methods the user used to authenticate. | [optional] 
**DigestAlgorithm** | Pointer to [**DigestAlgorithmEnum**](DigestAlgorithmEnum.md) |  | [optional] 
**SignatureAlgorithm** | Pointer to [**SignatureAlgorithmEnum**](SignatureAlgorithmEnum.md) |  | [optional] 
**SigningKp** | Pointer to **NullableString** | Keypair used to sign outgoing Responses going to the Service Provider. | [optional] 
**VerificationKp** | Pointer to **NullableString** | When selected, incoming assertion&#39;s Signatures will be validated against this certificate. To allow unsigned Requests, leave on default. | [optional] 
**EncryptionKp** | Pointer to **NullableString** | When selected, incoming assertions are encrypted by the IdP using the public key of the encryption keypair. The assertion is decrypted by the SP using the the private key. | [optional] 
**EncryptionAlgorithm** | Pointer to [**EncryptionAlgorithmEnum**](EncryptionAlgorithmEnum.md) | Block cipher used to encrypt the assertion. | [optional] 
**SignAssertion** | Pointer to **bool** |  | [optional] 
**SignResponse** | Pointer to **bool** |  | [optional] 
**SignLogoutRequest** | Pointer to **bool** |  | [optional] 
**SignLogoutResponse** | Pointer to **bool** |  | [optional] 
**IgnoreForceAuthn** | Pointer to **bool** | When enabled, the ForceAuthn attribute set by the Service Provider on an AuthnRequest is ignored and an existing session is used. When disabled, ForceAuthn requires the user to re-authenticate. | [optional] 
**SpBinding** | Pointer to [**SAMLBindingsEnum**](SAMLBindingsEnum.md) | This determines how authentik sends the response back to the Service Provider. | [optional] 
**SlsBinding** | Pointer to [**SAMLBindingsEnum**](SAMLBindingsEnum.md) | This determines how authentik sends the logout response back to the Service Provider. | [optional] 
**DefaultRelayState** | Pointer to **string** | Default relay_state value for IDP-initiated logins | [optional] 
**DefaultNameIdPolicy** | Pointer to [**SAMLNameIDPolicyEnum**](SAMLNameIDPolicyEnum.md) |  | [optional] 
**Url** | **string** | Base URL to SCIM requests, usually ends in /v2 | 
**VerifyCertificates** | Pointer to **bool** |  | [optional] 
**Token** | Pointer to **string** | Authentication token | [optional] 
**AuthBasicUser** | Pointer to **string** | Username used for Basic authentication | [optional] 
**AuthBasicPassword** | Pointer to **string** | Password used for Basic authentication | [optional] 
**AuthOauth** | Pointer to **NullableString** | OAuth Source used for authentication | [optional] 
**AuthOauthParams** | Pointer to **map[string]map[string]interface{}** | Additional OAuth parameters, such as grant_type | [optional] 
**CompatibilityMode** | Pointer to [**CompatibilityModeEnum**](CompatibilityModeEnum.md) | Alter authentik behavior for vendor-specific SCIM implementations. | [optional] 
**ServiceProviderConfigCacheTimeout** | Pointer to **string** | Cache duration for ServiceProviderConfig responses. Set minutes&#x3D;0 to disable. | [optional] 
**GroupFilters** | Pointer to **[]string** | Group filters used to define sync-scope for groups. | [optional] 
**OidcAuthProviders** | Pointer to **[]int32** |  | [optional] 
**EventRetention** | Pointer to **string** |  | [optional] 
**PushVerifyCertificates** | Pointer to **bool** |  | [optional] 
**ReplyUrl** | **string** |  | 
**Wtrealm** | **string** |  | 
**SamlVersion** | Pointer to [**WSFedSAMLVersionEnum**](WSFedSAMLVersionEnum.md) | SAML assertion version to issue in the security token. Microsoft Entra ID and classic ADFS-style relying parties typically require SAML 1.1. | [optional] 

## Methods

### NewModelRequest

`func NewModelRequest(name string, delegatedSubject string, credentials map[string]map[string]interface{}, defaultGroupEmailDomain string, authorizationFlow string, invalidationFlow string, clientId string, clientSecret string, tenantId string, signingKey string, redirectUris []RedirectURIRequest, externalHost string, acsUrl string, url string, replyUrl string, wtrealm string, ) *ModelRequest`

NewModelRequest instantiates a new ModelRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewModelRequestWithDefaults

`func NewModelRequestWithDefaults() *ModelRequest`

NewModelRequestWithDefaults instantiates a new ModelRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ModelRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ModelRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ModelRequest) SetName(v string)`

SetName sets Name field to given value.


### GetPropertyMappings

`func (o *ModelRequest) GetPropertyMappings() []string`

GetPropertyMappings returns the PropertyMappings field if non-nil, zero value otherwise.

### GetPropertyMappingsOk

`func (o *ModelRequest) GetPropertyMappingsOk() (*[]string, bool)`

GetPropertyMappingsOk returns a tuple with the PropertyMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPropertyMappings

`func (o *ModelRequest) SetPropertyMappings(v []string)`

SetPropertyMappings sets PropertyMappings field to given value.

### HasPropertyMappings

`func (o *ModelRequest) HasPropertyMappings() bool`

HasPropertyMappings returns a boolean if a field has been set.

### GetPropertyMappingsGroup

`func (o *ModelRequest) GetPropertyMappingsGroup() []string`

GetPropertyMappingsGroup returns the PropertyMappingsGroup field if non-nil, zero value otherwise.

### GetPropertyMappingsGroupOk

`func (o *ModelRequest) GetPropertyMappingsGroupOk() (*[]string, bool)`

GetPropertyMappingsGroupOk returns a tuple with the PropertyMappingsGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPropertyMappingsGroup

`func (o *ModelRequest) SetPropertyMappingsGroup(v []string)`

SetPropertyMappingsGroup sets PropertyMappingsGroup field to given value.

### HasPropertyMappingsGroup

`func (o *ModelRequest) HasPropertyMappingsGroup() bool`

HasPropertyMappingsGroup returns a boolean if a field has been set.

### GetDelegatedSubject

`func (o *ModelRequest) GetDelegatedSubject() string`

GetDelegatedSubject returns the DelegatedSubject field if non-nil, zero value otherwise.

### GetDelegatedSubjectOk

`func (o *ModelRequest) GetDelegatedSubjectOk() (*string, bool)`

GetDelegatedSubjectOk returns a tuple with the DelegatedSubject field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelegatedSubject

`func (o *ModelRequest) SetDelegatedSubject(v string)`

SetDelegatedSubject sets DelegatedSubject field to given value.


### GetCredentials

`func (o *ModelRequest) GetCredentials() map[string]map[string]interface{}`

GetCredentials returns the Credentials field if non-nil, zero value otherwise.

### GetCredentialsOk

`func (o *ModelRequest) GetCredentialsOk() (*map[string]map[string]interface{}, bool)`

GetCredentialsOk returns a tuple with the Credentials field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredentials

`func (o *ModelRequest) SetCredentials(v map[string]map[string]interface{})`

SetCredentials sets Credentials field to given value.


### GetScopes

`func (o *ModelRequest) GetScopes() string`

GetScopes returns the Scopes field if non-nil, zero value otherwise.

### GetScopesOk

`func (o *ModelRequest) GetScopesOk() (*string, bool)`

GetScopesOk returns a tuple with the Scopes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScopes

`func (o *ModelRequest) SetScopes(v string)`

SetScopes sets Scopes field to given value.

### HasScopes

`func (o *ModelRequest) HasScopes() bool`

HasScopes returns a boolean if a field has been set.

### GetExcludeUsersServiceAccount

`func (o *ModelRequest) GetExcludeUsersServiceAccount() bool`

GetExcludeUsersServiceAccount returns the ExcludeUsersServiceAccount field if non-nil, zero value otherwise.

### GetExcludeUsersServiceAccountOk

`func (o *ModelRequest) GetExcludeUsersServiceAccountOk() (*bool, bool)`

GetExcludeUsersServiceAccountOk returns a tuple with the ExcludeUsersServiceAccount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExcludeUsersServiceAccount

`func (o *ModelRequest) SetExcludeUsersServiceAccount(v bool)`

SetExcludeUsersServiceAccount sets ExcludeUsersServiceAccount field to given value.

### HasExcludeUsersServiceAccount

`func (o *ModelRequest) HasExcludeUsersServiceAccount() bool`

HasExcludeUsersServiceAccount returns a boolean if a field has been set.

### GetFilterGroup

`func (o *ModelRequest) GetFilterGroup() string`

GetFilterGroup returns the FilterGroup field if non-nil, zero value otherwise.

### GetFilterGroupOk

`func (o *ModelRequest) GetFilterGroupOk() (*string, bool)`

GetFilterGroupOk returns a tuple with the FilterGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFilterGroup

`func (o *ModelRequest) SetFilterGroup(v string)`

SetFilterGroup sets FilterGroup field to given value.

### HasFilterGroup

`func (o *ModelRequest) HasFilterGroup() bool`

HasFilterGroup returns a boolean if a field has been set.

### SetFilterGroupNil

`func (o *ModelRequest) SetFilterGroupNil(b bool)`

 SetFilterGroupNil sets the value for FilterGroup to be an explicit nil

### UnsetFilterGroup
`func (o *ModelRequest) UnsetFilterGroup()`

UnsetFilterGroup ensures that no value is present for FilterGroup, not even an explicit nil
### GetUserDeleteAction

`func (o *ModelRequest) GetUserDeleteAction() OutgoingSyncDeleteAction`

GetUserDeleteAction returns the UserDeleteAction field if non-nil, zero value otherwise.

### GetUserDeleteActionOk

`func (o *ModelRequest) GetUserDeleteActionOk() (*OutgoingSyncDeleteAction, bool)`

GetUserDeleteActionOk returns a tuple with the UserDeleteAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUserDeleteAction

`func (o *ModelRequest) SetUserDeleteAction(v OutgoingSyncDeleteAction)`

SetUserDeleteAction sets UserDeleteAction field to given value.

### HasUserDeleteAction

`func (o *ModelRequest) HasUserDeleteAction() bool`

HasUserDeleteAction returns a boolean if a field has been set.

### GetGroupDeleteAction

`func (o *ModelRequest) GetGroupDeleteAction() OutgoingSyncDeleteAction`

GetGroupDeleteAction returns the GroupDeleteAction field if non-nil, zero value otherwise.

### GetGroupDeleteActionOk

`func (o *ModelRequest) GetGroupDeleteActionOk() (*OutgoingSyncDeleteAction, bool)`

GetGroupDeleteActionOk returns a tuple with the GroupDeleteAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupDeleteAction

`func (o *ModelRequest) SetGroupDeleteAction(v OutgoingSyncDeleteAction)`

SetGroupDeleteAction sets GroupDeleteAction field to given value.

### HasGroupDeleteAction

`func (o *ModelRequest) HasGroupDeleteAction() bool`

HasGroupDeleteAction returns a boolean if a field has been set.

### GetDefaultGroupEmailDomain

`func (o *ModelRequest) GetDefaultGroupEmailDomain() string`

GetDefaultGroupEmailDomain returns the DefaultGroupEmailDomain field if non-nil, zero value otherwise.

### GetDefaultGroupEmailDomainOk

`func (o *ModelRequest) GetDefaultGroupEmailDomainOk() (*string, bool)`

GetDefaultGroupEmailDomainOk returns a tuple with the DefaultGroupEmailDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultGroupEmailDomain

`func (o *ModelRequest) SetDefaultGroupEmailDomain(v string)`

SetDefaultGroupEmailDomain sets DefaultGroupEmailDomain field to given value.


### GetSyncPageSize

`func (o *ModelRequest) GetSyncPageSize() int32`

GetSyncPageSize returns the SyncPageSize field if non-nil, zero value otherwise.

### GetSyncPageSizeOk

`func (o *ModelRequest) GetSyncPageSizeOk() (*int32, bool)`

GetSyncPageSizeOk returns a tuple with the SyncPageSize field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSyncPageSize

`func (o *ModelRequest) SetSyncPageSize(v int32)`

SetSyncPageSize sets SyncPageSize field to given value.

### HasSyncPageSize

`func (o *ModelRequest) HasSyncPageSize() bool`

HasSyncPageSize returns a boolean if a field has been set.

### GetSyncPageTimeout

`func (o *ModelRequest) GetSyncPageTimeout() string`

GetSyncPageTimeout returns the SyncPageTimeout field if non-nil, zero value otherwise.

### GetSyncPageTimeoutOk

`func (o *ModelRequest) GetSyncPageTimeoutOk() (*string, bool)`

GetSyncPageTimeoutOk returns a tuple with the SyncPageTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSyncPageTimeout

`func (o *ModelRequest) SetSyncPageTimeout(v string)`

SetSyncPageTimeout sets SyncPageTimeout field to given value.

### HasSyncPageTimeout

`func (o *ModelRequest) HasSyncPageTimeout() bool`

HasSyncPageTimeout returns a boolean if a field has been set.

### GetDryRun

`func (o *ModelRequest) GetDryRun() bool`

GetDryRun returns the DryRun field if non-nil, zero value otherwise.

### GetDryRunOk

`func (o *ModelRequest) GetDryRunOk() (*bool, bool)`

GetDryRunOk returns a tuple with the DryRun field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDryRun

`func (o *ModelRequest) SetDryRun(v bool)`

SetDryRun sets DryRun field to given value.

### HasDryRun

`func (o *ModelRequest) HasDryRun() bool`

HasDryRun returns a boolean if a field has been set.

### GetDiscoveryEnabled

`func (o *ModelRequest) GetDiscoveryEnabled() bool`

GetDiscoveryEnabled returns the DiscoveryEnabled field if non-nil, zero value otherwise.

### GetDiscoveryEnabledOk

`func (o *ModelRequest) GetDiscoveryEnabledOk() (*bool, bool)`

GetDiscoveryEnabledOk returns a tuple with the DiscoveryEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscoveryEnabled

`func (o *ModelRequest) SetDiscoveryEnabled(v bool)`

SetDiscoveryEnabled sets DiscoveryEnabled field to given value.

### HasDiscoveryEnabled

`func (o *ModelRequest) HasDiscoveryEnabled() bool`

HasDiscoveryEnabled returns a boolean if a field has been set.

### GetAuthenticationFlow

`func (o *ModelRequest) GetAuthenticationFlow() string`

GetAuthenticationFlow returns the AuthenticationFlow field if non-nil, zero value otherwise.

### GetAuthenticationFlowOk

`func (o *ModelRequest) GetAuthenticationFlowOk() (*string, bool)`

GetAuthenticationFlowOk returns a tuple with the AuthenticationFlow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthenticationFlow

`func (o *ModelRequest) SetAuthenticationFlow(v string)`

SetAuthenticationFlow sets AuthenticationFlow field to given value.

### HasAuthenticationFlow

`func (o *ModelRequest) HasAuthenticationFlow() bool`

HasAuthenticationFlow returns a boolean if a field has been set.

### SetAuthenticationFlowNil

`func (o *ModelRequest) SetAuthenticationFlowNil(b bool)`

 SetAuthenticationFlowNil sets the value for AuthenticationFlow to be an explicit nil

### UnsetAuthenticationFlow
`func (o *ModelRequest) UnsetAuthenticationFlow()`

UnsetAuthenticationFlow ensures that no value is present for AuthenticationFlow, not even an explicit nil
### GetAuthorizationFlow

`func (o *ModelRequest) GetAuthorizationFlow() string`

GetAuthorizationFlow returns the AuthorizationFlow field if non-nil, zero value otherwise.

### GetAuthorizationFlowOk

`func (o *ModelRequest) GetAuthorizationFlowOk() (*string, bool)`

GetAuthorizationFlowOk returns a tuple with the AuthorizationFlow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorizationFlow

`func (o *ModelRequest) SetAuthorizationFlow(v string)`

SetAuthorizationFlow sets AuthorizationFlow field to given value.


### GetInvalidationFlow

`func (o *ModelRequest) GetInvalidationFlow() string`

GetInvalidationFlow returns the InvalidationFlow field if non-nil, zero value otherwise.

### GetInvalidationFlowOk

`func (o *ModelRequest) GetInvalidationFlowOk() (*string, bool)`

GetInvalidationFlowOk returns a tuple with the InvalidationFlow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvalidationFlow

`func (o *ModelRequest) SetInvalidationFlow(v string)`

SetInvalidationFlow sets InvalidationFlow field to given value.


### GetBaseDn

`func (o *ModelRequest) GetBaseDn() string`

GetBaseDn returns the BaseDn field if non-nil, zero value otherwise.

### GetBaseDnOk

`func (o *ModelRequest) GetBaseDnOk() (*string, bool)`

GetBaseDnOk returns a tuple with the BaseDn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseDn

`func (o *ModelRequest) SetBaseDn(v string)`

SetBaseDn sets BaseDn field to given value.

### HasBaseDn

`func (o *ModelRequest) HasBaseDn() bool`

HasBaseDn returns a boolean if a field has been set.

### GetCertificate

`func (o *ModelRequest) GetCertificate() string`

GetCertificate returns the Certificate field if non-nil, zero value otherwise.

### GetCertificateOk

`func (o *ModelRequest) GetCertificateOk() (*string, bool)`

GetCertificateOk returns a tuple with the Certificate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCertificate

`func (o *ModelRequest) SetCertificate(v string)`

SetCertificate sets Certificate field to given value.

### HasCertificate

`func (o *ModelRequest) HasCertificate() bool`

HasCertificate returns a boolean if a field has been set.

### SetCertificateNil

`func (o *ModelRequest) SetCertificateNil(b bool)`

 SetCertificateNil sets the value for Certificate to be an explicit nil

### UnsetCertificate
`func (o *ModelRequest) UnsetCertificate()`

UnsetCertificate ensures that no value is present for Certificate, not even an explicit nil
### GetTlsServerName

`func (o *ModelRequest) GetTlsServerName() string`

GetTlsServerName returns the TlsServerName field if non-nil, zero value otherwise.

### GetTlsServerNameOk

`func (o *ModelRequest) GetTlsServerNameOk() (*string, bool)`

GetTlsServerNameOk returns a tuple with the TlsServerName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTlsServerName

`func (o *ModelRequest) SetTlsServerName(v string)`

SetTlsServerName sets TlsServerName field to given value.

### HasTlsServerName

`func (o *ModelRequest) HasTlsServerName() bool`

HasTlsServerName returns a boolean if a field has been set.

### GetUidStartNumber

`func (o *ModelRequest) GetUidStartNumber() int32`

GetUidStartNumber returns the UidStartNumber field if non-nil, zero value otherwise.

### GetUidStartNumberOk

`func (o *ModelRequest) GetUidStartNumberOk() (*int32, bool)`

GetUidStartNumberOk returns a tuple with the UidStartNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUidStartNumber

`func (o *ModelRequest) SetUidStartNumber(v int32)`

SetUidStartNumber sets UidStartNumber field to given value.

### HasUidStartNumber

`func (o *ModelRequest) HasUidStartNumber() bool`

HasUidStartNumber returns a boolean if a field has been set.

### GetGidStartNumber

`func (o *ModelRequest) GetGidStartNumber() int32`

GetGidStartNumber returns the GidStartNumber field if non-nil, zero value otherwise.

### GetGidStartNumberOk

`func (o *ModelRequest) GetGidStartNumberOk() (*int32, bool)`

GetGidStartNumberOk returns a tuple with the GidStartNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGidStartNumber

`func (o *ModelRequest) SetGidStartNumber(v int32)`

SetGidStartNumber sets GidStartNumber field to given value.

### HasGidStartNumber

`func (o *ModelRequest) HasGidStartNumber() bool`

HasGidStartNumber returns a boolean if a field has been set.

### GetSearchMode

`func (o *ModelRequest) GetSearchMode() LDAPAPIAccessMode`

GetSearchMode returns the SearchMode field if non-nil, zero value otherwise.

### GetSearchModeOk

`func (o *ModelRequest) GetSearchModeOk() (*LDAPAPIAccessMode, bool)`

GetSearchModeOk returns a tuple with the SearchMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchMode

`func (o *ModelRequest) SetSearchMode(v LDAPAPIAccessMode)`

SetSearchMode sets SearchMode field to given value.

### HasSearchMode

`func (o *ModelRequest) HasSearchMode() bool`

HasSearchMode returns a boolean if a field has been set.

### GetBindMode

`func (o *ModelRequest) GetBindMode() LDAPAPIAccessMode`

GetBindMode returns the BindMode field if non-nil, zero value otherwise.

### GetBindModeOk

`func (o *ModelRequest) GetBindModeOk() (*LDAPAPIAccessMode, bool)`

GetBindModeOk returns a tuple with the BindMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBindMode

`func (o *ModelRequest) SetBindMode(v LDAPAPIAccessMode)`

SetBindMode sets BindMode field to given value.

### HasBindMode

`func (o *ModelRequest) HasBindMode() bool`

HasBindMode returns a boolean if a field has been set.

### GetMfaSupport

`func (o *ModelRequest) GetMfaSupport() bool`

GetMfaSupport returns the MfaSupport field if non-nil, zero value otherwise.

### GetMfaSupportOk

`func (o *ModelRequest) GetMfaSupportOk() (*bool, bool)`

GetMfaSupportOk returns a tuple with the MfaSupport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMfaSupport

`func (o *ModelRequest) SetMfaSupport(v bool)`

SetMfaSupport sets MfaSupport field to given value.

### HasMfaSupport

`func (o *ModelRequest) HasMfaSupport() bool`

HasMfaSupport returns a boolean if a field has been set.

### GetClientId

`func (o *ModelRequest) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *ModelRequest) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *ModelRequest) SetClientId(v string)`

SetClientId sets ClientId field to given value.


### GetClientSecret

`func (o *ModelRequest) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *ModelRequest) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *ModelRequest) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.


### GetTenantId

`func (o *ModelRequest) GetTenantId() string`

GetTenantId returns the TenantId field if non-nil, zero value otherwise.

### GetTenantIdOk

`func (o *ModelRequest) GetTenantIdOk() (*string, bool)`

GetTenantIdOk returns a tuple with the TenantId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenantId

`func (o *ModelRequest) SetTenantId(v string)`

SetTenantId sets TenantId field to given value.


### GetClientType

`func (o *ModelRequest) GetClientType() ClientTypeEnum`

GetClientType returns the ClientType field if non-nil, zero value otherwise.

### GetClientTypeOk

`func (o *ModelRequest) GetClientTypeOk() (*ClientTypeEnum, bool)`

GetClientTypeOk returns a tuple with the ClientType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientType

`func (o *ModelRequest) SetClientType(v ClientTypeEnum)`

SetClientType sets ClientType field to given value.

### HasClientType

`func (o *ModelRequest) HasClientType() bool`

HasClientType returns a boolean if a field has been set.

### GetGrantTypes

`func (o *ModelRequest) GetGrantTypes() []GrantTypeEnum`

GetGrantTypes returns the GrantTypes field if non-nil, zero value otherwise.

### GetGrantTypesOk

`func (o *ModelRequest) GetGrantTypesOk() (*[]GrantTypeEnum, bool)`

GetGrantTypesOk returns a tuple with the GrantTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrantTypes

`func (o *ModelRequest) SetGrantTypes(v []GrantTypeEnum)`

SetGrantTypes sets GrantTypes field to given value.

### HasGrantTypes

`func (o *ModelRequest) HasGrantTypes() bool`

HasGrantTypes returns a boolean if a field has been set.

### GetAccessCodeValidity

`func (o *ModelRequest) GetAccessCodeValidity() string`

GetAccessCodeValidity returns the AccessCodeValidity field if non-nil, zero value otherwise.

### GetAccessCodeValidityOk

`func (o *ModelRequest) GetAccessCodeValidityOk() (*string, bool)`

GetAccessCodeValidityOk returns a tuple with the AccessCodeValidity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessCodeValidity

`func (o *ModelRequest) SetAccessCodeValidity(v string)`

SetAccessCodeValidity sets AccessCodeValidity field to given value.

### HasAccessCodeValidity

`func (o *ModelRequest) HasAccessCodeValidity() bool`

HasAccessCodeValidity returns a boolean if a field has been set.

### GetAccessTokenValidity

`func (o *ModelRequest) GetAccessTokenValidity() string`

GetAccessTokenValidity returns the AccessTokenValidity field if non-nil, zero value otherwise.

### GetAccessTokenValidityOk

`func (o *ModelRequest) GetAccessTokenValidityOk() (*string, bool)`

GetAccessTokenValidityOk returns a tuple with the AccessTokenValidity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessTokenValidity

`func (o *ModelRequest) SetAccessTokenValidity(v string)`

SetAccessTokenValidity sets AccessTokenValidity field to given value.

### HasAccessTokenValidity

`func (o *ModelRequest) HasAccessTokenValidity() bool`

HasAccessTokenValidity returns a boolean if a field has been set.

### GetRefreshTokenValidity

`func (o *ModelRequest) GetRefreshTokenValidity() string`

GetRefreshTokenValidity returns the RefreshTokenValidity field if non-nil, zero value otherwise.

### GetRefreshTokenValidityOk

`func (o *ModelRequest) GetRefreshTokenValidityOk() (*string, bool)`

GetRefreshTokenValidityOk returns a tuple with the RefreshTokenValidity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenValidity

`func (o *ModelRequest) SetRefreshTokenValidity(v string)`

SetRefreshTokenValidity sets RefreshTokenValidity field to given value.

### HasRefreshTokenValidity

`func (o *ModelRequest) HasRefreshTokenValidity() bool`

HasRefreshTokenValidity returns a boolean if a field has been set.

### GetRefreshTokenThreshold

`func (o *ModelRequest) GetRefreshTokenThreshold() string`

GetRefreshTokenThreshold returns the RefreshTokenThreshold field if non-nil, zero value otherwise.

### GetRefreshTokenThresholdOk

`func (o *ModelRequest) GetRefreshTokenThresholdOk() (*string, bool)`

GetRefreshTokenThresholdOk returns a tuple with the RefreshTokenThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenThreshold

`func (o *ModelRequest) SetRefreshTokenThreshold(v string)`

SetRefreshTokenThreshold sets RefreshTokenThreshold field to given value.

### HasRefreshTokenThreshold

`func (o *ModelRequest) HasRefreshTokenThreshold() bool`

HasRefreshTokenThreshold returns a boolean if a field has been set.

### GetRefreshTokenRevokeFamilyOnReuse

`func (o *ModelRequest) GetRefreshTokenRevokeFamilyOnReuse() bool`

GetRefreshTokenRevokeFamilyOnReuse returns the RefreshTokenRevokeFamilyOnReuse field if non-nil, zero value otherwise.

### GetRefreshTokenRevokeFamilyOnReuseOk

`func (o *ModelRequest) GetRefreshTokenRevokeFamilyOnReuseOk() (*bool, bool)`

GetRefreshTokenRevokeFamilyOnReuseOk returns a tuple with the RefreshTokenRevokeFamilyOnReuse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenRevokeFamilyOnReuse

`func (o *ModelRequest) SetRefreshTokenRevokeFamilyOnReuse(v bool)`

SetRefreshTokenRevokeFamilyOnReuse sets RefreshTokenRevokeFamilyOnReuse field to given value.

### HasRefreshTokenRevokeFamilyOnReuse

`func (o *ModelRequest) HasRefreshTokenRevokeFamilyOnReuse() bool`

HasRefreshTokenRevokeFamilyOnReuse returns a boolean if a field has been set.

### GetRefreshTokenReuseGracePeriod

`func (o *ModelRequest) GetRefreshTokenReuseGracePeriod() string`

GetRefreshTokenReuseGracePeriod returns the RefreshTokenReuseGracePeriod field if non-nil, zero value otherwise.

### GetRefreshTokenReuseGracePeriodOk

`func (o *ModelRequest) GetRefreshTokenReuseGracePeriodOk() (*string, bool)`

GetRefreshTokenReuseGracePeriodOk returns a tuple with the RefreshTokenReuseGracePeriod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenReuseGracePeriod

`func (o *ModelRequest) SetRefreshTokenReuseGracePeriod(v string)`

SetRefreshTokenReuseGracePeriod sets RefreshTokenReuseGracePeriod field to given value.

### HasRefreshTokenReuseGracePeriod

`func (o *ModelRequest) HasRefreshTokenReuseGracePeriod() bool`

HasRefreshTokenReuseGracePeriod returns a boolean if a field has been set.

### GetIncludeClaimsInIdToken

`func (o *ModelRequest) GetIncludeClaimsInIdToken() bool`

GetIncludeClaimsInIdToken returns the IncludeClaimsInIdToken field if non-nil, zero value otherwise.

### GetIncludeClaimsInIdTokenOk

`func (o *ModelRequest) GetIncludeClaimsInIdTokenOk() (*bool, bool)`

GetIncludeClaimsInIdTokenOk returns a tuple with the IncludeClaimsInIdToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeClaimsInIdToken

`func (o *ModelRequest) SetIncludeClaimsInIdToken(v bool)`

SetIncludeClaimsInIdToken sets IncludeClaimsInIdToken field to given value.

### HasIncludeClaimsInIdToken

`func (o *ModelRequest) HasIncludeClaimsInIdToken() bool`

HasIncludeClaimsInIdToken returns a boolean if a field has been set.

### GetSigningKey

`func (o *ModelRequest) GetSigningKey() string`

GetSigningKey returns the SigningKey field if non-nil, zero value otherwise.

### GetSigningKeyOk

`func (o *ModelRequest) GetSigningKeyOk() (*string, bool)`

GetSigningKeyOk returns a tuple with the SigningKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSigningKey

`func (o *ModelRequest) SetSigningKey(v string)`

SetSigningKey sets SigningKey field to given value.


### GetEncryptionKey

`func (o *ModelRequest) GetEncryptionKey() string`

GetEncryptionKey returns the EncryptionKey field if non-nil, zero value otherwise.

### GetEncryptionKeyOk

`func (o *ModelRequest) GetEncryptionKeyOk() (*string, bool)`

GetEncryptionKeyOk returns a tuple with the EncryptionKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEncryptionKey

`func (o *ModelRequest) SetEncryptionKey(v string)`

SetEncryptionKey sets EncryptionKey field to given value.

### HasEncryptionKey

`func (o *ModelRequest) HasEncryptionKey() bool`

HasEncryptionKey returns a boolean if a field has been set.

### SetEncryptionKeyNil

`func (o *ModelRequest) SetEncryptionKeyNil(b bool)`

 SetEncryptionKeyNil sets the value for EncryptionKey to be an explicit nil

### UnsetEncryptionKey
`func (o *ModelRequest) UnsetEncryptionKey()`

UnsetEncryptionKey ensures that no value is present for EncryptionKey, not even an explicit nil
### GetRedirectUris

`func (o *ModelRequest) GetRedirectUris() []RedirectURIRequest`

GetRedirectUris returns the RedirectUris field if non-nil, zero value otherwise.

### GetRedirectUrisOk

`func (o *ModelRequest) GetRedirectUrisOk() (*[]RedirectURIRequest, bool)`

GetRedirectUrisOk returns a tuple with the RedirectUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirectUris

`func (o *ModelRequest) SetRedirectUris(v []RedirectURIRequest)`

SetRedirectUris sets RedirectUris field to given value.


### GetLogoutUri

`func (o *ModelRequest) GetLogoutUri() string`

GetLogoutUri returns the LogoutUri field if non-nil, zero value otherwise.

### GetLogoutUriOk

`func (o *ModelRequest) GetLogoutUriOk() (*string, bool)`

GetLogoutUriOk returns a tuple with the LogoutUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoutUri

`func (o *ModelRequest) SetLogoutUri(v string)`

SetLogoutUri sets LogoutUri field to given value.

### HasLogoutUri

`func (o *ModelRequest) HasLogoutUri() bool`

HasLogoutUri returns a boolean if a field has been set.

### GetLogoutMethod

`func (o *ModelRequest) GetLogoutMethod() SAMLLogoutMethods`

GetLogoutMethod returns the LogoutMethod field if non-nil, zero value otherwise.

### GetLogoutMethodOk

`func (o *ModelRequest) GetLogoutMethodOk() (*SAMLLogoutMethods, bool)`

GetLogoutMethodOk returns a tuple with the LogoutMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoutMethod

`func (o *ModelRequest) SetLogoutMethod(v SAMLLogoutMethods)`

SetLogoutMethod sets LogoutMethod field to given value.

### HasLogoutMethod

`func (o *ModelRequest) HasLogoutMethod() bool`

HasLogoutMethod returns a boolean if a field has been set.

### GetSubMode

`func (o *ModelRequest) GetSubMode() SubModeEnum`

GetSubMode returns the SubMode field if non-nil, zero value otherwise.

### GetSubModeOk

`func (o *ModelRequest) GetSubModeOk() (*SubModeEnum, bool)`

GetSubModeOk returns a tuple with the SubMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubMode

`func (o *ModelRequest) SetSubMode(v SubModeEnum)`

SetSubMode sets SubMode field to given value.

### HasSubMode

`func (o *ModelRequest) HasSubMode() bool`

HasSubMode returns a boolean if a field has been set.

### GetIssuerMode

`func (o *ModelRequest) GetIssuerMode() IssuerModeEnum`

GetIssuerMode returns the IssuerMode field if non-nil, zero value otherwise.

### GetIssuerModeOk

`func (o *ModelRequest) GetIssuerModeOk() (*IssuerModeEnum, bool)`

GetIssuerModeOk returns a tuple with the IssuerMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerMode

`func (o *ModelRequest) SetIssuerMode(v IssuerModeEnum)`

SetIssuerMode sets IssuerMode field to given value.

### HasIssuerMode

`func (o *ModelRequest) HasIssuerMode() bool`

HasIssuerMode returns a boolean if a field has been set.

### GetJwtFederationSources

`func (o *ModelRequest) GetJwtFederationSources() []string`

GetJwtFederationSources returns the JwtFederationSources field if non-nil, zero value otherwise.

### GetJwtFederationSourcesOk

`func (o *ModelRequest) GetJwtFederationSourcesOk() (*[]string, bool)`

GetJwtFederationSourcesOk returns a tuple with the JwtFederationSources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJwtFederationSources

`func (o *ModelRequest) SetJwtFederationSources(v []string)`

SetJwtFederationSources sets JwtFederationSources field to given value.

### HasJwtFederationSources

`func (o *ModelRequest) HasJwtFederationSources() bool`

HasJwtFederationSources returns a boolean if a field has been set.

### GetJwtFederationProviders

`func (o *ModelRequest) GetJwtFederationProviders() []int32`

GetJwtFederationProviders returns the JwtFederationProviders field if non-nil, zero value otherwise.

### GetJwtFederationProvidersOk

`func (o *ModelRequest) GetJwtFederationProvidersOk() (*[]int32, bool)`

GetJwtFederationProvidersOk returns a tuple with the JwtFederationProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJwtFederationProviders

`func (o *ModelRequest) SetJwtFederationProviders(v []int32)`

SetJwtFederationProviders sets JwtFederationProviders field to given value.

### HasJwtFederationProviders

`func (o *ModelRequest) HasJwtFederationProviders() bool`

HasJwtFederationProviders returns a boolean if a field has been set.

### GetInternalHost

`func (o *ModelRequest) GetInternalHost() string`

GetInternalHost returns the InternalHost field if non-nil, zero value otherwise.

### GetInternalHostOk

`func (o *ModelRequest) GetInternalHostOk() (*string, bool)`

GetInternalHostOk returns a tuple with the InternalHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInternalHost

`func (o *ModelRequest) SetInternalHost(v string)`

SetInternalHost sets InternalHost field to given value.

### HasInternalHost

`func (o *ModelRequest) HasInternalHost() bool`

HasInternalHost returns a boolean if a field has been set.

### GetExternalHost

`func (o *ModelRequest) GetExternalHost() string`

GetExternalHost returns the ExternalHost field if non-nil, zero value otherwise.

### GetExternalHostOk

`func (o *ModelRequest) GetExternalHostOk() (*string, bool)`

GetExternalHostOk returns a tuple with the ExternalHost field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExternalHost

`func (o *ModelRequest) SetExternalHost(v string)`

SetExternalHost sets ExternalHost field to given value.


### GetInternalHostSslValidation

`func (o *ModelRequest) GetInternalHostSslValidation() bool`

GetInternalHostSslValidation returns the InternalHostSslValidation field if non-nil, zero value otherwise.

### GetInternalHostSslValidationOk

`func (o *ModelRequest) GetInternalHostSslValidationOk() (*bool, bool)`

GetInternalHostSslValidationOk returns a tuple with the InternalHostSslValidation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInternalHostSslValidation

`func (o *ModelRequest) SetInternalHostSslValidation(v bool)`

SetInternalHostSslValidation sets InternalHostSslValidation field to given value.

### HasInternalHostSslValidation

`func (o *ModelRequest) HasInternalHostSslValidation() bool`

HasInternalHostSslValidation returns a boolean if a field has been set.

### GetSkipPathRegex

`func (o *ModelRequest) GetSkipPathRegex() string`

GetSkipPathRegex returns the SkipPathRegex field if non-nil, zero value otherwise.

### GetSkipPathRegexOk

`func (o *ModelRequest) GetSkipPathRegexOk() (*string, bool)`

GetSkipPathRegexOk returns a tuple with the SkipPathRegex field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSkipPathRegex

`func (o *ModelRequest) SetSkipPathRegex(v string)`

SetSkipPathRegex sets SkipPathRegex field to given value.

### HasSkipPathRegex

`func (o *ModelRequest) HasSkipPathRegex() bool`

HasSkipPathRegex returns a boolean if a field has been set.

### GetBasicAuthEnabled

`func (o *ModelRequest) GetBasicAuthEnabled() bool`

GetBasicAuthEnabled returns the BasicAuthEnabled field if non-nil, zero value otherwise.

### GetBasicAuthEnabledOk

`func (o *ModelRequest) GetBasicAuthEnabledOk() (*bool, bool)`

GetBasicAuthEnabledOk returns a tuple with the BasicAuthEnabled field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasicAuthEnabled

`func (o *ModelRequest) SetBasicAuthEnabled(v bool)`

SetBasicAuthEnabled sets BasicAuthEnabled field to given value.

### HasBasicAuthEnabled

`func (o *ModelRequest) HasBasicAuthEnabled() bool`

HasBasicAuthEnabled returns a boolean if a field has been set.

### GetBasicAuthPasswordAttribute

`func (o *ModelRequest) GetBasicAuthPasswordAttribute() string`

GetBasicAuthPasswordAttribute returns the BasicAuthPasswordAttribute field if non-nil, zero value otherwise.

### GetBasicAuthPasswordAttributeOk

`func (o *ModelRequest) GetBasicAuthPasswordAttributeOk() (*string, bool)`

GetBasicAuthPasswordAttributeOk returns a tuple with the BasicAuthPasswordAttribute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasicAuthPasswordAttribute

`func (o *ModelRequest) SetBasicAuthPasswordAttribute(v string)`

SetBasicAuthPasswordAttribute sets BasicAuthPasswordAttribute field to given value.

### HasBasicAuthPasswordAttribute

`func (o *ModelRequest) HasBasicAuthPasswordAttribute() bool`

HasBasicAuthPasswordAttribute returns a boolean if a field has been set.

### GetBasicAuthUserAttribute

`func (o *ModelRequest) GetBasicAuthUserAttribute() string`

GetBasicAuthUserAttribute returns the BasicAuthUserAttribute field if non-nil, zero value otherwise.

### GetBasicAuthUserAttributeOk

`func (o *ModelRequest) GetBasicAuthUserAttributeOk() (*string, bool)`

GetBasicAuthUserAttributeOk returns a tuple with the BasicAuthUserAttribute field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBasicAuthUserAttribute

`func (o *ModelRequest) SetBasicAuthUserAttribute(v string)`

SetBasicAuthUserAttribute sets BasicAuthUserAttribute field to given value.

### HasBasicAuthUserAttribute

`func (o *ModelRequest) HasBasicAuthUserAttribute() bool`

HasBasicAuthUserAttribute returns a boolean if a field has been set.

### GetMode

`func (o *ModelRequest) GetMode() ProxyMode`

GetMode returns the Mode field if non-nil, zero value otherwise.

### GetModeOk

`func (o *ModelRequest) GetModeOk() (*ProxyMode, bool)`

GetModeOk returns a tuple with the Mode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMode

`func (o *ModelRequest) SetMode(v ProxyMode)`

SetMode sets Mode field to given value.

### HasMode

`func (o *ModelRequest) HasMode() bool`

HasMode returns a boolean if a field has been set.

### GetInterceptHeaderAuth

`func (o *ModelRequest) GetInterceptHeaderAuth() bool`

GetInterceptHeaderAuth returns the InterceptHeaderAuth field if non-nil, zero value otherwise.

### GetInterceptHeaderAuthOk

`func (o *ModelRequest) GetInterceptHeaderAuthOk() (*bool, bool)`

GetInterceptHeaderAuthOk returns a tuple with the InterceptHeaderAuth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInterceptHeaderAuth

`func (o *ModelRequest) SetInterceptHeaderAuth(v bool)`

SetInterceptHeaderAuth sets InterceptHeaderAuth field to given value.

### HasInterceptHeaderAuth

`func (o *ModelRequest) HasInterceptHeaderAuth() bool`

HasInterceptHeaderAuth returns a boolean if a field has been set.

### GetCookieDomain

`func (o *ModelRequest) GetCookieDomain() string`

GetCookieDomain returns the CookieDomain field if non-nil, zero value otherwise.

### GetCookieDomainOk

`func (o *ModelRequest) GetCookieDomainOk() (*string, bool)`

GetCookieDomainOk returns a tuple with the CookieDomain field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCookieDomain

`func (o *ModelRequest) SetCookieDomain(v string)`

SetCookieDomain sets CookieDomain field to given value.

### HasCookieDomain

`func (o *ModelRequest) HasCookieDomain() bool`

HasCookieDomain returns a boolean if a field has been set.

### GetSettings

`func (o *ModelRequest) GetSettings() map[string]map[string]interface{}`

GetSettings returns the Settings field if non-nil, zero value otherwise.

### GetSettingsOk

`func (o *ModelRequest) GetSettingsOk() (*map[string]map[string]interface{}, bool)`

GetSettingsOk returns a tuple with the Settings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSettings

`func (o *ModelRequest) SetSettings(v map[string]map[string]interface{})`

SetSettings sets Settings field to given value.

### HasSettings

`func (o *ModelRequest) HasSettings() bool`

HasSettings returns a boolean if a field has been set.

### GetAccessGroup

`func (o *ModelRequest) GetAccessGroup() string`

GetAccessGroup returns the AccessGroup field if non-nil, zero value otherwise.

### GetAccessGroupOk

`func (o *ModelRequest) GetAccessGroupOk() (*string, bool)`

GetAccessGroupOk returns a tuple with the AccessGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessGroup

`func (o *ModelRequest) SetAccessGroup(v string)`

SetAccessGroup sets AccessGroup field to given value.

### HasAccessGroup

`func (o *ModelRequest) HasAccessGroup() bool`

HasAccessGroup returns a boolean if a field has been set.

### SetAccessGroupNil

`func (o *ModelRequest) SetAccessGroupNil(b bool)`

 SetAccessGroupNil sets the value for AccessGroup to be an explicit nil

### UnsetAccessGroup
`func (o *ModelRequest) UnsetAccessGroup()`

UnsetAccessGroup ensures that no value is present for AccessGroup, not even an explicit nil
### GetMaximumConnections

`func (o *ModelRequest) GetMaximumConnections() int32`

GetMaximumConnections returns the MaximumConnections field if non-nil, zero value otherwise.

### GetMaximumConnectionsOk

`func (o *ModelRequest) GetMaximumConnectionsOk() (*int32, bool)`

GetMaximumConnectionsOk returns a tuple with the MaximumConnections field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaximumConnections

`func (o *ModelRequest) SetMaximumConnections(v int32)`

SetMaximumConnections sets MaximumConnections field to given value.

### HasMaximumConnections

`func (o *ModelRequest) HasMaximumConnections() bool`

HasMaximumConnections returns a boolean if a field has been set.

### GetAuthMode

`func (o *ModelRequest) GetAuthMode() SCIMAuthenticationModeEnum`

GetAuthMode returns the AuthMode field if non-nil, zero value otherwise.

### GetAuthModeOk

`func (o *ModelRequest) GetAuthModeOk() (*SCIMAuthenticationModeEnum, bool)`

GetAuthModeOk returns a tuple with the AuthMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthMode

`func (o *ModelRequest) SetAuthMode(v SCIMAuthenticationModeEnum)`

SetAuthMode sets AuthMode field to given value.

### HasAuthMode

`func (o *ModelRequest) HasAuthMode() bool`

HasAuthMode returns a boolean if a field has been set.

### GetConnectionExpiry

`func (o *ModelRequest) GetConnectionExpiry() string`

GetConnectionExpiry returns the ConnectionExpiry field if non-nil, zero value otherwise.

### GetConnectionExpiryOk

`func (o *ModelRequest) GetConnectionExpiryOk() (*string, bool)`

GetConnectionExpiryOk returns a tuple with the ConnectionExpiry field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionExpiry

`func (o *ModelRequest) SetConnectionExpiry(v string)`

SetConnectionExpiry sets ConnectionExpiry field to given value.

### HasConnectionExpiry

`func (o *ModelRequest) HasConnectionExpiry() bool`

HasConnectionExpiry returns a boolean if a field has been set.

### GetDeleteTokenOnDisconnect

`func (o *ModelRequest) GetDeleteTokenOnDisconnect() bool`

GetDeleteTokenOnDisconnect returns the DeleteTokenOnDisconnect field if non-nil, zero value otherwise.

### GetDeleteTokenOnDisconnectOk

`func (o *ModelRequest) GetDeleteTokenOnDisconnectOk() (*bool, bool)`

GetDeleteTokenOnDisconnectOk returns a tuple with the DeleteTokenOnDisconnect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeleteTokenOnDisconnect

`func (o *ModelRequest) SetDeleteTokenOnDisconnect(v bool)`

SetDeleteTokenOnDisconnect sets DeleteTokenOnDisconnect field to given value.

### HasDeleteTokenOnDisconnect

`func (o *ModelRequest) HasDeleteTokenOnDisconnect() bool`

HasDeleteTokenOnDisconnect returns a boolean if a field has been set.

### GetClientNetworks

`func (o *ModelRequest) GetClientNetworks() string`

GetClientNetworks returns the ClientNetworks field if non-nil, zero value otherwise.

### GetClientNetworksOk

`func (o *ModelRequest) GetClientNetworksOk() (*string, bool)`

GetClientNetworksOk returns a tuple with the ClientNetworks field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientNetworks

`func (o *ModelRequest) SetClientNetworks(v string)`

SetClientNetworks sets ClientNetworks field to given value.

### HasClientNetworks

`func (o *ModelRequest) HasClientNetworks() bool`

HasClientNetworks returns a boolean if a field has been set.

### GetSharedSecret

`func (o *ModelRequest) GetSharedSecret() string`

GetSharedSecret returns the SharedSecret field if non-nil, zero value otherwise.

### GetSharedSecretOk

`func (o *ModelRequest) GetSharedSecretOk() (*string, bool)`

GetSharedSecretOk returns a tuple with the SharedSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSharedSecret

`func (o *ModelRequest) SetSharedSecret(v string)`

SetSharedSecret sets SharedSecret field to given value.

### HasSharedSecret

`func (o *ModelRequest) HasSharedSecret() bool`

HasSharedSecret returns a boolean if a field has been set.

### GetAcsUrl

`func (o *ModelRequest) GetAcsUrl() string`

GetAcsUrl returns the AcsUrl field if non-nil, zero value otherwise.

### GetAcsUrlOk

`func (o *ModelRequest) GetAcsUrlOk() (*string, bool)`

GetAcsUrlOk returns a tuple with the AcsUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcsUrl

`func (o *ModelRequest) SetAcsUrl(v string)`

SetAcsUrl sets AcsUrl field to given value.


### GetSlsUrl

`func (o *ModelRequest) GetSlsUrl() string`

GetSlsUrl returns the SlsUrl field if non-nil, zero value otherwise.

### GetSlsUrlOk

`func (o *ModelRequest) GetSlsUrlOk() (*string, bool)`

GetSlsUrlOk returns a tuple with the SlsUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlsUrl

`func (o *ModelRequest) SetSlsUrl(v string)`

SetSlsUrl sets SlsUrl field to given value.

### HasSlsUrl

`func (o *ModelRequest) HasSlsUrl() bool`

HasSlsUrl returns a boolean if a field has been set.

### GetAudience

`func (o *ModelRequest) GetAudience() string`

GetAudience returns the Audience field if non-nil, zero value otherwise.

### GetAudienceOk

`func (o *ModelRequest) GetAudienceOk() (*string, bool)`

GetAudienceOk returns a tuple with the Audience field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAudience

`func (o *ModelRequest) SetAudience(v string)`

SetAudience sets Audience field to given value.

### HasAudience

`func (o *ModelRequest) HasAudience() bool`

HasAudience returns a boolean if a field has been set.

### GetIssuerOverride

`func (o *ModelRequest) GetIssuerOverride() string`

GetIssuerOverride returns the IssuerOverride field if non-nil, zero value otherwise.

### GetIssuerOverrideOk

`func (o *ModelRequest) GetIssuerOverrideOk() (*string, bool)`

GetIssuerOverrideOk returns a tuple with the IssuerOverride field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerOverride

`func (o *ModelRequest) SetIssuerOverride(v string)`

SetIssuerOverride sets IssuerOverride field to given value.

### HasIssuerOverride

`func (o *ModelRequest) HasIssuerOverride() bool`

HasIssuerOverride returns a boolean if a field has been set.

### GetAssertionValidNotBefore

`func (o *ModelRequest) GetAssertionValidNotBefore() string`

GetAssertionValidNotBefore returns the AssertionValidNotBefore field if non-nil, zero value otherwise.

### GetAssertionValidNotBeforeOk

`func (o *ModelRequest) GetAssertionValidNotBeforeOk() (*string, bool)`

GetAssertionValidNotBeforeOk returns a tuple with the AssertionValidNotBefore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssertionValidNotBefore

`func (o *ModelRequest) SetAssertionValidNotBefore(v string)`

SetAssertionValidNotBefore sets AssertionValidNotBefore field to given value.

### HasAssertionValidNotBefore

`func (o *ModelRequest) HasAssertionValidNotBefore() bool`

HasAssertionValidNotBefore returns a boolean if a field has been set.

### GetAssertionValidNotOnOrAfter

`func (o *ModelRequest) GetAssertionValidNotOnOrAfter() string`

GetAssertionValidNotOnOrAfter returns the AssertionValidNotOnOrAfter field if non-nil, zero value otherwise.

### GetAssertionValidNotOnOrAfterOk

`func (o *ModelRequest) GetAssertionValidNotOnOrAfterOk() (*string, bool)`

GetAssertionValidNotOnOrAfterOk returns a tuple with the AssertionValidNotOnOrAfter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssertionValidNotOnOrAfter

`func (o *ModelRequest) SetAssertionValidNotOnOrAfter(v string)`

SetAssertionValidNotOnOrAfter sets AssertionValidNotOnOrAfter field to given value.

### HasAssertionValidNotOnOrAfter

`func (o *ModelRequest) HasAssertionValidNotOnOrAfter() bool`

HasAssertionValidNotOnOrAfter returns a boolean if a field has been set.

### GetSessionValidNotOnOrAfter

`func (o *ModelRequest) GetSessionValidNotOnOrAfter() string`

GetSessionValidNotOnOrAfter returns the SessionValidNotOnOrAfter field if non-nil, zero value otherwise.

### GetSessionValidNotOnOrAfterOk

`func (o *ModelRequest) GetSessionValidNotOnOrAfterOk() (*string, bool)`

GetSessionValidNotOnOrAfterOk returns a tuple with the SessionValidNotOnOrAfter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionValidNotOnOrAfter

`func (o *ModelRequest) SetSessionValidNotOnOrAfter(v string)`

SetSessionValidNotOnOrAfter sets SessionValidNotOnOrAfter field to given value.

### HasSessionValidNotOnOrAfter

`func (o *ModelRequest) HasSessionValidNotOnOrAfter() bool`

HasSessionValidNotOnOrAfter returns a boolean if a field has been set.

### GetNameIdMapping

`func (o *ModelRequest) GetNameIdMapping() string`

GetNameIdMapping returns the NameIdMapping field if non-nil, zero value otherwise.

### GetNameIdMappingOk

`func (o *ModelRequest) GetNameIdMappingOk() (*string, bool)`

GetNameIdMappingOk returns a tuple with the NameIdMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNameIdMapping

`func (o *ModelRequest) SetNameIdMapping(v string)`

SetNameIdMapping sets NameIdMapping field to given value.

### HasNameIdMapping

`func (o *ModelRequest) HasNameIdMapping() bool`

HasNameIdMapping returns a boolean if a field has been set.

### SetNameIdMappingNil

`func (o *ModelRequest) SetNameIdMappingNil(b bool)`

 SetNameIdMappingNil sets the value for NameIdMapping to be an explicit nil

### UnsetNameIdMapping
`func (o *ModelRequest) UnsetNameIdMapping()`

UnsetNameIdMapping ensures that no value is present for NameIdMapping, not even an explicit nil
### GetAuthnContextClassRefMapping

`func (o *ModelRequest) GetAuthnContextClassRefMapping() string`

GetAuthnContextClassRefMapping returns the AuthnContextClassRefMapping field if non-nil, zero value otherwise.

### GetAuthnContextClassRefMappingOk

`func (o *ModelRequest) GetAuthnContextClassRefMappingOk() (*string, bool)`

GetAuthnContextClassRefMappingOk returns a tuple with the AuthnContextClassRefMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthnContextClassRefMapping

`func (o *ModelRequest) SetAuthnContextClassRefMapping(v string)`

SetAuthnContextClassRefMapping sets AuthnContextClassRefMapping field to given value.

### HasAuthnContextClassRefMapping

`func (o *ModelRequest) HasAuthnContextClassRefMapping() bool`

HasAuthnContextClassRefMapping returns a boolean if a field has been set.

### SetAuthnContextClassRefMappingNil

`func (o *ModelRequest) SetAuthnContextClassRefMappingNil(b bool)`

 SetAuthnContextClassRefMappingNil sets the value for AuthnContextClassRefMapping to be an explicit nil

### UnsetAuthnContextClassRefMapping
`func (o *ModelRequest) UnsetAuthnContextClassRefMapping()`

UnsetAuthnContextClassRefMapping ensures that no value is present for AuthnContextClassRefMapping, not even an explicit nil
### GetDigestAlgorithm

`func (o *ModelRequest) GetDigestAlgorithm() DigestAlgorithmEnum`

GetDigestAlgorithm returns the DigestAlgorithm field if non-nil, zero value otherwise.

### GetDigestAlgorithmOk

`func (o *ModelRequest) GetDigestAlgorithmOk() (*DigestAlgorithmEnum, bool)`

GetDigestAlgorithmOk returns a tuple with the DigestAlgorithm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDigestAlgorithm

`func (o *ModelRequest) SetDigestAlgorithm(v DigestAlgorithmEnum)`

SetDigestAlgorithm sets DigestAlgorithm field to given value.

### HasDigestAlgorithm

`func (o *ModelRequest) HasDigestAlgorithm() bool`

HasDigestAlgorithm returns a boolean if a field has been set.

### GetSignatureAlgorithm

`func (o *ModelRequest) GetSignatureAlgorithm() SignatureAlgorithmEnum`

GetSignatureAlgorithm returns the SignatureAlgorithm field if non-nil, zero value otherwise.

### GetSignatureAlgorithmOk

`func (o *ModelRequest) GetSignatureAlgorithmOk() (*SignatureAlgorithmEnum, bool)`

GetSignatureAlgorithmOk returns a tuple with the SignatureAlgorithm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignatureAlgorithm

`func (o *ModelRequest) SetSignatureAlgorithm(v SignatureAlgorithmEnum)`

SetSignatureAlgorithm sets SignatureAlgorithm field to given value.

### HasSignatureAlgorithm

`func (o *ModelRequest) HasSignatureAlgorithm() bool`

HasSignatureAlgorithm returns a boolean if a field has been set.

### GetSigningKp

`func (o *ModelRequest) GetSigningKp() string`

GetSigningKp returns the SigningKp field if non-nil, zero value otherwise.

### GetSigningKpOk

`func (o *ModelRequest) GetSigningKpOk() (*string, bool)`

GetSigningKpOk returns a tuple with the SigningKp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSigningKp

`func (o *ModelRequest) SetSigningKp(v string)`

SetSigningKp sets SigningKp field to given value.

### HasSigningKp

`func (o *ModelRequest) HasSigningKp() bool`

HasSigningKp returns a boolean if a field has been set.

### SetSigningKpNil

`func (o *ModelRequest) SetSigningKpNil(b bool)`

 SetSigningKpNil sets the value for SigningKp to be an explicit nil

### UnsetSigningKp
`func (o *ModelRequest) UnsetSigningKp()`

UnsetSigningKp ensures that no value is present for SigningKp, not even an explicit nil
### GetVerificationKp

`func (o *ModelRequest) GetVerificationKp() string`

GetVerificationKp returns the VerificationKp field if non-nil, zero value otherwise.

### GetVerificationKpOk

`func (o *ModelRequest) GetVerificationKpOk() (*string, bool)`

GetVerificationKpOk returns a tuple with the VerificationKp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerificationKp

`func (o *ModelRequest) SetVerificationKp(v string)`

SetVerificationKp sets VerificationKp field to given value.

### HasVerificationKp

`func (o *ModelRequest) HasVerificationKp() bool`

HasVerificationKp returns a boolean if a field has been set.

### SetVerificationKpNil

`func (o *ModelRequest) SetVerificationKpNil(b bool)`

 SetVerificationKpNil sets the value for VerificationKp to be an explicit nil

### UnsetVerificationKp
`func (o *ModelRequest) UnsetVerificationKp()`

UnsetVerificationKp ensures that no value is present for VerificationKp, not even an explicit nil
### GetEncryptionKp

`func (o *ModelRequest) GetEncryptionKp() string`

GetEncryptionKp returns the EncryptionKp field if non-nil, zero value otherwise.

### GetEncryptionKpOk

`func (o *ModelRequest) GetEncryptionKpOk() (*string, bool)`

GetEncryptionKpOk returns a tuple with the EncryptionKp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEncryptionKp

`func (o *ModelRequest) SetEncryptionKp(v string)`

SetEncryptionKp sets EncryptionKp field to given value.

### HasEncryptionKp

`func (o *ModelRequest) HasEncryptionKp() bool`

HasEncryptionKp returns a boolean if a field has been set.

### SetEncryptionKpNil

`func (o *ModelRequest) SetEncryptionKpNil(b bool)`

 SetEncryptionKpNil sets the value for EncryptionKp to be an explicit nil

### UnsetEncryptionKp
`func (o *ModelRequest) UnsetEncryptionKp()`

UnsetEncryptionKp ensures that no value is present for EncryptionKp, not even an explicit nil
### GetEncryptionAlgorithm

`func (o *ModelRequest) GetEncryptionAlgorithm() EncryptionAlgorithmEnum`

GetEncryptionAlgorithm returns the EncryptionAlgorithm field if non-nil, zero value otherwise.

### GetEncryptionAlgorithmOk

`func (o *ModelRequest) GetEncryptionAlgorithmOk() (*EncryptionAlgorithmEnum, bool)`

GetEncryptionAlgorithmOk returns a tuple with the EncryptionAlgorithm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEncryptionAlgorithm

`func (o *ModelRequest) SetEncryptionAlgorithm(v EncryptionAlgorithmEnum)`

SetEncryptionAlgorithm sets EncryptionAlgorithm field to given value.

### HasEncryptionAlgorithm

`func (o *ModelRequest) HasEncryptionAlgorithm() bool`

HasEncryptionAlgorithm returns a boolean if a field has been set.

### GetSignAssertion

`func (o *ModelRequest) GetSignAssertion() bool`

GetSignAssertion returns the SignAssertion field if non-nil, zero value otherwise.

### GetSignAssertionOk

`func (o *ModelRequest) GetSignAssertionOk() (*bool, bool)`

GetSignAssertionOk returns a tuple with the SignAssertion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignAssertion

`func (o *ModelRequest) SetSignAssertion(v bool)`

SetSignAssertion sets SignAssertion field to given value.

### HasSignAssertion

`func (o *ModelRequest) HasSignAssertion() bool`

HasSignAssertion returns a boolean if a field has been set.

### GetSignResponse

`func (o *ModelRequest) GetSignResponse() bool`

GetSignResponse returns the SignResponse field if non-nil, zero value otherwise.

### GetSignResponseOk

`func (o *ModelRequest) GetSignResponseOk() (*bool, bool)`

GetSignResponseOk returns a tuple with the SignResponse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignResponse

`func (o *ModelRequest) SetSignResponse(v bool)`

SetSignResponse sets SignResponse field to given value.

### HasSignResponse

`func (o *ModelRequest) HasSignResponse() bool`

HasSignResponse returns a boolean if a field has been set.

### GetSignLogoutRequest

`func (o *ModelRequest) GetSignLogoutRequest() bool`

GetSignLogoutRequest returns the SignLogoutRequest field if non-nil, zero value otherwise.

### GetSignLogoutRequestOk

`func (o *ModelRequest) GetSignLogoutRequestOk() (*bool, bool)`

GetSignLogoutRequestOk returns a tuple with the SignLogoutRequest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignLogoutRequest

`func (o *ModelRequest) SetSignLogoutRequest(v bool)`

SetSignLogoutRequest sets SignLogoutRequest field to given value.

### HasSignLogoutRequest

`func (o *ModelRequest) HasSignLogoutRequest() bool`

HasSignLogoutRequest returns a boolean if a field has been set.

### GetSignLogoutResponse

`func (o *ModelRequest) GetSignLogoutResponse() bool`

GetSignLogoutResponse returns the SignLogoutResponse field if non-nil, zero value otherwise.

### GetSignLogoutResponseOk

`func (o *ModelRequest) GetSignLogoutResponseOk() (*bool, bool)`

GetSignLogoutResponseOk returns a tuple with the SignLogoutResponse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSignLogoutResponse

`func (o *ModelRequest) SetSignLogoutResponse(v bool)`

SetSignLogoutResponse sets SignLogoutResponse field to given value.

### HasSignLogoutResponse

`func (o *ModelRequest) HasSignLogoutResponse() bool`

HasSignLogoutResponse returns a boolean if a field has been set.

### GetIgnoreForceAuthn

`func (o *ModelRequest) GetIgnoreForceAuthn() bool`

GetIgnoreForceAuthn returns the IgnoreForceAuthn field if non-nil, zero value otherwise.

### GetIgnoreForceAuthnOk

`func (o *ModelRequest) GetIgnoreForceAuthnOk() (*bool, bool)`

GetIgnoreForceAuthnOk returns a tuple with the IgnoreForceAuthn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIgnoreForceAuthn

`func (o *ModelRequest) SetIgnoreForceAuthn(v bool)`

SetIgnoreForceAuthn sets IgnoreForceAuthn field to given value.

### HasIgnoreForceAuthn

`func (o *ModelRequest) HasIgnoreForceAuthn() bool`

HasIgnoreForceAuthn returns a boolean if a field has been set.

### GetSpBinding

`func (o *ModelRequest) GetSpBinding() SAMLBindingsEnum`

GetSpBinding returns the SpBinding field if non-nil, zero value otherwise.

### GetSpBindingOk

`func (o *ModelRequest) GetSpBindingOk() (*SAMLBindingsEnum, bool)`

GetSpBindingOk returns a tuple with the SpBinding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSpBinding

`func (o *ModelRequest) SetSpBinding(v SAMLBindingsEnum)`

SetSpBinding sets SpBinding field to given value.

### HasSpBinding

`func (o *ModelRequest) HasSpBinding() bool`

HasSpBinding returns a boolean if a field has been set.

### GetSlsBinding

`func (o *ModelRequest) GetSlsBinding() SAMLBindingsEnum`

GetSlsBinding returns the SlsBinding field if non-nil, zero value otherwise.

### GetSlsBindingOk

`func (o *ModelRequest) GetSlsBindingOk() (*SAMLBindingsEnum, bool)`

GetSlsBindingOk returns a tuple with the SlsBinding field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlsBinding

`func (o *ModelRequest) SetSlsBinding(v SAMLBindingsEnum)`

SetSlsBinding sets SlsBinding field to given value.

### HasSlsBinding

`func (o *ModelRequest) HasSlsBinding() bool`

HasSlsBinding returns a boolean if a field has been set.

### GetDefaultRelayState

`func (o *ModelRequest) GetDefaultRelayState() string`

GetDefaultRelayState returns the DefaultRelayState field if non-nil, zero value otherwise.

### GetDefaultRelayStateOk

`func (o *ModelRequest) GetDefaultRelayStateOk() (*string, bool)`

GetDefaultRelayStateOk returns a tuple with the DefaultRelayState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultRelayState

`func (o *ModelRequest) SetDefaultRelayState(v string)`

SetDefaultRelayState sets DefaultRelayState field to given value.

### HasDefaultRelayState

`func (o *ModelRequest) HasDefaultRelayState() bool`

HasDefaultRelayState returns a boolean if a field has been set.

### GetDefaultNameIdPolicy

`func (o *ModelRequest) GetDefaultNameIdPolicy() SAMLNameIDPolicyEnum`

GetDefaultNameIdPolicy returns the DefaultNameIdPolicy field if non-nil, zero value otherwise.

### GetDefaultNameIdPolicyOk

`func (o *ModelRequest) GetDefaultNameIdPolicyOk() (*SAMLNameIDPolicyEnum, bool)`

GetDefaultNameIdPolicyOk returns a tuple with the DefaultNameIdPolicy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefaultNameIdPolicy

`func (o *ModelRequest) SetDefaultNameIdPolicy(v SAMLNameIDPolicyEnum)`

SetDefaultNameIdPolicy sets DefaultNameIdPolicy field to given value.

### HasDefaultNameIdPolicy

`func (o *ModelRequest) HasDefaultNameIdPolicy() bool`

HasDefaultNameIdPolicy returns a boolean if a field has been set.

### GetUrl

`func (o *ModelRequest) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *ModelRequest) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *ModelRequest) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetVerifyCertificates

`func (o *ModelRequest) GetVerifyCertificates() bool`

GetVerifyCertificates returns the VerifyCertificates field if non-nil, zero value otherwise.

### GetVerifyCertificatesOk

`func (o *ModelRequest) GetVerifyCertificatesOk() (*bool, bool)`

GetVerifyCertificatesOk returns a tuple with the VerifyCertificates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVerifyCertificates

`func (o *ModelRequest) SetVerifyCertificates(v bool)`

SetVerifyCertificates sets VerifyCertificates field to given value.

### HasVerifyCertificates

`func (o *ModelRequest) HasVerifyCertificates() bool`

HasVerifyCertificates returns a boolean if a field has been set.

### GetToken

`func (o *ModelRequest) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ModelRequest) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ModelRequest) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *ModelRequest) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetAuthBasicUser

`func (o *ModelRequest) GetAuthBasicUser() string`

GetAuthBasicUser returns the AuthBasicUser field if non-nil, zero value otherwise.

### GetAuthBasicUserOk

`func (o *ModelRequest) GetAuthBasicUserOk() (*string, bool)`

GetAuthBasicUserOk returns a tuple with the AuthBasicUser field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthBasicUser

`func (o *ModelRequest) SetAuthBasicUser(v string)`

SetAuthBasicUser sets AuthBasicUser field to given value.

### HasAuthBasicUser

`func (o *ModelRequest) HasAuthBasicUser() bool`

HasAuthBasicUser returns a boolean if a field has been set.

### GetAuthBasicPassword

`func (o *ModelRequest) GetAuthBasicPassword() string`

GetAuthBasicPassword returns the AuthBasicPassword field if non-nil, zero value otherwise.

### GetAuthBasicPasswordOk

`func (o *ModelRequest) GetAuthBasicPasswordOk() (*string, bool)`

GetAuthBasicPasswordOk returns a tuple with the AuthBasicPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthBasicPassword

`func (o *ModelRequest) SetAuthBasicPassword(v string)`

SetAuthBasicPassword sets AuthBasicPassword field to given value.

### HasAuthBasicPassword

`func (o *ModelRequest) HasAuthBasicPassword() bool`

HasAuthBasicPassword returns a boolean if a field has been set.

### GetAuthOauth

`func (o *ModelRequest) GetAuthOauth() string`

GetAuthOauth returns the AuthOauth field if non-nil, zero value otherwise.

### GetAuthOauthOk

`func (o *ModelRequest) GetAuthOauthOk() (*string, bool)`

GetAuthOauthOk returns a tuple with the AuthOauth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthOauth

`func (o *ModelRequest) SetAuthOauth(v string)`

SetAuthOauth sets AuthOauth field to given value.

### HasAuthOauth

`func (o *ModelRequest) HasAuthOauth() bool`

HasAuthOauth returns a boolean if a field has been set.

### SetAuthOauthNil

`func (o *ModelRequest) SetAuthOauthNil(b bool)`

 SetAuthOauthNil sets the value for AuthOauth to be an explicit nil

### UnsetAuthOauth
`func (o *ModelRequest) UnsetAuthOauth()`

UnsetAuthOauth ensures that no value is present for AuthOauth, not even an explicit nil
### GetAuthOauthParams

`func (o *ModelRequest) GetAuthOauthParams() map[string]map[string]interface{}`

GetAuthOauthParams returns the AuthOauthParams field if non-nil, zero value otherwise.

### GetAuthOauthParamsOk

`func (o *ModelRequest) GetAuthOauthParamsOk() (*map[string]map[string]interface{}, bool)`

GetAuthOauthParamsOk returns a tuple with the AuthOauthParams field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthOauthParams

`func (o *ModelRequest) SetAuthOauthParams(v map[string]map[string]interface{})`

SetAuthOauthParams sets AuthOauthParams field to given value.

### HasAuthOauthParams

`func (o *ModelRequest) HasAuthOauthParams() bool`

HasAuthOauthParams returns a boolean if a field has been set.

### GetCompatibilityMode

`func (o *ModelRequest) GetCompatibilityMode() CompatibilityModeEnum`

GetCompatibilityMode returns the CompatibilityMode field if non-nil, zero value otherwise.

### GetCompatibilityModeOk

`func (o *ModelRequest) GetCompatibilityModeOk() (*CompatibilityModeEnum, bool)`

GetCompatibilityModeOk returns a tuple with the CompatibilityMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompatibilityMode

`func (o *ModelRequest) SetCompatibilityMode(v CompatibilityModeEnum)`

SetCompatibilityMode sets CompatibilityMode field to given value.

### HasCompatibilityMode

`func (o *ModelRequest) HasCompatibilityMode() bool`

HasCompatibilityMode returns a boolean if a field has been set.

### GetServiceProviderConfigCacheTimeout

`func (o *ModelRequest) GetServiceProviderConfigCacheTimeout() string`

GetServiceProviderConfigCacheTimeout returns the ServiceProviderConfigCacheTimeout field if non-nil, zero value otherwise.

### GetServiceProviderConfigCacheTimeoutOk

`func (o *ModelRequest) GetServiceProviderConfigCacheTimeoutOk() (*string, bool)`

GetServiceProviderConfigCacheTimeoutOk returns a tuple with the ServiceProviderConfigCacheTimeout field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceProviderConfigCacheTimeout

`func (o *ModelRequest) SetServiceProviderConfigCacheTimeout(v string)`

SetServiceProviderConfigCacheTimeout sets ServiceProviderConfigCacheTimeout field to given value.

### HasServiceProviderConfigCacheTimeout

`func (o *ModelRequest) HasServiceProviderConfigCacheTimeout() bool`

HasServiceProviderConfigCacheTimeout returns a boolean if a field has been set.

### GetGroupFilters

`func (o *ModelRequest) GetGroupFilters() []string`

GetGroupFilters returns the GroupFilters field if non-nil, zero value otherwise.

### GetGroupFiltersOk

`func (o *ModelRequest) GetGroupFiltersOk() (*[]string, bool)`

GetGroupFiltersOk returns a tuple with the GroupFilters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGroupFilters

`func (o *ModelRequest) SetGroupFilters(v []string)`

SetGroupFilters sets GroupFilters field to given value.

### HasGroupFilters

`func (o *ModelRequest) HasGroupFilters() bool`

HasGroupFilters returns a boolean if a field has been set.

### GetOidcAuthProviders

`func (o *ModelRequest) GetOidcAuthProviders() []int32`

GetOidcAuthProviders returns the OidcAuthProviders field if non-nil, zero value otherwise.

### GetOidcAuthProvidersOk

`func (o *ModelRequest) GetOidcAuthProvidersOk() (*[]int32, bool)`

GetOidcAuthProvidersOk returns a tuple with the OidcAuthProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOidcAuthProviders

`func (o *ModelRequest) SetOidcAuthProviders(v []int32)`

SetOidcAuthProviders sets OidcAuthProviders field to given value.

### HasOidcAuthProviders

`func (o *ModelRequest) HasOidcAuthProviders() bool`

HasOidcAuthProviders returns a boolean if a field has been set.

### GetEventRetention

`func (o *ModelRequest) GetEventRetention() string`

GetEventRetention returns the EventRetention field if non-nil, zero value otherwise.

### GetEventRetentionOk

`func (o *ModelRequest) GetEventRetentionOk() (*string, bool)`

GetEventRetentionOk returns a tuple with the EventRetention field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEventRetention

`func (o *ModelRequest) SetEventRetention(v string)`

SetEventRetention sets EventRetention field to given value.

### HasEventRetention

`func (o *ModelRequest) HasEventRetention() bool`

HasEventRetention returns a boolean if a field has been set.

### GetPushVerifyCertificates

`func (o *ModelRequest) GetPushVerifyCertificates() bool`

GetPushVerifyCertificates returns the PushVerifyCertificates field if non-nil, zero value otherwise.

### GetPushVerifyCertificatesOk

`func (o *ModelRequest) GetPushVerifyCertificatesOk() (*bool, bool)`

GetPushVerifyCertificatesOk returns a tuple with the PushVerifyCertificates field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPushVerifyCertificates

`func (o *ModelRequest) SetPushVerifyCertificates(v bool)`

SetPushVerifyCertificates sets PushVerifyCertificates field to given value.

### HasPushVerifyCertificates

`func (o *ModelRequest) HasPushVerifyCertificates() bool`

HasPushVerifyCertificates returns a boolean if a field has been set.

### GetReplyUrl

`func (o *ModelRequest) GetReplyUrl() string`

GetReplyUrl returns the ReplyUrl field if non-nil, zero value otherwise.

### GetReplyUrlOk

`func (o *ModelRequest) GetReplyUrlOk() (*string, bool)`

GetReplyUrlOk returns a tuple with the ReplyUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReplyUrl

`func (o *ModelRequest) SetReplyUrl(v string)`

SetReplyUrl sets ReplyUrl field to given value.


### GetWtrealm

`func (o *ModelRequest) GetWtrealm() string`

GetWtrealm returns the Wtrealm field if non-nil, zero value otherwise.

### GetWtrealmOk

`func (o *ModelRequest) GetWtrealmOk() (*string, bool)`

GetWtrealmOk returns a tuple with the Wtrealm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWtrealm

`func (o *ModelRequest) SetWtrealm(v string)`

SetWtrealm sets Wtrealm field to given value.


### GetSamlVersion

`func (o *ModelRequest) GetSamlVersion() WSFedSAMLVersionEnum`

GetSamlVersion returns the SamlVersion field if non-nil, zero value otherwise.

### GetSamlVersionOk

`func (o *ModelRequest) GetSamlVersionOk() (*WSFedSAMLVersionEnum, bool)`

GetSamlVersionOk returns a tuple with the SamlVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSamlVersion

`func (o *ModelRequest) SetSamlVersion(v WSFedSAMLVersionEnum)`

SetSamlVersion sets SamlVersion field to given value.

### HasSamlVersion

`func (o *ModelRequest) HasSamlVersion() bool`

HasSamlVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


