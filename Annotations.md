**@Configuration**
>Usually the class that defines the main method is a good candidate as the primary @Configuration. The @Import annotation can be used to import additional configuration classes. Alternatively, you can use @ComponentScan to automatically pick up all Spring components, including @Configuration classes

**Importing XML Configuration**
>Use an @ImportResource annotation to load XML configuration files

**Disabling Specific Auto-configuration Classes** 
>If the class is not on the classpath, you can use the excludeName attribute of the annotation and specify the fully qualified name instead. Finally, you can also control the list of auto-configuration classes to exclude by using the spring.autoconfigure.exclude property.
```
@EnableAutoConfiguration(exclude={DataSourceAutoConfiguration.class})
```
**Spring Beans and Dependency Injection**

**@ComponentScan** (to find your beans) and using **@Autowired** (to do constructor injection)
> If main class is in root package, you can add @ComponentScan without any arguments. All of your application components (@Component, @Service, @Repository, @Controller etc.) are automatically registered as Spring Beans.
_**If a bean has one constructor, you can omit the @Autowired**_

**@SpringBootApplication Class**
>@SpringBootApplication annotation is equivalent to using @Configuration, @EnableAutoConfiguration, and @ComponentScan with their default attributes
```
@SpringBootApplication // same as @Configuration @EnableAutoConfiguration @ComponentScan
public class Application {

	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}

}
```
**Disabling Restart**
> Use property spring.devtools.restart.enabled = false in application.properties or SpringApplication.run(…​) or a Trigger File property spring.devtools.restart.trigger-file
```
public static void main(String[] args) {
	System.setProperty("spring.devtools.restart.enabled", "false");
	SpringApplication.run(MyApp.class, args);
}
```

