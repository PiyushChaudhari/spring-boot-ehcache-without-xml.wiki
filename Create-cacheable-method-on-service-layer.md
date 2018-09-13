Create cacheable method on service layer on [CountryServiceImpl.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/service/CountryServiceImpl.java)  as below.<br>

`@Cacheable("countryListCache")` <br>
`	@Override` <br>
`	public List<Country> list() {` <br>
`		logger.info("list called... ");` <br>
`		return countryDao.findAll();` <br>
`	}` <br>