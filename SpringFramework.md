The org.springframework.beans and org.springframework.context packages are the basis for Spring Framework’s IoC container. The BeanFactory interface provides an advanced configuration mechanism capable of managing any type of object. ApplicationContext is a sub-interface of BeanFactory. It adds easier integration with Spring’s AOP features; message resource handling (for use in internationalization), event publication; and application-layer specific contexts such as the WebApplicationContext for use in web applications

The BeanFactory provides the configuration framework and basic functionality, and the ApplicationContext adds more enterprise-specific functionality

### Java Annotations
The `@Bean` annotation is used to indicate that a method instantiates, configures and initializes a new object to be managed by the Spring IoC container. For those familiar with Spring’s <beans/> XML configuration the @Bean annotation plays the same role as the <bean/> element. You can use `@Bean annotated methods with any Spring @Component`, however, they are most often used with `@Configuration` beans.

Annotating a class with `@Configuration` indicates that its primary purpose is as a source of bean definitions. Furthermore, @Configuration classes allow inter-bean dependencies to be defined by simply calling other @Bean methods in the same class. 

```
@Configuration
public class AppConfig {

    @Bean
    public MyService myService() {
        return new MyServiceImpl();
    }
}

The AppConfig class above would be equivalent to the following Spring <beans/> XML:
<beans>
    <bean id="myService" class="com.acme.services.MyServiceImpl"/>
</beans>
```
When @Bean methods are declared within classes that are not annotated with @Configuration they are referred to as being processed in a 'lite' mode. Unlike full @Configuration, lite @Bean methods cannot declare inter-bean dependencies. Instead, they operate on their containing component’s internal state and optionally on arguments that they may declare. Such an @Bean method should therefore not invoke other @Bean methods;In common scenarios, @Bean methods are to be declared within @Configuration classes, ensuring that 'full' mode is always used and that cross-method references will therefore get redirected to the container’s lifecycle management. 

### Spring Container Instantiation
When `@Configuration` classes are provided as input, the @Configuration class itself is registered as a bean definition, and all declared @Bean methods within the class are also registered as bean definitions. When `@Component` and JSR-330 classes are provided, they are registered as bean definitions, and it is assumed that DI metadata such as @Autowired or @Inject are used within those classes where necessary.

```
public static void main(String[] args) {
    ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);
    MyService myService = ctx.getBean(MyService.class);
    myService.doStuff();
}
```
AnnotationConfigApplicationContext is not limited to working only with @Configuration classes. Any @Component or JSR-330 annotated class may be supplied as input to the constructor. ssumes that MyServiceImpl, Dependency1 and Dependency2 use Spring dependency injection annotations such as @Autowired.
```
public static void main(String[] args) {
    ApplicationContext ctx = new AnnotationConfigApplicationContext(MyServiceImpl.class, Dependency1.class, Dependency2.class);
    MyService myService = ctx.getBean(MyService.class);
    myService.doStuff();
}
```

An AnnotationConfigApplicationContext may be instantiated using a no-arg constructor and then configured using the `register()` method. This approach is particularly useful when programmatically building an AnnotationConfigApplicationContext.
```
public static void main(String[] args) {
    AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
    ctx.register(AppConfig.class, OtherConfig.class);
    ctx.register(AdditionalConfig.class);
    ctx.refresh();
    MyService myService = ctx.getBean(MyService.class);
    myService.doStuff();
}
```
### Component Scan
To enable component scanning, just annotate your `@Configuration` class as follows. The com.acme package will be scanned, looking for any @Component-annotated classes, and those classes will be registered as Spring bean definitions within the container. nnotationConfigApplicationContext exposes the `scan(String…​)` method to allow for the same component-scanning functionality:
```
@Configuration
@ComponentScan(basePackages = "com.acme")
public class AppConfig  {
    ...
}
```
A `WebApplicationContext `variant of AnnotationConfigApplicationContext is available with `AnnotationConfigWebApplicationContext`. This implementation may be used when configuring the Spring `ContextLoaderListener `servlet listener, Spring MVC `DispatcherServlet`, etc. 

## @Bean
@Bean is a method-level annotation and a direct analog of the XML <bean/> element. The annotation supports some of the attributes offered by <bean/>, such as: init-method, destroy-method, autowiring and name
> Bean dependencies - A @Bean annotated method can have an arbitrary number of parameters describing the dependencies required to build that bean. For instance if our TransferService requires an AccountRepository we can materialize that dependency via a method parameter such as Constructor Arguments or properties. 

### Lifecycle callbacks
Any classes defined with the @Bean annotation support the regular lifecycle callbacks and can use the `@PostConstruct and @PreDestroy `annotations from JSR-250. The regular Spring lifecycle callbacks are fully supported as well. If a bean implements `InitializingBean, DisposableBean, or Lifecycle`, their respective methods are called by the container.
The standard set of **`*Aware`** interfaces such as `BeanFactoryAware, BeanNameAware, MessageSourceAware, ApplicationContextAware,` and so on are also fully supported.

To interact with the container’s management of the bean lifecycle, you can implement the Spring `InitializingBean `and `DisposableBean `interfaces. The container calls afterPropertiesSet() for the former and destroy() for the latter to allow the bean to perform certain actions upon initialization and destruction of your beans.

> _Internally, the Spring Framework uses BeanPostProcessor implementations to process any callback interfaces it can find and call the appropriate methods._

Supports specifying arbitrary initialization and destruction callback methods, much like Spring XML’s **init-method and destroy-method** attributes on the bean element
```
public class Foo {
    public void init() {
        // initialization logic
    }
}

@Configuration
public class AppConfig {

    @Bean(initMethod = "init")
    public Foo foo() {
        return new Foo();
    }
}
```
> By default, beans defined using Java config that have a public close or shutdown method are automatically enlisted with a destruction callback. If you have a public close or shutdown method and you do not wish for it to be called when the container shuts down, simply add @Bean(destroyMethod="") to your bean definition to disable the default (inferred) mode.

### Bean Name, Description, Bean aliasing and Scope
The default scope is singleton, but you can override this with the @Scope annotation:
```
    @Bean(name = "myFoo")
    @Bean(name = {"myFoo", "myBar"})
    @Description("Provides a basic example of a bean")
    @Scope("prototype")
    public Encryptor encryptor() {
        // ...
    }
```
## @Configuration annotation
@Configuration is a class-level annotation indicating that an object is a source of bean definitions. @Configuration classes declare beans via public @Bean annotated methods. Calls to @Bean methods on @Configuration classes can also be used to define inter-bean dependencies
> Injecting inter-bean dependencies
```
@Configuration
public class AppConfig {
    @Bean
    public Foo foo() {
        return new Foo(bar());
    }

    @Bean
    public Bar bar() {
        return new Bar();
    }
}
```
**_This method of declaring inter-bean dependencies only works when the @Bean method is declared within a @Configuration class. You cannot declare inter-bean dependencies using plain @Component classes._**

### Lookup method injection
Lookup method injection is an advanced feature that you should use rarely. It is useful in cases where a **`singleton-scoped bean has a dependency on a prototype-scoped bean`**.
```
@Configuration
public class ServiceConfig {
    @Bean
    public TransferService transferService(AccountRepository accountRepository) {
        return new TransferServiceImpl(accountRepository);
    }

OR
    @Autowired
    private AccountRepository accountRepository;

    @Bean
    public TransferService transferService() {
        return new TransferServiceImpl(accountRepository);
    }
}
@Configuration
public class RepositoryConfig {
    @Bean
    public AccountRepository accountRepository(DataSource dataSource) {
        return new JdbcAccountRepository(dataSource);
    }
OR
    private final DataSource dataSource;

    @Autowired
    public RepositoryConfig(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @Bean
    public AccountRepository accountRepository() {
        return new JdbcAccountRepository(dataSource);
    }

}
   @Configuration
   @Import({ServiceConfig.class, RepositoryConfig.class})
   public class SystemTestConfig {
    @Bean
    public DataSource dataSource() {
        // return new DataSource
    }
}

public static void main(String[] args) {
    ApplicationContext ctx = new AnnotationConfigApplicationContext(SystemTestConfig.class);
    // everything wires up across configuration classes...
    TransferService transferService = ctx.getBean(TransferService.class);
    transferService.transfer(100.00, "A123", "C456");
}
```
> Constructor injection in @Configuration classes is only supported as of Spring Framework 4.3. Note also that there is **no need to specify @Autowired if the target bean defines only one constructor**; in the example above, @Autowired is not necessary on the RepositoryConfig constructor

### @Profile
he @Profile annotation allows you to indicate that a component is eligible for registration when one or more specified profiles are active.
```
@Configuration
@Profile("default")
@Profile("development")
@Profile({"p1", "!p2"}),
public class StandaloneDataConfig {
 ...
}
```
> ctx.getEnvironment().setActiveProfiles("profile1", "profile2");
> -Dspring.profiles.active="profile1,profile2"

### Scopes
* Prototype scope: The non-singleton, prototype scope of bean deployment results in the creation of a new bean instance every time a request for that specific bean is made. That is, the bean is injected into another bean or you request it through a getBean() method call on the container. As a rule, use the prototype scope for all stateful beans and the singleton scope for stateless beans.

> _In contrast to the other scopes, Spring does not manage the complete lifecycle of a prototype bean: the container instantiates, configures, and otherwise assembles a prototype object, and hands it to the client, with no further record of that prototype instance. Thus, although initialization lifecycle callback methods are called on all objects regardless of scope, in the case of prototypes, configured destruction lifecycle callbacks are not called. The client code must clean up prototype-scoped objects and release expensive resources that the prototype bean(s) are holding. To get the Spring container to release resources held by prototype-scoped beans, try using a custom bean post-processor, which holds a reference to beans that need to be cleaned up_

