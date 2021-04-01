<a name="Albis+getApplicationsStatus"></a>

### albis.getApplicationsStatus(albisToken) ⇒ [<code>ResponseGetApplicationsStatus</code>](#ResponseGetApplicationsStatus)
getApplicationsStatus(albisToken) get an array of all posible application status

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseGetApplicationsStatus</code>](#ResponseGetApplicationsStatus) - response  

| Param | Type | Description |
| --- | --- | --- |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.getApplicationsStatus({ token: '12345' })
```

<a name="ResponseGetApplicationsStatus"></a>

### ResponseGetApplicationsStatus : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>Array.&lt;string&gt;</code> | array of strings with names of applications status |