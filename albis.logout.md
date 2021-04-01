<a name="Albis+logout"></a>

### albis.logout(albisToken) ⇒ [<code>ResponseLogout</code>](#ResponseLogout)
logout(albisToken) logs the user out

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseLogout</code>](#ResponseLogout) - response object  

| Param | Type | Description |
| --- | --- | --- |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.logout({ token: '12345' })
```

<a name="ResponseLogout"></a>

### ResponseLogout : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>null</code> |  |