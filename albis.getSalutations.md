<a name="Albis+getSalutations"></a>

### albis.getSalutations(albisToken) ⇒ [<code>ResponseGetSalutations</code>](#ResponseGetSalutations)
getSalutations(albisToken) get an array of all posible salutations (needed for saveApplication in values.lessee.manager.salutation)

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseGetSalutations</code>](#ResponseGetSalutations) - response object  

| Param | Type | Description |
| --- | --- | --- |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.getSalutations({ token: '12345' })
```

<a name="ResponseGetSalutations"></a>

### ResponseGetSalutations : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>Array.&lt;Object&gt;</code> | array with objects like: {   id: 1,   text: 'Herr' } |