_Authorization is required (you have to send authorization  header with success token)_<br/>

### Scope
read-only-doctor

### URL
api/doctors

### Method
GET

### Parametrs
 hasReviews =  true - returns doctors with reviews<br/>
 is_active = 1, returns only active doctors<br/>
 qualification = array of qualifications ids, or int - returns doctors with requested qualifications <br/>
 medcenter = int - returns doctors for requested medcenter<br/>
 illnesses = array of illnesses ids - returns doctors for requested medcenter<br/>
 district = int - returns doctors by district <br/>
skills = array of skills ids - returns doctors for requested skills<br/>
city = int - returns doctors for requested city<br/>
user = int - returns doctor for requested user<br/>
skills = array of skills ids - returns doctors for requested skills<br/> 
withMedcenters = 1 - Returns doctor with medcenters<br/>

| Key             | Type          | Description                                                                       |
| ----------------|:-------------:| ---------------------------------------------------------------------------------:|
| `hasAccount `   | bool          | Returns doctors with user (or without)                                            |
| `status     `   | 0/1           | retusns doctors by status                                                         |
| `hasPhone `     | true          | returns doctors with phone                                                        |
 |`hasReviews`    | true          |returns only active doctors                                                        |
 |`qualification `| int/array     | array of qualifications ids, if int - returns doctors with requested qualification|
 |`medcenter `    | int           | returns doctors for requested medcenter                                           |
 |`illnesses `    | array of ids  | returns doctors for requested medcenter                                           |
 |`skills `       | array of ids  | returns doctors for requested skills                                              |
 |`city `         | int           |returns doctors for requested city                                                 |
 |`withMedcenters`| true          |Returns doctor with medcenters                                                     |





### Success
Returns doctor proffesional data
**httpStatusCode**: 200<br/>
**Response exapmle**:<br/>
 ```
{
    "data": [
        {
            "id": 1,
            "name": "Любой Любой",
            "alias": "1-lyuboy-lyuboy",
            "user_id": 2,
            "phone": null,
            "email": null,
            "avatar": "/images/doctors/1/1/SLg1o1FBogSseukrHStFg7XKT9qVd2zFtrJTlu15_300x300.png",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Высшая категория",
                    "id": 4,
                    "pivot": {
                        "doctor_id": 1,
                        "qualification_id": 4
                    }
                }
            ],
            "skills": [
                {
                    "name": "Senior manager",
                    "id": 293,
                    "pivot": {
                        "doctor_id": 1,
                        "skill_id": 293,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "2013",
            "illnesses": [
                {
                    "name": "Абсцесс",
                    "id": 50,
                    "pivot": {
                        "doctor_id": 1,
                        "illness_id": 50
                    }
                },
                {
                    "name": "Аденовирус",
                    "id": 52,
                    "pivot": {
                        "doctor_id": 1,
                        "illness_id": 52
                    }
                },
                {
                    "name": "Аденомиоз тела матки",
                    "id": 54,
                    "pivot": {
                        "doctor_id": 1,
                        "illness_id": 54
                    }
                }
            ],
            "services": [],
            "child": 0,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 1,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77777777777",
            "show_phone": 0,
            "status": 0,
            "avg_rate": 0,
            "about_text": "213gddjm",
            "treatment_text": null,
            "grad_text": null,
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/1-lyuboy-lyuboy/mass-feedback",
            "medcenters": [
                {
                    "id": 190,
                    "name": ""
                }
            ],
            "replaced_phone": "87273468717,8",
            "comments_count": 6
        },
        {
            "id": 2,
            "name": "Алдабергенова Алия",
            "alias": "2-aldabergenova-aliya",
            "user_id": null,
            "phone": "77272609848",
            "email": "sbsmed.keremet@mail.ru",
            "avatar": "/uploads/doctor/2/optimized/687b3cfda5e4dd860132fd178435b9f4_300x300-q-85.JPG",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 2,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Невролог (Невропатолог)",
                    "id": 24,
                    "pivot": {
                        "doctor_id": 2,
                        "skill_id": 24,
                        "weight": 0
                    }
                },
                {
                    "name": "Педиатр",
                    "id": 29,
                    "pivot": {
                        "doctor_id": 2,
                        "skill_id": 29,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1979",
            "illnesses": [
                {
                    "name": "Абсцесс",
                    "id": 50,
                    "pivot": {
                        "doctor_id": 2,
                        "illness_id": 50
                    }
                },
                {
                    "name": "Аденовирус",
                    "id": 52,
                    "pivot": {
                        "doctor_id": 2,
                        "illness_id": 52
                    }
                },
                {
                    "name": "Аденома простаты",
                    "id": 53,
                    "pivot": {
                        "doctor_id": 2,
                        "illness_id": 53
                    }
                }
            ],
            "services": [],
            "child": 0,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77273026000",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 5,
            "about_text": "<h3><br></h3>",
            "treatment_text": "<ul><li>Осмотр оценка физического и в психомоторного развития ребенка</li><li>комплексная оценка состояния здоровья, анамнеза, перенесенных заболеваний</li><li>рекомендации по уходу и питанию, иммунопрофилактике</li><li>план дальнейшего наблюдения и обследований. Образование</li></ul>",
            "grad_text": "<ul><li>АГМИ</li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1976-1982 гг.</p><ul><li>АГИУВ </li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2009 г.</p>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/2-aldabergenova-aliya/mass-feedback"
        },
        {
            "id": 6,
            "name": "Толемисова Ажар Жапаровна",
            "alias": "6-tolemisova-azhar-zhaparovna",
            "user_id": 2,
            "phone": null,
            "email": "+",
            "avatar": "/images/no-userpic.gif",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [],
            "skills": [
                {
                    "name": "Стоматолог",
                    "id": 39,
                    "pivot": {
                        "doctor_id": 6,
                        "skill_id": 39,
                        "weight": 0
                    }
                },
                {
                    "name": "Врач ЛФК",
                    "id": 100,
                    "pivot": {
                        "doctor_id": 6,
                        "skill_id": 100,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "2007",
            "illnesses": [
                {
                    "name": "Варикозное расширение вен",
                    "id": 103,
                    "pivot": {
                        "doctor_id": 6,
                        "illness_id": 103
                    }
                },
                {
                    "name": "Шизофрения",
                    "id": 36,
                    "pivot": {
                        "doctor_id": 6,
                        "illness_id": 36
                    }
                }
            ],
            "services": [],
            "child": 0,
            "child_min_age": null,
            "child_max_age": null,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": null,
            "show_phone": 0,
            "status": 0,
            "avg_rate": 3.6666666666666665,
            "about_text": null,
            "treatment_text": "<ul><li>кариес и его осложнения</li><li>некариозные поражения</li><li>пульпит</li><li>периодонтит</li><li>эрозия</li><li>клиновидный дефект</li><li>гипоплазия твёрдых тканей зубов</li></ul>",
            "grad_text": "<ul><li>Семипалатинский государственный Медицинский институт.</li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1988 — 1992 гг.&nbsp;&nbsp;</p><ul><li>Семипалатинский государственный Медицинский институт.</li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1988 — 1992 гг.&nbsp;&nbsp;</p>",
            "exp_text": "<br>",
            "community_text": "&nbsp;",
            "certs_text": "&nbsp;",
            "feedback_link": "https://idoctor.kz/almaty/doctor/6-tolemisova-azhar-zhaparovna/mass-feedback"
        },
        {
            "id": 7,
            "name": "Кыдырбаева Алия Манарбековна",
            "alias": "7-kyidyirbaeva-aliya-manarbekovna",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/images/no-userpic.gif",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [],
            "skills": [
                {
                    "name": "Ревматолог",
                    "id": 36,
                    "pivot": {
                        "doctor_id": 7,
                        "skill_id": 36,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "2002",
            "illnesses": [
                {
                    "name": "Авитаминоз",
                    "id": 51,
                    "pivot": {
                        "doctor_id": 7,
                        "illness_id": 51
                    }
                },
                {
                    "name": "Аденомиоз тела матки",
                    "id": 54,
                    "pivot": {
                        "doctor_id": 7,
                        "illness_id": 54
                    }
                },
                {
                    "name": "Аллергический ринит",
                    "id": 279,
                    "pivot": {
                        "doctor_id": 7,
                        "illness_id": 279
                    }
                }
            ],
            "services": [],
            "child": 0,
            "child_min_age": null,
            "child_max_age": null,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": null,
            "show_phone": 0,
            "status": 1,
            "avg_rate": 3.6,
            "about_text": "<p><br></p>",
            "treatment_text": "<ul><li>остеопороз</li><li>ревматоидный артрит</li><li>диффузные заболевания соединительной ткани</li></ul>",
            "grad_text": null,
            "exp_text": "<ul><li>2005г- повышение квалификации по теме « Актуальные вопросы по ревматологии»</li><li>2008г- переподготовка по циклу « Ультразвуковая диагностика заболеваний заболеваний органов брюшной полости, забрюшинного пространства и органов малого таза».</li><li>2012г-курс переподготовки по специальности « Лучевая диагностика».</li><li>2014г- повышение квалификации по теме «Ультразвуковая диагностика сосудистых заболеваний» в г. Барнауле, РФ</li></ul>",
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/7-kyidyirbaeva-aliya-manarbekovna/mass-feedback"
        },
        {
            "id": 8,
            "name": "Кораблёв Андрей Анатольевич",
            "alias": "8-korablev-andrey-anatolevich",
            "user_id": null,
            "phone": "77272596026",
            "email": "+",
            "avatar": "/uploads/doctor/8/optimized/70509ff3eb4f1432e99a608394e1f0d3_300x300-q-85.JPG",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [],
            "skills": [
                {
                    "name": "Стоматолог",
                    "id": 39,
                    "pivot": {
                        "doctor_id": 8,
                        "skill_id": 39,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1991",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": null,
            "child_max_age": null,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77272596026",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 4.833333333333333,
            "about_text": "<p><br></p>",
            "treatment_text": "<ul><li>Протезирования зубов</li><li>Имплантология</li></ul>",
            "grad_text": "<ul><li>АГМИ-1990., интернатура ГСП №6</li><li>АШУВ – повышение квалификации врача стоматолога ортопеда-хирурга</li></ul>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/8-korablev-andrey-anatolevich/mass-feedback"
        },
        {
            "id": 9,
            "name": "Калмыкова Татьяна Александровна",
            "alias": "9-kalmykova-tatyana-aleksandrovna",
            "user_id": null,
            "phone": "77089722782",
            "email": "+",
            "avatar": "/images/Gu7BJC6GWOsa5DJhQCTSUUnGDIxv6el3NyayhmqU_300x300.png",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [],
            "skills": [
                {
                    "name": "Стоматолог",
                    "id": 39,
                    "pivot": {
                        "doctor_id": 9,
                        "skill_id": 39,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1995",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": null,
            "child_max_age": null,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77279722782",
            "show_phone": 1,
            "status": 0,
            "avg_rate": 4.416666666666667,
            "about_text": "-",
            "treatment_text": "<ul><li>Лечение заболеваний парадонта;</li><li>Методы современной эндодонтии;</li><li>Эффективные методы отбеливания в эстетической стоматологии;</li><li>Реставрация зубов разной сложности.&nbsp; &nbsp;&nbsp;</li></ul>",
            "grad_text": "<ul><li>Алматинский Государственный Медицинский Институт (АГМИ) по специальности \"Стоматология\"</li></ul>",
            "exp_text": "-",
            "community_text": "-",
            "certs_text": "<ul><li>Клиническая пародонтология, Протокол консервативного лечения заболеваний тканей пародонта.</li><li> Второй международный стоматологический конгресс «Dentsply Sirona World СНГ 2018».</li><li> Revolutionary Innovations in Shaping and Obturation of Root canal, Practical aspects of Everyday Endodontics</li></ul>",
            "feedback_link": "https://idoctor.kz/almaty/doctor/9-kalmykova-tatyana-aleksandrovna/mass-feedback"
        },
        {
            "id": 10,
            "name": "Доненбаева Алия Темирболатовна",
            "alias": "10-donenbaeva-aliya-temirbolatovna",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/uploads/doctor/10/optimized/3c741930e3495c5efe8cf74161cb2a22_300x300-q-85.JPG",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [],
            "skills": [
                {
                    "name": "Стоматолог",
                    "id": 39,
                    "pivot": {
                        "doctor_id": 10,
                        "skill_id": 39,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "2003",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": null,
            "child_max_age": null,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": null,
            "show_phone": 0,
            "status": 1,
            "avg_rate": 3.1,
            "about_text": null,
            "treatment_text": "<ul><li>прикус у детей и взрослых</li><li> кариес и его осложнения</li><li>кариозные и некариозные поражения</li></ul>",
            "grad_text": null,
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/10-donenbaeva-aliya-temirbolatovna/mass-feedback"
        },
        {
            "id": 11,
            "name": "Джубатканова Гульмира Аманшаевна",
            "alias": "11-djubatkanova-gulmira-amanshaevna",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/uploads/doctor/11/0a20de3a244b65b04a39d59ddfb41287_300x300.png",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [],
            "skills": [
                {
                    "name": "ЛОР (Отоларинголог)",
                    "id": 19,
                    "pivot": {
                        "doctor_id": 11,
                        "skill_id": 19,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1997",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": null,
            "child_max_age": null,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": null,
            "show_phone": 0,
            "status": 1,
            "avg_rate": 3.65,
            "about_text": "<p>Врач поможет в решении следующих проблем:</p><ul><li>Заболевания наружного и среднего уха,</li><li>острого хронического ринита,</li><li>Ангина;</li><li>Отит;</li><li>Безоперационное лечение хронического тонзиллита;</li><li>Острый и хронический ларингит;</li><li>Хронический фарингит;</li><li>Аденоидит без оперативного вмешательства;</li><li>Удаление инородных тел из ЛОР-органов.</li></ul>",
            "treatment_text": null,
            "grad_text": "<ul><li>Актюбинский государственный медицинский институт, первичная переподготовка на базе городской клинической больницы №5 г. Алматы.</li></ul>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/11-djubatkanova-gulmira-amanshaevna/mass-feedback"
        },
        {
            "id": 12,
            "name": "Гавричков Андрей Валерьевич",
            "alias": "12-gavrichkov-andrey-valerevich",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/uploads/doctor/12/optimized/abff29e253310c8e8c0b9b99b0ed244b_300x300-q-85.JPG",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 12,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Стоматолог",
                    "id": 39,
                    "pivot": {
                        "doctor_id": 12,
                        "skill_id": 39,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1991",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77768866222",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 3.9,
            "about_text": "<p><br></p>",
            "treatment_text": "<p><br></p>",
            "grad_text": null,
            "exp_text": "<ul><li>1992г. АГМИ высшее медицинское, специальность терапевт</li></ul><ul><li>1992г.-1993г. Интернатура в РСП</li><li><br></li><li>1993г.-1994г. 11-я стомотологическая поликлиника</li><li><br></li><li>1994г.-1995г. кафедра терапевтической стоматологии АГМИ</li><li><br></li><li>1995г.-1998г. 1-я городская стомотологическая поликлиника</li><li><br></li><li>1998г.-2001г. ИП \"стоматология\" салон САЛТ</li><li><br></li><li>2001г.-2005г. Фонд \"Бобек\"- реабилитационный центр по лечению детей с хроническими заболеваниями</li></ul>",
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/12-gavrichkov-andrey-valerevich/mass-feedback"
        },
        {
            "id": 13,
            "name": "Бердибаева Гульнар Мусахановна",
            "alias": "13-berdibaeva-gulnar-musahanovna",
            "user_id": null,
            "phone": null,
            "email": null,
            "avatar": "/uploads/doctor/13/optimized/822a364b0c4c448e74c0b5135611d949_300x300-q-85.jpg",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Специалист",
                    "id": 13,
                    "pivot": {
                        "doctor_id": 13,
                        "qualification_id": 13
                    }
                }
            ],
            "skills": [
                {
                    "name": "УЗИ-специалист",
                    "id": 42,
                    "pivot": {
                        "doctor_id": 13,
                        "skill_id": 42,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1985",
            "illnesses": [],
            "services": [],
            "child": 1,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77272223995",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 4.75,
            "about_text": null,
            "treatment_text": "<ul><li>УЗИ брюшной полости</li><li>УЗИ щитовидной железы</li><li>УЗИ молочной железы</li><li>УЗИ почек и надпочечников</li><li>УЗИ головного мозга у детей (нейросонография)<br></li><li>Исследование проходимости и тромбооклюзионных поражений, </li><li>Исследование проходимости артерий </li><li>Исследование проходимости вен нижних и верхних конечностей</li><li>Исследование проходимости брахиоцефальных артерий</li><li>Исследование проходимости интракраниальных сосудов</li><li>Исследование проходимости брюшной аорты и висцеральных ветвей</li><li>Исследование проходимости почечных артерий</li><li>Радиометрия молочных желез</li><li>Радиометрия щитовидной железы</li><li>Радиометрия матки и яичников</li><li>Радиометрия печени</li><li>Радиометрия почек</li></ul>",
            "grad_text": "<ul><li>АГМИ </li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1982г.</p><ul><li>АГИУВ КазНМУ, Повышение квалификации</li></ul>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/13-berdibaeva-gulnar-musahanovna/mass-feedback"
        },
        {
            "id": 15,
            "name": "Назарова Татьяна Александровна",
            "alias": "15-nazarova-tatyana-aleksandrovna",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/uploads/doctor/15/bcb0a68ffa1973689798158d42e3472d_300x300.png",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [],
            "skills": [
                {
                    "name": "Косметолог",
                    "id": 17,
                    "pivot": {
                        "doctor_id": 15,
                        "skill_id": 17,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "2009",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": null,
            "child_max_age": null,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77272217777",
            "show_phone": 0,
            "status": 1,
            "avg_rate": 5,
            "about_text": "<p><br></p>",
            "treatment_text": "<div>Лечение угревой болезни<br></div><div>дермообразия&nbsp;</div><div>пилинги</div><div>омолаживание</div><div>имплантация волос</div><div>нитевой лифтинг (альтернатива хирургическому смаслифтингу)</div><div>Лазерная БИОРЕВИТАЛИЗАЦИЯ (RedLine)</div><div>Контурная пластика ( увеличение объёма губ, восполнение недостающих объёмов лица, удаление морщин)</div><div>ЭНДОПИЛ - процедура безоперационной подтяжки кожи лица, подтяжка ягодиц, внутренней поверхности бедра)</div><div>Диспорт, Ботокс</div><div>чистка лица (механическая чистка ,ультразвуковая чистка, маска по типу кожи, маска парафиновая)</div><div>удаление новообразований на коже (электрокоагуляция, криотерапия) - бородавка, папилломы, родинки)</div><div>Удаление сосудов (звезчатые сосуды,купероз )</div><div>уходовые процедуры&nbsp;</div>",
            "grad_text": "<div>АГМИ-факультет дерматокосметологии</div><div><br></div><div>Международный конгресс г.Москва</div>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/15-nazarova-tatyana-aleksandrovna/mass-feedback"
        },
        {
            "id": 16,
            "name": "Клышева Галина Гайнизалловна",
            "alias": "16-klyisheva-galina-gaynizallovna",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/uploads/doctor/16/optimized/63d58046546bc7c3b3d1e06e10c61986_300x300-q-85.JPG",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [],
            "skills": [
                {
                    "name": "Аллерголог",
                    "id": 3,
                    "pivot": {
                        "doctor_id": 16,
                        "skill_id": 3,
                        "weight": 0
                    }
                },
                {
                    "name": "Педиатр",
                    "id": 29,
                    "pivot": {
                        "doctor_id": 16,
                        "skill_id": 29,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1972",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": null,
            "child_max_age": null,
            "ambulatory": 1,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": null,
            "show_phone": 0,
            "status": 1,
            "avg_rate": 4.178571428571429,
            "about_text": "<p><br></p>",
            "treatment_text": "<div>Аллергология</div><div>Иммунология</div><div>Педиатрия.</div>",
            "grad_text": "<div>Санкт-петербург, клиника Раухфуса;&nbsp;</div><div>Алма-ата АГИУВ</div>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/16-klyisheva-galina-gaynizallovna/mass-feedback"
        },
        {
            "id": 17,
            "name": "Киреева Елена Николаевна",
            "alias": "17-kireeva-elena-nikolaevna",
            "user_id": 2,
            "phone": "77272465371",
            "email": null,
            "avatar": "/images/optimized/9iy7sOfwyoTHx566hTmTEbK3zneiWFKI0ynUlZpK_300x300-q-85.jpeg",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 17,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Невролог (Невропатолог)",
                    "id": 24,
                    "pivot": {
                        "doctor_id": 17,
                        "skill_id": 24,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1993",
            "illnesses": [],
            "services": [],
            "child": 1,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 1,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77272465371",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 3.8125,
            "about_text": "<p><br></p>\n<p> Врач временно в отпуске. </p>",
            "treatment_text": null,
            "grad_text": null,
            "exp_text": "<div>В 1987 г. Куйбышевский медицинский институт (Россия)</div><div><br></div><div>С 1992г. Первая специализация по детской неврологии.</div><div><br></div><div>Курсы повышения на кафедре детской неврологии</div><div><br></div><div>Дополнительная информация о враче:</div><div><br></div><div>АТИУВ каждые 5-лет;</div><div><br></div>",
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/17-kireeva-elena-nikolaevna/mass-feedback"
        },
        {
            "id": 18,
            "name": "Кенеева Гульжана Карабековна",
            "alias": "18-keneeva-guljana-karabekovna",
            "user_id": 13369,
            "phone": "77777366271",
            "email": "Keneeva_1966@mail.ru",
            "avatar": "/images/optimized/yRrPIFEnITee3hLeiUVKRNOLJ0cu3VE6esAaCQaB_300x300-q-85.jpeg",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 18,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Инфекционист",
                    "id": 15,
                    "pivot": {
                        "doctor_id": 18,
                        "skill_id": 15,
                        "weight": 0
                    }
                },
                {
                    "name": "Педиатр",
                    "id": 29,
                    "pivot": {
                        "doctor_id": 18,
                        "skill_id": 29,
                        "weight": 0
                    }
                },
                {
                    "name": "Детский гастроэнтеролог",
                    "id": 195,
                    "pivot": {
                        "doctor_id": 18,
                        "skill_id": 195,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1988",
            "illnesses": [
                {
                    "name": "Гастрит",
                    "id": 119,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 119
                    }
                },
                {
                    "name": "Гастрит у детей",
                    "id": 1279,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 1279
                    }
                },
                {
                    "name": "Гастрит хронический",
                    "id": 899,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 899
                    }
                },
                {
                    "name": "Гастродуоденит",
                    "id": 901,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 901
                    }
                },
                {
                    "name": "Гастродуоденит у детей",
                    "id": 1280,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 1280
                    }
                },
                {
                    "name": "Дуоденит",
                    "id": 166,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 166
                    }
                },
                {
                    "name": "Желчекаменная болезнь",
                    "id": 169,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 169
                    }
                },
                {
                    "name": "Колит",
                    "id": 199,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 199
                    }
                },
                {
                    "name": "Колит у детей",
                    "id": 1319,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 1319
                    }
                },
                {
                    "name": "Острый гастрит",
                    "id": 956,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 956
                    }
                },
                {
                    "name": "Панкреатит",
                    "id": 257,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 257
                    }
                },
                {
                    "name": "Панкреатит у детей",
                    "id": 1347,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 1347
                    }
                },
                {
                    "name": "Туберкулез",
                    "id": 14,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 14
                    }
                },
                {
                    "name": "Туберкулез гортани",
                    "id": 1231,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 1231
                    }
                },
                {
                    "name": "Туберкулез костей",
                    "id": 756,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 756
                    }
                },
                {
                    "name": "Туберкулез молочных желез",
                    "id": 426,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 426
                    }
                },
                {
                    "name": "Туберкулез позвоночника",
                    "id": 757,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 757
                    }
                },
                {
                    "name": "Туберкулез почек",
                    "id": 2176,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 2176
                    }
                },
                {
                    "name": "Туберкулез суставов",
                    "id": 758,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 758
                    }
                },
                {
                    "name": "Туберкулез у детей",
                    "id": 1392,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 1392
                    }
                },
                {
                    "name": "Холецистит",
                    "id": 27,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 27
                    }
                },
                {
                    "name": "Холецистит острый",
                    "id": 994,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 994
                    }
                },
                {
                    "name": "Холецистит хронический",
                    "id": 995,
                    "pivot": {
                        "doctor_id": 18,
                        "illness_id": 995
                    }
                }
            ],
            "services": [],
            "child": 1,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 1,
            "ambulatory_price": "10000.00",
            "price": null,
            "showing_phone": "77272223995",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 4.87037037037037,
            "about_text": null,
            "treatment_text": "<ul><li>Фтизиатрия</li><li>Педиатрия</li><li>Инфекционные заболевания (включая детские)</li><li>Гастроэнтерологические заболевания</li></ul>",
            "grad_text": "<ul><li>Алматинский государственный медицинский институт</li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1983 - 1989 гг.</p><div><br></div>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/18-keneeva-guljana-karabekovna/mass-feedback"
        },
        {
            "id": 19,
            "name": "Иванова Ирина Станиславовна",
            "alias": "19-ivanova-irina-stanislavovna",
            "user_id": null,
            "phone": null,
            "email": null,
            "avatar": "/uploads/doctor/19/optimized/55efe38e3519a861a0fa96c8e8c50299_300x300-q-85.JPG",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 19,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Ортопед",
                    "id": 28,
                    "pivot": {
                        "doctor_id": 19,
                        "skill_id": 28,
                        "weight": 0
                    }
                },
                {
                    "name": "Хирург",
                    "id": 45,
                    "pivot": {
                        "doctor_id": 19,
                        "skill_id": 45,
                        "weight": 0
                    }
                },
                {
                    "name": "Детский хирург-ортопед",
                    "id": 255,
                    "pivot": {
                        "doctor_id": 19,
                        "skill_id": 255,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1979",
            "illnesses": [
                {
                    "name": "Бедренная грыжа",
                    "id": 883,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 883
                    }
                },
                {
                    "name": "Вывих",
                    "id": 538,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 538
                    }
                },
                {
                    "name": "Вывих голеностопного сустава",
                    "id": 539,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 539
                    }
                },
                {
                    "name": "Вывих коленного сустава",
                    "id": 540,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 540
                    }
                },
                {
                    "name": "Вывих надколенника",
                    "id": 541,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 541
                    }
                },
                {
                    "name": "Вывих пальца",
                    "id": 542,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 542
                    }
                },
                {
                    "name": "Вывих предплечья",
                    "id": 544,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 544
                    }
                },
                {
                    "name": "Вывих стопы",
                    "id": 545,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 545
                    }
                },
                {
                    "name": "Вывихи кисти",
                    "id": 546,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 546
                    }
                },
                {
                    "name": "Грыжа межпозвоночных дисков",
                    "id": 227,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 227
                    }
                },
                {
                    "name": "Грыжа пищеводного отверстия диафрагмы",
                    "id": 915,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 915
                    }
                },
                {
                    "name": "Грыжи",
                    "id": 916,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 916
                    }
                },
                {
                    "name": "Плоскостопие",
                    "id": 268,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 268
                    }
                },
                {
                    "name": "Плоскостопие у детей",
                    "id": 1352,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 1352
                    }
                },
                {
                    "name": "Подвывих шейного позвонка",
                    "id": 686,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 686
                    }
                },
                {
                    "name": "Поперечное плоскостопие",
                    "id": 692,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 692
                    }
                },
                {
                    "name": "Продольное плоскостопие",
                    "id": 700,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 700
                    }
                },
                {
                    "name": "Пупочная грыжа",
                    "id": 971,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 971
                    }
                },
                {
                    "name": "Пупочная грыжа у детей",
                    "id": 1359,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 1359
                    }
                },
                {
                    "name": "Ущемление грыжи",
                    "id": 992,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 992
                    }
                },
                {
                    "name": "Артрит",
                    "id": 78,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 78
                    }
                },
                {
                    "name": "Артрит у детей",
                    "id": 1263,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 1263
                    }
                },
                {
                    "name": "Косолапость",
                    "id": 204,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 204
                    }
                },
                {
                    "name": "Переломы костей",
                    "id": 664,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 664
                    }
                },
                {
                    "name": "Полая стопа",
                    "id": 688,
                    "pivot": {
                        "doctor_id": 19,
                        "illness_id": 688
                    }
                }
            ],
            "services": [],
            "child": 1,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77272223995",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 4.1,
            "about_text": "<p>Прием только детского населения. </p>",
            "treatment_text": "<ul><li>Сколиоз</li><li>Дисплазия</li><li><span style=\"font-family: Arial, Helvetica, Verdana, Tahoma, sans-serif; font-size: 15px; line-height: 1.45em;\">Косолапость</span></li></ul>",
            "grad_text": "<ul><li>АГИУВ повышение квалификации</li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1985 г.&nbsp;</p><ul><li>КазНМУ (бывш. АГМИ) им. Асфендиярова педиатрический факультет</li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1980 г.<br></p>",
            "exp_text": "0",
            "community_text": "0",
            "certs_text": "0",
            "feedback_link": "https://idoctor.kz/almaty/doctor/19-ivanova-irina-stanislavovna/mass-feedback"
        },
        {
            "id": 20,
            "name": "Батталов Берик Пулатович",
            "alias": "20-battalov-berik-pulatovich",
            "user_id": null,
            "phone": "77772624103",
            "email": null,
            "avatar": "/images/optimized/y7jOY3HR81ietwdgXbGgPb2zxTlLuY7lrZYG3R7k_300x300-q-85.jpeg",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Высшая категория",
                    "id": 4,
                    "pivot": {
                        "doctor_id": 20,
                        "qualification_id": 4
                    }
                }
            ],
            "skills": [
                {
                    "name": "Уролог",
                    "id": 43,
                    "pivot": {
                        "doctor_id": 20,
                        "skill_id": 43,
                        "weight": 0
                    }
                },
                {
                    "name": "Уролог-андролог",
                    "id": 259,
                    "pivot": {
                        "doctor_id": 20,
                        "skill_id": 259,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "2008",
            "illnesses": [
                {
                    "name": "Аденома простаты",
                    "id": 53,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 53
                    }
                },
                {
                    "name": "Калькулезный простатит",
                    "id": 1786,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 1786
                    }
                },
                {
                    "name": "Кандидоз",
                    "id": 1249,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 1249
                    }
                },
                {
                    "name": "Мочекаменная болезнь",
                    "id": 237,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 237
                    }
                },
                {
                    "name": "Мужское бесплодие",
                    "id": 88,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 88
                    }
                },
                {
                    "name": "Острый пиелонефрит",
                    "id": 2159,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 2159
                    }
                },
                {
                    "name": "Острый простатит",
                    "id": 1797,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 1797
                    }
                },
                {
                    "name": "Пиелонефрит",
                    "id": 265,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 265
                    }
                },
                {
                    "name": "Пиелонефрит у детей",
                    "id": 1350,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 1350
                    }
                },
                {
                    "name": "Простатит",
                    "id": 1804,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 1804
                    }
                },
                {
                    "name": "Уретрит",
                    "id": 2181,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 2181
                    }
                },
                {
                    "name": "Хронический пиелонефрит",
                    "id": 2184,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 2184
                    }
                },
                {
                    "name": "Хронический простатит",
                    "id": 1818,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 1818
                    }
                },
                {
                    "name": "Цистит",
                    "id": 2185,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 2185
                    }
                },
                {
                    "name": "Цистит у мужчин",
                    "id": 2186,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 2186
                    }
                },
                {
                    "name": "Эпидидимит",
                    "id": 43,
                    "pivot": {
                        "doctor_id": 20,
                        "illness_id": 43
                    }
                }
            ],
            "services": [],
            "child": 0,
            "child_min_age": 12,
            "child_max_age": 0,
            "ambulatory": 1,
            "ambulatory_price": "10000.00",
            "price": null,
            "showing_phone": "77772624103",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 4.714285714285714,
            "about_text": null,
            "treatment_text": "<ul><li>Простатит</li><li>Мужское бесплодие</li><li>Пиелонефрит</li><li>ИППП</li><li>Аденома простаты</li><li>Мочекаменная болезнь</li><li>Кандидоз</li><li>Уретрит</li><li>Цистит</li><li>Пиелонефрит</li><li>Вирусные заболевания мочеполовой системы</li><li>Эпидидимит</li></ul>",
            "grad_text": "<ul><li>ВШОЗ, г. Алматы, Управление качеством медицинской помощи. Основы экспертной деятельности. Совершенствование службы внутреннего аудита</li></ul><p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2012 г.</p><ul><li>КРМУ&nbsp; г. Алматы, Инновационные технологии в диагностике и лечении урологических заболеваний</li></ul><p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2011 г.</p><ul><li>АГИУВ г. Алматы, Эндовидеохирургические вмешательства в урологии<br></li></ul><p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2011 г.</p><ul><li>АГИУВг. Алматы, Современные методы генитальной хирургии<br></li></ul><p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2011 г.&nbsp;</p><ul><li>АГИУВ г. Алматы, Нефрология</li></ul><p>&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; 2009 г.</p><ul><li>Казахстанский Медицинский Университет, Интернатура, Урология</li><li>Казахский Национальный Медицинский Университет, Лечебное дело</li></ul>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/20-battalov-berik-pulatovich/mass-feedback"
        },
        {
            "id": 21,
            "name": "Александрова Юлия Сергеевна",
            "alias": "21-aleksandrova-yuliya",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/uploads/doctor/21/optimized/5d4db163ca17a0210c605d4fad73b8a1_300x300-q-85.JPG",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 21,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Невролог (Невропатолог)",
                    "id": 24,
                    "pivot": {
                        "doctor_id": 21,
                        "skill_id": 24,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "2006",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77272792284",
            "show_phone": 0,
            "status": 1,
            "avg_rate": 3.8333333333333335,
            "about_text": null,
            "treatment_text": "<div>судорогоэпилепсии<br></div><div>остехондроза</div><div>консервативное (без операции )</div><div>лечение протрузии дисков, грыж, болей в спене</div><div>головных болей</div><div>восстановительный период инсультов</div><div>Парез лицевого нерва&nbsp;</div>",
            "grad_text": null,
            "exp_text": "<div>КазМУ – врач невропотолог, специализация по нейрофизиологии</div><div>2011 г</div>",
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/21-aleksandrova-yuliya/mass-feedback"
        },
        {
            "id": 22,
            "name": "Адилова Лейла Мукановна",
            "alias": "22-adilova-leyla-mukanovna",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/uploads/doctor/22/optimized/c3367896b753f5404c53bbfb745fbebc_300x300-q-85.JPG",
            "city": {
                "name": "Алматы",
                "id": 6,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 22,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Дерматолог",
                    "id": 12,
                    "pivot": {
                        "doctor_id": 22,
                        "skill_id": 12,
                        "weight": 0
                    }
                },
                {
                    "name": "Трихолог",
                    "id": 41,
                    "pivot": {
                        "doctor_id": 22,
                        "skill_id": 41,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1996",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77272724141",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 3.6,
            "about_text": "<p>Кандидат Медицинских Наук<br></p>\n<p> При записи на прием необходимо 2 дня не мыть голову. </p>",
            "treatment_text": "<ul><li>Лечениеинфекций, передающихся половым путем (ИППП), контактно-бытовым, наследственным, серологическим путем: хламидиоз, уреа- и микоплазмоз, гарднереллез, кандидоз, вирусные заболевания</li><li>Профилактика заболеваний, передающихся половым путем (ЗППП)</li><li>Диагностика и лечение паразитарных, грибковых, гнойничковых дерматозов</li></ul>",
            "grad_text": "<ul><li>КазНМУ (бывш. АГМИ) им. Асфендиярова, врач-педиатр</li></ul><p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1990 - 1996 гг.<br></p>",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/almaty/doctor/22-adilova-leyla-mukanovna/mass-feedback"
        },
        {
            "id": 23,
            "name": "Баженова Елена Борисовна",
            "alias": "23-bajenova-elena",
            "user_id": 2,
            "phone": "77019799153",
            "email": "hr.iclinic2018@gmail.com",
            "avatar": "/images/no-userpic.gif",
            "city": {
                "name": "Астана",
                "id": 7,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 23,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Терапевт",
                    "id": 40,
                    "pivot": {
                        "doctor_id": 23,
                        "skill_id": 40,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1987",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77172955955",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 5,
            "about_text": "<p>Занимается диагностикой и лечением основных&nbsp; видов заболеваний общего профиля.<br></p>",
            "treatment_text": "Общая практика, пульмонология, токсилогия.",
            "grad_text": "Целиноградский государственный медицинский институт (1989 г.)",
            "exp_text": null,
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/astana/doctor/23-bajenova-elena/mass-feedback"
        },
        {
            "id": 24,
            "name": "Громакова Татьяна Никаноровна",
            "alias": "24-gromakova-tatyana",
            "user_id": null,
            "phone": null,
            "email": "+",
            "avatar": "/images/no-userpic.gif",
            "city": {
                "name": "Астана",
                "id": 7,
                "href": "https://idoctor.kz/doctors"
            },
            "qualifications": [
                {
                    "name": "Врач",
                    "id": 1,
                    "pivot": {
                        "doctor_id": 24,
                        "qualification_id": 1
                    }
                }
            ],
            "skills": [
                {
                    "name": "Гинеколог",
                    "id": 10,
                    "pivot": {
                        "doctor_id": 24,
                        "skill_id": 10,
                        "weight": 0
                    }
                }
            ],
            "works_since_year": "1973",
            "illnesses": [],
            "services": [],
            "child": 0,
            "child_min_age": 0,
            "child_max_age": 0,
            "ambulatory": 0,
            "ambulatory_price": "0.00",
            "price": null,
            "showing_phone": "77172373083",
            "show_phone": 1,
            "status": 1,
            "avg_rate": 3.5,
            "about_text": null,
            "treatment_text": "<div>воспалительных заболеваний органов малого таза;</div><div>ЗППП (хламидиоз, папилломо-вирусную инфекцию, уреаплазмоз, микоплазмоз, герпетическую инфекцию, токсоплазмоз, аднексит, эндометрит, вульвит, бактериальный вагиноз и др.);</div><div>миомы матки;</div><div>гиперплазии эндометрия;</div><div>эндометриоза;</div><div>аденомиоза;</div><div>полипов;</div><div>поликистоза;</div><div>дисфункции яичников;</div><div>нарушений менструального цикла.</div>",
            "grad_text": null,
            "exp_text": "<div>Целиноградский государственный медицинский институт (1974 г.)</div><div><br></div><div><br></div>",
            "community_text": null,
            "certs_text": null,
            "feedback_link": "https://idoctor.kz/astana/doctor/24-gromakova-tatyana/mass-feedback"
        }
    ],
    "links": {
        "first": "https://idoctor.kz/api/secured/doctors?page=1",
        "last": "https://idoctor.kz/api/secured/doctors?page=1141",
        "prev": null,
        "next": "https://idoctor.kz/api/secured/doctors?page=2"
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 1141,
        "path": "https://idoctor.kz/api/secured/doctors",
        "per_page": 20,
        "to": 20,
        "total": 22801
    }
}
```

### Error
**httpStatusCode**: 404<br/>
**"errors": "Not Found!"**