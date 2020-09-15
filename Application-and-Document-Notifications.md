
##  Description
* This functionality enables to have responsive information sent to the Albis' client about created Application and Documents.
* It uses AWS queuing services to take care that the notification will be delivered or the failure notification email will be sent.
* In case of the problem in delivery of the notification email will be send (optional, when configured).

## Functionality 

* Save Application with notification service enabled

[[images/saveApplication.png]]

To enable notifications to be delivered at the receiver endpoint you need to provide a `receiverEndpoint`. When it is passed in the payload the json object post will be send. 

By placing `receiverToken` in the payload you will receive it in the notification payload. It can be used to validate delivered notification - you will have the same one that you pass in the saveApplication. If `receiverToken` is not passed or is empty then it will be generated and returned in the response of saveApplication.

[[images/popsub.png]]