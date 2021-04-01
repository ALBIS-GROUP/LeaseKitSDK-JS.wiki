### albis.getAlbisToken() ⇒ [<code>ResponseGetAlbisToken</code>](#ResponseGetAlbisToken)
getAlbisToken() returns albisToken needed to call other Albis functions

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseGetAlbisToken</code>](#ResponseGetAlbisToken) - response object  
**Example**  
```js
Albis.getAlbisToken()
```

<a name="ResponseGetAlbisToken"></a>

### ResponseGetAlbisToken : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| albisToken.token | <code>string</code> | token used for user authorisation |
| albisToken.scope | <code>string</code> | shows users access |
| albisToken.token_type | <code>string</code> | token type |
| albisToken.expires_in_Auth0 | <code>number</code> | how long the token will be valid (number of seconds) |
| albisToken.expires | <code>number</code> | how long the token will be valid (Unix time stamp) |