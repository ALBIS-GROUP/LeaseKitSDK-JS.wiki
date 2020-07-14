<a name="Albis+saveApplication"></a>

### albis.saveApplication(values, albisToken) ⇒ <code>number</code>
saveApplication(values, albisToken) saves an application

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>number</code> - a unique number of the application  

| Param | Type | Description |
| --- | --- | --- |
| values | <code>Object</code> | An object with values data |
| values.object | <code>string</code> | Name of the object (80 char max) |
| values.purchasePrice | <code>number</code> |  |
| values.downPayment | <code>number</code> |  |
| values.leasePayments | <code>number</code> |  |
| values.leaseTerm | <code>number</code> |  |
| values.leasePaymentsWithInsurance | <code>number</code> |  |
| values.finalPayment | <code>number</code> |  |
| values.lessee | <code>Object</code> |  |
| values.lessee.name | <code>string</code> |  |
| values.lessee.street | <code>string</code> |  |
| values.lessee.zipCode | <code>number</code> |  |
| values.lessee.city | <code>string</code> |  |
| values.lessee.phoneNumber | <code>string</code> |  |
| values.lessee.email | <code>string</code> |  |
| values.lessee.legalForm | <code>string</code> |  |
| values.provision | <code>number</code> |  |
| values.productGroup | <code>string</code> |  |
| values.contractType | <code>string</code> |  |
| values.paymentMethod | <code>string</code> |  |
| values.iban | <code>string</code> |  |
| values.ssv | <code>boolean</code> |  |
| values.serviceFee | <code>number</code> |  |
| values.contractByEmail | <code>boolean</code> |  |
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