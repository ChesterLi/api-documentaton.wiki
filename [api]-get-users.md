_Authorization is required (you have to send authorization  header with success token)_<br/>

### Scopes
read-only-user

### URL
api/user

### Method
GET

### Parametrs
phone = string - Returns users with requeted phone<br/>

### Success
**httpStatusCode**: 200<br/>
**Response exapmle**:<br/>
 ```
{
    "data": [
        {
            "id": 89,
            "firstname": "Ирина Шегай",
            "lastname": "",
            "patronymic": null,
            "birthday": null,
            "phone": "77773519951",
            "showing_phone": "",
            "email": "shegay0103@gmail.com",
            "doctor_id": null,
            "roles": [
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 10:19:08.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-04-15 15:37:09.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 90,
            "firstname": "Салтанат",
            "lastname": "Турыскулова",
            "patronymic": null,
            "birthday": null,
            "phone": "77010800095",
            "showing_phone": "",
            "email": "t.salta@mail.ru",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 10:19:22.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 10:20:50.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 91,
            "firstname": "Asset",
            "lastname": "Mamyraimov",
            "patronymic": null,
            "birthday": null,
            "phone": "77473903110",
            "showing_phone": "",
            "email": "mamiraimov.aset@gmail.com",
            "doctor_id": null,
            "roles": [
                null,
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 10:23:14.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-02-08 18:29:07.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 93,
            "firstname": "Динара",
            "lastname": "Куликешева",
            "patronymic": "Амерхановна",
            "birthday": null,
            "phone": "77788758866",
            "showing_phone": "",
            "email": "d.kulikesheva@gmail.com",
            "doctor_id": null,
            "roles": [
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 10:38:17.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-05-16 16:58:00.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 95,
            "firstname": "Alex Fed",
            "lastname": "fed",
            "patronymic": "r",
            "birthday": null,
            "phone": "77017201942",
            "showing_phone": "",
            "email": "alex@fed.kz",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 10:42:16.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-02-12 13:27:18.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 97,
            "firstname": "Айша",
            "lastname": "Ахметова",
            "patronymic": "Нурмухамедкызы",
            "birthday": null,
            "phone": "77765554131",
            "showing_phone": "",
            "email": "tvixa40@gmail.com",
            "doctor_id": null,
            "roles": [
                null,
                null,
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 10:44:05.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 10:48:22.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 98,
            "firstname": "Женя",
            "lastname": "Доктор",
            "patronymic": null,
            "birthday": "2019-01-27",
            "phone": "77777777776",
            "showing_phone": "+7 (700) 799-87",
            "email": "zhenya_doctor@mail.ru",
            "doctor_id": 8163,
            "roles": [
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 10:52:03.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 10:52:03.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 105,
            "firstname": "lolol",
            "lastname": "ololo",
            "patronymic": null,
            "birthday": null,
            "phone": "77772090355",
            "showing_phone": "",
            "email": "evgeniya.polyukhovich@gmail.com",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 11:30:24.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 11:30:24.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 110,
            "firstname": "Garfild",
            "lastname": "Pekinesovich",
            "patronymic": null,
            "birthday": null,
            "phone": "77088050857",
            "showing_phone": "",
            "email": "tvixa40@yandex.kz",
            "doctor_id": 29916,
            "roles": [
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 12:27:22.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-02-12 15:46:25.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 111,
            "firstname": "Стефани",
            "lastname": "Буттхавонг",
            "patronymic": null,
            "birthday": null,
            "phone": "77072335233",
            "showing_phone": "",
            "email": "vongstef@gmail.com",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 12:33:09.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 12:33:34.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 112,
            "firstname": "Айсана",
            "lastname": "Жуманова",
            "patronymic": null,
            "birthday": null,
            "phone": "77474173153",
            "showing_phone": "",
            "email": "zhumanova.aisana@gmail.com",
            "doctor_id": null,
            "roles": [
                null,
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 12:58:15.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-03-13 15:38:28.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 113,
            "firstname": "Aziza",
            "lastname": "Nauryzbayeva",
            "patronymic": "Ardakkyzy",
            "birthday": null,
            "phone": "77010982000",
            "showing_phone": "",
            "email": "nauryzbayeva.aktau@gmail.com",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 13:04:38.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 13:06:23.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 115,
            "firstname": "iDoctor.kz",
            "lastname": "Консультант",
            "patronymic": null,
            "birthday": null,
            "phone": "77021526367",
            "showing_phone": "77021526366",
            "email": "kamila.mccaslin@gmail.com",
            "doctor_id": 29908,
            "roles": [
                null,
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 13:37:30.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-04-08 21:44:33.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 116,
            "firstname": "Гульжахан",
            "lastname": "Иргайбаева",
            "patronymic": "Ахиновна",
            "birthday": "1974-08-29",
            "phone": "77474707990",
            "showing_phone": "77474707990",
            "email": "guljahan.1974.1@gmail.com",
            "doctor_id": 1748,
            "roles": [
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 13:47:59.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-06-04 04:07:31.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 117,
            "firstname": "Сабина",
            "lastname": "Саятжан",
            "patronymic": null,
            "birthday": null,
            "phone": "77017179812",
            "showing_phone": "",
            "email": "ssytzhn@gmail.com",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 15:51:03.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-23 00:29:48.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 118,
            "firstname": "Алинур",
            "lastname": "Абдураимова",
            "patronymic": null,
            "birthday": null,
            "phone": "77022689609",
            "showing_phone": "",
            "email": "abduraimovaat@gmail.com",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 16:24:45.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 16:25:13.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 119,
            "firstname": "Кайрат",
            "lastname": "Абдразаков",
            "patronymic": "Балташевич",
            "birthday": "1969-12-20",
            "phone": "77778333436",
            "showing_phone": "77778333436",
            "email": "nevrolog_kaira@mail.ru",
            "doctor_id": 334,
            "roles": [
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 16:42:33.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 16:48:52.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 120,
            "firstname": "Кристина",
            "lastname": "Ким",
            "patronymic": null,
            "birthday": null,
            "phone": "77074082928",
            "showing_phone": "",
            "email": "kristinakim99@gmail.com",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 18:11:56.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 18:13:45.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 121,
            "firstname": "Абдусамад",
            "lastname": "Рустамбеков",
            "patronymic": null,
            "birthday": null,
            "phone": "77077060705",
            "showing_phone": "",
            "email": "Abdyssamad97@gmail.com",
            "doctor_id": null,
            "roles": [
                null
            ],
            "created_at": {
                "date": "2019-01-22 18:13:03.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 18:13:23.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        },
        {
            "id": 122,
            "firstname": "Галия",
            "lastname": "Калибекова",
            "patronymic": null,
            "birthday": null,
            "phone": "77011016616",
            "showing_phone": "77016614002",
            "email": "kalibekova.galiya@mail.ru",
            "doctor_id": 29917,
            "roles": [
                null,
                null
            ],
            "created_at": {
                "date": "2019-01-22 19:35:44.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            },
            "updated_at": {
                "date": "2019-01-22 19:36:06.000000",
                "timezone_type": 3,
                "timezone": "Asia/Almaty"
            }
        }
    ],
    "links": {
        "first": "http://cabinet.idoctor.local/api/user?page=1",
        "last": "http://cabinet.idoctor.local/api/user?page=46",
        "prev": null,
        "next": "http://cabinet.idoctor.local/api/user?page=2"
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 46,
        "path": "http://cabinet.idoctor.local/api/user",
        "per_page": 20,
        "to": 20,
        "total": 917
    }
}
```

### Error
**httpStatusCode**: 404<br/>
**"errors": "Not Found!"**