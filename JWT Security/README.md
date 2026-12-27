# JWT Security

## Overview

**JWT Security** is a TryHackMe room focused on JSON Web Tokens (JWTs), their implementation, common vulnerabilities, and security best practices.

The room explores token-based authentication, sensitive information disclosure, signature validation mistakes, JWT lifetimes, and cross-service relay attacks.

## Learning Objectives

- Understand token-based authentication.
- Learn the structure of JSON Web Tokens.
- Identify sensitive information disclosure in JWTs.
- Understand JWT signature validation vulnerabilities.
- Explore JWT expiration and lifetime weaknesses.
- Understand cross-service relay attacks.
- Learn how to secure JWT implementations.

## Tasks and Answers

### Task 1 — Introduction

```text
No answer needed
```

### Task 2 — Token-Based Authentication

**What is the common header used to transport the JWT in a request?**

```text
Authorization: Bearer
```

### Task 3 — JSON Web Tokens

**1. HS256 is an example of what type of signing algorithm?**

```text
Symmetric
```

**2. RS256 is an example of what type of signing algorithm?**

```text
Asymmetric
```

**3. What is the name used for encrypted JWTs?**

```text
JWE
```

### Task 4 — Sensitive Information Disclosure

**What is the flag for example 1?**

```text
THM{9cc039cc-d85f-45d1-ac3b-818c8383a560}
```

### Task 5 — Signature Validation Mistakes

**1. What is the flag for example 2?**

```text
THM{6e32dca9-0d10-4156-a2d9-5e5c7000648a}
```

**2. What is the flag for example 3?**

```text
THM{fb9341e4-5823-475f-ae50-4f9a1a4489ba}
```

**3. What is the flag for example 4?**

```text
THM{e1679fef-df56-41cc-85e9-af1e0e12981b}
```

**4. What is the flag for example 5?**

```text
THM{f592dfe2-ec65-4514-a135-70ba358f22c4}
```

### Task 6 — JWT Lifetimes

**What is the flag for example 6?**

```text
THM{a450ae48-7226-4633-a63d-38a625368669}
```

### Task 7 — Cross-Service Relay Attacks

**What is the flag for example 7?**

```text
THM{f0d34fe1-2ba1-44d4-bae7-99bd555a4128}
```

### Task 8 — Conclusion

```text
No answer needed
```

## Key Concepts

### JSON Web Token (JWT)

A JWT is a compact token format used to securely transmit claims between parties.

A standard JWT consists of three parts:

- **Header:** Contains metadata, including the signing algorithm.
- **Payload:** Contains claims and information about the user.
- **Signature:** Allows the receiver to verify token integrity and authenticity.

### Signing Algorithms

| Algorithm | Type |
|---|---|
| HS256 | Symmetric |
| RS256 | Asymmetric |

**HS256:** Uses the same secret key to sign and verify tokens.

**RS256:** Uses a private key for signing and a public key for verification.

### JWT Types

- **JWS:** JSON Web Signature. Provides integrity and authenticity.
- **JWE:** JSON Web Encryption. Provides confidentiality through encryption.

### Sensitive Information Disclosure

JWT payloads are commonly Base64URL-encoded, not encrypted. Sensitive information placed inside an ordinary signed JWT can therefore be readable by anyone who obtains the token.

### Signature Validation

Applications must correctly validate JWT signatures and reject insecure algorithms or improperly configured tokens.

### JWT Lifetimes

JWT expiration and lifetime restrictions help reduce the impact of stolen or compromised tokens.

### Cross-Service Relay Attacks

A token accepted by multiple services can create security risks when services do not correctly validate its intended audience, issuer, and permissions.

## Tools and Techniques

- **Burp Suite:** Intercepting and modifying HTTP requests.
- **cURL:** Sending requests to API endpoints.
- **JWT.io:** Inspecting and decoding JWT structures.
- **Python:** Automating API interactions.
- **JWT libraries:** Creating, signing, and validating tokens.

## Security Recommendations

- Always validate JWT signatures.
- Use strong cryptographic algorithms and securely managed keys.
- Never store sensitive information in unencrypted JWT payloads.
- Set appropriate expiration times.
- Validate issuer (`iss`) and audience (`aud`) claims.
- Reject unexpected algorithms.
- Avoid accepting the same token across unrelated services without proper validation.

## Disclaimer

This writeup is for educational purposes and documents a controlled TryHackMe lab environment. All techniques should only be used against systems for which explicit authorization has been granted.

## Room Link

https://tryhackme.com/room/jwtsecurity
