<a name="Albis+getApplicationsStatus"></a>

### albis.getApplicationsStatus(albisToken) ⇒ <code>Object</code>
getApplicationsStatus(albisToken) get an array of all posible application status

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - An object with array of possible application status (plural)  

| Param | Type | Description |
| --- | --- | --- |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
getApplicationsStatus({token: '12345'})
```