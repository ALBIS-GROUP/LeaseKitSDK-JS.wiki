<a name="Albis"></a>

## Albis
An Albis class

**Kind**: global class  

* [Albis](#Albis)
    * [new Albis(settings)](#new_Albis_new)
    * [.getAlbisToken()](#Albis+getAlbisToken) ⇒ <code>Object</code>
    * [.ping(albisToken)](#Albis+ping) ⇒ <code>string</code>
    * [.getRates(values, albisToken)](#Albis+getRates) ⇒ <code>Object</code>
    * [.saveApplication(values, albisToken)](#Albis+saveApplication) ⇒ <code>number</code>
    * [.getLegalForms(albisToken)](#Albis+getLegalForms) ⇒ <code>Object</code>

<a name="new_Albis_new"></a>

### new Albis(settings)
Create an Albis object
Note: due to security reasons, keep all sensitive data (i.e. APIid, APIsecret, username, ...)


| Param | Type | Description |
| --- | --- | --- |
| settings | <code>Object</code> |  |
| [settings.APIid] | <code>string</code> | API id used for retrieving a valid a token |
| [settings.APIsecret] | <code>string</code> | API secret used for retrieving a valid token |
| [settings.username] | <code>string</code> | shop owner or shop admins username |
| [settings.password] | <code>string</code> | shop owner or shop admin password |
| [settings.realm] | <code>string</code> | shop owner connection name |
| [settings.provision] | <code>number</code> | provision - defines how much commission, retailer wants to receives for each deal. Possible values min: 0, max: 5. Default 0. |
| [settings.auth0Endpoint] | <code>string</code> | Auth0 endpoint - needed to create a token usable in Albis methods |
| [settings.SDKendpoint] | <code>string</code> | SDK endpoint |
| [settings.audience] | <code>string</code> | Auth0 audience - needed to create a token usable in Albis methods |
| [settings.grantType] | <code>string</code> | Auth0 grantType - needed to create a token usable in Albis methods |
| [settings.apiStage] | <code>boolean</code> | defines proper API Gateway endpoints stage (API version) for requests |
| [settings.nodeEnv] | <code>string</code> | defines the environment (development, production, test) |

**Example**  
```js
new Albis(
 {
   APIid: 'abcde',
   APIsecret: 'asdf',
   username: 'username',
   password: 'password',
   realm: 'shop',
   provision: 3,
   auth0Endpoint: 'https://urlToTokenProvider/token',
   SDKendpoint: 'https://sdkEndpoint',
   audience:'https://urlToTokenProvider/v2',
   grantType: 'https://urlToTokenProvider/password-realm',
   apiStage: 'staging',
   nodeEnv: 'development'
 })
```