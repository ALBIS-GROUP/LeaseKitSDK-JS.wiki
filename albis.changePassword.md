<a name="Albis+changePassword"></a>

### albis.changePassword([albisNewPassword], [auth0NewPassword], albisToken) ⇒ [<code>ResponseChangePassword</code>](#ResponseChangePassword)
changePassword(albisNewPassword, auth0NewPassword, albisToken)

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseChangePassword</code>](#ResponseChangePassword) - response object  

| Param | Type | Description |
| --- | --- | --- |
| [albisNewPassword] | <code>string</code> | albis new password (optional) |
| [auth0NewPassword] | <code>string</code> | auth0 new password (optional) |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.changePassword("albisNewPassword", "auth0NewPassword", { token: 12345 })
```

<a name="ResponseChangePassword"></a>

### ResponseChangePassword : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.albisPassChangeStatus.id | <code>string</code> | json rpc lib id |
| response.albisPassChangeStatus.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.albisPassChangeStatus.result | <code>string</code> | null |
| response.auth0PassChangeStatus.created_at | <code>string</code> | date when the user has been created |
| response.auth0PassChangeStatus.email | <code>string</code> | user's email (same as login) |
| response.auth0PassChangeStatus.email_verified | <code>boolean</code> | is email verified |
| response.auth0PassChangeStatus.identities | <code>Object</code> | object with description of user connection |
| response.auth0PassChangeStatus.name | <code>boolean</code> | user login name (same as email) |
| response.auth0PassChangeStatus.nickname | <code>boolean</code> | user nickname name (same as email without the domain ending) |
| response.auth0PassChangeStatus.picture | <code>string</code> | user picture URL (png) |
| response.auth0PassChangeStatus.updated_at | <code>string</code> | date of the last update |
| response.auth0PassChangeStatus.user_id | <code>string</code> | auth0 user id |
| response.auth0PassChangeStatus.last_password_reset | <code>string</code> | date of the last password reset |
| response.auth0PassChangeStatus.last_ip | <code>string</code> | ip used for the last connection |
| response.auth0PassChangeStatus.last_login | <code>string</code> | date of the last login |
| response.auth0PassChangeStatus.logins_count | <code>number</code> | number of total logins of this user |