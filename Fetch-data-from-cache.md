Run Spring Boot Application. <br>
Fetch data from cache we need to use below REST API [CountryController.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/controller/CountryController.java)  as below. <br>

URL: `http://localhost:8080/v1/country/list` <br>
Method: `GET` <br>

***
Response: `
{  
   "countryList":[  
      {  
         "id":1,
         "name":"Australia"
      },
      {  
         "id":2,
         "name":"Brazil"
      },
      {  
         "id":3,
         "name":"Canada"
      },
      {  
         "id":4,
         "name":"Denmark"
      },
      {  
         "id":5,
         "name":"Egypt"
      }
   ]
}
`
