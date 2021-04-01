<a name="Albis+uploadDocuments"></a>

### albis.uploadDocuments(id, documents, albisToken) ⇒ [<code>ResponseUploadDocuments</code>](#ResponseUploadDocuments)
uploadDocuments(applicationId, documents, albisToken) lets to upload application documents

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseUploadDocuments</code>](#ResponseUploadDocuments) - response object  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> | application id |
| documents | <code>Array.&lt;Object&gt;</code> | array of objects |
| documents.art | <code>number</code> | document type number (possible values: 1 for Identity card, 2 for Acquired possession form, 3 for Signed contract, 4 for Direct debit authorization, 99 for miscellaneous) |
| documents.ext | <code>string</code> | file extension (possible values: 'pdf', 'jpg', 'jpeg', 'png') |
| documents.doc | <code>string</code> | string created by file encoding using base64 |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.uploadDocuments(12345, [{ art: 1, ext: "pdf", "doc": "string created by file encoding using base64" }], { token: '12345' })
```

<a name="ResponseUploadDocuments"></a>

### ResponseUploadDocuments : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>string</code> | an approval message |