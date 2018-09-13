Create spring boot **spring-boot-ehcache-without-xml** project. <br>
Add below dependencies in your project [build.gradle](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/build.gradle) <br>.

`compile('org.springframework.boot:spring-boot-starter-cache')` for cache implementation <br>
`compile('org.springframework.boot:spring-boot-starter-data-jpa')` for JPA data store <br>
`runtime('mysql:mysql-connector-java')` for mysql connection <br>
`compile 'net.sf.ehcache:ehcache:2.8.3'` for ehcache implementation <br>