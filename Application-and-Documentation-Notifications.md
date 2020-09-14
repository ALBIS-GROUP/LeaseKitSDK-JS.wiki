
##  Description

## Functionality 

## Examples

* Save Application with notification service enabled

```{
     "receiverEndpoint": "company.com/endpoint",
     "receiverFailEmails": "['abc@gmail.com', 'abc2@gmail.com']"
     "receiverToken": "ttttt" 
}

* Notification example that will be delivered at receiver endpoint url:

```{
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
      "token":"b460872f2448b6a95f86bee2b37ce0a5-1",
      "messageDateTime":"2020-09-08T21:09:01"
   }
}