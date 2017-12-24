```
@RestController
@EnableAutoConfiguration
public class Example {

	@RequestMapping("/")
	String home() {
		return "Hello World!";
	}

	public static void main(String[] args) throws Exception {
		SpringApplication.run(Example.class, args);
	}

}
```

Main method delegates to Spring Boot’s SpringApplication class by calling run. SpringApplication bootstraps our application, starting Spring, which, in turn, starts the auto-configured Tomcat web server.

Class is @RestController. This is known as a stereotype annotation. It provides hints for people reading the code and for Spring that the class plays a specific role.

The @RequestMapping annotation provides “routing” information. It tells Spring that any HTTP request with the / path should be mapped to the home method. The @RestController annotation tells Spring to render the resulting string directly back to the caller

@EnableAutoConfiguration. This annotation tells Spring Boot to “guess” how you want to configure Spring, based on the jar dependencies that you have added

_You should only ever add one @EnableAutoConfiguration annotation. We generally recommend that you add it to your primary @Configuration class_

**SpringBoot Application Run Command**
```
$ java -jar myproject-0.0.1-SNAPSHOT.jar [--debug]
```
**Customizing the Banner**
> The banner that is printed on start up can be changed by adding a banner.txt file to your classpath or by setting the spring.banner.location property to the location of such a file. In addition to a text file, you can also add a banner.gif, banner.jpg, or banner.png image file to your classpath or set the spring.banner.image.location property.

_You can also use the spring.main.banner-mode property to determine if the banner has to be printed on System.out (console), sent to the configured logger (log), or not produced at all (off)._
```
spring:
	main:
		banner-mode: "off"

...
public static void main(String[] args) {
	SpringApplication app = new SpringApplication(MySpringConfiguration.class);
	app.setBannerMode(Banner.Mode.OFF);
	app.run(args);
}
```
**Application Events and Listeners**
> Some events are actually triggered before the ApplicationContext is created, **_so you cannot register a listener on those as a @Bean_**. You can register them with the **SpringApplication.addListeners(…​) or SpringApplicationBuilder.listeners(…​)** methods.
If you want those listeners to be registered automatically, regardless of the way the application is created, you can add a META-INF/spring.factories file to your project and reference your listener(s) by using the org.springframework.context.ApplicationListener key, as shown in the following example:
org.springframework.context.ApplicationListener=com.example.project.MyListener

**Accessing Application Arguments**
> If you need to access the application arguments that were passed to SpringApplication.run(…​), you can inject a org.springframework.boot.ApplicationArguments bean. The ApplicationArguments interface provides access to both the raw String[] arguments as well as parsed option and non-option arguments
```
@Component
public class MyBean {

	@Autowired
	public MyBean(ApplicationArguments args) {
		boolean debug = args.containsOption("debug");
		List<String> files = args.getNonOptionArgs();
		// if run with "--debug logfile.txt" debug=true, files=["logfile.txt"]
	}

}
```
**ApplicationRunner or CommandLineRunner**
If you need to run some specific code once the SpringApplication has started, you can implement the ApplicationRunner or CommandLineRunner interfaces
>The CommandLineRunner interfaces provides access to application arguments as a simple string array, whereas the ApplicationRunner uses the ApplicationArguments
```
@Component
public class MyBean implements CommandLineRunner {

	public void run(String... args) {
		// Do something...
	}

}
```
**Application Exit**
Each SpringApplication registers a shutdown hook with the JVM to ensure that the ApplicationContext closes gracefully on exit. All the standard Spring lifecycle callbacks (such as the DisposableBean interface or the @PreDestroy annotation) can be used

**Admin Features**
It is possible to enable admin-related features for the application by specifying the _**spring.application.admin.enabled**_ property. This exposes the SpringApplicationAdminMXBean on the platform MBeanServer

**Configuration**
```
Spring Boot uses a very particular PropertySource order that is designed to allow sensible overriding of values. 1. 1. Properties are considered in the following

Devtools global settings properties on your home directory (~/.spring-boot-devtools.properties when devtools is active).
* @TestPropertySource annotations on your tests.
* @SpringBootTest#properties annotation attribute on your tests.
* Command line arguments.
* Properties from SPRING_APPLICATION_JSON (inline JSON embedded in an environment variable or system property).
* ServletConfig init parameters.
* ServletContext init parameters.
* JNDI attributes from java:comp/env.
* Java System properties (System.getProperties()).
* OS environment variables.
* A RandomValuePropertySource that only has properties in random.*.
* Profile-specific application properties outside of your packaged jar (application-{profile}.properties and YAML variants).
* Profile-specific application properties packaged inside your jar (application-{profile}.properties and YAML variants).
* Application properties outside of your packaged jar (application.properties and YAML variants).
* Application properties packaged inside your jar (application.properties and YAML variants).
* @PropertySource annotations on your @Configuration classes.
* Default properties (specified using SpringApplication.setDefaultProperties).
```
**Application Property Files**
SpringApplication loads properties from application.properties files in the following locations and adds them to the Spring Environment:
1. A /config subdirectory of the current directory.
2. The current directory
3. classpath /config package
4. The classpath root
>The list is ordered by precedence (properties defined in locations higher in the list override those defined in lower locations).

**Profile-specific Properties**
> Profiles specified by the spring.profiles.active property are added after those configured through the SpringApplication API and therefore take precedence.

**Configuring Random Values**
> The RandomValuePropertySource is useful for injecting random values (for example, into secrets or test cases). It can produce integers, longs, uuids or strings
```
my.secret=${random.value}
my.number=${random.int}
my.bignumber=${random.long}
my.uuid=${random.uuid}
my.number.less.than.ten=${random.int(10)}
my.number.in.range=${random.int[1024,65536]}
```
**Placeholders in Properties**
```
app.name=MyApp
app.description=${app.name} is a Spring Boot application
```
**YAML**
```
@Component
@ConfigurationProperties(prefix="acme")
@Validated //Spring Boot attempts to validate @ConfigurationProperties
public class AcmeProperties {
        private boolean enabled;
	private InetAddress remoteAddress;

        @Valid
        public Security getSecurity() { ... }
        setters(...)
        ...
        public static class Security {
		private String username;        
                ...
                setters(...)
        }
}
...
# application.yml

acme:
	remote-address: 192.168.1.1
	security:
		username: admin
		roles:
		  - USER
		  - ADMIN

```
> In order to validate the values of nested properties, you must annotate the associated field as @Valid to trigger its validation

**Relaxed Binding**
> Supported only with @ConfigurationProperties
```
acme.my-project.person.firstName - Standard camel case syntax.
acme.my-project.person.first-name - Kebab case, which is recommended for use in .properties and .yml files.
acme.my-project.person.first_name - Underscore notation, which is an alternative format for use in .properties and .yml files.
ACME_MYPROJECT_PERSON_FIRSTNAME - Upper case format, which is recommended when using a system environment variables.
```
**Error Handling**
Define a class annotated with @ControllerAdvice to customize the JSON document to return for a particular controller and/or exception type
```
@ControllerAdvice(basePackageClasses = AcmeController.class)
public class AcmeControllerAdvice extends ResponseEntityExceptionHandler {

	@ExceptionHandler(YourException.class)
	@ResponseBody
	ResponseEntity<?> handleControllerException(HttpServletRequest request, Throwable ex) {
		HttpStatus status = getStatus(request);
		return new ResponseEntity<>(new CustomErrorType(status.value(), ex.getMessage()), status);
	}

	private HttpStatus getStatus(HttpServletRequest request) {
		Integer statusCode = (Integer) request.getAttribute("javax.servlet.error.status_code");
		if (statusCode == null) {
			return HttpStatus.INTERNAL_SERVER_ERROR;
		}
		return HttpStatus.valueOf(statusCode);
	}
}
```

