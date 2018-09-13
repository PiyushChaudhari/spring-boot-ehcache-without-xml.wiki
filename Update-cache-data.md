To update cache data we use REST API [CountryController.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/controller/CountryController.java) create new record on database as below.<br>

URL: `http://localhost:8080/v1/country/create` <br>
Method: `POST` <br>
Request: `{
	"name":"Fiji"
}`

Response: `
{
    "country": {
        "id": 6,
        "name": "Fiji"
    }
}
`
***



To update cache data we use REST API [CachingController.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/controller/CachingController.java)  as below, <br>

URL: `http://localhost:8080/v1/caching/clear/{name}` where `{name}` is replace by caching name e.g `countryListCache` configured on [CountryServiceImpl.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/service/CountryServiceImpl.java) with `@Cacheable("countryListCache")` <br>
Method: `GET` <br>

Response: `{"cachingUpdate":true}` <br>

***
Fetch data from cache we need to use below REST API [CountryController.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/controller/CountryController.java)  as below. <br>

URL: `http://localhost:8080/v1/country/list` <br>
Method: `GET` <br>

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
      },
     {  
         "id":6,
         "name":"Fiji"
      }
   ]
}
`