<a name="Albis+updateApplication"></a>

### albis.updateApplication(values, albisToken) ⇒ [<code>ResponseUpdateApplication</code>](#ResponseUpdateApplication)
updateApplication(values, albisToken) updates an application. Warning: empty/null values will overwrite atributes to empty/null. If you wouldn't like to overwrite value to empty/null then please fill the attribute with proper data

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseUpdateApplication</code>](#ResponseUpdateApplication) - response object  

| Param | Type | Description |
| --- | --- | --- |
| values | <code>Object</code> | An object with application data |
| values.id | <code>number</code> | application number, which will be updated |
| values.contactByEmail | <code>boolean</code> | indicator that the leasing contract should be sent to the lessee by e-mail after approval |
| values.contractType | <code>number</code> | contract type |
| values.downPayment | <code>number</code> | down payment |
| values.iban | <code>string</code> | iban |
| values.lessee | <code>Object</code> | lessee data |
| values.lessee.city | <code>string</code> | lessee city |
| values.lessee.email | <code>string</code> | lessee email |
| values.lessee.legalForm | <code>number</code> | lessee legal form |
| values.lessee.name | <code>string</code> | lessee name |
| values.lessee.phoneNumber | <code>string</code> | lessee phone number |
| values.lessee.street | <code>string</code> | lessee street |
| values.lessee.zipCode | <code>string</code> | lessee zip code |
| values.leaseTerm | <code>number</code> | lease term (returned from getRates() method) |
| values.object | <code>string</code> | name of the object (80 char max) |
| values.paymentMethod | <code>number</code> | payment method |
| values.productGroup | <code>number</code> | product group |
| values.promotionId | <code>string</code> | promotionId (returned from getRates() if conditions matched any promotion) |
| values.provision | <code>string</code> | defines how much commission, retailer wants to receives for each deal. Possible values min: 0, max: 5. Default 0 |
| values.purchasePrice | <code>number</code> | purchase price (object value) |
| values.receiverEndpoint | <code>string</code> | endpoint address where requests about application/documentation updates should be delivered |
| values.receiverFailEmails | <code>Array.&lt;String&gt;</code> | array of string emails where info about connection with reveiver endpoint should be delivered |
| values.receiverToken | <code>string</code> | a string, which can be used by a client to ensure that the notification concerns his application |
| values.rate | <code>number</code> | rate (returned from getRates() method) |
| values.reference | <code>string</code> | application reference (helper for shop employees) |
| values.residualValuePercent | <code>number</code> | required if contract type equals 2 |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with SDK API (returned from getAlbisToken() method) |

**Example**  
```js
Albis.updateApplication(
 {
  "applicationId": 272076,
  "contactByEmail": true,
  "contractType": 1,
  "downPayment": 1000,
  "iban": "DE88100900001234567892",
  "leaseTerm": 54,
  "lessee": {
    "name": "John Doe",
    "legalForm": 1,
    "street": "Fifth Avenue 10",
    "zipCode": "50000",
    "city": "Wroclaw",
    "email": "abc@gmail.com",
    "phoneNumber": "123456789"
   },
  "object": "Skoda",
  "paymentMethod": 2,
  "productGroup": 1,
  "provision": 2,
  "promotionId": "zyx",
  "purchasePrice": 50000,
  "rate": 10,
  "reference": "abc321321",
  "receiverEndpoint": "https://companyName/shop1",
  "receiverFailEmails": ["abc@gmail.com", "abc2@gmail.com"]
},
{ token: '12345' })
```

<a name="ResponseUpdateApplication"></a>

### ResponseUpdateApplication : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.result | <code>null</code> | null |
| response.jsonrpc | <code>string</code> | "2.0" |
| response.id | <code>number</code> | json rpc lib id |
| response.receiverToken | <code>string</code> | receiver token (if used in input params), a string, which can be used by a client to ensure that the notification concerns his application |