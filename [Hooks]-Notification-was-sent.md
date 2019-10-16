Triggered when any notification was sent.

# Webhook name
Notification was sent

# Webhook event name
NotificationSent

# Events API payload

| Key           | Type          | Description  |
| ------------- |:-------------:| ------------:|
| `event       `| string        | event name   |
| `unique      `| current time  | current time |
| `data        `| object        | appointment object resource |

# Webhook payload example
```
"{
    "event":"NotificationSent",
    "unique":1571126544,
    "data":{
       "message":"Уважаемый(ая) Евгения1 Бугагашевна, пользователь оставил онлайн заявку на прием с сайта iDoctor.kz. 
        Данные пользователя:
        yevgeniya polyukhovich,
        телефон: 77772090300,
        email: zhenya@ololo.com,
        комментарий: would like to visit this doctor,
        дата и время: 2019-10-15 00:00:00,"
     "addressee":{
         "custom_fields":{
             "email":"el.viento.de.plata@gmail.com",
             "phone":"77772090306"
         }
      }
    }
}"
```
# Headers
| Header| Description|
| ------------- |:-------------:|
|`sign `| sha1 of (client secret + full webhook payload)
