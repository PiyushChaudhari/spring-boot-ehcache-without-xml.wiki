Configure database properties on [application.properties](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/resources/application.properties)  as below <br>.

`spring.datasource.url=jdbc:mysql://localhost:3306/EhcacheDB?createDatabaseIfNotExist=true`<br>
`spring.datasource.username=root`<br>
`spring.datasource.password=root`<br>
`spring.datasource.driver-class-name=com.mysql.jdbc.Driver`<br>
`spring.jpa.hibernate.ddl-auto=update`<br>