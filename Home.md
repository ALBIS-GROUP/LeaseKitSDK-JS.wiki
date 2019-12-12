# Info
This SDK provides developers and shop owners the option to use the ALBIS Leasing services in a easy, streamlined and intuitive way to add leasing as a payment option.

## AWS, Auth0 and Security
The SDK is technically implemented securely in the AWS cloud using AWS API gateway, Lambdas and Auth0 security tokens. This means that the functions can be made available securely, quickly and with high availability. 

The shop authenticates itself to use the leasing function via a Token ID provided by ALBIS after registering with ALBIS Leasing. To register, get in touch: vertrieb@albis-leasing.de.

## Interface for Testing
The following URI is used for the connection to the test environment.

A test interface is provided Für die Verbindung zur Test-Umgebung wird folgende URI verwendet: https://testschnittstelle.albis-leasing.de/shop 

After successful integration and submission of test applications, ALBIS provides the URI for the live environment.

* [[The Albis Class | class-albis]]


## SDK Functions

### Get Leasing Rates:
* [[albis.getRates | albis.getRates]]

### Leasing application:
* [[albis.saveApplication | albis.saveApplication]]
* [[albis.findApplication | albis.findApplication]]
* [[albis.updateApplication | albis.updateApplication]]

### Other SDK functions
* [[albis.getLegalForms | albis.getLegalForms]]
* [[albis.ping | albis.ping]]

## Lambda API Documentation (internal)

* [[GET /v1/ping | lambda:-ping-get]] - For testing the backend and IDs
* [[GET /v1/rate | lambda:-rate-get]] - Get a rate for specific lease parameters
* [[/GET /v1/application| lambda:-GET-application]] - Retrieve information about an application by ID
* [[/POST /v1/application| lambda:-create-a-leasing-application]] - Create a new application
* [[/PUT /v1/application| lambda:-application-PUT]] - Update an existing application by ID
* [[/GET /v1/productgroup| lambda:-GET-product-groups]] - Retrieve a list of product groups and their respective IDs
* [[/GET /v1/legalforms| lambda:-GET-legal-forms]] - Retrieve a list of legal forms and their respective IDs


