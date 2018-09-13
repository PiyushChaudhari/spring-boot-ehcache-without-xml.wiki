Configure config on [CachingConfig.java](https://github.com/PiyushChaudhari/spring-boot-ehcache-without-xml/blob/master/src/main/java/com/ehcache/example/config/CachingConfig.java). <br>

`@Configuration`<br>
`@EnableCaching`<br>
`public class CachingConfig implements CachingConfigurer {`<br>

`	@Bean(destroyMethod = "shutdown")`<br>
`	public net.sf.ehcache.CacheManager ehCacheManager() {`<br>
`		CacheConfiguration cacheConfiguration = new CacheConfiguration();`<br>
`		cacheConfiguration.setName("countryListCache");`<br>
`		cacheConfiguration.setMemoryStoreEvictionPolicy("LRU");`<br>
`		cacheConfiguration.setMaxEntriesLocalHeap(1000);`<br>



`		net.sf.ehcache.config.Configuration config = new net.sf.ehcache.config.Configuration();`<br>
`		config.addCache(cacheConfiguration);`<br>

`		return net.sf.ehcache.CacheManager.newInstance(config);`<br>
`	}`<br>

`	@Bean`<br>
`	@Override`<br>
`	public CacheManager cacheManager() {`<br>
`		return new EhCacheCacheManager(ehCacheManager());`<br>
`	}`<br>

`	@Bean`<br>
`	@Override`<br>
`	public KeyGenerator keyGenerator() {`<br>
`		return new SimpleKeyGenerator();`<br>
`	}`<br>

`	@Bean`<br>
`	@Override`<br>
`	public CacheResolver cacheResolver() {`<br>
`		return new SimpleCacheResolver(cacheManager());`<br>
`	}`<br>

`	@Bean`<br>
`	@Override`<br>
`	public CacheErrorHandler errorHandler() {`<br>
`		return new SimpleCacheErrorHandler();`<br>
`	}`<br>

`}`<br>
