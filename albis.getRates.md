<a name="Albis+getRates"></a>

### albis.getRates(values) ⇒ <code>Object</code>
getRates(values) retrieves proposed rates. Returned object is needed for proceed getApplication()

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: <code>Object</code> - An Object with attributes passed to the function and additional attributes:
leaseTerm,
value,
ensurance
finalPayment (if there is an opportunity to shrotening the lease term)  

| Param | Type | Description |
| --- | --- | --- |
| values | <code>Object</code> | An object with data for providing rate offers |
| values.purchasePrice | <code>number</code> | Total net value of the cart [EUR] |
| values.productGroup | <code>number</code> | Product group of chosen products FOR NOW constant 1    ~~~~~ |
| [values.downPayment] | <code>number</code> | Net value of down payment [EUR]. Default 0 |
| values.contractType | <code>number</code> | Contract type FOR NOW contant 1                        ~~~~~ |
| values.paymentMethod | <code>string</code> | Payment options - possible values: 'quarterly' or 'monthly' |

**Example**  
```js
albis.getRates({  purchasePrice: 5000, 
                  productGroup: 1, 
                  downPayment: 500, 
                  contractType: 1, 
                  paymentMethod: 'quarterly'
              })
```