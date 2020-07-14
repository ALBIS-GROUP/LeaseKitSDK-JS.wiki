<a name="Albis+saveApplication"></a>

### albis.saveApplication(values, albisToken) ⇒ <code>number</code>
saveApplication(values, albisToken) saves an application

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>number</code> - a unique number of the application  

| Param | Type | Description |
| --- | --- | --- |
| values | <code>Object</code> | An object with values data |
| values.object | <code>string</code> | Name of the object (80 char max) |
| values.purchasePrice | <code>number</code> | purchase price (object value) |
| values.downPayment | <code>number</code> | down payment |
| values.leasePayments | <code>number</code> | lease payments (returned from getRates() method) |
| values.leaseTerm | <code>number</code> | lease term (returned from getRates() method) |
| values.leasePaymentsWithInsurance | <code>number</code> | lease payments with insurance (returned from getRates() method) |
| values.finalPayment | <code>number</code> | final payment (returned from getRates() method) |
| values.lessee | <code>Object</code> |  |
| values.lessee.name | <code>string</code> | lessee name |
| values.lessee.street | <code>string</code> | lessee street |
| values.lessee.zipCode | <code>number</code> | lessee zip code |
| values.lessee.city | <code>string</code> | lessee city |
| values.lessee.phoneNumber | <code>string</code> | lessee phone number |
| values.lessee.email | <code>string</code> | lessee email |
| values.lessee.legalForm | <code>string</code> | lessee legal form |
| values.provision | <code>number</code> | shop provision |
| values.productGroup | <code>string</code> | product group |
| values.contractType | <code>string</code> | contract type |
| values.paymentMethod | <code>string</code> | payment method ('monthly' or 'quarterly') |
| values.iban | <code>string</code> | iban |
| values.ssv | <code>boolean</code> | insurance value |
| values.serviceFee | <code>number</code> | service fee |
| values.contractByEmail | <code>boolean</code> | is contact by email required |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
saveApplication(
 {
   object: 'Fridge VW',
   purchasePrice: 5000,
   downPayment: null,
   leasePayments: 300,
   leaseTerm: 12,
   leasePaymentsWithInsurance: 23,
   finalPayment: 150,
   lessee: {
     name: 'Antonina',
     street: 'Lichtenrade',
     city: 'Berlin',
     zipCode: 50000,
     phoneNumber: '+48500000000',
     faxNumber: '+48500000000'
     email: 'abc@gmail.com',
     legalForm: 'GmbH'
   },
   provision: 3,
   productGroup: 1,
   contractType: 1,
   paymentMethod: 'quarterly',
   iban: 'DE88100900001234567892',
   ssv: true,
   serviceFee: 300,
   contractByEmail: true
},
{token: '12345'})
```