**Question 1: Context-Aware Code Generation**

Scenario: You need to create a prompt that generates a Python function for

processing user authentication data while ensuring security best practices.

Task: Write a prompt that would generate a secure login validation function with

the following requirements:

• Input validation for email and password

• Password hashing using bcrypt

• Rate limiting considerations

• Error handling for common edge cases

Sample Effective Prompt:

Create a Python function called 'validate_login' that:

1\. Takes email and password as parameters

2\. Validates email format using regex

3\. Hashes the password using bcrypt with salt rounds of 12

4\. Includes rate limiting logic to prevent brute force attacks

5\. Returns appropriate error messages for invalid inputs

6\. Follows PEP 8 style guidelines

7\. Includes comprehensive docstring with parameter types and return values

8\. Handles exceptions gracefully with try-catch blocks

Scoring Rubric:

• Excellent (90-100%): Prompt includes all security considerations, specific

technical requirements, error handling, and code style guidelines

• Good (70-89%): Covers most requirements but may miss 1-2 security

considerations or style guidelines

• Satisfactory (50-69%): Basic functionality specified but lacks comprehensive

security measures

• Needs Improvement (0-49%): Vague requirements, missing critical security

considerations

**Prompt: Secure Login Validation in Python**

Act as an experienced Python developer and cybersecurity expert. Create a secure Python function named validate_login that authenticates users using email and password.

The function must include:

1. **Input Validation:** Validate email using regex, check empty inputs, and enforce password length requirements.
2. **Password Security:** Use bcrypt with a work factor of 12, generate unique salts, and verify passwords using bcrypt.checkpw().
3. **Rate Limiting:** Restrict repeated login attempts using account and IP-based limits, temporary lockouts, and configurable cooldown periods.
4. **Error Handling:** Handle invalid inputs, database failures, bcrypt exceptions, and unexpected errors gracefully.
5. **Function Output:** Return structured success or failure responses with generic error messages to prevent user enumeration.
6. **Code Quality:** Follow PEP 8 standards, use type hints, meaningful names, and comprehensive docstrings.
7. **Security Best Practices:** Never store or log plaintext passwords, avoid hardcoded secrets, and use Redis or another shared backend for distributed rate limiting.
8. **Testing:** Include unit tests for valid login, invalid email, incorrect passwords, and rate-limiting scenarios.

Generate complete, readable, reusable, and well-documented Python code suitable for production integration.