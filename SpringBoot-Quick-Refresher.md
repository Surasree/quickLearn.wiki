Welcome to the Spring Boot Quick Refresher. This is a summary of the most important concepts of SpringBoot that I learned with the help of few online courses. Hope you enjoy reading this!



Reference materials
youtube course- interview questions
https://www.youtube.com/watch?v=vp1m6YGKo9A
Udemy course on springboot project

Basic Level Spring Boot Interview Questions and Answers: 
 
Q1. What is Spring Boot?  
Q.2 Spring Boot vs. Traditional Spring Framework  
Q.3. Key features of Spring Boot  
Q4. What are Spring Boot starters?  
actuator, web, jpa(database),
Q5. How to create a Spring Boot app using Spring Initializer? 
Havent tried
Q6. Purpose of @SpringBootApplication annotation 
Makes it runnable on server 
Q7. Role of application.properties file  
Q8. How to run a Spring Boot app on a custom port?  
in application.properties change the server : port : 4000 (example)
Q9. What is Spring Boot DevTools?  
Q10. What are embedded servers, and which ones are used?  
TOMCAT(default), jetty, undertow

👨‍💻 Intermediate Level Spring Boot Interview Questions:

Q11. What is Spring Boot Actuator?  
for monitoring health of services. TODO: impelementation

Q12. How does Spring Boot auto-configuration work?  
Q13. Significance of spring-boot-starter-parent  
Q14. How to define and store properties in Spring Boot? 
 
Q15. Purpose of the @RestController annotation 
 @RestController for request handling, routing to the correct service layer.
Q16. How to create a basic REST API in Spring Boot?  
Q17. Difference between @Component, @Service, @Repository, and @Controller  
@Component is important for spring framework to do dependency injection. That is instantiating it.
@Service for marking a class as business logic. These will not be dependency mostly?(not sure)
@Repository mostly for marking the or DAO layer for CRUD operations.
@Controller

Q18. How does Spring Boot handle dependency management?  
Q19. Role of @Value annotation  
If we add something in the properties file,something frequently changeable like person name, we can mark it as @Value and use inside the application. This is to prevent hardcoding a name.
Q20. How to implement exception handling in Spring Boot?  
TODO

👨‍💻 Spring Boot Interview Questions and Answers for Experienced:

Q21. Purpose of the @Configuration annotation  
best example is like storing url endpoints, server ports etc.
@ConfigurationProperties(prefix= api)
Q22. How does Spring Boot support externalized configuration?  
Q23. Ways to package a Spring Boot app  
Q24. How to secure a Spring Boot app?  
Q25. Role of @EnableAutoConfiguration annotation  
Read more: Made the application runnable
Q26. Creating a RESTful web service in Spring Boot  
Q27. Significance of @Entity annotation
It marks objects that will be stored in Db, it has all properties from corresponding model class.  
Q28. Common testing annotations in Spring Boot  
TODO
Q29. Purpose of application.yml file  

Q30. How to monitor and manage a Spring Boot app in production?
