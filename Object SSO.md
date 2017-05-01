# ESIEve.Authenticated.SSO

`SSO` is only available through the `Authenticated` object.

## Adjacent Objects

### TokenVerification

| Parameter Name | Parameter Type |
|-|-|
| CharacterID | Integer |
| CharacterName | String |
| ExpiresOn | DateTime |
| Scopes | List&lt;Scope&gt; |
| TokenType | String |
| CharacterOwnerHash | String |

## Methods

### AddScope
* Input
	* `ESISharp.Enumerations.Scope` or `IEnumerable<ESISharp.Enumerations.Scope>`
* Output
	* `void`
* Description
	* Add a single or multiple scopes to the requested scopes list.
* Comments
	* If any requested scopes are not on the authenticated list, the user will be required to authenticate again.

### ClearRequestedScopes
* Input
	* *None*
* Output
	* `void`
* Description
	* Removes all scopes from the requested scopes list.
* Comment
	* Clearing this list will not require the user to authenticate again.

### ForceAuthorization
* Input
	* *None*
* Output
	* `Boolean`
* Description
	* Forces user authentication.

### GetAuthorizedScopes
* Input
	* *None*
* Output
	* `List<ESISharp.Enumerations.Scopes>`
* Description
	* Returns the current list of authorized scopes.

### GetRefreshToken
* Input
	* *None*
* Output
	* `String`
* Description
	* Retrieves the refresh token.
* Comments
	* Refresh tokens are only returned if the `Authentication` Grant Type was used.

### GetRequestedScopes
* Input
	* *None*
* Output
	* `List<ESISharp.Enumerations.Scopes>`
* Description
	* Returns the current list of requested, but not yet authorized scopes.

### RemoveAllScopes
* Input
	* *None*
* Output
	* `void`
* Description
	* Remove all scopes from the requested and authenticated lists.
* Comments
	* The user will be required to authenticate again.

### RemoveScope
* Input
	* `ESISharp.Enumerations.Scope` or `IEnumerable<ESISharp.Enumerations.Scope>`
* Output
	* `void`
* Description
	* Remove a single or multiple scopes from the authorized scopes list.
* Comments
	* Changing the authenticated scopes list will require the user to authenticate again.

### SetApplicationCredentials
* Input
	* `String` ClientID
	* `String` SecretKey
* Output
	* `void`
* Description
	* Sets the Client ID and Secret Key application credentials.
* Comments
	* These should really only be set when initializing the `Authenticated` object.

### SetAuthRouterFileDirectory
* Input
	* `String`
* Output
	* `void`
* Description
	* Sets the directory path that the authentication router program is located
* Comments
	* By default, the authentication router location is the same directory `ESISharp.dll` is.

### SetAuthRouterFileName
* Input
	* `String`
* Output
	* `void`
* Description
	* Sets the file name of the authentication router program if it was changed.
* Comments
	* By default, this is `EveSSOAuthRouter`.

### SetCallbackProtocol
* Input
	* `String`
* Output
	* `void`
* Description
	* Sets the protocol the authentication router should respond to.
* Comments
	* By default, this is `eveosso`, making the entire URI protocol ***`eveosso://`***.

### SetClientID
* Input
	* `String`
* Output
	* `void`
* Description
	* Sets the application Client ID.
* Comments
	* This should really only be set when initializing the `Authenticated` object.

### SetGrantType
* Input
	* `ESISharp.Enumerations.OAuthGrant`
* Output
	* `void`
* Description
	* Sets the SSO token type (Authentication or Implicit).
* Comments
	* The `Authentication` token type is only requested is a Secret Key was provided and that token type was set here.
	* The `Authentication` token type will return a refresh token.
	* The `Implicit` token type is used by default.
	* The `Implicit` token does not return a refresh token and expires in 1,200 seconds (20 minutes).

### SetRefreshToken
* Input
	* `String`
* Output
	* `void`
* Description
	* Sets the refresh token used for requests.
* Comments
	* This is only obtained if a Secret Key was provided.

### SetSecretKey
* Input
	* `String`
* Output
	* `void`
* Description
	* Sets the application Secret Key.
* Comments
	* This should really only be set when initializing the `Authenticated` object.

### VerifyCallbackProtocolRegistryKey
* Input
	* *None*
* Output
	* `void`
* Description
	* Verifies the callback protocol registry key and creates it if there is any error in it.

### VerifyToken
* Input
	* *None*
* Output
	* `ESIEve.Sso.TokenVerification`
* Description
	* Request information about the authorization token.