_Authorization is required (you have to send authorization  header with success token)_<br/>

### Scope 
manage-doctor

### URL
/api/doctors/{id} 

### Method
PATCH

### Parametrs
firstname          &nbsp;- required|string<br/>
lastname           &nbsp;- required|string<br/>
patronymic         &nbsp;- string<br/>
qualifications     &nbsp;- required|array of int<br/>
skills             &nbsp;- required|array of int<br/>
illnesses          &nbsp;- required|array of int<br/>
city_id            &nbsp;- required|integer<br/>
works_since_year   &nbsp;- required|int<br/>
services:<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  services[i]id   &nbsp;- required|integer<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; services[i]price&nbsp;- required|decimal<br/>
child             &nbsp;- required|integer<br/>
child_min_age     &nbsp;- integer|required_if:child=1<br/>
child_max_age     &nbsp;- integer|required_if:child=1<br/>
user_id           &nbsp;- required|integer<br/>
about_text        &nbsp;- string<br/>
treatment_text    &nbsp;- string<br/>
grad_text        &nbsp;- string<br/>
exp_text         &nbsp;- string<br/>
community_text   &nbsp;- string<br/>
certs_text       &nbsp;- string<br/>
status           &nbsp;- required|integer<br/>
email            &nbsp;- required|string<br/>
ambulatory       &nbsp;- required|integer<br/>
ambulatory_price &nbsp;- required_if:ambulatory = 1|integer<br/>
show_phone       &nbsp;- required|integer<br/>
phones.*         &nbsp;-required|numeric|digits:11 <br/>


### Success
returns updated doctor proffesional data
**httpStatusCode**: 200<br/>
**Response exapmle**:<br/>
 ```
{
    "doctor": {
        "id": 1303,
        "user_id": 119,
        "phones": [
            {
                "id": 32333,
                "number": "77772228101",
                "active": 1,
                "verified_at": null
            },
            {
                "id": 32334,
                "number": "77773334201",
                "active": 1,
                "verified_at": null
            }
        ],
        "avatar": "/images/no-userpic.gif",
        "city": {
            "name": "Астана",
            "id": 7,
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
            },
            {
                "name": "Врач",
                "id": 1,
                "pivot": {
                    "doctor_id": 1303,
                    "qualification_id": 1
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
            }
        ],
        "works_since_year": "2000",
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
            }
        ],
        "services": [
            {
                "name": "УЗИ брюшной полости (печень, желчный пузырь,поджелудочная железа,селезенка)",
                "id": 2,
                "pivot": {
                    "doctor_id": 1303,
                    "service_id": 2,
                    "price": 0
                }
            },
            {
                "name": "УЗИ почек",
                "id": 3,
                "pivot": {
                    "doctor_id": 1303,
                    "service_id": 3,
                    "price": null
                }
            }
        ],
        "child": 1,
        "child_min_age": "12",
        "child_max_age": "18",
        "ambulatory": "1",
        "ambulatory_price": "1000",
        "showing_phone": "77772090311",
        "about_text": "olololo",
        "treatment_text": null,
        "grad_text": null,
        "exp_text": null,
        "community_text": null,
        "certs_text": null
    },
    "status": 200
}
```

### Errors
**httpStatusCode**:401<br/>
**OAuthServerException **

**httpStatusCode**: 404<br/>
**"errors": "Not Found!"**

**httpStatusCode**: 422<br/>
**Example:**
```
{
    "message": "The given data was invalid.",
    "errors": {
        "skills": [
            "Поле skills обязательно для заполнения."
        ]
    }
}
```

