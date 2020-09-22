
##  Description
This function of the ALBIS LeaseKit lets users receive the changes to the status of a leasing application and documents of the application. It uses AWS queuing services to make sure the notification of a change will be delivered or in case of a persisting error a failure notification email will be sent.

## Functionality 

Save a leasing application and continuously receive updates of its status to be able to act upon it automatically.

[[images/saveApplication.png]]

## Calling saveApplication

1. Any corporate data center wanting to create an Application in Albis Portal integrates with LeaseKit SDK. By providing necessary payload for `saveApplication` method new leasing application can be created.
2. Execute `albis.saveApplication` from LeaseKit SDK
3. Resource `saveApplication` JSON object payload example:

`request:
{
     [...]
     "receiverEndpoint": "company.com/endpoint/shop2",
     "receiverFailEmails": "['abc@gmail.com', 'abc2@gmail.com']",
     "receiverToken": "056961c2-341f-44cc-bc4d-02f7bf9d9c81",
     [...]
}
response:
{
    "jsonrpc": "2.0",
    "result": 271385,
    "id": "2020-09-14T15:31:47.946Z",
    "receiverToken": "056961c2-341f-44cc-bc4d-02f7bf9d9c81"
}`


To enable notifications to be delivered to the receiver endpoint a `receiverEndpoint` needs to be provided. When it is passed in the payload the JSON object post will be sent. 

By placing `receiverToken` in the payload the notification payload will contain it to validate the notification - it is the same that is passed in the saveApplication. If `receiverToken` is not passed or is empty then it will be generated and returned with the response of saveApplication.

[[images/popsub.png]]