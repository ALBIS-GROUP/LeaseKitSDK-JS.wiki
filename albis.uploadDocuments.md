### albis.uploadDocuments(id, documents, albisToken) ⇒ <code>string</code>
uploadDocuments(id, documents, albisToken) lets to upload application documents

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>string</code> - An approval message  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | application number |
| documents | <code>Array.&lt;Object&gt;</code> | array of objects |
| documents.art | <code>number</code> | document type number (possible values: 1 for Identity card, 2 for Acquired possession form, 3 for Signed contract, 4 for Direct debit authorization, 99 for miscellaneous) |
| documents.ext | <code>string</code> | file extension (possible values: 'pdf', 'jpg', 'jpeg', 'png') |
| documents.doc | <code>string</code> | string created by file encoding using base64 |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
uploadDocuments(12345, [{art: 1, ext: "pdf", "doc": "string created by file encoding using base64"}], {token: '12345'})
```