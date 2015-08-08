**API Specifications**


**POST requests:**



Request  |    URL    | Query Parameters | Header    | JSON Body |
----------|:-------------:|------:|------------------:|-------------------:|
 POST |  /users/ | N/A | Content-Type:application/json   |{"username":"sherylj","email":"test@gmail.com","password":"xyz"}| 
 POST |    /login |   N/A | Content-Type:application/json | {"email":"test2@gmail.com","password":"trt"}
 POST |    /logout |   N/A | Content-Type:application/json, X-AUTH-TOKEN: "auth-token" | {}
 POST | /languages/ |  N/A |Content-Type:application/json |{"name":"English"}
 POST | /professions/ | N/A |Content-Type:application/json |{"name":"Student"}
POST |  /skills/ | N/A |Content-Type:application/json |{"name":"Databases"}
POST |  /areas/ | N/A |Content-Type:application/json |{"name":"Computer Science"}
POST |  /questions/ | N/A |Content-Type:application/json, X-AUTH-TOKEN: "auth-token" |{"askerName": "sherylj", "skill": "Databases","content":"How to connect to MySQL with Java?","askerId": 1}
POST |  /answers/ | N/A |Content-Type:application/json, X-AUTH-TOKEN: "auth-token" |{"questionId": 1, "content": "Use jdbc connector to connect in Java","answererId": 1}



---------
**GET Requests**


 Request  |    URL    | Query Parameters | Header | JSON Body | Response |
----------|:-------------:|------:|---------:|-------------------:|
 GET | /users | username (E.g. /users?username=sherylj)- Optional | N/A | N/A| N/A | {"boolean":1}
 GET | /languages |  N/A | n/a |N/A| {"data":[{"id":...}]}
 GET | /professions | N/A |N/A |N/A|{"data":[{"id":...}]}
 GET |  /skills | N/A |n/a |n/a|{"data":[{"id":...}]}
 GET |  /areas | N/A |N/A |N/A|{"data":[{"id":...}]}
 GET |  /questions | skillName (E.g. ?skillName=Databases)- Optional | X-AUTH-TOKEN: "auth-token" |n/a| {"data":[{"id":1...}]}
 GET | /answers | questionId (E.g. ?questionId=1)- Optional |X-AUTH-TOKEN: "auth-token" |n/a|{"data":[{"id":1...}]}


---------
--------