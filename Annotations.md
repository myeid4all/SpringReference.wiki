@Configuration
>Usually the class that defines the main method is a good candidate as the primary @Configuration. The @Import annotation can be used to import additional configuration classes. Alternatively, you can use @ComponentScan to automatically pick up all Spring components, including @Configuration classes

Importing XML Configuration
>Use an @ImportResource annotation to load XML configuration files

