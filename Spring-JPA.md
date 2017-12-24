**Entity Classes**
Traditionally, JPA ‘Entity’ classes are specified in a persistence.xml file. With Spring Boot, this file is not necessary and ‘Entity Scanning’ is used instead. By default, all packages below your main configuration class (the one annotated with @EnableAutoConfiguration or @SpringBootApplication) are searched
>Any classes annotated with @Entity, @Embeddable or @MappedSuperclass are considered
```
@Entity
public class City implements Serializable {

	@Id
	@GeneratedValue
	private Long id;
```
**Spring Data JPA Repositories**
Spring Data JPA repositories are interfaces that you can define to access data. JPA queries are created automatically from your method names. For more complex queries, you can annotate your method with Spring Data’s Query annotation.
```
public interface CityRepository extends Repository<City, Long> {

	Page<City> findAll(Pageable pageable);

	City findByNameAndCountryAllIgnoringCase(String name, String country);

}
```
**Creating and Dropping JPA Databases**
```
spring.jpa.hibernate.ddl-auto=create-drop
```
**Open EntityManager in View**
If you are running a web application, Spring Boot by default registers OpenEntityManagerInViewInterceptor to apply the "Open EntityManager in View" pattern, _**to allow for lazy loading in web views**_. If you do not want this behavior, you should set `spring.jpa.open-in-view` to false in your application.properties

