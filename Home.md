The design and code must support the following high-level requirements:
•Your application must implement a user registration module and login module.
•Your application must be designed using an N-Layer architecture with distinct and separate presentation components, business services, and persistence services.
•Your application must adhere to industry best practices, exception handling, and error handling as discussed either in topic readings, lectures, or provided as peer code review feedback.
•Your application presentation must be entirely written using Spring MVC compliant pages using Thymeleaf templates.
•Your application must perform data validation on all form data entry fields.
•Your application must support a responsive design using the Bootstrap framework.
•Your application must not have business logic or business rules implemented in Spring MVC views, models, or controllers.
•Your application must implement all CRUD methods on whatever business domain is being addressed (i.e., products, music, blogs, etc.). A page that lists all "products" as a tabular report. A page that allows a user to create a new "product." A page that allows a user to display the details of a "product." A page that allows a user to update an existing "product." A page that allows a user to delete an existing "product."
•Your application must use a relational database, such as MySQL or PostgreSQL. It should be noted that if you develop your application using Spring Data JDBC and use the CrudRepository, you could easily port your application over to use MongoDB, but this will not be possible until you finish Topic 5. You must receive permission from your instructor to use MongoDB.
•Your application must use the Spring JDBC or Spring Data JDBC to access the database.
•Your application must use SpringBeans to implement all business services and persistence services.
•Your application must use proper declarative Spring annotations within all components and use DI for all models, controllers, services, and resources required by the application.
•Your application must be deployed using Spring Boot and use the embedded Tomcat (version 9.x or later).
•Your application must not be able to access secure pages (all but the root, registration, and login pages) without first logging into the application. Your application will automatically redirect the user to the login page if they try to access a secure page without first logging in. Your application must be secured using Spring Security Form-based authentication and a database.
•Your APIs must not be anonymous and must be secured using Spring Security and at a minimum use Basic HTTP Authentication using a database.
3•Your application classes must be fully documented using JavaDoc format. Project Milestones: The team project will be designed and built using an iterative approach and delivered over the following 8 milestones. It should be noted that all milestones will include a Design Report and, except for Milestone 1, delivery of application code to support the appropriate milestone requirements. It is expected that the code will be refactored during each iteration based on peer code review or instructor feedback.Milestone 
1: •Project Proposal, draft Sitemap, and draft division of work across teamMilestone 
2:•Main Application Module (using Spring MVC)
•Registration Module (using Spring MVC)oWithout a database.
•Login Module (using Spring MVC)oWithout a database.
•Responsive design (using the Bootstrap Framework)
•Page Layouts using Thymeleaf Layouts
•Design Report
•Screencast running on local development environment.Milestone 
Product Creation Module (using Spring MVC and Spring Core)oRegistration Module and Login Module will be refactored to use SpringBeans and IoC.oWithout a database. 
•Updated Design Report
•Screencast running on local development environment.Milestone 
•RefactoringoRegistration Module and Login Module will be refactored to use using Spring JDBC or Spring Data JDBC. Product Creation Module will be refactored to use using Spring JDBC or Spring Data JDBC.
•Built as a JAR file using Maven.
•Updated Design Report
Screencast running on local development environment.Milestone 
5: Product Display Module (using Spring MVC and using Spring JDBC or Spring Data JDBC)
Product Update/Delete Modules (using Spring MVC and using Spring JDBC or Spring Data JDBC)
•Updated Design Report•Screencast running on local development environment.Milestone 
6: Refactored Login Module (using Spring Security)oUse Form-based authentication and a database.oAll pages, excluding the Login and Registration Modules, will be protected and secured using Spring Security.•Updated Design Report
•Screencast running on local development environment.Milestone 
7:•REST APIs:oREST API design using Microsoft Word template or Swagger.oREST API 1: Return all products.
REST API 2: Return a desired product.oAll APIs must be secured using Spring Security and, at minimum, use Basic HTTP Authentication using a database.
•Design and Code Cleanup
•Updated Design ReportMilestone 
8:
JavaDoc generation
•Final Application Code
•Final Project Presentation
•Final Design Report
