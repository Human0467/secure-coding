# 🚀 Secure Coding Training Application - Setup Guide

## ✅ Prerequisites Completed

The repository has been set up with the following fixes:

1. ✅ **pom.xml** - Fixed main class to `victor.training.spring.SecureApp` (was pointing to non-existent `SSOApplication`)
2. ✅ **Test Configuration** - Created `/src/test/resources/application.properties` for unit tests
3. ✅ **Database Configuration** - Reverted to original design: uses external H2 TCP server

---

## 🎯 Running the Application

### Step 1: Start the H2 Database Server

The application requires an external H2 database server running on port 9092. This is **intentional** - it teaches client/server database architecture.

**Option A: Run from IDE**
```java
// Open and run: src/main/java/victor/training/spring/StartDatabase.java
// Right-click → Run (or Shift+F10 in IntelliJ)
```

**Option B: Run from Terminal**
```bash
cd /home/john/IdeaProjects/secure-coding/secure-app/src/main/java/victor/training/spring
java StartDatabase

# Output should show:
# Started DB...
# Connecting to 'jdbc:h2:tcp://localhost:9092/~/test' will auto-create a database file 'test.mv.db' in user home (~)...
# Database server started
```

### Step 2: Start the Spring Boot Application

In a **second terminal**:
```bash
cd /home/john/IdeaProjects/secure-coding/secure-app
mvn clean spring-boot:run
```

**Wait for the startup message:**
```
🎈🎈🎈 Application started in XXXXms on port :8080 connected to DB jdbc:h2:tcp://localhost:9092/~/test
```

### Step 3: Verify the Application is Running

```bash
# Test the health endpoint
curl http://localhost:8080/actuator/health

# Should return JSON with "status": "UP"
```

---

## 🔐 Authentication Methods

The application supports multiple authentication mechanisms. The default is **username/password**:

### Basic Authentication (Default)
```bash
# Credentials: user / user
curl -H "Authorization: Basic dXNlcjp1c2Vy" http://localhost:8080/api/user/current

# Response:
{
    "username": "user",
    "authorities": ["ROLE_USER"],
    "managedTeacherIds": []
}
```

### API Key Authentication
```bash
# Global API key
curl -H "X-Api-Key: strongapikey" http://localhost:8080/api/user/current

# Client-specific keys
curl -H "X-Api-Key: c1key" http://localhost:8080/api/user/current
curl -H "X-Api-Key: c2key" http://localhost:8080/api/user/current
```

### Switch Authentication Modes
Edit `application.properties`:
```properties
# Current: userpass
spring.profiles.include=userpass

# Options: preauth, jwt, keycloak, apikey, or <none>
# spring.profiles.include=jwt
# spring.profiles.include=keycloak
# spring.profiles.include=apikey
```

---

## 🎯 Vulnerability Testing Endpoints

All endpoints are under `/api/vulnerability/` and demonstrate real-world security issues.

### 1. SQL Injection (`SQLInjection.java`)
**Vulnerable Code:** String concatenation in SQL queries

```bash
# Basic test
curl "http://localhost:8080/api/vulnerability/sql-injection?name=test&orderBy=name"

# Try injection payloads
curl "http://localhost:8080/api/vulnerability/sql-injection?name=*&orderBy=NAME"
curl "http://localhost:8080/api/vulnerability/sql-injection?name=test&orderBy=1;DROP TABLE STUDENT;--"

# JPQL Injection
curl "http://localhost:8080/api/vulnerability/jpql-injection?name=test"
```

**Learning Goals:**
- Understand parameterized queries
- Identify string concatenation in queries
- Practice escaping/filtering user input

---

### 2. Mass Assignment / Over-Posting (`MassAssignment.java`)
**Vulnerable Code:** Mapper copies all fields from DTO to Entity without whitelisting

```bash
# Get current player details
curl "http://localhost:8080/api/vulnerability/player/details" \
  -H "Authorization: Basic dXNlcjp1c2Vy"

# Try to modify protected fields (mass assignment)
curl -X PUT "http://localhost:8080/api/vulnerability/player/details" \
  -H "Authorization: Basic dXNlcjp1c2Vy" \
  -H "Content-Type: application/json" \
  -d '{
    "id": 999,
    "cash": 999999,
    "username": "hacker",
    "fullName": "Hacker Name"
  }'

# The vulnerability: You can modify 'cash' and 'id' which should be protected
```

**Learning Goals:**
- Understand input validation limitations
- Create separate DTOs for input vs output
- Whitelist fields explicitly

---

### 3. Brute Force / Rate Limiting (`BruteForce.java`)
**Vulnerable Code:** Password reset with no rate limiting

```bash
# Step 1: Request password reset (generates random 5-digit SMS code)
curl "http://localhost:8080/user/testuser/reset-password/step1"
# Response: "SMS sent. Please check your phone"

# Step 2: Brute force the 5-digit code (99,999 possible combinations)
# No rate limiting = attacker can try all codes rapidly

# Attack script (example - brute force 10000-10100)
for i in {10000..10100}; do
  echo "Trying code: $i"
  curl -X POST "http://localhost:8080/user/testuser/reset-password/step2" \
    -H "Content-Type: application/json" \
    -d "{\"smsCode\": $i, \"newPassword\": \"newpass123\"}" \
    -s | grep -q "Password Changed" && echo "FOUND IT: $i" && break
done
```

**Learning Goals:**
- Understand rate limiting importance
- Implement Resilience4j `@RateLimiter` annotation
- Add progressive delays on failed attempts
- Track attempt counts per user

---

### 4. Data Exposure (`DataExposure.java`)
**Vulnerable Code:** API returns entire entity with sensitive data

```bash
# Get list of all articles (minimal data shown)
curl "http://localhost:8080/api/vulnerability/articles"

# Get specific article (RETURNS SENSITIVE DATA!)
curl "http://localhost:8080/api/vulnerability/articles/1" | python3 -m json.tool

# Returns email addresses, internal IDs, all comments with user info
```

**Learning Goals:**
- Use DTO projections to limit response data
- Identify what data should not be exposed
- Implement proper information hiding

---

### 5. Object Authorization (`ObjectAuthorizationAppointments.java`, `ObjectAuthorizationShops.java`)
**Vulnerable Code:** Missing authorization checks on entity access

```bash
# Assuming you're user 'user' (ID: 1)
# Try to access/modify another user's objects

# Check the code to understand entity structure
# Then test accessing objects with different IDs
curl "http://localhost:8080/api/appointments/999" \
  -H "Authorization: Basic dXNlcjp1c2Vy"

# Vulnerability: No check if user owns the object
```

**Learning Goals:**
- Add @PreAuthorize with security expressions
- Check user permissions on each resource
- Implement tenant/ownership validation

---

### 6. Other Vulnerabilities

**Insecure Deserialization** (`InsecureDeserialization.java`)
- Unsafe Java object deserialization
- Risk: Remote code execution

**Server-Side Request Forgery** (`ServerSideRequestForgery.java`)
- Application makes HTTP requests with user-provided URLs
- Risk: Access internal services, metadata endpoints

**File Upload** (`Upload.java`)
- Unrestricted file uploads
- Risks: Path traversal, malicious execution, DoS

**Limits/Rate Limiting** (`Limits.java`)
- DoS protection implementation

---

## 📊 Monitoring & Observability

### Actuator Endpoints

```bash
# Health check
curl http://localhost:8080/actuator/health | python3 -m json.tool

# All available endpoints
curl http://localhost:8080/actuator | python3 -m json.tool

# Mapped controller endpoints
curl http://localhost:8080/actuator/mappings | python3 -m json.tool

# Prometheus metrics
curl http://localhost:8080/actuator/prometheus
```

### Database Inspection

The H2 database file is created at: `~/test.mv.db`

You can inspect it using H2's web console or command line tools.

---

## 🧪 Running Tests

All tests are configured to use in-memory H2 (not the TCP server).

```bash
# Run all tests
cd /home/john/IdeaProjects/secure-coding/secure-app
mvn clean test

# Run specific test
mvn test -Dtest=AuthorizationTest

# Run with verbose output
mvn test -e
```

### Test Configuration
Tests use separate configuration in: `/src/test/resources/application.properties`
- Uses in-memory H2 (`jdbc:h2:mem:testdb`)
- Doesn't require the external database server
- Automatically creates and populates test data

---

## 📁 Key Files & Directories

### Vulnerabilities (Review in Order)
```
src/main/java/victor/training/spring/vulnerability/
├── SQLInjection.java                    # String concatenation in queries
├── MassAssignment.java                  # Over-posting / bulk field update
├── DataExposure.java                    # Sensitive data in responses
├── BruteForce.java                      # No rate limiting
├── ObjectAuthorizationAppointments.java # Missing authorization checks
├── InsecureDeserialization.java         # Unsafe deserialization
├── ServerSideRequestForgery.java        # SSRF attacks
└── Upload.java                          # File upload validation
```

### Security Configuration
```
src/main/java/victor/training/spring/security/
├── jwt/JwtSecurityConfig.java          # JWT configuration
├── preauth/PreAuthSecurityConfig.java  # Pre-authentication
└── [other configs]                      # Various auth mechanisms
```

### Application Classes
```
src/main/java/victor/training/spring/
├── SecureApp.java                       # Main application class
├── StartDatabase.java                   # External DB server launcher
├── InitialData.java                     # Test data initialization
└── web/                                 # Controllers, entities, repos
```

---

## 🛠️ Development Tips

### IntelliJ HTTP Client
Create `.http` files in the root directory for easy testing:

```http
### Get current user
GET http://localhost:8080/api/user/current
Authorization: Basic dXNlcjp1c2Vy

### Test SQL injection
GET http://localhost:8080/api/vulnerability/sql-injection?name=test&orderBy=name
```

Then click "Run" on each request.

### Enable Detailed SQL Logging
Edit `application.properties`:
```properties
logging.level.p6spy=DEBUG
```

All SQL queries will be logged to console (see `p6spy` output).

### Check Available Users
Review `InitialData.java` for default test users and data structure.

---

## ⚙️ Common Issues & Solutions

### "Connection refused: localhost:9092"
**Problem:** H2 database server not running
**Solution:** 
```bash
java StartDatabase  # Run in first terminal
# Wait for "Database server started" message
```

### "Could not connect to database"
**Problem:** Application tried to start before DB was ready
**Solution:** Wait for H2 server startup message, then start the application

### Tests fail with database errors
**Problem:** Test configuration missing
**Solution:** Confirm `/src/test/resources/application.properties` exists
```bash
ls -la src/test/resources/application.properties
```

### "Main class not found" error
**Problem:** pom.xml has wrong mainClass
**Solution:** Verify pom.xml has `<mainClass>victor.training.spring.SecureApp</mainClass>`

---

## 📋 Training Workflow

### Day 1: Setup & Exploration
1. ✅ Start H2 database server
2. ✅ Start Spring Boot application
3. ✅ Test basic endpoints
4. ✅ Review code structure

### Days 2-7: Exploit Each Vulnerability
For each vulnerability:
1. Read the code and understand the flaw
2. Test the endpoint with attack payloads
3. Document findings (attack example, impact, root cause)
4. Implement secure fix
5. Verify fix with tests

### Example Vulnerability Report
```
Vulnerability: SQL Injection
File: src/main/java/victor/training/spring/vulnerability/SQLInjection.java:31

VULNERABLE CODE:
String sql = "SELECT NAME || ' of ' || TENANT_ID " +
             "FROM STUDENT " +
             "WHERE UPPER(NAME) LIKE '%" + name.toUpperCase() + "%' " +
             "ORDER BY " + orderBy;

ATTACK EXAMPLE:
curl "http://localhost:8080/api/vulnerability/sql-injection?name=test&orderBy=1;DROP TABLE STUDENT;--"

IMPACT: 
- Data breach (read all records)
- Data destruction (DROP TABLE)
- Database takeover

FIX:
Use parameterized queries with PreparedStatement or @Query with placeholders
```

---

## 📞 Key Contacts / Resources

- **Main Application:** `http://localhost:8080`
- **H2 Database Server:** `jdbc:h2:tcp://localhost:9092/~/test`
- **Test Database:** In-memory, configured in `/src/test/resources/application.properties`
- **Database File:** `~/test.mv.db` (created by StartDatabase.java)

---

## ✨ Startup Checklist

```bash
# 1. Terminal 1 - Start database server
cd /home/john/IdeaProjects/secure-coding/secure-app/src/main/java/victor/training/spring
java StartDatabase
# Wait for: "Database server started"

# 2. Terminal 2 - Start application
cd /home/john/IdeaProjects/secure-coding/secure-app
mvn clean spring-boot:run
# Wait for: "🎈🎈🎈 Application started..."

# 3. Terminal 3 - Test endpoints
curl http://localhost:8080/actuator/health
# Should return: {"status":"UP",...}

# 4. Start exploring vulnerabilities!
curl -H "Authorization: Basic dXNlcjp1c2Vy" http://localhost:8080/api/user/current
```

---

**You're ready for secure coding training!** 🎓

The application setup respects the original pedagogical design while being fully functional for learning security vulnerabilities.

