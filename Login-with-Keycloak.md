# Module: Login with Keycloak

Author: Michaja Hummel, Marcel Nicklaß

## Introduction

### Motivation

Login with Keycloak for authentication and authorization. Keycloak is necessary to obtain a secure login to the web dashboard. Frontend User Story #3 has been implemented.

### Terminology

- Token: Digital certificate issued by Keycloak after successful login. Applications use tokens to verify a user's identity.

- Single Sign-On (SSO): One-time login to access multiple applications without re-entering credentials.

- OAuth 2.0 / OpenID Connect: Industry standards for authentication and authorization supported by Keycloak.
## Technical Description

1. The user accesses the web dashboard.

2. The application automatically redirects the user to Keycloak for authentication.

3. The user logs in to the Keycloak interface with their credentials.

4. After successful login, Keycloak issues a token.

5. The application verifies the token and allows the user to access the application.

6. Roles and permissions are also managed by Keycloak and transferred to the application.

##

## Risks
- Availability risk: If the Keycloak server fails, users will no longer be able to log in.

- Complexity: The introduction of Keycloak increases the complexity of the system architecture.

- Integration errors: Incorrect configuration can lead to security problems or access disruptions.

- Dependence on external components: Keycloak must be maintained and updated regularly to avoid security vulnerabilities.