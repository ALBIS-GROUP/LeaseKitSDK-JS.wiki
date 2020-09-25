<a name="Albis+getLegalForms"></a>

### albis.getLegalForms(albisToken) ⇒ <code>Object</code>
getLegalForms(albisToken) get a map of all legal forms (needed for lessee data)

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - An object with legal forms and their respective IDs  

| Param | Type | Description |
| --- | --- | --- |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
getLegalForms({token: '12345'})
```