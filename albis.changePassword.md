<a name="Albis+changePassword"></a>

### albis.changePassword(albisNewPassword, auth0NewPassword, albisToken) ⇒ <code>Object</code>
changePassword(albisNewPassword, auth0NewPassword, albisToken)

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - An object containing attributes: 
auth0PassChangeStatus - object returned by Auth0
albisPassChangeStatus - object returned by Albis  

| Param | Type | Description |
| --- | --- | --- |
| albisNewPassword | <code>string</code> | albis new password |
| auth0NewPassword | <code>string</code> | auth0 new password |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
changePassword("albisNewPassword", "auth0NewPassword", {token: 12345})
```