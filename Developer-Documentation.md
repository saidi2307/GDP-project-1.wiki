## Project Documentation

### Tools/Services Used:
1. Spring Boot
2. Spring Tool Suite (STS)
3. SQL Database (e.g., MySQL, PostgreSQL)
4. HTML/CSS/JavaScript (for front-end development)

### Setting Up Development Environment:
1. Install Java Development Kit (JDK) on your system. You can download it from the [Java SE Downloads](https://www.oracle.com/java/technologies/javase-downloads.html) website.
2. Download and install Spring Tool Suite (STS) from the [Spring Tool Suite](https://spring.io/tools) website.
3. Clone the project repository from the version control system (e.g., GitHub).
4. Open STS and import the cloned project into your workspace.
5. Ensure that you have a SQL database server installed and running on your system. You can use MySQL, PostgreSQL, or any other SQL database server of your choice.
6. Set up a new database schema for your project on the SQL database server.
7. Configure the `application.properties` file in your Spring Boot project to connect to your SQL database. Modify the following properties:

spring.datasource.url=jdbc:mysql://localhost:3306/your_database_name
spring.datasource.username=your_database_username
spring.datasource.password=your_database_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver (for MySQL)

Replace the URL, username, and password with your SQL database connection details.

### Running the Code for Testing:
1. Start the Spring Boot application by running the main class (usually annotated with `@SpringBootApplication`) as a Java application in Spring Tool Suite.
2. Deploy your front-end code (HTML/CSS/JavaScript) to a web server. You can use any web server of your choice (e.g., Apache Tomcat, Nginx).
3. Access the deployed application in a web browser. The URL will depend on the configuration of your web server.
4. You can now test the login functionality by registering new users or logging in with existing credentials. The authentication logic is handled by Spring Security and the SQL database.
5. Test the integration with the SQL database by checking if user data is being stored/retrieved correctly.

### Modifying Code for Personal Use:
1. Customize the SQL database schema according to your application's requirements. You may need to add or modify tables/columns to suit your needs.
2. Update the `application.properties` file with your SQL database connection details.
3. Modify the HTML/CSS/JavaScript code to match your application's design and functionality requirements.

By following these instructions, developers should be able to set up a development environment and modify it for their own use without much difficulty.
