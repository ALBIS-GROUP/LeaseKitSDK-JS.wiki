<a name="Albis"></a>

## Albis
An Albis class

**Kind**: global class  

* [Albis](#Albis)
    * [new Albis(settings)](#new_Albis_new)
    * [.getAlbisToken()](#Albis+getAlbisToken) ⇒ [<code>ResponseGetAlbisToken</code>](#ResponseGetAlbisToken)
    * [.ping(albisToken)](#Albis+ping) ⇒ [<code>ResponsePing</code>](#ResponsePing)
    * [.echo([data], albisToken)](#Albis+echo) ⇒ [<code>ResponseEcho</code>](#ResponseEcho)
    * [.getDocuments(applicationId, albisToken)](#Albis+getDocuments) ⇒ [<code>ResponseGetDocuments</code>](#ResponseGetDocuments)
    * [.changePassword([albisNewPassword], [auth0NewPassword], albisToken)](#Albis+changePassword) ⇒ [<code>ResponseChangePassword</code>](#ResponseChangePassword)
    * [.getRates(values, albisToken)](#Albis+getRates) ⇒ [<code>ResponseGetRates</code>](#ResponseGetRates)
    * [.saveApplication(values, albisToken)](#Albis+saveApplication) ⇒ [<code>ResponseSaveApplication</code>](#ResponseSaveApplication)
    * [.updateApplication(values, albisToken)](#Albis+updateApplication) ⇒ [<code>ResponseUpdateApplication</code>](#ResponseUpdateApplication)
    * [.findApplication(id, albisToken)](#Albis+findApplication) ⇒ [<code>ResponseFindApplication</code>](#ResponseFindApplication)
    * [.getLegalForms(albisToken)](#Albis+getLegalForms) ⇒ [<code>ResponseGetLegalForms</code>](#ResponseGetLegalForms)
    * [.getApplicationsStatus(albisToken)](#Albis+getApplicationsStatus) ⇒ [<code>ResponseGetApplicationsStatus</code>](#ResponseGetApplicationsStatus)
    * [.uploadDocuments(id, documents, albisToken)](#Albis+uploadDocuments) ⇒ [<code>ResponseUploadDocuments</code>](#ResponseUploadDocuments)
    * [.getSalutations(albisToken)](#Albis+getSalutations) ⇒ [<code>ResponseGetSalutations</code>](#ResponseGetSalutations)
    * [.logout(albisToken)](#Albis+logout) ⇒ [<code>ResponseLogout</code>](#ResponseLogout)

<a name="new_Albis_new"></a>

### new Albis(settings)
Create an Albis object
Note: due to security reasons, keep all sensitive data (i.e. APIid, APIsecret, username, ...)


| Param | Type | Description |
| --- | --- | --- |
| settings | <code>Object</code> |  |
| settings.username | <code>string</code> | shop owner or shop admins Albis username |
| settings.password | <code>string</code> | shop owner or shop admins Albis password |
| settings.auth0Username | <code>string</code> | shop owner or shop admins auth0 username |
| settings.auth0Password | <code>string</code> | shop owner or shop admin auth0 password |
| settings.realm | <code>string</code> | shop owner connection name |
| settings.provision | <code>number</code> | provision - defines how much commission, retailer wants to receives for each deal. Possible values min: 0, max: 5. Default 0. Value in half percentage i.e. 1.5 not 1.65 |
| settings.SDKendpoint | <code>string</code> | SDK endpoint |
| settings.apiStage | <code>boolean</code> | defines proper API Gateway endpoints stage (API version) for requests |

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
 })
```