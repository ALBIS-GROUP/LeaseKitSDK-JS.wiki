<a name="Albis+getLegalForms"></a>

### albis.getLegalForms(albisToken) ⇒ [<code>ResponseGetLegalForms</code>](#ResponseGetLegalForms)
getLegalForms(albisToken) get a map of all legal forms (needed for lessee data)

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseGetLegalForms</code>](#ResponseGetLegalForms) - response object  

| Param | Type | Description |
| --- | --- | --- |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.getLegalForms({ token: '12345' })
```

<a name="ResponseGetLegalForms"></a>

### ResponseGetLegalForms : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>Array.&lt;Object&gt;</code> | array of objects like: {   id: 1,   text: 'GmbH' } |