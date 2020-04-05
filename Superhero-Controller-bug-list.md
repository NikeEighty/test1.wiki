### 1. Internal server error при отправке post без параметра mainSkill
**отправить запрос**  
curl -X POST "https://superhero.qa-test.csssr.com/superheroes" -H "accept: */*" -H "Content-Type: application/json" -d "{ \"birthDate\": \"2019-02-21\", \"city\": \"New York\", \"fullName\": \"Iron Mane\", \"gender\": \"M\", \"phone\": \"+74998884433\"}"

**возвращается**  
{  
  "timestamp": "2020-03-29T10:03:31.138+0000",  
  "status": 500,  
  "error": "Internal Server Error",  
  "message": "could not execute statement; SQL [n/a]; constraint [null]; nested exception is org.hibernate.exception.ConstraintViolationException: could not execute statement",  
  "path": "/superheroes"  
}

**ожидался ответ обработанной ошибкой**

**при запросе без других параметров, например,fullName, возвращается**  
code 403  
Error:  
{  
  "message": "Incorrect request data",  
  "code": "BAD_REQUEST"  
}

### 2.Можно добавить запись с пустым fullName
**отправить запрос**  
curl -X POST "https://superhero.qa-test.csssr.com/superheroes" -H "accept: */*" -H "Content-Type: application/json" -d "{ \"birthDate\": \"2019-02-21\", \"city\": \"New York\", \"fullName\": \"\", \"gender\": \"M\", \"mainSkill\": \"Warior\", \"phone\": \"+74998884433\"}"  
**возвращается**  
code200  
{  
  "id": 662,  
  "fullName": "",  
  "birthDate": "2019-02-21",  
  "city": "New York",  
  "mainSkill": "Warior",  
  "gender": "M",  
  "phone": null  
}  
**ожидалось**  
code 403  
Error:  
{  
  "message": "Incorrect request data",  
  "code": "BAD_REQUEST"  
}

### 3. Не всегда возвращается успешно созданная запись
повторяется не стабильно
POST завершается успешно, но при вызове GET /superheroes новая запись не возвращается.
Если повторить GET несколько раз, запись возвращается, но общее количество записей при этом отличается на 10.
С GET /id 

