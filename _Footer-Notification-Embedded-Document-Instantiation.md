``` class Notification(EmbeddedDocument):```
    ```notification_id = ObjectIdField(default=ObjectId)```
    ```title = DB.StringField(max_length=255)```
    ```description = DB.StringField(max_length=255)```
    ```link = DB.URLField()```



 


To make an instance of Notification:

`n = Notification(description = "string" ,title="string" ,link= url)`