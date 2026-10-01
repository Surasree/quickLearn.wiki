Welcome to the Spring Boot Quick Refresher. This is a summary of the most important concepts of SpringBoot that I learned with the help of few online courses. Hope you enjoy reading this!



Reference materials
youtube course- interview questions
https://www.youtube.com/watch?v=vp1m6YGKo9A

Udemy course on springboot project

Basic Level Spring Boot Interview Questions and Answers: 
 
Q1. What is Spring Boot?  
Q.2 Spring Boot vs. Traditional Spring Framework  
Q.3. Key features of Spring Boot  
Q4. **What are Spring Boot starters?**  
actuator, web, jpa(database), these dependencies are included in build.gradle.kts and clicking sync downloads them.

Q5. How to create a Spring Boot app using Spring Initializer? 
Havent tried
Q6. **Purpose of @SpringBootApplication annotation **
**@SpringBootApplication** marks the class that starts your Spring Boot app. It combines three annotations:
- **@SpringBootConfiguration** — marks it as a source of Spring configuration (a specialized @Configuration).
-** @EnableAutoConfiguration **— asks Spring Boot to configure common features based on the dependencies and settings it finds.
-** @ComponentScan **— searches this class’s package and its subpackages for Spring components such as @Service, @RestController, and @Repository.
In your project, it’s on Main, so Spring scans spring.course and finds classes such as UserController and TimeServiceImpl. The call to SpringApplication.run(...) then starts the application context and, with the web starter present, the web server.

Makes it runnable on server basically

Q7. **Role of application.properties file. IS it same as application.yaml? **

Yes. application.properties and application.yaml serve the same purpose: both provide Spring Boot configuration, and Spring Boot can load either from the application’s classpath, typically src/main/resources.
For example, these settings are equivalent:
api:
  endpoint: "https://gateway.timeapi.world/timezone/"
  continent: "Europe"
api.endpoint=https://gateway.timeapi.world/timezone/
api.continent=Europe


Q8. **How to run a Spring Boot app on a custom port?**   

in application.properties change the server : port : 4000 (example)

Q9. What is Spring Boot DevTools?  
TODO

Q10. ** What are embedded servers, and which ones are used?**  

TOMCAT(default), jetty, undertow

👨‍💻 Intermediate Level Spring Boot Interview Questions:

Q11. ** What is Spring Boot Actuator? ** 

Spring Boot Actuator gives your app management and monitoring endpoints. Think of them as built-in URLs that report how the service is doing.
With the setup above:
- **GET /actuator/health** 
reports whether the app is healthy. If database health checks are available, it can include the database status.
- **GET /actuator/info** 
provides app information, but it will be mostly empty until you configure values for it.

Q12. How does Spring Boot auto-configuration work?  

Q13. Significance of spring-boot-starter-parent  

spring-boot-starter-parent is a Maven parent project. It gives Maven projects sensible defaults for Spring Boot, including dependency version management, plugin configuration, and build settings. That way, you can often omit versions from Spring Boot dependencies.
My project uses gradle so not applicable here?
Q14. **How to define and store properties in Spring Boot? **

1. Store values in src/main/resources/application.yaml:
   api:
     endpoint: "https://gateway.timeapi.world/timezone/"
     continent: "Europe"
2. Bind them to a Java class with @ConfigurationProperties:
   Your TimeApiConfig uses @ConfigurationProperties(prefix = "api"), so Spring maps api.endpoint and api.continent to its fields. Because the class is also annotated with @Configuration, Spring registers it as a bean.
3. Inject and use the bean:
   TimeServiceImpl receives TimeApiConfig in its constructor and reads those values with getEndpoint() and getContinent().
So you can change the API endpoint or continent in the YAML file without changing the service code. Spring Boot also supports environment variables and other external configuration sources, which are useful for values that vary between environments. [Spring Boot externalized configuration](https://docs.spring.io/spring-boot/4.2/reference/features/external-config.html)
One practical distinction: database credentials are also in your YAML, but credentials are usually supplied through environment variables instead of being committed to source control.
 
Q15. ** Purpose of the @RestController annotation** 

 For REST APIs, you’ll often see @RestController. It combines @Controller with @ResponseBody, so the return value is written directly to the HTTP response, usually as JSON.

In your project, UserController uses @RestController for HTTP endpoints. UserRepository extends Spring Data’s JpaRepository, so Spring Data creates the repository implementation for you; you generally don’t add @Repository to that interface yourself

Q16. How to create a basic REST API in Spring Boot?  
Refer to project
Q17. **Difference between @Component, @Service, @Repository, and @Controller ** 

**@Component** is important for spring framework to do dependency injection. That is instantiating it.
**@Component** tells Spring, “create and manage an instance of this class as a bean.”
**@Configuration** does that too, but also marks the class as a source of bean definitions—usually methods annotated with **@Bean**.
Spring processes** @Configuration** specially so that calls between @Bean methods return the managed bean, rather than creating a second instance.

Follow up-
Give an example to distinguish between @Component and @Configuration
Here’s a concrete example showing what @Configuration adds beyond @Component: Spring manages calls between @Bean methods.
@Component
class BasicConfig {
    @Bean
    Engine engine() {
        return new Engine();
    }

    @Bean
    Car car() {
        return new Car(engine());
    }
}
With plain @Component, Spring registers the methods as bean factory methods, but a direct call to engine() inside car() is an ordinary Java call. It creates another Engine, so the Car may get a different instance from the Engine bean in the application context.
Change the annotation to @Configuration:
@Configuration
class AppConfig {
    @Bean
    Engine engine() {
        return new Engine();
    }

    @Bean
    Car car() {
        return new Car(engine());
    }
}
Now Spring enhances the configuration class so engine() returns the managed Engine bean. The Car gets the same instance Spring manages.

**@Service** for marking a class as business logic. 
Compared with @Component, the basic bean registration behavior is the same. The difference is meaning and convention: @Service communicates the class’s role to people reading the code and to tools that recognize Spring stereotypes. It does not make Spring automatically apply transactions or other behavior just because the class is a service
**@Repository** mostly for marking the or DAO layer for CRUD operations.
**@Controller**
Both are specialized @Component annotations, like @Service, but they identify different roles:
-** @Controller** marks a class that handles web requests and usually returns a view, such as a rendered HTML page.
- **@Repository** marks a class that accesses stored data. Spring can also translate persistence-specific exceptions into Spring’s data-access exception hierarchy.


Q18. How does Spring Boot handle dependency management?
  
Q19. **Role of @Value annotation**  
If we add something in the properties file, something frequently changeable like person name, we can mark it as @Value and use inside the application. This is to prevent hardcoding a name.
Q20. How to implement exception handling in Spring Boot?  
TODO

👨‍💻 Spring Boot Interview Questions and Answers for Experienced:

Q21. **Purpose of the @Configuration annotation**  
best example is like storing url endpoints, server ports etc.
@ConfigurationProperties(prefix= api)

Q22. ** How does Spring Boot support externalized configuration? ** 

Spring Boot externalizes configuration by letting the same setting come from different sources, so you can change it without editing Java code.
Your TimeApiConfig binds the winning value to its continent field. To avoid storing the database password in YAML, you could reference an environment variable like this:
spring:
  datasource:
    password: ${DB_PASSWORD}

Q23. **Ways to package a Spring Boot app ** 
JAR,WAR,docker,native
Q24. How to secure a Spring Boot app?  
TODO
Q25.** Role of @EnableAutoConfiguration annotation  **

**@EnableAutoConfiguration** tells Spring Boot to configure beans based on what it finds in the classpath and your settings. For example, with the web starter present, it configures a web server; with Spring Data JPA and a database driver present, it can configure database access.
Your app doesn’t need to add it separately because @SpringBootApplication already includes it, along with component scanning and @Configuration:
@SpringBootApplication
public class Main {
    public static void main(String[] args) {
        SpringApplication.run(Main.class, args);
    }
}
So in your project, @SpringBootApplication on Main enables auto-configuration. Adding @EnableAutoConfiguration to Main as well would be redundant

Q26. Creating a RESTful web service in Spring Boot  
Refer to project
Q27. **Significance of @Entity annotation**

@Entity marks a Java class as a database entity that JPA can map to a table. Its fields represent stored columns, and each entity needs an identifier marked with @Id.
In this project, UserEntity is annotated with @Entity, so Spring Data JPA can persist and load it through UserRepository. The annotation doesn’t create a table by itself

It marks objects that will be stored in Db, it has all properties from corresponding model class. 
 
Q28. Common testing annotations in Spring Boot  
TODO
Q29. **Purpose of application.yaml file  **

application.yaml is a place to keep your app’s settings outside Java code. Spring Boot loads it at startup and uses those settings to configure the application.
In your project, it stores the time API endpoint and continent, database connection settings, and which Actuator endpoints are exposed. For example:
api:
  continent: "Europe"
Your TimeApiConfig binds that to its continent field, so changing the value in YAML doesn’t require changing the Java class.

Q30. How to monitor and manage a Spring Boot app in production?
