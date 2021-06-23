<a name="Albis+saveApplication"></a>

### albis.saveApplication(values, albisToken) ⇒ [<code>ResponseSaveApplication</code>](#ResponseSaveApplication)
saveApplication(values, albisToken) saves an application

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseSaveApplication</code>](#ResponseSaveApplication) - response - response object  

| Param | Type | Description |
| --- | --- | --- |
| values | <code>Object</code> | An object with application data |
| [values.contactByEmail] | <code>boolean</code> | indicator that the leasing contract should be sent to the lessee by e-mail after approval. TRUE/FALSE, Default:FALSE (optional) |
| values.contractType | <code>number</code> | contract type (result of getContractTypes() method) |
| [values.downPayment] | <code>number</code> | down payment (optional) |
| [values.iban] | <code>string</code> | IBAN of account to be charged with contract instalments (may be entered with spaces) (optional) |
| values.lessee | <code>Object</code> | lessee data |
| values.lessee.city | <code>string</code> | lessee city |
| values.lessee.email | <code>string</code> | lessee email |
| values.lessee.legalForm | <code>number</code> | lessee legal form |
| values.lessee.name | <code>string</code> | lessee name |
| values.lessee.phoneNumber | <code>string</code> | lessee phone number |
| values.lessee.street | <code>string</code> | lessee street |
| values.lessee.zipCode | <code>string</code> | lessee zip code |
| values.lessee.manager | <code>Object</code> | lessee's manager data |
| values.lessee.manager.birthDate | <code>string</code> | lessee's manager birth date (format required: "YYYY-MM-DD") |
| values.lessee.manager.city | <code>string</code> | lessee's manager city |
| [values.lessee.manager.faxNumber] | <code>string</code> | lessee's manager phone number (optional) |
| values.lessee.manager.firstName | <code>string</code> | lessee's manager first name |
| values.lessee.manager.lastName | <code>string</code> | lessee's manager last name |
| [values.lessee.manager.phoneNumber] | <code>string</code> | lessee's manager phone number (optional) |
| values.lessee.manager.salutation | <code>integer</code> | lessee's manager salutation form id (result of getSalutations() method) |
| values.lessee.manager.street | <code>string</code> | lessee's manager street |
| values.lessee.manager.zipCode | <code>string</code> | lessee's manager zip code |
| values.leaseTerm | <code>number</code> | lease term (returned from getRates() method) |
| values.object | <code>string</code> | name of the object (80 char max) |
| values.paymentMethod | <code>number</code> | payment method (result of getPaymentMethods() method) |
| values.productGroup | <code>number</code> | product group (is a part of "credentials". Can be assigned by Albis only) |
| [values.promotionId] | <code>string</code> | lease term (returned from getRates() if conditions matched any promotion) (optional) |
| values.purchasePrice | <code>number</code> | purchase price (object value) |
| values.rate | <code>number</code> | rate (returned from getRates() method) |
| [values.reference] | <code>string</code> | application reference (helper for shop employees) (optional) |
| [values.receiverEndpoint] | <code>string</code> | endpoint address where requests about application/documentation updates should be delivered (optional) |
| [values.receiverFailEmails] | <code>Array.&lt;String&gt;</code> | array of string emails where info about connection with reveiver endpoint should be delivered (optional) |
| [values.receiverToken] | <code>string</code> | a string, which can be used by a client to ensure that the notification concerns his application (optional) |
| [values.residualValuePercent] | <code>number</code> | required if contract type equals 2 (optional) |
| [values.serviceFee] | <code>number</code> | required if contract type equals 7 or 12 (optional) |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with SDK API (returned from getAlbisToken() method) |

**Example**  
```js
Albis.saveApplication(
 {
   contactByEmail: true,
   contractType: 1,
   downPayment: 500,
   finalPayment: 150,
   iban: 'DE88100900001234567892',
   lessee: {
     name: 'Antonina',
     street: 'Lichtenrade',
     city: 'Berlin',
     zipCode: '50000',
     phoneNumber: '+48500000000',
     email: 'abc@gmail.com',
     legalForm: 1,
     manager: {
       salutation: 1,
       firstName: 'Johanna',
       lastName: 'Surname',
       street: 'Piłsudskiego',
       zipCode: '50000',
       city: 'Hamburg',
       birthDate: '1990-12-30'
     },
   },
   leaseTerm: 12,
   object: 'Fridge VW',
   paymentMethod: 1,
   productGroup: 1,
   promotionId: 'xyz',
   purchasePrice: 5000,
   rate: 300,
   rateWithInsurance: 323,
   reference: 'abc123',
   ssv: true,
   receiverToken: '123abc',
   receiverEndpoint: 'company.com/endpoint',
   receiverFailEmails: ['abc@gmail.com', 'abc2@gmail.com']
},
{token: '12345'})
```

<a name="ResponseSaveApplication"></a>

### ResponseSaveApplication : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.id | <code>string</code> | json rpc lib id |
| response.jsonrpc | <code>string</code> | json rpc version number ("2.0") |
| response.result | <code>number</code> | a unique number of the application |
| response.receiverToken | <code>string</code> | receiver token (if used in input params), a string, which can be used by a client to ensure that the notification concerns his application |