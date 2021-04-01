<a name="Albis+getRates"></a>

### albis.getRates(values, albisToken) ⇒ [<code>ResponseGetRates</code>](#ResponseGetRates)
getRates(values, albisToken) retrieves proposed rates. Returned object is needed for proceed getApplication(albisToken)

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseGetRates</code>](#ResponseGetRates) - response object  

| Param | Type | Description |
| --- | --- | --- |
| values | <code>Object</code> | An object with data for providing rate offers |
| values.purchasePrice | <code>number</code> | Total net value of the cart [EUR] |
| values.productGroup | <code>number</code> | Product group of chosen products |
| [values.downPayment] | <code>number</code> | Net value of down payment [EUR]. Default 0 (optional) |
| values.contractType | <code>number</code> | Contract type |
| values.paymentMethod | <code>number</code> | Payment options |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.getRates({ purchasePrice: 5000, productGroup: 1, downPayment: 500, contractType: 1, paymentMethod: 1 }, { token: '12345' })
```

<a name="ResponseGetRates"></a>

### ResponseGetRates : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>Array.&lt;Object&gt;</code> | array of objects i.e.  {    leaseTerm: 18,    rate: 188.8,    rateWithInsurance: 195.7,    total: 3522.6  } |