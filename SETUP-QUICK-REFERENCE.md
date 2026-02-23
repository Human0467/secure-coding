# Secure Coding Training - Quick Setup Guide

## Prerequisites & Fixes Applied
- ✅ Fixed `pom.xml` mainClass → `victor.training.spring.SecureApp`
- ✅ Created test configuration at `/src/test/resources/application.properties`
- ✅ Uses external H2 TCP database server (intentional design)

## Startup Instructions

### Terminal 1: Start Database Server
- Navigate to: `secure-app/src/main/java/victor/training/spring/`
- Run: `java StartDatabase`
- Wait for output: "Database server started" on port 9092
- Database file created at: `~/test.mv.db`

### Terminal 2: Start Application
- Navigate to: `secure-app/`
- Run: `mvn clean spring-boot:run`
- Wait for startup message: `🎈🎈🎈 Application started...on port :8080`
- Application connects to database at: `jdbc:h2:tcp://localhost:9092/~/test`

### Terminal 3: Verify Setup
- Run: `curl http://localhost:8080/actuator/health`
- Should return JSON with `"status": "UP"`

## Authentication (Default: user/user)

### Basic Auth
```
curl -H "Authorization: Basic dXNlcjp1c2Vy" http://localhost:8080/api/user/current
```

### API Keys
```
curl -H "X-Api-Key: strongapikey" http://localhost:8080/api/user/current
```

## Vulnerability Testing Endpoints

- **SQL Injection**: `/api/vulnerability/sql-injection?name=test&orderBy=name`
- **JPQL Injection**: `/api/vulnerability/jpql-injection?name=test`
- **Mass Assignment**: `/api/vulnerability/player/details` (PUT request)
- **Brute Force**: `/user/{username}/reset-password/step1` → `/step2`
- **Data Exposure**: `/api/vulnerability/articles` → `/articles/{id}`
- **Object Authorization**: `/api/appointments/{id}`, `/api/shops/{id}`
- **Insecure Deserialization**: `InsecureDeserialization.java`
- **SSRF**: `ServerSideRequestForgery.java`
- **File Upload**: `Upload.java`

## Running Tests

```bash
# All tests
mvn clean test

# Specific test
mvn test -Dtest=AuthorizationTest

# Tests use in-memory H2 (separate from TCP server)
```

## Key Files

| File | Purpose |
|------|---------|
| `SecureApp.java` | Main application class |
| `StartDatabase.java` | H2 database server launcher |
| `InitialData.java` | Test data initialization |
| `vulnerability/*.java` | Vulnerable code examples |
| `/src/test/resources/application.properties` | Test database config |

## Monitoring

- **Health**: `curl http://localhost:8080/actuator/health`
- **Endpoints**: `curl http://localhost:8080/actuator`
- **Metrics**: `curl http://localhost:8080/actuator/prometheus`
- **Mappings**: `curl http://localhost:8080/actuator/mappings`

## Common Issues

| Issue | Solution |
|-------|----------|
| Connection refused: localhost:9092 | Start `StartDatabase.java` in Terminal 1 |
| Could not connect to database | Ensure DB server is running before app |
| Test failures with DB errors | Verify `/src/test/resources/application.properties` exists |
| Main class not found | Check `pom.xml` has correct mainClass |

## Training Approach

1. **Read** the vulnerable code in `vulnerability/` directory
2. **Exploit** the endpoint with attack payloads
3. **Document** findings (code location, attack example, impact)
4. **Fix** the vulnerability using secure coding patterns
5. **Test** the fix with unit tests
6. **Repeat** for next vulnerability

## Pro Tips

- Use IntelliJ HTTP Client for testing (create `.http` files)
- Enable SQL logging: `logging.level.p6spy=DEBUG` in `application.properties`
- Check `InitialData.java` for available test users and data
- Look for `FIXME` comments in code for hints
- Database file at `~/test.mv.db` can be inspected with H2 tools

## Files Modified During Setup

- `pom.xml` - Fixed mainClass configuration
- `/src/test/resources/application.properties` - Created for test environment
- `/src/main/resources/application.properties` - Database config (no changes needed)

---

**Ready to start learning secure coding!** 🎓

