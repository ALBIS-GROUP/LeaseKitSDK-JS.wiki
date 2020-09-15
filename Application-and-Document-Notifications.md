
##  Description
* This functionality enables to have responsive information sent to the Albis' client about created Application and Documents.
* It uses AWS queuing services to take care that the notification will be delivered or the failure notification email will be sent.
* In case of the problem in delivery of the notification email will be send (optional, when configured).

## Functionality 

* Save Application with notification service enabled



To enable notifications to be delivered at the receiver endpoint you need to provide a `receiverEndpoint`. When it is passed in the payload the json object post will be send. 

By placing `receiverToken` in the payload you will receive it in the notification payload. It can be used to validate delivered notification - you will have the same one that you pass in the saveApplication. If `receiverToken` is not passed or is empty then it will be generated and returned in the response of saveApplication

```
{
    "jsonrpc": "2.0",
    "result": 271384,
    "id": "2020-09-14T15:31:47.946Z",
    "receiverToken": "8dd069fa-f13e-4be0-bace-8c8629b8fe60"
}
```

## Examples

```
{
     [...]
     "receiverEndpoint": "company.com/endpoint",
     "receiverFailEmails": "['abc@gmail.com', 'abc2@gmail.com']",
     "receiverToken": "056961c2-341f-44cc-bc4d-02f7bf9d9c81",
     [...]
}
```
then in the response:
```
{
    "jsonrpc": "2.0",
    "result": 271385,
    "id": "2020-09-14T15:31:47.946Z",
    "receiverToken": "056961c2-341f-44cc-bc4d-02f7bf9d9c81"
}
```


* Notification example that will be delivered at receiver endpoint url:

```
{
   "method":"post",
   "data":{
      "Type":"Notification",
      "Subject":"Status update for application",
      "Message":{
         "vertr_app":{
            "status":{
               "Statusupdate":"Antrag genehmigt. Bitte Unterlagen einsenden."
            },
            "eing":"2020-09-08 15:30:01.293251"
         }
      },
      "messageRetry":"0",
      "messageNo":"8511c300-f217-11ea-b3bf-005056b85bcb",
      "applicationNo":"271294",
      "token":"056961c2-341f-44cc-bc4d-02f7bf9d9c81",
      "messageDateTime":"2020-09-08T21:09:01"
   }
}
```