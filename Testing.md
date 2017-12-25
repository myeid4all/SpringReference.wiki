**Working with Random Ports**
If you need to start a full running server for tests use `@SpringBootTest(webEnvironment=WebEnvironment.RANDOM_PORT)`
```
@RunWith(SpringRunner.class)
@SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
public class RandomPortExampleTests {

	@Autowired
	private TestRestTemplate restTemplate;

	@Test
	public void exampleTest() {
		String body = this.restTemplate.getForObject("/", String.class);
		assertThat(body).isEqualTo("Hello World");
	}

}
```
**Mocking and Spying Beans**
When running tests, it is sometimes necessary to mock certain components within your application context. For example, you may have a facade over some remote service that is unavailable during development.
> Spring Boot includes a @MockBean annotation that can be used to define a Mockito mock for a bean inside your ApplicationContext
```
@RunWith(SpringRunner.class)
@SpringBootTest
public class MyTests {

	@MockBean
	private RemoteService remoteService;

	@Autowired
	private Reverser reverser;

	@Test
	public void exampleTest() {
		// RemoteService has been injected into the reverser bean
		given(this.remoteService.someCall()).willReturn("mock");
		String reverse = reverser.reverseSomeCall();
		assertThat(reverse).isEqualTo("kcom");
	}

}
```
**@JsonTest**
To test that object JSON serialization and deserialization is working as expected you can use the @JsonTest annotation
