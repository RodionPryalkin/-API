# -API

Задание 1.

Коллекция в swagger, с которой предстоит работать: https://petstore.swagger.io/
Вам необходимо на основе этой коллекции, создать коллекцию в Postman
Нужно будет работать с запросами:

1. Создать нового питомца (метод POST /pet)
Прописать скрипт, который берет из тела ответа id созданного питомца и записывает в 
окружение.
Подсказка: скрипт прописывается во вкладке «tests», для записи переменной в 
окружение можно использовать pm.environment
При создании питомца id передавать не нужно, он проставляется автоматически

2. Запросить питомца по id (метод GET /pet/{petId}) используя в запросе ранее 
записанную переменную из окружения
Прописать скрипт, который будет брать тело ответа, менять параметр «status» на 
«sold» (продан) и перенаправлять его в запрос на изменение питомца (метод PUT 
/pet)
Подсказка, скрипт прописывается во вкладке «tests», для перенаправления запроса 
можно использовать pm.sendRequest

3. Коллекцию необходимо экспортировать (Export/ Export Collection) и отправить на почту (ссылками на постман не принимаю!).
В итоге должно быть два запроса, при отправке которых должен создаваться новый 
питомец и он же продаваться

Решение:
ссылка на коллекцию в Postman: 
https://qwe000-7396.postman.co/workspace/qwe-Workspace~71bf9a3d-2d65-402f-8dda-18b739e0a765/collection/26778584-b9852561-d84c-4e0b-8dc6-5feeee7d3a31?action=share&source=copy-link&creator=26778584



Задание 2.	
Create checklist for testing endpoint according documentation   

POST /api/create-order

REQUEST PARAMETERS

Name	Type	Description
product_id*	string	Product identifier in the system
count*	integer	Product qty
price*	float	Product price


RESPONSE DATA  PAYLOAD

Name	Type	Description
message	string	Message informing success or error
order_id	string	Unique order identifier 


JSON

{ 
 "result": {
      "message": "string",
      "order_id": "string"
      
    }
}


Чек-лист проверовк API

1)request with valid data
2)mandatory field "product_id"
3)mandatory field "invoice"
4)mandatory field "price"
5)checking the success of the request "message" (in the response body)
6)uniqueness of the value "order_id" (in the response body)

7)creating an order with a non-existent "product_id"
8)creating an order with a large "invoice", for example 10000000000
9)creating an order with zero "counts" ("count": 0)
10)creating an order with a negative "invoice"
11)creating an order with a large "price", for example 10000000
12)creating an order with zero "price" ("price": 0)
13)creating an order with a negative "price".
14)invalid data format for field "product_id" (integer, float, boolean, null)
15)invalid data format for field "count" (string, float, bool, null)
16)invalid data format for field "price" (integer, string, boolean, null)
17)validation in "message" with empty request
