@Autowired
>The required attribute of @Autowired is recommended over the @Required annotation. The required attribute indicates that the property is not required for autowiring purposes, the property is ignored if it cannot be autowired. @Required, on the other hand, is stronger in that it enforces the property that was set by any means supported by the container. If no value is injected, a corresponding exception is raised.

Spring provides further stereotype annotations: @Component, @Service, and @Controller. @Component is a generic stereotype for any Spring-managed component. @Repository, @Service, and @Controller are specializations of @Component for more specific use cases

**@Bean and @Configuration** - Annotating a class with @Configuration indicates that its primary purpose is as a source of bean definitions. The @Bean annotation is used to indicate that a method instantiates, configures and initializes a new object to be managed by the Spring IoC container. For those familiar with Spring’s <beans/> XML configuration the @Bean annotation plays the same role as the <bean/> element.
>Can use @Bean annotated methods with any Spring @Component, however, they are most often used with @Configuration beans. 

**@Configuration** is a class-level annotation indicating that an object is a source of bean definitions. @Configuration classes declare beans via public @Bean annotated methods. Calls to @Bean methods on @Configuration classes can also be used to define inter-bean dependencies.
```
@Configuration
public class AppConfig {

    @Bean
    public MyService myService() {
        return new MyServiceImpl();
    }
}
...
<beans>
    <bean id="myService" class="com.acme.services.MyServiceImpl"/>
</beans>
```
**@Bean annotation**
@Bean is a method-level annotation and a direct analog of the XML <bean/> element.
> You can use the @Bean annotation in a @Configuration-annotated or in a @Component-annotated class.
```
init-method and destroy-method attributes
@Configuration
public class AppConfig {

    @Bean(initMethod = "init")
    public Foo foo() {
        return new Foo();
    }

    @Bean(destroyMethod = "cleanup")
    public Bar bar() {
        return new Bar();
    }
}
```
