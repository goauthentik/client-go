# PatchedOAuth2ProviderRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**AuthenticationFlow** | Pointer to **NullableString** | Flow used for authentication when the associated application is accessed by an un-authenticated user. | [optional] 
**AuthorizationFlow** | Pointer to **string** | Flow used when authorizing this provider. | [optional] 
**InvalidationFlow** | Pointer to **string** | Flow used ending the session from a provider. | [optional] 
**PropertyMappings** | Pointer to **[]string** |  | [optional] 
**ClientType** | Pointer to [**ClientTypeEnum**](ClientTypeEnum.md) | Confidential clients are capable of maintaining the confidentiality of their credentials. Public clients are incapable | [optional] 
**GrantTypes** | Pointer to [**[]GrantTypeEnum**](GrantTypeEnum.md) |  | [optional] 
**ClientId** | Pointer to **string** |  | [optional] 
**ClientSecret** | Pointer to **string** |  | [optional] 
**AccessCodeValidity** | Pointer to **string** | Access codes not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**AccessTokenValidity** | Pointer to **string** | Tokens not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**RefreshTokenValidity** | Pointer to **string** | Tokens not valid on or after current time + this value (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**RefreshTokenThreshold** | Pointer to **string** | When refreshing a token, if the refresh token is valid for less than this duration, it will be renewed. When set to seconds&#x3D;0, token will always be renewed. (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**RefreshTokenRevokeFamilyOnReuse** | Pointer to **bool** | When a refresh token which has already been rotated is used again, revoke all refresh and access tokens issued from the same authorization. Reuse indicates that the token may have been stolen. | [optional] 
**RefreshTokenReuseGracePeriod** | Pointer to **string** | Allow the most recently rotated refresh token to be used again for this duration without revoking its family, for clients which retry or send concurrent refresh requests. Only applies when revoking the family on reuse is enabled. (Format: hours&#x3D;1;minutes&#x3D;2;seconds&#x3D;3). | [optional] 
**IncludeClaimsInIdToken** | Pointer to **bool** | Include User claims from scopes in the id_token, for applications that don&#39;t access the userinfo endpoint. | [optional] 
**SigningKey** | Pointer to **NullableString** | Key used to sign the tokens. | [optional] 
**EncryptionKey** | Pointer to **NullableString** | Key used to encrypt the tokens. When set, tokens will be encrypted and returned as JWEs. | [optional] 
**RedirectUris** | Pointer to [**[]RedirectURIRequest**](RedirectURIRequest.md) |  | [optional] 
**LogoutUri** | Pointer to **string** |  | [optional] 
**LogoutMethod** | Pointer to [**OAuth2ProviderLogoutMethodEnum**](OAuth2ProviderLogoutMethodEnum.md) | Backchannel logs out with server to server calls. Frontchannel uses iframes in your browser | [optional] 
**SubMode** | Pointer to [**SubModeEnum**](SubModeEnum.md) | Configure what data should be used as unique User Identifier. For most cases, the default should be fine. | [optional] 
**IssuerMode** | Pointer to [**IssuerModeEnum**](IssuerModeEnum.md) | Configure how the issuer field of the ID Token should be filled. | [optional] 
**JwtFederationSources** | Pointer to **[]string** |  | [optional] 
**JwtFederationProviders** | Pointer to **[]int32** |  | [optional] 

## Methods

### NewPatchedOAuth2ProviderRequest

`func NewPatchedOAuth2ProviderRequest() *PatchedOAuth2ProviderRequest`

NewPatchedOAuth2ProviderRequest instantiates a new PatchedOAuth2ProviderRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedOAuth2ProviderRequestWithDefaults

`func NewPatchedOAuth2ProviderRequestWithDefaults() *PatchedOAuth2ProviderRequest`

NewPatchedOAuth2ProviderRequestWithDefaults instantiates a new PatchedOAuth2ProviderRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedOAuth2ProviderRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedOAuth2ProviderRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedOAuth2ProviderRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedOAuth2ProviderRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetAuthenticationFlow

`func (o *PatchedOAuth2ProviderRequest) GetAuthenticationFlow() string`

GetAuthenticationFlow returns the AuthenticationFlow field if non-nil, zero value otherwise.

### GetAuthenticationFlowOk

`func (o *PatchedOAuth2ProviderRequest) GetAuthenticationFlowOk() (*string, bool)`

GetAuthenticationFlowOk returns a tuple with the AuthenticationFlow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthenticationFlow

`func (o *PatchedOAuth2ProviderRequest) SetAuthenticationFlow(v string)`

SetAuthenticationFlow sets AuthenticationFlow field to given value.

### HasAuthenticationFlow

`func (o *PatchedOAuth2ProviderRequest) HasAuthenticationFlow() bool`

HasAuthenticationFlow returns a boolean if a field has been set.

### SetAuthenticationFlowNil

`func (o *PatchedOAuth2ProviderRequest) SetAuthenticationFlowNil(b bool)`

 SetAuthenticationFlowNil sets the value for AuthenticationFlow to be an explicit nil

### UnsetAuthenticationFlow
`func (o *PatchedOAuth2ProviderRequest) UnsetAuthenticationFlow()`

UnsetAuthenticationFlow ensures that no value is present for AuthenticationFlow, not even an explicit nil
### GetAuthorizationFlow

`func (o *PatchedOAuth2ProviderRequest) GetAuthorizationFlow() string`

GetAuthorizationFlow returns the AuthorizationFlow field if non-nil, zero value otherwise.

### GetAuthorizationFlowOk

`func (o *PatchedOAuth2ProviderRequest) GetAuthorizationFlowOk() (*string, bool)`

GetAuthorizationFlowOk returns a tuple with the AuthorizationFlow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthorizationFlow

`func (o *PatchedOAuth2ProviderRequest) SetAuthorizationFlow(v string)`

SetAuthorizationFlow sets AuthorizationFlow field to given value.

### HasAuthorizationFlow

`func (o *PatchedOAuth2ProviderRequest) HasAuthorizationFlow() bool`

HasAuthorizationFlow returns a boolean if a field has been set.

### GetInvalidationFlow

`func (o *PatchedOAuth2ProviderRequest) GetInvalidationFlow() string`

GetInvalidationFlow returns the InvalidationFlow field if non-nil, zero value otherwise.

### GetInvalidationFlowOk

`func (o *PatchedOAuth2ProviderRequest) GetInvalidationFlowOk() (*string, bool)`

GetInvalidationFlowOk returns a tuple with the InvalidationFlow field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInvalidationFlow

`func (o *PatchedOAuth2ProviderRequest) SetInvalidationFlow(v string)`

SetInvalidationFlow sets InvalidationFlow field to given value.

### HasInvalidationFlow

`func (o *PatchedOAuth2ProviderRequest) HasInvalidationFlow() bool`

HasInvalidationFlow returns a boolean if a field has been set.

### GetPropertyMappings

`func (o *PatchedOAuth2ProviderRequest) GetPropertyMappings() []string`

GetPropertyMappings returns the PropertyMappings field if non-nil, zero value otherwise.

### GetPropertyMappingsOk

`func (o *PatchedOAuth2ProviderRequest) GetPropertyMappingsOk() (*[]string, bool)`

GetPropertyMappingsOk returns a tuple with the PropertyMappings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPropertyMappings

`func (o *PatchedOAuth2ProviderRequest) SetPropertyMappings(v []string)`

SetPropertyMappings sets PropertyMappings field to given value.

### HasPropertyMappings

`func (o *PatchedOAuth2ProviderRequest) HasPropertyMappings() bool`

HasPropertyMappings returns a boolean if a field has been set.

### GetClientType

`func (o *PatchedOAuth2ProviderRequest) GetClientType() ClientTypeEnum`

GetClientType returns the ClientType field if non-nil, zero value otherwise.

### GetClientTypeOk

`func (o *PatchedOAuth2ProviderRequest) GetClientTypeOk() (*ClientTypeEnum, bool)`

GetClientTypeOk returns a tuple with the ClientType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientType

`func (o *PatchedOAuth2ProviderRequest) SetClientType(v ClientTypeEnum)`

SetClientType sets ClientType field to given value.

### HasClientType

`func (o *PatchedOAuth2ProviderRequest) HasClientType() bool`

HasClientType returns a boolean if a field has been set.

### GetGrantTypes

`func (o *PatchedOAuth2ProviderRequest) GetGrantTypes() []GrantTypeEnum`

GetGrantTypes returns the GrantTypes field if non-nil, zero value otherwise.

### GetGrantTypesOk

`func (o *PatchedOAuth2ProviderRequest) GetGrantTypesOk() (*[]GrantTypeEnum, bool)`

GetGrantTypesOk returns a tuple with the GrantTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGrantTypes

`func (o *PatchedOAuth2ProviderRequest) SetGrantTypes(v []GrantTypeEnum)`

SetGrantTypes sets GrantTypes field to given value.

### HasGrantTypes

`func (o *PatchedOAuth2ProviderRequest) HasGrantTypes() bool`

HasGrantTypes returns a boolean if a field has been set.

### GetClientId

`func (o *PatchedOAuth2ProviderRequest) GetClientId() string`

GetClientId returns the ClientId field if non-nil, zero value otherwise.

### GetClientIdOk

`func (o *PatchedOAuth2ProviderRequest) GetClientIdOk() (*string, bool)`

GetClientIdOk returns a tuple with the ClientId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientId

`func (o *PatchedOAuth2ProviderRequest) SetClientId(v string)`

SetClientId sets ClientId field to given value.

### HasClientId

`func (o *PatchedOAuth2ProviderRequest) HasClientId() bool`

HasClientId returns a boolean if a field has been set.

### GetClientSecret

`func (o *PatchedOAuth2ProviderRequest) GetClientSecret() string`

GetClientSecret returns the ClientSecret field if non-nil, zero value otherwise.

### GetClientSecretOk

`func (o *PatchedOAuth2ProviderRequest) GetClientSecretOk() (*string, bool)`

GetClientSecretOk returns a tuple with the ClientSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientSecret

`func (o *PatchedOAuth2ProviderRequest) SetClientSecret(v string)`

SetClientSecret sets ClientSecret field to given value.

### HasClientSecret

`func (o *PatchedOAuth2ProviderRequest) HasClientSecret() bool`

HasClientSecret returns a boolean if a field has been set.

### GetAccessCodeValidity

`func (o *PatchedOAuth2ProviderRequest) GetAccessCodeValidity() string`

GetAccessCodeValidity returns the AccessCodeValidity field if non-nil, zero value otherwise.

### GetAccessCodeValidityOk

`func (o *PatchedOAuth2ProviderRequest) GetAccessCodeValidityOk() (*string, bool)`

GetAccessCodeValidityOk returns a tuple with the AccessCodeValidity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessCodeValidity

`func (o *PatchedOAuth2ProviderRequest) SetAccessCodeValidity(v string)`

SetAccessCodeValidity sets AccessCodeValidity field to given value.

### HasAccessCodeValidity

`func (o *PatchedOAuth2ProviderRequest) HasAccessCodeValidity() bool`

HasAccessCodeValidity returns a boolean if a field has been set.

### GetAccessTokenValidity

`func (o *PatchedOAuth2ProviderRequest) GetAccessTokenValidity() string`

GetAccessTokenValidity returns the AccessTokenValidity field if non-nil, zero value otherwise.

### GetAccessTokenValidityOk

`func (o *PatchedOAuth2ProviderRequest) GetAccessTokenValidityOk() (*string, bool)`

GetAccessTokenValidityOk returns a tuple with the AccessTokenValidity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessTokenValidity

`func (o *PatchedOAuth2ProviderRequest) SetAccessTokenValidity(v string)`

SetAccessTokenValidity sets AccessTokenValidity field to given value.

### HasAccessTokenValidity

`func (o *PatchedOAuth2ProviderRequest) HasAccessTokenValidity() bool`

HasAccessTokenValidity returns a boolean if a field has been set.

### GetRefreshTokenValidity

`func (o *PatchedOAuth2ProviderRequest) GetRefreshTokenValidity() string`

GetRefreshTokenValidity returns the RefreshTokenValidity field if non-nil, zero value otherwise.

### GetRefreshTokenValidityOk

`func (o *PatchedOAuth2ProviderRequest) GetRefreshTokenValidityOk() (*string, bool)`

GetRefreshTokenValidityOk returns a tuple with the RefreshTokenValidity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenValidity

`func (o *PatchedOAuth2ProviderRequest) SetRefreshTokenValidity(v string)`

SetRefreshTokenValidity sets RefreshTokenValidity field to given value.

### HasRefreshTokenValidity

`func (o *PatchedOAuth2ProviderRequest) HasRefreshTokenValidity() bool`

HasRefreshTokenValidity returns a boolean if a field has been set.

### GetRefreshTokenThreshold

`func (o *PatchedOAuth2ProviderRequest) GetRefreshTokenThreshold() string`

GetRefreshTokenThreshold returns the RefreshTokenThreshold field if non-nil, zero value otherwise.

### GetRefreshTokenThresholdOk

`func (o *PatchedOAuth2ProviderRequest) GetRefreshTokenThresholdOk() (*string, bool)`

GetRefreshTokenThresholdOk returns a tuple with the RefreshTokenThreshold field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenThreshold

`func (o *PatchedOAuth2ProviderRequest) SetRefreshTokenThreshold(v string)`

SetRefreshTokenThreshold sets RefreshTokenThreshold field to given value.

### HasRefreshTokenThreshold

`func (o *PatchedOAuth2ProviderRequest) HasRefreshTokenThreshold() bool`

HasRefreshTokenThreshold returns a boolean if a field has been set.

### GetRefreshTokenRevokeFamilyOnReuse

`func (o *PatchedOAuth2ProviderRequest) GetRefreshTokenRevokeFamilyOnReuse() bool`

GetRefreshTokenRevokeFamilyOnReuse returns the RefreshTokenRevokeFamilyOnReuse field if non-nil, zero value otherwise.

### GetRefreshTokenRevokeFamilyOnReuseOk

`func (o *PatchedOAuth2ProviderRequest) GetRefreshTokenRevokeFamilyOnReuseOk() (*bool, bool)`

GetRefreshTokenRevokeFamilyOnReuseOk returns a tuple with the RefreshTokenRevokeFamilyOnReuse field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenRevokeFamilyOnReuse

`func (o *PatchedOAuth2ProviderRequest) SetRefreshTokenRevokeFamilyOnReuse(v bool)`

SetRefreshTokenRevokeFamilyOnReuse sets RefreshTokenRevokeFamilyOnReuse field to given value.

### HasRefreshTokenRevokeFamilyOnReuse

`func (o *PatchedOAuth2ProviderRequest) HasRefreshTokenRevokeFamilyOnReuse() bool`

HasRefreshTokenRevokeFamilyOnReuse returns a boolean if a field has been set.

### GetRefreshTokenReuseGracePeriod

`func (o *PatchedOAuth2ProviderRequest) GetRefreshTokenReuseGracePeriod() string`

GetRefreshTokenReuseGracePeriod returns the RefreshTokenReuseGracePeriod field if non-nil, zero value otherwise.

### GetRefreshTokenReuseGracePeriodOk

`func (o *PatchedOAuth2ProviderRequest) GetRefreshTokenReuseGracePeriodOk() (*string, bool)`

GetRefreshTokenReuseGracePeriodOk returns a tuple with the RefreshTokenReuseGracePeriod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshTokenReuseGracePeriod

`func (o *PatchedOAuth2ProviderRequest) SetRefreshTokenReuseGracePeriod(v string)`

SetRefreshTokenReuseGracePeriod sets RefreshTokenReuseGracePeriod field to given value.

### HasRefreshTokenReuseGracePeriod

`func (o *PatchedOAuth2ProviderRequest) HasRefreshTokenReuseGracePeriod() bool`

HasRefreshTokenReuseGracePeriod returns a boolean if a field has been set.

### GetIncludeClaimsInIdToken

`func (o *PatchedOAuth2ProviderRequest) GetIncludeClaimsInIdToken() bool`

GetIncludeClaimsInIdToken returns the IncludeClaimsInIdToken field if non-nil, zero value otherwise.

### GetIncludeClaimsInIdTokenOk

`func (o *PatchedOAuth2ProviderRequest) GetIncludeClaimsInIdTokenOk() (*bool, bool)`

GetIncludeClaimsInIdTokenOk returns a tuple with the IncludeClaimsInIdToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIncludeClaimsInIdToken

`func (o *PatchedOAuth2ProviderRequest) SetIncludeClaimsInIdToken(v bool)`

SetIncludeClaimsInIdToken sets IncludeClaimsInIdToken field to given value.

### HasIncludeClaimsInIdToken

`func (o *PatchedOAuth2ProviderRequest) HasIncludeClaimsInIdToken() bool`

HasIncludeClaimsInIdToken returns a boolean if a field has been set.

### GetSigningKey

`func (o *PatchedOAuth2ProviderRequest) GetSigningKey() string`

GetSigningKey returns the SigningKey field if non-nil, zero value otherwise.

### GetSigningKeyOk

`func (o *PatchedOAuth2ProviderRequest) GetSigningKeyOk() (*string, bool)`

GetSigningKeyOk returns a tuple with the SigningKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSigningKey

`func (o *PatchedOAuth2ProviderRequest) SetSigningKey(v string)`

SetSigningKey sets SigningKey field to given value.

### HasSigningKey

`func (o *PatchedOAuth2ProviderRequest) HasSigningKey() bool`

HasSigningKey returns a boolean if a field has been set.

### SetSigningKeyNil

`func (o *PatchedOAuth2ProviderRequest) SetSigningKeyNil(b bool)`

 SetSigningKeyNil sets the value for SigningKey to be an explicit nil

### UnsetSigningKey
`func (o *PatchedOAuth2ProviderRequest) UnsetSigningKey()`

UnsetSigningKey ensures that no value is present for SigningKey, not even an explicit nil
### GetEncryptionKey

`func (o *PatchedOAuth2ProviderRequest) GetEncryptionKey() string`

GetEncryptionKey returns the EncryptionKey field if non-nil, zero value otherwise.

### GetEncryptionKeyOk

`func (o *PatchedOAuth2ProviderRequest) GetEncryptionKeyOk() (*string, bool)`

GetEncryptionKeyOk returns a tuple with the EncryptionKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEncryptionKey

`func (o *PatchedOAuth2ProviderRequest) SetEncryptionKey(v string)`

SetEncryptionKey sets EncryptionKey field to given value.

### HasEncryptionKey

`func (o *PatchedOAuth2ProviderRequest) HasEncryptionKey() bool`

HasEncryptionKey returns a boolean if a field has been set.

### SetEncryptionKeyNil

`func (o *PatchedOAuth2ProviderRequest) SetEncryptionKeyNil(b bool)`

 SetEncryptionKeyNil sets the value for EncryptionKey to be an explicit nil

### UnsetEncryptionKey
`func (o *PatchedOAuth2ProviderRequest) UnsetEncryptionKey()`

UnsetEncryptionKey ensures that no value is present for EncryptionKey, not even an explicit nil
### GetRedirectUris

`func (o *PatchedOAuth2ProviderRequest) GetRedirectUris() []RedirectURIRequest`

GetRedirectUris returns the RedirectUris field if non-nil, zero value otherwise.

### GetRedirectUrisOk

`func (o *PatchedOAuth2ProviderRequest) GetRedirectUrisOk() (*[]RedirectURIRequest, bool)`

GetRedirectUrisOk returns a tuple with the RedirectUris field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirectUris

`func (o *PatchedOAuth2ProviderRequest) SetRedirectUris(v []RedirectURIRequest)`

SetRedirectUris sets RedirectUris field to given value.

### HasRedirectUris

`func (o *PatchedOAuth2ProviderRequest) HasRedirectUris() bool`

HasRedirectUris returns a boolean if a field has been set.

### GetLogoutUri

`func (o *PatchedOAuth2ProviderRequest) GetLogoutUri() string`

GetLogoutUri returns the LogoutUri field if non-nil, zero value otherwise.

### GetLogoutUriOk

`func (o *PatchedOAuth2ProviderRequest) GetLogoutUriOk() (*string, bool)`

GetLogoutUriOk returns a tuple with the LogoutUri field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoutUri

`func (o *PatchedOAuth2ProviderRequest) SetLogoutUri(v string)`

SetLogoutUri sets LogoutUri field to given value.

### HasLogoutUri

`func (o *PatchedOAuth2ProviderRequest) HasLogoutUri() bool`

HasLogoutUri returns a boolean if a field has been set.

### GetLogoutMethod

`func (o *PatchedOAuth2ProviderRequest) GetLogoutMethod() OAuth2ProviderLogoutMethodEnum`

GetLogoutMethod returns the LogoutMethod field if non-nil, zero value otherwise.

### GetLogoutMethodOk

`func (o *PatchedOAuth2ProviderRequest) GetLogoutMethodOk() (*OAuth2ProviderLogoutMethodEnum, bool)`

GetLogoutMethodOk returns a tuple with the LogoutMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogoutMethod

`func (o *PatchedOAuth2ProviderRequest) SetLogoutMethod(v OAuth2ProviderLogoutMethodEnum)`

SetLogoutMethod sets LogoutMethod field to given value.

### HasLogoutMethod

`func (o *PatchedOAuth2ProviderRequest) HasLogoutMethod() bool`

HasLogoutMethod returns a boolean if a field has been set.

### GetSubMode

`func (o *PatchedOAuth2ProviderRequest) GetSubMode() SubModeEnum`

GetSubMode returns the SubMode field if non-nil, zero value otherwise.

### GetSubModeOk

`func (o *PatchedOAuth2ProviderRequest) GetSubModeOk() (*SubModeEnum, bool)`

GetSubModeOk returns a tuple with the SubMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubMode

`func (o *PatchedOAuth2ProviderRequest) SetSubMode(v SubModeEnum)`

SetSubMode sets SubMode field to given value.

### HasSubMode

`func (o *PatchedOAuth2ProviderRequest) HasSubMode() bool`

HasSubMode returns a boolean if a field has been set.

### GetIssuerMode

`func (o *PatchedOAuth2ProviderRequest) GetIssuerMode() IssuerModeEnum`

GetIssuerMode returns the IssuerMode field if non-nil, zero value otherwise.

### GetIssuerModeOk

`func (o *PatchedOAuth2ProviderRequest) GetIssuerModeOk() (*IssuerModeEnum, bool)`

GetIssuerModeOk returns a tuple with the IssuerMode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIssuerMode

`func (o *PatchedOAuth2ProviderRequest) SetIssuerMode(v IssuerModeEnum)`

SetIssuerMode sets IssuerMode field to given value.

### HasIssuerMode

`func (o *PatchedOAuth2ProviderRequest) HasIssuerMode() bool`

HasIssuerMode returns a boolean if a field has been set.

### GetJwtFederationSources

`func (o *PatchedOAuth2ProviderRequest) GetJwtFederationSources() []string`

GetJwtFederationSources returns the JwtFederationSources field if non-nil, zero value otherwise.

### GetJwtFederationSourcesOk

`func (o *PatchedOAuth2ProviderRequest) GetJwtFederationSourcesOk() (*[]string, bool)`

GetJwtFederationSourcesOk returns a tuple with the JwtFederationSources field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJwtFederationSources

`func (o *PatchedOAuth2ProviderRequest) SetJwtFederationSources(v []string)`

SetJwtFederationSources sets JwtFederationSources field to given value.

### HasJwtFederationSources

`func (o *PatchedOAuth2ProviderRequest) HasJwtFederationSources() bool`

HasJwtFederationSources returns a boolean if a field has been set.

### GetJwtFederationProviders

`func (o *PatchedOAuth2ProviderRequest) GetJwtFederationProviders() []int32`

GetJwtFederationProviders returns the JwtFederationProviders field if non-nil, zero value otherwise.

### GetJwtFederationProvidersOk

`func (o *PatchedOAuth2ProviderRequest) GetJwtFederationProvidersOk() (*[]int32, bool)`

GetJwtFederationProvidersOk returns a tuple with the JwtFederationProviders field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetJwtFederationProviders

`func (o *PatchedOAuth2ProviderRequest) SetJwtFederationProviders(v []int32)`

SetJwtFederationProviders sets JwtFederationProviders field to given value.

### HasJwtFederationProviders

`func (o *PatchedOAuth2ProviderRequest) HasJwtFederationProviders() bool`

HasJwtFederationProviders returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


