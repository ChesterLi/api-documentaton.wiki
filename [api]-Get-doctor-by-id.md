_Authorization is required (you have to send authorization  header with success token)_<br/>

### Scope
read-only-doctor

### URL
api/doctors/{id} 

### Method
GET

### Parametrs
 with_documents = true - Returns doctor with user (in cabinet, doestn work with old users), with documents<br/>
 withMedcenters = 1 - Returns doctor with medcenters<br/>

### Success
Returns doctor proffesional data
**httpStatusCode**: 200<br/>
**Response exapmle**:<br/>
 ```
{
    "doctor": {
        "id": 1303,
        "name": "Федорченко Александр gfdgfd",
        "alias": "14572-gfggg-gfgd-gfdgfd",
        "user_id": 119,
        "phone": "77772090311",
        "email": "trolololo222@mail.ru",
        "avatar": "/images/no-userpic.gif",
        "city": {
            "name": "Алматы",
            "id": 6,
            "href": "http://idoctor.local/doctors"
        },
        "qualifications": [
            {
                "name": "Вторая категория",
                "id": 2,
                "pivot": {
                    "doctor_id": 1303,
                    "qualification_id": 2
                }
            }
        ],
        "skills": [
            {
                "name": "Аллерголог",
                "id": 3,
                "pivot": {
                    "doctor_id": 1303,
                    "skill_id": 3,
                    "weight": 0
                }
            },
            {
                "name": "Андролог",
                "id": 4,
                "pivot": {
                    "doctor_id": 1303,
                    "skill_id": 4,
                    "weight": 0
                }
            },
            {
                "name": "Гастроэнтеролог",
                "id": 7,
                "pivot": {
                    "doctor_id": 1303,
                    "skill_id": 7,
                    "weight": 0
                }
            },
            {
                "name": "Дерматолог",
                "id": 12,
                "pivot": {
                    "doctor_id": 1303,
                    "skill_id": 12,
                    "weight": 0
                }
            }
        ],
        "works_since_year": "1993",
        "illnesses": [
            {
                "name": "Трахеит",
                "id": 8,
                "pivot": {
                    "doctor_id": 1303,
                    "illness_id": 8
                }
            },
            {
                "name": "Эпидемический сыпной тиф",
                "id": 6,
                "pivot": {
                    "doctor_id": 1303,
                    "illness_id": 6
                }
            },
            {
                "name": "Аллергический альвеолит",
                "id": 305,
                "pivot": {
                    "doctor_id": 1303,
                    "illness_id": 305
                }
            }
        ],
        "services": [
            {
                "name": "Комплексное УЗИ органов (печень, желчный пузырь, поджелудочная железа, селезенка, почки)",
                "id": 1,
                "pivot": {
                    "doctor_id": 1303,
                    "service_id": 1,
                    "price": 0
                }
            },
            {
                "name": "УЗИ брюшной полости (печень, желчный пузырь,поджелудочная железа,селезенка)",
                "id": 2,
                "pivot": {
                    "doctor_id": 1303,
                    "service_id": 2,
                    "price": 0
                }
            }
        ],
        "child": 1,
        "child_min_age": 0,
        "child_max_age": 7,
        "ambulatory": 1,
        "ambulatory_price": 2000,
        "about_text": "olololo",
        "treatment_text": null,
        "grad_text": null,
        "exp_text": null,
        "community_text": null,
        "certs_text": null,
        "feedback_link": "http://idoctor.local/almaty/doctor/14572-gfggg-gfgd-gfdgfd/mass-feedback",
        "medcenters": [
                {
                    "id": 190,
                    "name": ""
                }
            ],
            "replaced_phone": "87273468717,8",
            "comments_count": 6
    },
    "status": 200
}
```

### Error
**httpStatusCode**: 404<br/>
**"errors": "Not Found!"**