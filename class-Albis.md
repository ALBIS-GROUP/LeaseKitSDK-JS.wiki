<a name="Albis"></a>
## Albis
An Albis class

**Kind**: global class  

* [Albis](#Albis)
    * [new Albis(APIid, APIsecret, username, password, realm, provision, devMode)](#new_Albis_new)
    * [.ping()](#Albis+ping) ⇒ <code>string</code>
    * [.getRates(values)](#Albis+getRates) ⇒ <code>Object</code>
    * [.saveApplication(values)](#Albis+saveApplication) ⇒
    * [.findApplication(id)](#Albis+findApplication) ⇒ <code>Object</code>
    * [.updateApplication(id, leaseTerm)](#Albis+updateApplication) ⇒
    * [.getLegalForms()](#Albis+getLegalForms) ⇒ <code>Object</code>

<a name="new_Albis_new"></a>

### new Albis(APIid, APIsecret, username, password, realm, provision, devMode)
Create an Albis object


| Param | Type | Description |
| --- | --- | --- |
| APIid | <code>string</code> | API id used for retrieving a valid a token |
| APIsecret | <code>string</code> | API secret used for retrieving a valid token |
| username | <code>string</code> | shop owner or shop admins username |
| password | <code>string</code> | shop owner or shop admin password |
| realm | <code>string</code> | shop owner connection name |
| provision | <code>number</code> | provision - defines how much commission, retailer wants to receives for each deal. Possible values min: 0, max: 5. Default 0. |
| devMode | <code>boolean</code> | defines proper API Gateway enpoints for requests (true - /staging, false - /v1) |

**Example**  
```js
new Albis('abcde', 
          'asdf', 
          'username', 
          'password', 
          'shop', 3, 
          'https://urlToTokenProvider', 
          false)
```