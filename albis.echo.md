### albis.echo([data], albisToken) ⇒ [<code>ResponseEcho</code>](#ResponseEcho)
echo(data, albisToken)

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseEcho</code>](#ResponseEcho) - response object  

| Param | Type | Description |
| --- | --- | --- |
| [data] | <code>string</code> | random string (optional) |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.echo("Hello World", { token: '1234' })
```

<a name="ResponseEcho"></a>

### ResponseEcho : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>string</code> | data input string (or default "Test") |