### albis.saveApplication(values, albisToken, jsonrpc, id) ⇒ <code>Object</code>
saveApplication(values, albisToken) saves an application

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - response - response object  

| Param | Type | Description |
| --- | --- | --- |
| values | <code>Object</code> | An object with application data |
| values.contactByEmail | <code>boolean</code> | is contact by email required |
| values.contractType | <code>number</code> | contract type |
| values.downPayment | <code>number</code> | down payment |
| values.finalPayment | <code>number</code> | final payment (returned from getRates() method) |
| values.hid400 | <code>number</code> | salesman number (Albis provides this number for each shop) |
| values.iban | <code>string</code> | iban |
| values.lessee | <code>Object</code> | lessee data |
| values.lessee.city | <code>string</code> | lessee city |
| values.lessee.email | <code>string</code> | lessee email |
| values.lessee.legalForm | <code>string</code> | lessee legal form |
| values.lessee.name | <code>string</code> | lessee name |
| values.lessee.phoneNumber | <code>string</code> | lessee phone number |
| values.lessee.street | <code>string</code> | lessee street |
| values.lessee.zipCode | <code>string</code> | lessee zip code |
| values.lessee.manager | <code>Object</code> | lessee's manager data |
| values.lessee.manager.birthDate | <code>string</code> | lessee's manager birth date (format required: "DD.MM.YYYY") |
| values.lessee.manager.city | <code>string</code> | lessee's manager city |
| values.lessee.manager.firstName | <code>string</code> | lessee's manager first name |
| values.lessee.manager.lastName | <code>string</code> | lessee's manager last name |
| values.lessee.manager.salutation | <code>string</code> | lessee's manager salutation form |
| values.lessee.manager.street | <code>string</code> | lessee's manager street |
| values.lessee.manager.zipCode | <code>string</code> | lessee's manager zip code |
| values.leaseTerm | <code>number</code> | lease term (returned from getRates() method) |
| values.object | <code>string</code> | name of the object (80 char max) |
| values.paymentMethod | <code>string</code> | payment method ('monthly' or 'quarterly') |
| values.productGroup | <code>number</code> | product group |
| values.promotion_id | <code>string</code> | lease term (returned from getRates() if conditions matched any promotion) |
| values.purchasePrice | <code>number</code> | purchase price (object value) |
| values.rate | <code>number</code> | rate (returned from getRates() method) |
| values.rateWithInsurance | <code>number</code> | rate with insurance (returned from getRates() method) |
| values.reference | <code>string</code> | application reference (helper for shop employees) |
| values.retailer | <code>Object</code> | retailer (supplier) data - a company, which stores the object |
| values.retailer.city | <code>string</code> | retailer (supplier) city |
| values.retailer.email | <code>string</code> | retailer (supplier) email |
| values.retailer.name | <code>string</code> | retailer (supplier) name |
| values.retailer.street | <code>string</code> | retailer (supplier) street |
| values.retailer.telnr | <code>string</code> | retailer (supplier) phone number |
| values.retailer.zipCode | <code>string</code> | retailer (supplier) zip code |
| values.receiverEndpoint | <code>string</code> | endpoint address where requests about application/documentation updates should be delivered (optional) |
| values.receiverFailEmails | <code>Array.&lt;Object&gt;</code> | array of emails where info about connection with reveiver endpoint should be delivered (optional) |
| values.residualValue |  | required if contract type equals 2 |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with SDK API (returned from getAlbisToken() method) |
| response.result |  | a unique number of the application |
| jsonrpc |  | "2.0" |
| id |  | json rpc lib id |

**Example**  
```js
saveApplication(
 {
   contactByEmail: true,
   contractType: 1,
   downPayment: null,
   finalPayment: 150,
   hid400: 1234567,
   iban: 'DE88100900001234567892',
   lessee: {
     name: 'Antonina',
     street: 'Lichtenrade',
     city: 'Berlin',
     zipCode: '50000',
     phoneNumber: '+48500000000',
     email: 'abc@gmail.com',
     legalForm: 'GmbH',
     manager: {
       salutation: 1,
       firstName: 'Johanna',
       lastName: 'Surname',
       street: 'Piłsudskiego',
       zipCode: '50000',
       city: 'Hamburg',
       birthDate: '01.01.1990'
     },
   },
   leaseTerm: 12,
   object: 'Fridge VW',
   paymentMethod: 'quarterly',
   productGroup: 1,
   promotion_id: 'xyz',
   purchasePrice: 5000,
   rate: 300,
   rateWithInsurance: 323,
   reference: 'abc123',
   ssv: true,,
   retailer: {
     email: 'xyz@gmai.com',
     name: 'Retailer company',
     city: 'Hamburg',
     zipCode: '10000',
     street: 'Kitzingstrasse',
     phoneNumber: '123456789'
   },
   receiverEndpoint: 'company.com/endpoint',
   receiverFailEmails: ['abc@gmail.com', 'abc2@gmail.com']
},
{token: '12345'})
```