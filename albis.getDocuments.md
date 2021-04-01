<a name="Albis+getDocuments"></a>

### albis.getDocuments(applicationId, albisToken) ⇒ [<code>ResponseGetDocuments</code>](#ResponseGetDocuments)
getDocuments(applicationId, albisToken) returns needed documents. Warning: this function needs sometimes (rare) even up to 2mins for response

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseGetDocuments</code>](#ResponseGetDocuments) - response object  

| Param | Type | Description |
| --- | --- | --- |
| applicationId | <code>number</code> | application number |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.getDocuments(123456, { token: 12345 })
```
<a name="ResponseGetDocuments"></a>

### ResponseGetDocuments : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>string</code> | base64 string (i.e. a PDF file) |