# Spring Boot 3 Active Directory Login Application

A modern, secure login application built with Spring Boot 3, Maven, and Thymeleaf that integrates with Active Directory (LDAP) for user authentication.

## Features

✅ **Spring Boot 3** - Latest Spring Boot framework  
✅ **Active Directory Integration** - LDAP/AD authentication  
✅ **Spring Security 6** - Enterprise-grade security  
✅ **Thymeleaf Templates** - Dynamic server-side rendering  
✅ **Maven Build** - Easy dependency management  
✅ **Role-Based Access Control** - Admin and user roles  
✅ **Responsive UI** - Bootstrap 5 design  
✅ **Session Management** - Secure user sessions  

## Project Structure

```
spring-boot-ad-login/
├── src/
│   ├── main/
│   │   ├── java/com/example/
│   │   │   ├── SpringBootAdLoginApplication.java
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java
│   │   │   └── controller/
│   │   │       ├── AuthController.java
│   │   │       └── AdminController.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── templates/
│   │           ├── login.html
│   │           ├── dashboard.html
│   │           ├── admin/
│   │           │   ├── dashboard.html
│   │           │   └── users.html
│   │           ├── access-denied.html
│   │           ├── home.html
│   │           └── layout.html
│   └── test/
└── pom.xml
```

## Prerequisites

- **Java 17+**
- **Maven 3.8+**
- **Active Directory Server** (Windows Server with AD or compatible LDAP server)
- **IDE** (IntelliJ IDEA, VS Code, or Eclipse)

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/glorynirmalairudayanathan/spring-boot-ad-login.git
cd spring-boot-ad-login
```

### 2. Configure Active Directory

Edit `src/main/resources/application.properties`:

```properties
# Active Directory Configuration
spring.ldap.urls=ldap://your-ad-server:389
spring.ldap.base=dc=yourdomain,dc=com
spring.ldap.username=cn=bind-user,cn=users,dc=yourdomain,dc=com
spring.ldap.password=bind-user-password

# User Search Configuration
ad.user-search-base=cn=users
ad.user-search-filter=(sAMAccountName={0})
```

**Configuration Details:**

- `spring.ldap.urls` - LDAP server URL (usually port 389 for standard, 636 for SSL)
- `spring.ldap.base` - Base DN of your Active Directory
- `spring.ldap.username` - Bind user for LDAP queries (service account)
- `spring.ldap.password` - Bind user password
- `ad.user-search-base` - Base DN for user searches (usually `cn=users`)
- `ad.user-search-filter` - Filter to search users (use `sAMAccountName` for AD)

### 3. Build the Project

```bash
mvn clean install
```

### 4. Run the Application

```bash
mvn spring-boot:run
```

Or run the JAR file:

```bash
java -jar target/spring-boot-ad-login-1.0.0.jar
```

### 5. Access the Application

- **URL:** `http://localhost:8080`
- **Login Page:** `http://localhost:8080/login`
- **Dashboard:** `http://localhost:8080/dashboard` (requires authentication)
- **Admin Panel:** `http://localhost:8080/admin/dashboard` (requires ADMIN role)

## Usage

### Login

1. Navigate to `http://localhost:8080/login`
2. Enter your Active Directory credentials
3. Username format: `username` or `domain\username` (depending on AD configuration)
4. Click "Sign In"

### Endpoints

| Endpoint | Description | Auth Required |
|----------|-------------|---------------|
| `/` | Home page | No |
| `/login` | Login page | No |
| `/dashboard` | User dashboard | Yes |
| `/admin/dashboard` | Admin dashboard | Yes (ADMIN role) |
| `/admin/users` | User management | Yes (ADMIN role) |
| `/access-denied` | Access denied page | No |
| `/logout` | Logout | Yes |

## Security Configuration

### Current Settings

- ✅ Password encoding handled by Active Directory
- ✅ CSRF protection enabled (can be disabled in config)
- ✅ Session management configured
- ✅ Role-based access control (RBAC)
- ✅ Secure logout

### For Production

1. **Enable CSRF Protection:**
   ```java
   .csrf(csrf -> csrf.enable())
   ```

2. **Use SSL/TLS:**
   ```properties
   server.ssl.key-store=classpath:keystore.p12
   server.ssl.key-store-password=your-password
   server.ssl.key-store-type=PKCS12
   ```

3. **Use LDAP over SSL:**
   ```properties
   spring.ldap.urls=ldaps://your-ad-server:636
   ```

## Configuration Examples

### Active Directory on Windows Server

```properties
spring.ldap.urls=ldap://dc1.company.com:389
spring.ldap.base=dc=company,dc=com
spring.ldap.username=cn=service-account,cn=users,dc=company,dc=com
spring.ldap.password=serviceAccountPassword123

ad.user-search-base=cn=users
ad.user-search-filter=(sAMAccountName={0})
ad.group-search-base=cn=users
ad.group-search-filter=(member={0})
```

### OpenLDAP

```properties
spring.ldap.urls=ldap://ldap.company.com:389
spring.ldap.base=dc=company,dc=com
spring.ldap.username=cn=admin,dc=company,dc=com
spring.ldap.password=admin-password

ad.user-search-base=ou=users
ad.user-search-filter=(uid={0})
```

## Customization

### Add Custom User Properties

1. Create a `User` entity class
2. Fetch user attributes from LDAP
3. Store in your database if needed

### Implement User Service

```java
@Service
public class LdapUserService {
    @Autowired
    private LdapTemplate ldapTemplate;
    
    public List<String> getAllUsers() {
        // Query AD for users
    }
}
```

### Add More Admin Functions

Extend the `AdminController` with additional endpoints:

```java
@GetMapping("/reports")
public String reports(Model model) {
    // Add reporting functionality
    return "admin/reports";
}
```

## Troubleshooting

### Common Issues

**1. "Invalid credentials" error**
- Verify AD server is running
- Check username format (use sAMAccountName)
- Verify bind user credentials
- Check LDAP URL and base DN

**2. Connection timeout**
- Check AD server firewall
- Verify LDAP port (389 for standard, 636 for SSL)
- Check network connectivity

**3. User not found**
- Verify user exists in AD
- Check user search filter
- Verify user search base path

### Enable Debug Logging

```properties
logging.level.org.springframework.security=DEBUG
logging.level.org.springframework.ldap=DEBUG
```

## Dependencies

- Spring Boot 3.3.0
- Spring Security 6
- Spring LDAP 3.2.1
- Thymeleaf 3.1.1
- Bootstrap 5.3.0
- Java 17

## API Documentation

### Authentication Flow

1. User enters credentials on login page
2. Spring Security intercepts request
3. `ActiveDirectoryLdapAuthenticationProvider` validates against AD
4. User authorities loaded from AD groups
5. Session created
6. Redirect to dashboard or login error

## Testing

Run unit tests:

```bash
mvn test
```

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to branch
5. Create Pull Request

## License

MIT License - see LICENSE file for details

## Support

For issues or questions:

1. Check the troubleshooting section
2. Review AD configuration
3. Check application logs
4. Enable debug logging

## Author

Glory Nirmalairudayanathan

## Changelog

### Version 1.0.0
- Initial release
- Spring Boot 3 setup
- AD/LDAP authentication
- Role-based access control
- Thymeleaf templates
- Admin panel

---

**Happy Coding! 🚀**
