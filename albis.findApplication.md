<a name="Albis+findApplication"></a>

### albis.findApplication(id, albisToken) ⇒ [<code>ResponseFindApplication</code>](#ResponseFindApplication)
findApplication(id, albisToken) finds application by its id

**Kind**: instance method of [<code>Albis</code>](#Albis)  
**Returns**: [<code>ResponseFindApplication</code>](#ResponseFindApplication) - response - An object with application data  

| Param | Type | Description |
| --- | --- | --- |
| id | <code>number</code> |  |
| albisToken | <code>Object</code> | object with Albis token, which lets to communicate with Albis API |

**Example**  
```js
Albis.findApplication(54321, { token: '12345' })
```

<a name="ResponseFindApplication"></a>

### ResponseFindApplication : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| response.jsonrpc | <code>string</code> | "2.0" |
| response.id | <code>string</code> | json rpc lib id |
| response.result | <code>Object</code> | object with application data |
| response.result.applicationId | <code>number</code> | application id i.e. 54321 |
| response.result.applicationStatus | <code>number</code> | application status number i.e. 1150 (you can compare the result with getApplicationsStatus method) |
| response.result.applicationStatusDesc | <code>string</code> | application status description i.e. 'in Bearbeitung' (you can compare the result with getApplicationsStatus method) |
| response.result.applicationReceptionDate | <code>string</code> | when application data were received i.e. '2020-12-21 09:04:11' |
| response.result.bankName | <code>string</code> | bank name, which will cover the transation i.e. 'Berliner Volksbank' |
| response.result.bankIdentifierCode | <code>string</code> | bank identifier code i.e. 'BEVODEBBXYZ' |
| response.result.contractDocuments | <code>Array.&lt;Object&gt;</code> | list of missing or incorrect contract documents. Array with objects, i.e. {    errorNumber: 1,    errorText: 'Id document is needed to proceed the application',    value: 'some more information about the document error',    documentReceptionDate: '2021-02-20',    documentType: 'id' } |
| response.result.contractType | <code>number</code> | contract type i.e. 1 (you can compare the result with getContractTypes method) |
| response.result.decisionDocuments | <code>Array.&lt;string&gt;</code> | list of missing documents for the decision i.e. ['id'] |
| response.result.downPayment | <code>number</code> | down payment id i.e. 500 |
| response.result.finalPayment | <code>number</code> | possible final payment if the term is shortened. This field is only available to be filled if the contract is cancellable id i.e. 2831.08 |
| response.result.iban | <code>string</code> | IBAN of account to be charged with contract instalments i.e. 'DE88100900001234567892' |
| response.result.insurance | <code>boolean</code> | is insurance i.e. true |
| response.result.isContactByEmail | <code>boolean</code> | indicator that the leasing contract should be sent to the lessee by e-mail after approval i.e. true |
| response.result.isLesseeEmailContact | <code>boolean</code> | did lessee agreed to receive an email i.e. true |
| response.result.leaseTerm | <code>number</code> | term of lease in months i.e. 54 |
| response.result.lessee | <code>Object</code> | object with lessee data |
| response.result.lessee.city | <code>string</code> | lessee city i.e. 'New York' |
| response.result.lessee.email | <code>string</code> | lessee email i.e. 'johndoe@gmail.com' |
| response.result.lessee.fax | <code>string</code> | lessee fax i.e. '0123 123 123' |
| response.result.lessee.manager | <code>Object</code> | lessee manager data |
| response.result.lessee.manager.birthDate | <code>string</code> | lessee manager birth date, i.e. '1960-12-24' (format YYYY-MM-DD) |
| response.result.lessee.manager.city | <code>string</code> | lessee manager city, i.e. 'New York' |
| response.result.lessee.manager.firstName | <code>string</code> | lessee manager first name, i.e. 'Susane' |
| response.result.lessee.manager.fullName | <code>string</code> | lessee manager full name, i.e. 'Susane Cooper' |
| response.result.lessee.manager.lastName | <code>string</code> | lessee manager last name, i.e. 'Cooper' |
| response.result.lessee.manager.salutation | <code>number</code> | lessee manager salutation, i.e. 2 (you can compare the result with getSalutations method) |
| response.result.lessee.manager.salutationDesc | <code>string</code> | lessee manager salutation description, i.e. 'Frau' (you can compare the result with getSalutations method) |
| response.result.lessee.manager.street | <code>string</code> | lessee manager street, i.e. 'Fifth Avenue' |
| response.result.lessee.manager.zipCode | <code>string</code> | lessee manager zip code, i.e. '50123' |
| response.result.lessee.mobileNumber | <code>string</code> | lessee mobile number, i.e. '+49 543 123 123' |
| response.result.lessee.name | <code>string</code> | lessee name, i.e. 'John Doe' |
| response.result.lessee.legalForm | <code>number</code> | lessee legal form, i.e. 1 (you can compare the result with getLegalFroms method) |
| response.result.lessee.phoneNumber | <code>string</code> | lessee phone number, i.e. '030 1234 1234' |
| response.result.lessee.street | <code>string</code> | lessee street, i.e. 'Fifth Avenue' |
| response.result.lessee.zipCode | <code>string</code> | lessee zip code, i.e. '50125' |
| response.result.object | <code>string</code> | designation of object of lease i.e. 'Fridge Samsung model XYZ' |
| response.result.paymentMethod | <code>string</code> | payment method i.e. 2 (you can compare the result with getPaymentMethods method) |
| response.result.productGroup | <code>string</code> | product group of object of lease i.e. 1 |
| response.result.promotionId | <code>string</code> | promotionId (if conditions matched any promotion) i.e. 'xyz' |
| response.result.provision | <code>number</code> | commission, i.e. 4.5 |
| response.result.purchasePrice | <code>number</code> | purchase price for object of lease, i.e. 5000 |
| response.result.rate | <code>number</code> | monthly leasing rate i.e. 117.87 |
| response.result.receiverEndpoint | <code>string</code> | endpoint address where requests about application/documentation updates should be delivered i.e. 'https://companyName.com/shop1' |
| response.result.receiverFailEmails | <code>Array.&lt;string&gt;</code> | array of string emails where info about connection with reveiver endpoint should be delivered i.e. ['emailToBeNotified@gmail.com'] |
| response.result.receiverToken | <code>string</code> | a string, which can be used by a client to ensure that the notification concerns his application i.e. 'xyz123' |
| response.result.reference | <code>string</code> | application reference (helper for shop employees) i.e. '123abc' |
| response.result.residualValue | <code>number</code> | residual value i.e. 300 (0 if contract type different than 2) |
| response.result.residualValuePercent | <code>number</code> | residual value percent i.e. 3.0 (null if contract type different than 2) |
| response.result.saleAndLeaseBack | <code>boolean</code> | is application of type sale and lease back i.e. true |
| response.result.salesmanId | <code>number</code> | salesman id which created the application i.e. 12345 |
| response.result.terminationTerm | <code>number</code> | when the lease is possible to terminate i.e. 30 |