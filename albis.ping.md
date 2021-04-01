<a name="Albis+ping"></a>

### albis.ping(albisToken) ⇒ [<code>ResponsePing</code>](#ResponsePing)
ping(albisToken) checks the connection with Albis API and shop credentials

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponsePing</code>](#ResponsePing) - response object  

| Param | Type | Description |
| --- | --- | --- |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.ping({ token: '1234' })
```

<a name="ResponsePing"></a>

### ResponsePing : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>string</code> | 'pong' |