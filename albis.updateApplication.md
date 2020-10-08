### albis.updateApplication(values, albisToken) ⇒ <code>Object</code>
updateApplication(values, albisToken) updates an application

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - response - response object  

| Param | Type | Description |
| --- | --- | --- |
| values | <code>Object</code> | An object with application data |
| values.id | <code>number</code> | application number, which will be updated |
| values.contactByEmail | <code>boolean</code> | is contact by email required |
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
| values.promotionId | <code>string</code> | lease term (returned from getRates() if conditions matched any promotion) |
| values.provision | <code>string</code> | defines how much commission, retailer wants to receives for each deal. Possible values min: 0, max: 5. Default 0 |
| values.purchasePrice | <code>number</code> | purchase price (object value) |
| values.rate | <code>number</code> | rate (returned from getRates() method) |
| values.reference | <code>string</code> | application reference (helper for shop employees) |
| values.receiverEndpoint | <code>string</code> | endpoint address where requests about application/documentation updates should be delivered (optional) |
| values.receiverFailEmails | <code>Array.&lt;Object&gt;</code> | array of string emails where info about connection with reveiver endpoint should be delivered (optional) |
| values.residualValuePercent |  | required if contract type equals 2 |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with SDK API (returned from getAlbisToken() method) |
| response.result |  | a unique number of the application |
| response.resultjsonrpc |  | "2.0" |
| response.resultid |  | json rpc lib id |

**Example**  
```js
updateApplication(
 {
   id: 12345,
   contactByEmail: true,
   contractType: 1,
   downPayment: null,
   iban: 'DE88100900001234567892',
   lessee: {
     name: 'Antonina',
     street: 'Lichtenrade',
     city: 'Berlin',
     zipCode: '50000',
     phoneNumber: '+48500000000',
     email: 'abc@gmail.com',
     legalForm: 1,
   },
   leaseTerm: 12,
   object: 'Fridge VW',
   paymentMethod: 1,
   productGroup: 1,
   promotionId: 'xyz',
   provision: 3,
   purchasePrice: 5000,
   rate: 300,
   reference: 'abc123',
   <!-- receiverEndpoint: 'company.com/endpoint', -->
   <!-- receiverFailEmails: ['abc@gmail.com', 'abc2@gmail.com'] -->
},
{token: '12345'})
```