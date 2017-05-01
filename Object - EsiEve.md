# ESIEve Object

`ESIEve` is the main object use to interact with ESI. All request setup is done with this object and all request paths are child parameter objects.

`ESIEve` has no public constructor, so the sub-objects `Public` and `Authenticated` are used to build the entire object.

`Public` has access to all paths that do not require authentication to query.

`Authenticated` has access to all paths requiring character authentication, including all paths in `Public`.

---

## Sub-Objects

### Authenticated
* Input
	* `String` ClientID
	* `String` SecretKey (Optional)
* Output
	* `ESIEve.Authenticated`
* Parameters
	* `Alliance`
	* `Character`
	* `Corporation`
	* `Dogma`
	* `Fleet`
	* `Incursions`
	* `Insurance`
	* `Killmails`
	* `Loyalty`
	* `Market`
	* `PlanetaryInteraction`
	* `Search`
	* `Sovereignty`
	* `SSO`
	* `Universe`
	* `UserInterface`
	* `Wars`

### Public
* Input
	* *None*
* Output
	* `ESIEve.Public`
* Parameters
	* `Alliance`
	* `Character`
	* `Corporation`
	* `Dogma`
	* `Incursions`
	* `Insurance`
	* `Industry`
	* `Killmails`
	* `Loyalty`
	* `Market`
	* `PlanetaryInteraction`
	* `Search`
	* `Sovereignty`
	* `Status`
	* `Universe`
	* `Wars`

## Methods

### SetDataSource
* Input
	* `ESISharp.Enumerations.Datasource`
* Output
	* `void`
* Description
	* Sets the default server to make the requests to

### SetResponseType
* Input
	* `ESISharp.Enumerations.ResponseType`
* Output
	* `void`
* Description
	* Sets the default response content type
* Comments
	* The only option is JSON at the moment.

### SetRoute
* Input
	* `ESISharp.Enumerations.Route`
* Output
	* `void`
* Description
	* Sets the default path route/version
* Comments
	* By default, all requests are made to `latest`. Not all paths will have the same version numbers, so setting this globally for the request object probably isn't smart. ***Set the route/version on the individual calls instead so that you know what you're getting.***

### SetUserAgent
* Input
	* `String`
* Output
	* `void`
* Description
	* Sets the UserAgent ESISharp will use when making calls.
* Comments
	* *Default links to this GitHub repo, but **PLEASE CHANGE IT ** to properly identify your project to CCP.*

### SetRetryStrategy
* Input
	* `IEnumerable<TimeSpan>`
* Output
	* `void`
* Description
	* Sets the number of times and the delay between retry of failed requests.
* Comments
	* An empty set as input will disable retries.

### SetTimeout
* Input
	* `TimeSpan`
* Output
	* `void`
* Description
	* Sets the delay before requests time out.