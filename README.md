# prompt
## 🔍 Code Review & Debugging

### Code Review
Review this code as a senior engineer. Identify:
- Bugs
- Security issues
- Performance problems
- Code style issues  
Explain each and suggest fixes:
[PASTE CODE]

### Debug This Error
I am getting this error:
[ERROR MESSAGE]

Here is the code:
[PASTE CODE]

List all possible causes and fix each one step by step.

### Explain This Code
Explain what this code does, how it works, and why it is written this way:
[PASTE CODE]

---

## 🧹 Refactoring & Optimization

### Refactor for Readability
Refactor this code to be cleaner and easier to read. Do not change functionality. Add comments:
[PASTE CODE]

### Optimize Performance
Find performance bottlenecks and rewrite inefficient parts:
[PASTE CODE]

### Convert to Async
Convert this function to async/await and handle errors properly:
[PASTE FUNCTION]

---

## 🧪 Testing

### Write Unit Tests
Write unit tests that cover:
- Normal cases
- Edge cases
- Invalid inputs
- Errors  
[PASTE FUNCTION]

### Write Integration Tests
Write integration tests for this API endpoint including full request/response flow:
[PASTE CODE]

---

## 🌐 Backend & API

### Generate API Endpoint
Write a REST API endpoint in [LANGUAGE/FRAMEWORK] that:
- Validates input
- Handles errors
- Returns proper HTTP status codes

### Add Pagination
Add cursor-based pagination with limits and metadata:
[PASTE CODE]

### Authentication System
Design a JWT authentication system with:
- Signup
- Login
- Token refresh
- Protected routes

---

## 🗄️ Database & Data

### Design Database Schema
Design a database schema with:
- Tables
- Relationships
- Indexes  
Explain decisions.

### Optimize SQL Query
This query is slow:
[PASTE QUERY]

Explain why and optimize it. Suggest indexes.

### Data Validation Layer
Design input validation that:
- Prevents invalid data
- Returns clear error messages

---

## ⚙️ System Design

### Architecture Review
Analyze this system and identify scaling problems. What breaks first?
[DESCRIBE SYSTEM]

### Design Microservice
Design a microservice for:
[DESCRIBE FUNCTION]

Include:
- Endpoints
- Data model
- Communication

### Caching Strategy
Design caching:
- What to cache
- Expiration
- Invalidation strategy

---

## 🔐 Security & Reliability

### Security Audit
Check for:
- SQL injection
- XSS
- Auth issues
- Exposed secrets  
[PASTE CODE]

### Retry Logic
Add retry logic with exponential backoff for API calls:
[PASTE FUNCTION]

### Error Handling
Add full error handling and logging:
[PASTE CODE]

---

## 🛠️ DevOps & Tools

### CI/CD Pipeline
Write a GitHub Actions workflow:
- Run tests
- Check code quality
- Build
- Deploy

### Logging System
Design structured logging with:
- Request ID
- User context
- Performance metrics

### Health Check Endpoint
Create endpoint that checks:
- Database
- External services
- System health

---

## ⚡ Advanced Systems

### Queue System
Design a job queue with:
- Retries
- Priority
- Dead-letter queue

### Feature Flags
Design system to enable/disable features dynamically.

### Rate Limiter
Implement rate limiting:
[X requests per Y time per user]
