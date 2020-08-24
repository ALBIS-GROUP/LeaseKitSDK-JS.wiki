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


| Param | Type | Description |
| --- | --- | --- |
| settings | <code>Object</code> |  |
| [settings.username] | <code>string</code> | shop owner or shop admins Albis username |
| [settings.password] | <code>string</code> | shop owner or shop admins Albis password |
| [settings.auth0Username] | <code>string</code> | shop owner or shop admins auth0 username |
| [settings.auth0Password] | <code>string</code> | shop owner or shop admin auth0 password |
| [settings.realm] | <code>string</code> | shop owner connection name |
| [settings.provision] | <code>number</code> | provision - defines how much commission, retailer wants to receives for each deal. Possible values min: 0, max: 5. Default 0. |
| [settings.SDKendpoint] | <code>string</code> | SDK endpoint |
| [settings.apiStage] | <code>boolean</code> | defines proper API Gateway endpoints stage (API version) for requests |
| [settings.nodeEnv] | <code>string</code> | defines the environment (development, production, test) |

**Example**  
```js
new Albis(
 {
   username: 'username',
   password: 'password',
   auth0Username: 'auth0Username',
   auth0Password: 'auth0Password',
   realm: 'shop',
   provision: 3,
   SDKendpoint: 'https://sdkEndpoint',
   apiStage: 'staging',
   nodeEnv: 'development'
 })
```