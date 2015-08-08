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
