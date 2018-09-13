To update cache data we use REST API [CachingController.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/controller/CachingController.java)  as below <br>.

URL: `http://localhost:8080/v1/caching/clear/{name}` where `{name}` is replace by caching name e.g `countryListCache` configured on [CountryServiceImpl.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/service/CountryServiceImpl.java) with `@Cacheable("countryListCache")` <br>
Method: `GET` <br>

Response: `{"cachingUpdate":true}` <br>