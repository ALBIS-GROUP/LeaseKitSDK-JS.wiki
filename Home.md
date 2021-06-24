# Info
Add leasing next to other payment options or integrate leasing to an ERP order workflow.

This SDK provides developers of eCommerce systems (e.g. shops, ERP systems) the option to use the ALBIS Leasing services in an easy, streamlined and intuitive way to add leasing as a payment option.

## AWS, Auth0 and Security
The SDK is technically implemented securely in the AWS cloud using AWS API gateway, Lambdas and Auth0 security tokens. This means that the functions can be made available securely, quickly and with high availability. 

The shop authenticates itself to use the leasing function via a Token ID provided by ALBIS after registering with ALBIS Leasing. To register, get in touch: vertrieb@albis-leasing.de.

## Interface for Testing
A test interface is provided. The following URI is used for the connection to the test environment: https://testschnittstelle.albis-leasing.de/shop 

After successful integration and submission of test applications, ALBIS provides the URI for the live environment.

* [[The Albis Class | class-albis]]


## SDK Functions

### Get Leasing Rates:
* [[albis.getRates | albis.getRates]]

### Leasing application:
* [[albis.saveApplication | albis.saveApplication]]
* [[albis.updateApplication | albis.updateApplication]]
* [[albis.findApplication | albis.findApplication]]

### Other SDK functions
* [[albis.ping | albis.ping]]
* [[albis.getLegalForms | albis.getLegalForms]]
* [[albis.getApplicationsStatus | albis.getApplicationsStatus]]
* [[albis.getSalutations | albis.getSalutations]]
* [[albis.uploadDocuments | albis.uploadDocuments]]
* [[albis.echo | albis.echo]]
* [[albis.getDocuments | albis.getDocuments]]
* [[albis.changePassword | albis.changePassword]]
* [[albis.logout | albis.logout]]

