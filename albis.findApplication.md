<a name="Albis+findApplication"></a>

### albis.findApplication(id, albisToken) ⇒ <code>Object</code>
findApplication(id, albisToken) finds application by its id

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - An object with application data (see saveApplication function parameter)  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> |  |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
findApplication(54321, {token: '12345'})
```