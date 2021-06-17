# 		                        API DOCUMENTATION   📖





​					*Author : Bruno Gomes de Oliveira Pinho*



<hr></hr>

## 📌 USER



**POST**:  https://bruno-lanches.herokuapp.com/users

<h2>To insert a user you will need to enter the attributes below.</h2>	

**Note :**

- The CPF field must be entered correctly.
- The Phone number filed must be entered correctly.
- The Date format must be entered like 'dd/MM/yyyy'.
- The Email field must be a valid email.

```json

{
		 "name": "bruno",
	        "phone": "75981395179",
                "email": "bruno@gmail.com",
		"cpf":"999.999.999-99",
	        "date": "21/11/1980",
		"address": "Avenida Artemia Pires,Hortoo Florestal",
		"number": "Casa 18"
    }

```

<hr></hr>

**PUT**:  https://bruno-lanches.herokuapp.com/users/updated



<h2>To update a user you will need to enter the User 'id' and pass the new  parameter values.</h2>

**Note :**

- The CPF field must be entered correctly.
- The Phone number filed must be entered correctly.
- The Date format must be entered like 'dd/MM/yyyy'.

```json
{		
    
         "id":1,
	 "name": "bruno",
	 "phone": "75981395179",
         "email": "bruno@gmail.com",
         "cpf":"999.999.999-99",
         "date": "21/11/1980",
         "address": "Avenida Artemia Pires,Hortoo Florestal",
	 "number": "Casa 18"
	
}
```



<hr></hr>

**DELETE**:  https://bruno-lanches.herokuapp.com/users/1/removed



<h2>To delete a user you will need to enter the User 'id'.</h2>

**Note :**

- The 'id' MUST exists.



<hr></hr>

**GET**:  https://bruno-lanches.herokuapp.com/users

<h2>List all users by birth date</h2>



 ```json
[    
    {
    "id": 1,
    "name": "Bruno",
    "phone": "75981395179",
    "email": "bruno@gmail.com",
    "date": "1980-11-21",
    "address": "Avenida Artemia Pires,Hortoo Florestal",
    "number": "Casa 18"
  }
]
 ```

<hr></hr>

**GET**: https://bruno-lanches.herokuapp.com/users/bruno/found

<h2>List  user by name</h2>

**Note :**

- Your first name letter will be set to UpperCase().

  

  ```json
    {
    "id": 1,
    "name": "Bruno",
    "phone": "75981395179",
    "email": "bruno@gmail.com",
    "date": "1980-11-21",
    "address": "Avenida Artemia Pires,Hortoo Florestal",
    "number": "Casa 18"
  }
  ```



<hr></hr>

**GET**: https://bruno-lanches.herokuapp.com/users/1/orders

<h2>List all orders of the User id</h2>

**Note :**

- The 'id' MUST exists.

```json
{
    "id": 1,
    "cpf": "086.649.845-14",
    "orders": [
      {
        "id": 1,
        "moment": "2021-06-17T12:39:48Z",
        "status": "PENDING",
        "client_name": "Bruno",
        "client_phone": "75981395179",
        "address": "Avenida Artemia Pires,Hortoo Florestal",
        "number": "Casa 18",
        "deliveryman_name": "marcos",
        "deliveryman_phone": "75981395174",
        "products": [
          {
            "id": 4,
            "name": "MOZZARELLA PIZZA",
            "description": "A DELICIOUS MOZZARELLA PIZZA MADE WITH THE BEST INGREDIENTS",
            "price": 15.0,
            "categories": [
              {
                "id": 2,
                "name": "PIZZA"
              }
            ]
          }
        ]
      }
    ]
  }
  
```

<hr></hr>

**GET**: https://bruno-lanches.herokuapp.com/users/1/orders/status/delivered

<h2>List all delivered orders of the user id</h2>

**Note :**

- The 'id' MUST exists.

```json
  {
    "id": 1,
    "cpf": "086.649.845-14",
    "orders": [
      {
        "id": 1,
        "moment": "2021-06-17T12:39:48Z",
        "status": "DELIVERED",
        "client_name": "Bruno",
        "client_phone": "75981395179",
        "address": "Avenida Artemia Pires,Hortoo Florestal",
        "number": "Casa 18",
        "deliveryman_name": "marcos",
        "deliveryman_phone": "75981395174",
        "products": [
          {
            "id": 4,
            "name": "MOZZARELLA PIZZA",
            "description": "A DELICIOUS MOZZARELLA PIZZA MADE WITH THE BEST INGREDIENTS",
            "price": 15.0,
            "categories": [
              {
                "id": 2,
                "name": "PIZZA"
              }
            ]
          }
        ]
      }
    ]
  }
```

<hr></hr>

**GET**: https://bruno-lanches.herokuapp.com/users/1/orders/status/pending

<h2>List all pending orders of the user id</h2>

**Note :**

- The 'id' MUST exists.

```json
  {
    "id": 1,
    "cpf": "086.649.845-14",
    "orders": [
      {
        "id": 1,
        "moment": "2021-06-17T12:39:48Z",
        "status": "PENDING",
        "client_name": "Bruno",
        "client_phone": "75981395179",
        "address": "Avenida Artemia Pires,Hortoo Florestal",
        "number": "Casa 18",
        "deliveryman_name": "marcos",
        "deliveryman_phone": "75981395174",
        "products": [
          {
            "id": 4,
            "name": "MOZZARELLA PIZZA",
            "description": "A DELICIOUS MOZZARELLA PIZZA MADE WITH THE BEST INGREDIENTS",
            "price": 15.0,
            "categories": [
              {
                "id": 2,
                "name": "PIZZA"
              }
            ]
          }
        ]
      }
    ]
  }
```

<hr></hr>

