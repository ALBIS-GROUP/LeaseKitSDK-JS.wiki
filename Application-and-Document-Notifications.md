
##  Description
This function of the ALBIS LeaseKit lets users receive the changes to the status of a leasing application and documents of the application. It uses AWS queuing services to make sure the notification of a change will be delivered or in case of a persisting error a failure notification email will be sent.

## Functionality 

Save a leasing application and continuously receive updates of its status to be able to act upon it automatically.

[[images/saveApplication.png]]

To enable notifications to be delivered to the receiver endpoint a `receiverEndpoint` needs to be provided. When it is passed in the payload the JSON object post will be sent. 

By placing `receiverToken` in the payload the notification payload will contain it to validate the notification - it is the same that is passed in the saveApplication. If `receiverToken` is not passed or is empty then it will be generated and returned with the response of saveApplication.

[[images/popsub.png]]