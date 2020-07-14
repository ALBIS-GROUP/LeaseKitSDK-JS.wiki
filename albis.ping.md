<a name="Albis+ping"></a>

### albis.ping(albisToken) ⇒ <code>string</code>
ping(albisToken) checks the connection with Albis API and shop credentials

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>string</code> - "{result: "pong"}"  

| Param | Type | Description |
| --- | --- | --- |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
ping({token: '1234'})
```