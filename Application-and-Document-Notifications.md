
##  Description
This function of the ALBIS LeaseKit lets users receive the changes to the status of a leasing application and documents of the application. It uses AWS queuing services to make sure the notification of a change will be delivered or in case of a persisting error a failure notification email will be sent.

## Functionality 

Save a leasing application and continiously receive updates of it’s status to be able to act upon it automatically.

[[images/saveApplication.png]]

To enable notifications to be delivered at the receiver endpoint you need to provide a `receiverEndpoint`. When it is passed in the payload the json object post will be send. 

By placing `receiverToken` in the payload you will receive it in the notification payload. It can be used to validate delivered notification - you will have the same one that you pass in the saveApplication. If `receiverToken` is not passed or is empty then it will be generated and returned in the response of saveApplication.

[[images/popsub.png]]