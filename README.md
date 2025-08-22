# Job Portal

This project is a complete end-to-end **Job Portal** application built using modern Java technologies. It provides a platform for job seekers and employers to connect, post jobs, and apply for opportunities.

## Features

- **User Management**: Registration, login, and role-based access control (Admin, Employer, Job Seeker).
- **Job Management**: Employers can post, update, and delete job listings.
- **Job Search**: Job seekers can search and filter job listings.
- **Application Management**: Job seekers can apply for jobs, and employers can review applications.
- **Secure Authentication**: Spring Security for user authentication and authorization.
- **Responsive UI**: Built with Thymeleaf for dynamic and user-friendly interfaces.

## Technologies Used

- **Spring MVC**: For building the web application.
- **Thymeleaf**: For server-side rendering of HTML templates.
- **Spring Security**: For authentication and authorization.
- **Spring Data JPA**: For database interaction.
- **Hibernate**: ORM framework for managing database entities.
- **MySQL**: Relational database for storing application data.

## Prerequisites

- Java 17 or higher
- Maven 3.8+
- MySQL 8.0+
- IDE (e.g., IntelliJ IDEA, Eclipse)

## Setup Instructions

1. Clone the repository:

   ```bash
   git clone https://github.com/yadavsunnykumar/Job-Portal-Springboot.git
   cd jobportal
   ```

2. Configure the database:

   - Create a MySQL database named `jobportal`.
   - Update the `application.properties` file with your database credentials:
     ```properties
     spring.datasource.url=jdbc:mysql://localhost:3306/jobportal
     spring.datasource.username=your_username
     spring.datasource.password=your_password
     ```

3. Build and run the application:

   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

4. Access the application:
   - Open your browser and navigate to `http://localhost:8080`.

## Project Structure

- **Controller Layer**: Handles HTTP requests and responses.
- **Service Layer**: Contains business logic.
- **Repository Layer**: Interfaces with the database.
- **Entity Layer**: Defines database entities.
- **View Layer**: Thymeleaf templates for UI.

## Future Enhancements

- Add REST APIs for mobile app integration.
- Implement advanced search filters.
- Add email notifications for job applications.

## License

This project is licensed under the [MIT License](LICENSE).

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request.

## Contact

For any queries, feel free to reach out at `your-email@example.com`.
