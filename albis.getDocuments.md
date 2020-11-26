<a name="Albis+getDocuments"></a>

### albis.getDocuments(applicationId, purchasePrice, iban, rate, albisToken) ⇒ <code>Object</code>
getDocuments(applicationId, purchasePrice, iban, rate, albisToken) returns needed documents

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - returns Base64 string (pdf file)  

| Param | Type | Description |
| --- | --- | --- |
| applicationId | <code>number</code> | application number |
| purchasePrice | <code>number</code> | purchase price |
| iban | <code>string</code> | iban |
| rate | <code>number</code> | rate |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
getDocuments(123456, 5000, "DE88100900001234567892", 300, {token: 12345})
```