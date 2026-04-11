# Logto — Complete Feature List

> **Source**: 337 API endpoints from OpenAPI spec + source code mapping  
> **Stack**: Koa.js (TypeScript) + PostgreSQL (raw SQL schemas) + React (frontend)  
> **Note**: Logto uses raw SQL schema files (not Prisma). Schemas are defined in `packages/schemas/tables/*.sql` and TypeScript types in `packages/schemas/src/`.

---

## DOMAIN: Applications (28 features)

### 1. List Applications
- **Endpoint**: `GET /api/applications`
- **Description**: Get applications with pagination and filtering by type, third-party status, search params.
- **Request**: Query: `types`, `excludeRoleId`, `excludeOrganizationId`, `isThirdParty`, `page`, `page_size`, `search_params`
- **Response**: Array of applications (id, name, secret, type, oidcClientMetadata, customClientMetadata, isThirdParty, createdAt)
- **Files**:
  - controller: `packages/core/src/routes/applications/application.ts`
  - service: `packages/core/src/queries/application.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: medium

### 2. Create Application
- **Endpoint**: `POST /api/applications`
- **Description**: Create a new application (Native, SPA, Traditional, M2M, Protected, SAML).
- **Request**: `name`, `type`, `description`, `oidcClientMetadata`, `customClientMetadata`, `customData`, `isThirdParty`, `protectedAppMetadata`
- **Response**: Created application object
- **Files**:
  - controller: `packages/core/src/routes/applications/application.ts`
  - service: `packages/core/src/queries/application.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: medium

### 3. Get Application
- **Endpoint**: `GET /api/applications/{id}`
- **Description**: Get application details by ID.
- **Request**: Path: `id`
- **Response**: Application object + `isAdmin` flag
- **Files**:
  - controller: `packages/core/src/routes/applications/application.ts`
  - service: `packages/core/src/queries/application.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: simple

### 4. Update Application
- **Endpoint**: `PATCH /api/applications/{id}`
- **Description**: Update application details by ID.
- **Request**: Path: `id`, Body: partial application fields
- **Response**: Updated application object
- **Files**:
  - controller: `packages/core/src/routes/applications/application.ts`
  - service: `packages/core/src/queries/application.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: simple

### 5. Delete Application
- **Endpoint**: `DELETE /api/applications/{id}`
- **Description**: Delete application by ID.
- **Request**: Path: `id`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/applications/application.ts`
  - service: `packages/core/src/queries/application.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: simple

### 6. Update Application Custom Data
- **Endpoint**: `PATCH /api/applications/{applicationId}/custom-data`
- **Description**: Update the custom data of an application.
- **Request**: Path: `applicationId`, Body: arbitrary JSON object
- **Response**: Updated custom data JSON
- **Files**:
  - controller: `packages/core/src/routes/applications/application-custom-data.ts`
  - service: `packages/core/src/queries/application.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: simple

### 7. List Application Roles
- **Endpoint**: `GET /api/applications/{applicationId}/roles`
- **Description**: Get API resource roles assigned to the application with pagination.
- **Request**: Path: `applicationId`, Query: `page`, `page_size`, `search_params`
- **Response**: Array of roles (id, name, description, type, isDefault)
- **Files**:
  - controller: `packages/core/src/routes/applications/application-role.ts`
  - service: `packages/core/src/queries/applications-roles.ts`
  - schema: `packages/schemas/tables/applications_roles.sql`
- **Complexity**: simple

### 8. Assign Application Roles
- **Endpoint**: `POST /api/applications/{applicationId}/roles`
- **Description**: Assign API resource roles to the specified application.
- **Request**: Path: `applicationId`, Body: `roleIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/applications/application-role.ts`
  - service: `packages/core/src/queries/applications-roles.ts`
  - schema: `packages/schemas/tables/applications_roles.sql`
- **Complexity**: simple

### 9. Replace Application Roles
- **Endpoint**: `PUT /api/applications/{applicationId}/roles`
- **Description**: Replace all API resource roles for the application.
- **Request**: Path: `applicationId`, Body: `roleIds[]`
- **Response**: 200 OK
- **Files**:
  - controller: `packages/core/src/routes/applications/application-role.ts`
  - service: `packages/core/src/queries/applications-roles.ts`
  - schema: `packages/schemas/tables/applications_roles.sql`
- **Complexity**: simple

### 10. Delete Application Role
- **Endpoint**: `DELETE /api/applications/{applicationId}/roles/{roleId}`
- **Description**: Remove an API resource role from the application.
- **Request**: Path: `applicationId`, `roleId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/applications/application-role.ts`
  - service: `packages/core/src/queries/applications-roles.ts`
  - schema: `packages/schemas/tables/applications_roles.sql`
- **Complexity**: simple

### 11. List Application Protected App Custom Domains
- **Endpoint**: `GET /api/applications/{id}/protected-app-metadata/custom-domains`
- **Description**: Get application custom domains for protected apps.
- **Request**: Path: `id`
- **Response**: Array of custom domain objects
- **Files**:
  - controller: `packages/core/src/routes/applications/application-protected-app-metadata.ts`
  - service: `packages/core/src/queries/application.ts`, `packages/core/src/libraries/protected-app.ts`
  - schema: `packages/schemas/tables/applications.sql` (protectedAppMetadata JSONB)
- **Complexity**: complex

### 12. Create Application Protected App Custom Domain
- **Endpoint**: `POST /api/applications/{id}/protected-app-metadata/custom-domains`
- **Description**: Add a custom domain to the protected application.
- **Request**: Path: `id`, Body: `domain`
- **Response**: Updated protected app metadata
- **Files**:
  - controller: `packages/core/src/routes/applications/application-protected-app-metadata.ts`
  - service: `packages/core/src/libraries/protected-app.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: complex

### 13. Delete Application Protected App Custom Domain
- **Endpoint**: `DELETE /api/applications/{id}/protected-app-metadata/custom-domains/{domain}`
- **Description**: Remove custom domain from protected application.
- **Request**: Path: `id`, `domain`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/applications/application-protected-app-metadata.ts`
  - service: `packages/core/src/libraries/protected-app.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: complex

### 14. List Application Organizations
- **Endpoint**: `GET /api/applications/{id}/organizations`
- **Description**: Get organizations the application is a member of.
- **Request**: Path: `id`
- **Response**: Array of organizations
- **Files**:
  - controller: `packages/core/src/routes/applications/application-organization.ts`
  - service: `packages/core/src/queries/organization/application-relations.ts`
  - schema: `packages/schemas/tables/organization_application_relations.sql`
- **Complexity**: simple

### 15. Delete Application Legacy Secret
- **Endpoint**: `DELETE /api/applications/{id}/legacy-secret`
- **Description**: Delete application legacy secret.
- **Request**: Path: `id`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/applications/application.ts`
  - service: `packages/core/src/queries/application.ts`
  - schema: `packages/schemas/tables/applications.sql`
- **Complexity**: simple

### 16. List Application Secrets
- **Endpoint**: `GET /api/applications/{id}/secrets`
- **Description**: Get application secrets.
- **Request**: Path: `id`
- **Response**: Array of application secrets
- **Files**:
  - controller: `packages/core/src/routes/applications/application-secret.ts`
  - service: `packages/core/src/queries/application-secrets.ts`
  - schema: `packages/schemas/tables/application_secrets.sql`
- **Complexity**: simple

### 17. Create Application Secret
- **Endpoint**: `POST /api/applications/{id}/secrets`
- **Description**: Add application secret.
- **Request**: Path: `id`
- **Response**: Created application secret
- **Files**:
  - controller: `packages/core/src/routes/applications/application-secret.ts`
  - service: `packages/core/src/queries/application-secrets.ts`
  - schema: `packages/schemas/tables/application_secrets.sql`
- **Complexity**: simple

### 18. Delete Application Secret
- **Endpoint**: `DELETE /api/applications/{id}/secrets/{name}`
- **Description**: Delete application secret.
- **Request**: Path: `id`, `name`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/applications/application-secret.ts`
  - service: `packages/core/src/queries/application-secrets.ts`
  - schema: `packages/schemas/tables/application_secrets.sql`
- **Complexity**: simple

### 19. Update Application Secret
- **Endpoint**: `PATCH /api/applications/{id}/secrets/{name}`
- **Description**: Update application secret.
- **Request**: Path: `id`, `name`
- **Response**: Updated application secret
- **Files**:
  - controller: `packages/core/src/routes/applications/application-secret.ts`
  - service: `packages/core/src/queries/application-secrets.ts`
  - schema: `packages/schemas/tables/application_secrets.sql`
- **Complexity**: simple

### 20. Assign User Consent Scopes to Application
- **Endpoint**: `POST /api/applications/{applicationId}/user-consent-scopes`
- **Description**: Assign user consent scopes to application.
- **Request**: Path: `applicationId`, Body: scope data
- **Response**: Created consent scope
- **Files**:
  - controller: `packages/core/src/routes/applications/application-user-consent-scope.ts`
  - service: `packages/core/src/queries/application-user-consent-scopes.ts`
  - schema: `packages/schemas/tables/application_user_consent_user_scopes.sql`
- **Complexity**: medium

### 21. List Application User Consent Scopes
- **Endpoint**: `GET /api/applications/{applicationId}/user-consent-scopes`
- **Description**: List all user consent scopes of an application.
- **Request**: Path: `applicationId`
- **Response**: Array of consent scopes
- **Files**:
  - controller: `packages/core/src/routes/applications/application-user-consent-scope.ts`
  - service: `packages/core/src/queries/application-user-consent-scopes.ts`
  - schema: `packages/schemas/tables/application_user_consent_user_scopes.sql`
- **Complexity**: simple

### 22. Delete Application User Consent Scope
- **Endpoint**: `DELETE /api/applications/{applicationId}/user-consent-scopes/{scopeType}/{scopeId}`
- **Description**: Remove user consent scope from application.
- **Request**: Path: `applicationId`, `scopeType`, `scopeId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/applications/application-user-consent-scope.ts`
  - service: `packages/core/src/queries/application-user-consent-scopes.ts`
  - schema: `packages/schemas/tables/application_user_consent_user_scopes.sql`
- **Complexity**: simple

### 23. Replace Application Sign-In Experience
- **Endpoint**: `PUT /api/applications/{applicationId}/sign-in-experience`
- **Description**: Update application level sign-in experience.
- **Request**: Path: `applicationId`, Body: SIE data
- **Response**: Updated sign-in experience
- **Files**:
  - controller: `packages/core/src/routes/applications/application-sign-in-experience.ts`
  - service: `packages/core/src/queries/application-sign-in-experience.ts`
  - schema: `packages/schemas/tables/application_sign_in_experiences.sql`
- **Complexity**: medium

### 24. Get Application Sign-In Experience
- **Endpoint**: `GET /api/applications/{applicationId}/sign-in-experience`
- **Description**: Get the application level sign-in experience.
- **Request**: Path: `applicationId`
- **Response**: Sign-in experience object
- **Files**:
  - controller: `packages/core/src/routes/applications/application-sign-in-experience.ts`
  - service: `packages/core/src/queries/application-sign-in-experience.ts`
  - schema: `packages/schemas/tables/application_sign_in_experiences.sql`
- **Complexity**: simple

### 25. List Application User Consent Organizations
- **Endpoint**: `GET /api/applications/{id}/users/{userId}/consent-organizations`
- **Description**: List all user consented organizations for an application.
- **Request**: Path: `id`, `userId`
- **Response**: Array of organizations
- **Files**:
  - controller: `packages/core/src/routes/applications/application-user-consent-organization.ts`
  - service: `packages/core/src/queries/application-user-consent-organizations.ts`
  - schema: `packages/schemas/tables/application_user_consent_organizations.sql`
- **Complexity**: medium

### 26. Replace Application User Consent Organizations
- **Endpoint**: `PUT /api/applications/{id}/users/{userId}/consent-organizations`
- **Description**: Grant/replace organization access for a user for an application.
- **Request**: Path: `id`, `userId`, Body: organization IDs
- **Response**: Updated consent organizations
- **Files**:
  - controller: `packages/core/src/routes/applications/application-user-consent-organization.ts`
  - service: `packages/core/src/queries/application-user-consent-organizations.ts`
  - schema: `packages/schemas/tables/application_user_consent_organizations.sql`
- **Complexity**: medium

### 27. Create Application User Consent Organization
- **Endpoint**: `POST /api/applications/{id}/users/{userId}/consent-organizations`
- **Description**: Grant organization access for a user for an application.
- **Request**: Path: `id`, `userId`, Body: organization IDs
- **Response**: Created consent organization
- **Files**:
  - controller: `packages/core/src/routes/applications/application-user-consent-organization.ts`
  - service: `packages/core/src/queries/application-user-consent-organizations.ts`
  - schema: `packages/schemas/tables/application_user_consent_organizations.sql`
- **Complexity**: medium

### 28. Delete Application User Consent Organization
- **Endpoint**: `DELETE /api/applications/{id}/users/{userId}/consent-organizations/{organizationId}`
- **Description**: Revoke a user's access to an organization for an application.
- **Request**: Path: `id`, `userId`, `organizationId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/applications/application-user-consent-organization.ts`
  - service: `packages/core/src/queries/application-user-consent-organizations.ts`
  - schema: `packages/schemas/tables/application_user_consent_organizations.sql`
- **Complexity**: simple

---

## DOMAIN: Users (39 features)

### 29. List Users
- **Endpoint**: `GET /api/users`
- **Description**: Get users with pagination and search.
- **Request**: Query: `page`, `page_size`, `search_params`, `roleIds`, `isSuspended`
- **Response**: Array of users
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 30. Create User
- **Endpoint**: `POST /api/users`
- **Description**: Create a new user with profile data.
- **Request**: Body: `username`, `primaryEmail`, `primaryPhone`, `password`, `name`, `avatar`, etc.
- **Response**: Created user object
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`, `packages/core/src/libraries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 31. Get User
- **Endpoint**: `GET /api/users/{userId}`
- **Description**: Get user by ID.
- **Request**: Path: `userId`
- **Response**: User object
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 32. Update User
- **Endpoint**: `PATCH /api/users/{userId}`
- **Description**: Update user profile data.
- **Request**: Path: `userId`, Body: partial user fields
- **Response**: Updated user object
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 33. Delete User
- **Endpoint**: `DELETE /api/users/{userId}`
- **Description**: Delete user by ID.
- **Request**: Path: `userId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 34. Get User Custom Data
- **Endpoint**: `GET /api/users/{userId}/custom-data`
- **Description**: Get user custom data.
- **Request**: Path: `userId`
- **Response**: Custom data JSON
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql` (customData JSONB)
- **Complexity**: simple

### 35. Update User Custom Data
- **Endpoint**: `PATCH /api/users/{userId}/custom-data`
- **Description**: Update user custom data.
- **Request**: Path: `userId`, Body: arbitrary JSON
- **Response**: Updated custom data
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 36. List User Logto Configs
- **Endpoint**: `GET /api/users/{userId}/logto-configs`
- **Description**: Get user logto config.
- **Request**: Path: `userId`
- **Response**: User logto configs
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 37. Update User Logto Configs
- **Endpoint**: `PATCH /api/users/{userId}/logto-configs`
- **Description**: Update user logto config.
- **Request**: Path: `userId`, Body: config data
- **Response**: Updated config
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 38. Update User Profile
- **Endpoint**: `PATCH /api/users/{userId}/profile`
- **Description**: Update user profile fields.
- **Request**: Path: `userId`, Body: profile fields
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 39. Update User Password
- **Endpoint**: `PATCH /api/users/{userId}/password`
- **Description**: Update user password.
- **Request**: Path: `userId`, Body: `password`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`, `packages/core/src/libraries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 40. Verify User Password
- **Endpoint**: `POST /api/users/{userId}/password/verify`
- **Description**: Verify user password.
- **Request**: Path: `userId`, Body: `password`
- **Response**: 204 No Content (or error)
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 41. Get User Has Password
- **Endpoint**: `GET /api/users/{userId}/has-password`
- **Description**: Check if user has password.
- **Request**: Path: `userId`
- **Response**: `{ hasPassword: boolean }`
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 42. Update User Suspension Status
- **Endpoint**: `PATCH /api/users/{userId}/is-suspended`
- **Description**: Update user suspension status.
- **Request**: Path: `userId`, Body: `isSuspended`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/basics.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 43. List User Roles
- **Endpoint**: `GET /api/users/{userId}/roles`
- **Description**: Get roles for user.
- **Request**: Path: `userId`
- **Response**: Array of roles
- **Files**:
  - controller: `packages/core/src/routes/admin-user/role.ts`
  - service: `packages/core/src/queries/users-roles.ts`
  - schema: `packages/schemas/tables/users_roles.sql`
- **Complexity**: simple

### 44. Assign User Roles
- **Endpoint**: `POST /api/users/{userId}/roles`
- **Description**: Assign roles to user.
- **Request**: Path: `userId`, Body: `roleIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/admin-user/role.ts`
  - service: `packages/core/src/queries/users-roles.ts`
  - schema: `packages/schemas/tables/users_roles.sql`
- **Complexity**: simple

### 45. Replace User Roles
- **Endpoint**: `PUT /api/users/{userId}/roles`
- **Description**: Replace all roles for user.
- **Request**: Path: `userId`, Body: `roleIds[]`
- **Response**: 200 OK
- **Files**:
  - controller: `packages/core/src/routes/admin-user/role.ts`
  - service: `packages/core/src/queries/users-roles.ts`
  - schema: `packages/schemas/tables/users_roles.sql`
- **Complexity**: simple

### 46. Delete User Role
- **Endpoint**: `DELETE /api/users/{userId}/roles/{roleId}`
- **Description**: Remove role from user.
- **Request**: Path: `userId`, `roleId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/role.ts`
  - service: `packages/core/src/queries/users-roles.ts`
  - schema: `packages/schemas/tables/users_roles.sql`
- **Complexity**: simple

### 47. Replace User Identity
- **Endpoint**: `PUT /api/users/{userId}/identities/{target}`
- **Description**: Update social identity of user.
- **Request**: Path: `userId`, `target`
- **Response**: Updated identity
- **Files**:
  - controller: `packages/core/src/routes/admin-user/social.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql` (identities JSONB)
- **Complexity**: medium

### 48. Delete User Identity
- **Endpoint**: `DELETE /api/users/{userId}/identities/{target}`
- **Description**: Delete social identity from user.
- **Request**: Path: `userId`, `target`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/social.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 49. Get User Identity
- **Endpoint**: `GET /api/users/{userId}/identities/{target}`
- **Description**: Retrieve social identity and token storage.
- **Request**: Path: `userId`, `target`
- **Response**: Social identity object
- **Files**:
  - controller: `packages/core/src/routes/admin-user/social.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 50. Create User Identity
- **Endpoint**: `POST /api/users/{userId}/identities`
- **Description**: Link social identity to user.
- **Request**: Path: `userId`, Body: connector auth data
- **Response**: Updated user identities
- **Files**:
  - controller: `packages/core/src/routes/admin-user/social.ts`
  - service: `packages/core/src/queries/user.ts`, `packages/core/src/libraries/social.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 51. List User Organizations
- **Endpoint**: `GET /api/users/{userId}/organizations`
- **Description**: Get organizations for a user.
- **Request**: Path: `userId`
- **Response**: Array of organizations
- **Files**:
  - controller: `packages/core/src/routes/admin-user/organization.ts`
  - service: `packages/core/src/queries/organization/user-relations.ts`
  - schema: `packages/schemas/tables/organization_user_relations.sql`
- **Complexity**: simple

### 52. List User Grants
- **Endpoint**: `GET /api/users/{userId}/grants`
- **Description**: Get user active grants.
- **Request**: Path: `userId`
- **Response**: Array of grants
- **Files**:
  - controller: `packages/core/src/routes/admin-user/grants.ts`
  - service: `packages/core/src/libraries/session/grant.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: medium

### 53. Delete User Grant
- **Endpoint**: `DELETE /api/users/{userId}/grants/{grantId}`
- **Description**: Revoke a user grant.
- **Request**: Path: `userId`, `grantId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/grants.ts`
  - service: `packages/core/src/queries/oidc-model-instance.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: simple

### 54. List User MFA Verifications
- **Endpoint**: `GET /api/users/{userId}/mfa-verifications`
- **Description**: Get user's MFA verifications.
- **Request**: Path: `userId`
- **Response**: Array of MFA verifications
- **Files**:
  - controller: `packages/core/src/routes/admin-user/mfa-verifications.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql` (mfaVerifications JSONB)
- **Complexity**: simple

### 55. Create User MFA Verification
- **Endpoint**: `POST /api/users/{userId}/mfa-verifications`
- **Description**: Create an MFA verification for a user.
- **Request**: Path: `userId`, Body: MFA data
- **Response**: Created MFA verification
- **Files**:
  - controller: `packages/core/src/routes/admin-user/mfa-verifications.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 56. Delete User MFA Verification
- **Endpoint**: `DELETE /api/users/{userId}/mfa-verifications/{verificationId}`
- **Description**: Delete an MFA verification for a user.
- **Request**: Path: `userId`, `verificationId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/mfa-verifications.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 57. List User Personal Access Tokens
- **Endpoint**: `GET /api/users/{userId}/personal-access-tokens`
- **Description**: Get personal access tokens.
- **Request**: Path: `userId`
- **Response**: Array of tokens
- **Files**:
  - controller: `packages/core/src/routes/admin-user/personal-access-token.ts`
  - service: `packages/core/src/queries/personal-access-tokens.ts`
  - schema: `packages/schemas/tables/personal_access_tokens.sql`
- **Complexity**: simple

### 58. Create User Personal Access Token
- **Endpoint**: `POST /api/users/{userId}/personal-access-tokens`
- **Description**: Add personal access token.
- **Request**: Path: `userId`, Body: `name`, `expiresIn`, `scopes`
- **Response**: Created token (with raw token value)
- **Files**:
  - controller: `packages/core/src/routes/admin-user/personal-access-token.ts`
  - service: `packages/core/src/queries/personal-access-tokens.ts`
  - schema: `packages/schemas/tables/personal_access_tokens.sql`
- **Complexity**: medium

### 59. Update Personal Access Token
- **Endpoint**: `PATCH /api/users/{userId}/personal-access-tokens`
- **Description**: Update personal access token name.
- **Request**: Path: `userId`, Body: `name`, `newName`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/personal-access-token.ts`
  - service: `packages/core/src/queries/personal-access-tokens.ts`
  - schema: `packages/schemas/tables/personal_access_tokens.sql`
- **Complexity**: simple

### 60. Update User Personal Access Token
- **Endpoint**: `PATCH /api/users/{userId}/personal-access-tokens/{name}`
- **Description**: Update personal access token.
- **Request**: Path: `userId`, `name`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/personal-access-token.ts`
  - service: `packages/core/src/queries/personal-access-tokens.ts`
  - schema: `packages/schemas/tables/personal_access_tokens.sql`
- **Complexity**: simple

### 61. Delete User Personal Access Token
- **Endpoint**: `DELETE /api/users/{userId}/personal-access-tokens/{name}`
- **Description**: Delete personal access token.
- **Request**: Path: `userId`, `name`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/personal-access-token.ts`
  - service: `packages/core/src/queries/personal-access-tokens.ts`
  - schema: `packages/schemas/tables/personal_access_tokens.sql`
- **Complexity**: simple

### 62. Delete Personal Access Token (POST)
- **Endpoint**: `POST /api/users/{userId}/personal-access-tokens/delete`
- **Description**: Delete personal access token (POST variant).
- **Request**: Path: `userId`, Body: `name`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/personal-access-token.ts`
  - service: `packages/core/src/queries/personal-access-tokens.ts`
  - schema: `packages/schemas/tables/personal_access_tokens.sql`
- **Complexity**: simple

### 63. Get User SSO Identity
- **Endpoint**: `GET /api/users/{userId}/sso-identities/{ssoConnectorId}`
- **Description**: Retrieve enterprise SSO identity and token secret.
- **Request**: Path: `userId`, `ssoConnectorId`
- **Response**: SSO identity object
- **Files**:
  - controller: `packages/core/src/routes/admin-user/enterprise-sso.ts`
  - service: `packages/core/src/queries/user-sso-identities.ts`
  - schema: `packages/schemas/tables/user_sso_identities.sql`
- **Complexity**: simple

### 64. List User All Identities
- **Endpoint**: `GET /api/users/{userId}/all-identities`
- **Description**: Retrieve all identities and token secrets.
- **Request**: Path: `userId`
- **Response**: Array of identity objects
- **Files**:
  - controller: `packages/core/src/routes/admin-user/enterprise-sso.ts`
  - service: `packages/core/src/queries/user-sso-identities.ts`
  - schema: `packages/schemas/tables/user_sso_identities.sql`
- **Complexity**: simple

### 65. List User Sessions
- **Endpoint**: `GET /api/users/{userId}/sessions`
- **Description**: Get user active sessions.
- **Request**: Path: `userId`
- **Response**: Array of sessions
- **Files**:
  - controller: `packages/core/src/routes/admin-user/session.ts`
  - service: `packages/core/src/queries/oidc-model-instance.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: medium

### 66. Get User Session
- **Endpoint**: `GET /api/users/{userId}/sessions/{sessionId}`
- **Description**: Get user active session.
- **Request**: Path: `userId`, `sessionId`
- **Response**: Session object
- **Files**:
  - controller: `packages/core/src/routes/admin-user/session.ts`
  - service: `packages/core/src/queries/oidc-model-instance.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: medium

### 67. Delete User Session
- **Endpoint**: `DELETE /api/users/{userId}/sessions/{sessionId}`
- **Description**: Revoke a user session.
- **Request**: Path: `userId`, `sessionId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/admin-user/session.ts`
  - service: `packages/core/src/queries/oidc-model-instance.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: medium

---

## DOMAIN: My Account / End-User (29 features)

### 68. Get Profile
- **Endpoint**: `GET /api/my-account`
- **Description**: Get current user's profile.
- **Request**: Authenticated session
- **Response**: User profile object
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 69. Update Profile
- **Endpoint**: `PATCH /api/my-account`
- **Description**: Update current user's profile.
- **Request**: Body: profile fields
- **Response**: Updated profile
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 70. Update Other Profile
- **Endpoint**: `PATCH /api/my-account/profile`
- **Description**: Update specific profile fields.
- **Request**: Body: specific fields
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 71. Update Password (End User)
- **Endpoint**: `POST /api/my-account/password`
- **Description**: Update current user's password.
- **Request**: Body: `password`, `verifiedIdentifiers`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 72. Get MFA Settings
- **Endpoint**: `GET /api/my-account/mfa-settings`
- **Description**: Get MFA settings for current user.
- **Request**: Auth session
- **Response**: MFA settings object
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/libraries/sign-in-experience/mfa.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: medium

### 73. Update MFA Settings
- **Endpoint**: `PATCH /api/my-account/mfa-settings`
- **Description**: Update MFA settings.
- **Request**: Body: MFA settings
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/libraries/sign-in-experience/mfa.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: medium

### 74. Get Logto Config
- **Endpoint**: `GET /api/my-account/logto-configs`
- **Description**: Get logto config for current user.
- **Request**: Auth session
- **Response**: Config object
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/logto-config.ts`
  - schema: `packages/schemas/tables/logto_configs.sql`
- **Complexity**: simple

### 75. Update Logto Config
- **Endpoint**: `PATCH /api/my-account/logto-configs`
- **Description**: Update logto config.
- **Request**: Body: config data
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/logto-config.ts`
  - schema: `packages/schemas/tables/logto_configs.sql`
- **Complexity**: simple

### 76. Get Social Identity Access Token
- **Endpoint**: `GET /api/my-account/identities/{target}/access-token`
- **Description**: Retrieve access token from social provider.
- **Request**: Path: `target`
- **Response**: Access token object
- **Files**:
  - controller: `packages/core/src/routes-me/social.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 77. Update Social Identity Access Token
- **Endpoint**: `PUT /api/my-account/identities/{target}/access-token`
- **Description**: Update access token for social identity.
- **Request**: Path: `target`, Body: token data
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/social.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 78. Get Enterprise SSO Identity Access Token
- **Endpoint**: `GET /api/my-account/sso-identities/{connectorId}/access-token`
- **Description**: Retrieve access token from enterprise SSO.
- **Request**: Path: `connectorId`
- **Response**: Access token object
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user-sso-identities.ts`
  - schema: `packages/schemas/tables/user_sso_identities.sql`
- **Complexity**: medium

### 79. Update Primary Email
- **Endpoint**: `POST /api/my-account/primary-email`
- **Description**: Update primary email (with verification).
- **Request**: Body: email, verification data
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 80. Delete Primary Email
- **Endpoint**: `DELETE /api/my-account/primary-email`
- **Description**: Delete primary email.
- **Request**: Auth session
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 81. Update Primary Phone
- **Endpoint**: `POST /api/my-account/primary-phone`
- **Description**: Update primary phone.
- **Request**: Body: phone, verification data
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 82. Delete Primary Phone
- **Endpoint**: `DELETE /api/my-account/primary-phone`
- **Description**: Delete primary phone.
- **Request**: Auth session
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 83. Add User Identity
- **Endpoint**: `POST /api/my-account/identities`
- **Description**: Add a user identity (link social account).
- **Request**: Body: connector auth data
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`, `packages/core/src/libraries/social.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 84. Delete Identity
- **Endpoint**: `DELETE /api/my-account/identities/{target}`
- **Description**: Delete a user identity.
- **Request**: Path: `target`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 85. Get MFA Verifications
- **Endpoint**: `GET /api/my-account/mfa-verifications`
- **Description**: Get MFA verifications for current user.
- **Request**: Auth session
- **Response**: Array of MFA verifications
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 86. Add MFA Verification
- **Endpoint**: `POST /api/my-account/mfa-verifications`
- **Description**: Add an MFA verification.
- **Request**: Body: MFA data
- **Response**: Created MFA verification
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 87. Create or Replace TOTP MFA Verification
- **Endpoint**: `PUT /api/my-account/mfa-verifications/totp`
- **Description**: Create or replace the authenticator app.
- **Request**: Body: TOTP secret, verification code
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 88. Generate TOTP Secret
- **Endpoint**: `POST /api/my-account/mfa-verifications/totp-secret/generate`
- **Description**: Generate a TOTP secret.
- **Request**: Auth session
- **Response**: TOTP secret and QR code URL
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 89. Generate Backup Codes
- **Endpoint**: `POST /api/my-account/mfa-verifications/backup-codes/generate`
- **Description**: Generate backup codes.
- **Request**: Auth session
- **Response**: Backup codes array
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 90. Get Backup Codes
- **Endpoint**: `GET /api/my-account/mfa-verifications/backup-codes`
- **Description**: Get backup codes.
- **Request**: Auth session
- **Response**: Backup codes (masked)
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 91. Update MFA Verification Name
- **Endpoint**: `PATCH /api/my-account/mfa-verifications/{verificationId}/name`
- **Description**: Update an MFA verification name.
- **Request**: Path: `verificationId`, Body: `name`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 92. Delete MFA Verification
- **Endpoint**: `DELETE /api/my-account/mfa-verifications/{verificationId}`
- **Description**: Delete an MFA verification.
- **Request**: Path: `verificationId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 93. Get Sessions
- **Endpoint**: `GET /api/my-account/sessions`
- **Description**: Get all active sessions for current user.
- **Request**: Auth session
- **Response**: Array of sessions
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/libraries/session/grant.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: medium

### 94. Delete Session
- **Endpoint**: `DELETE /api/my-account/sessions/{sessionId}`
- **Description**: Revoke a session by ID.
- **Request**: Path: `sessionId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/oidc-model-instance.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: medium

### 95. Get Grants
- **Endpoint**: `GET /api/my-account/grants`
- **Description**: Get all active grants for current user.
- **Request**: Auth session
- **Response**: Array of grants
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/libraries/session/grant.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: medium

### 96. Delete Grant
- **Endpoint**: `DELETE /api/my-account/grants/{grantId}`
- **Description**: Revoke a grant by ID.
- **Request**: Path: `grantId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes-me/user.ts`
  - service: `packages/core/src/queries/oidc-model-instance.ts`
  - schema: `packages/schemas/tables/oidc_model_instances.sql`
- **Complexity**: medium

---

## DOMAIN: Experience / Authentication Flow (36 features)

### 97. Initialize Interaction
- **Endpoint**: `PUT /api/experience`
- **Description**: Initialize a new authentication interaction.
- **Request**: Body: interaction event (SignIn, Register, ForgotPassword)
- **Response**: Interaction session data
- **Files**:
  - controller: `packages/core/src/routes/experience/index.ts`
  - service: `packages/core/src/routes/interaction/verifications/index.ts`
  - schema: `packages/schemas/src/types/interactions.ts`
- **Complexity**: complex

### 98. Update Interaction Event
- **Endpoint**: `PUT /api/experience/interaction-event`
- **Description**: Update interaction event type.
- **Request**: Body: new event type
- **Response**: Updated interaction data
- **Files**:
  - controller: `packages/core/src/routes/experience/index.ts`
  - service: `packages/core/src/routes/interaction/utils/interaction.ts`
  - schema: `packages/schemas/src/types/interactions.ts`
- **Complexity**: complex

### 99. Identify User
- **Endpoint**: `POST /api/experience/identification`
- **Description**: Identify user for the current interaction.
- **Request**: Body: identifier payload (email, phone, social, etc.)
- **Response**: Updated interaction data
- **Files**:
  - controller: `packages/core/src/routes/experience/index.ts`
  - service: `packages/core/src/routes/interaction/verifications/identifier-payload-verification.ts`
  - schema: `packages/schemas/src/types/interactions.ts`
- **Complexity**: complex

### 100. Submit Interaction
- **Endpoint**: `POST /api/experience/submit`
- **Description**: Submit and complete the authentication interaction.
- **Request**: Body: profile data (for registration)
- **Response**: OIDC redirect / tokens
- **Files**:
  - controller: `packages/core/src/routes/experience/actions/submit-interaction.ts`
  - service: `packages/core/src/libraries/session/index.ts`
  - schema: `packages/schemas/src/types/interactions.ts`
- **Complexity**: complex

### 101. Get Interaction
- **Endpoint**: `GET /api/experience/interaction`
- **Description**: Get public interaction data.
- **Request**: Session cookie
- **Response**: Interaction object
- **Files**:
  - controller: `packages/core/src/routes/experience/index.ts`
  - service: `packages/core/src/routes/interaction/utils/interaction.ts`
  - schema: `packages/schemas/src/types/interactions.ts`
- **Complexity**: medium

### 102. Create Password Verification
- **Endpoint**: `POST /api/experience/verification/password`
- **Description**: Create password verification record.
- **Request**: Body: `password`
- **Response**: Verification record ID
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/password.ts`
  - service: `packages/core/src/libraries/verification.ts`
  - schema: `packages/schemas/src/types/verification-records/password-verification.ts`
- **Complexity**: medium

### 103. Create and Send Verification Code
- **Endpoint**: `POST /api/experience/verification/verification-code`
- **Description**: Create and send verification code (email/SMS).
- **Request**: Body: `email` or `phone`, captcha data
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/verification-code.ts`
  - service: `packages/core/src/libraries/passcode.ts`
  - schema: `packages/schemas/tables/passcodes.sql`
- **Complexity**: complex

### 104. Verify Verification Code
- **Endpoint**: `POST /api/experience/verification/verification-code/verify`
- **Description**: Verify verification code.
- **Request**: Body: `email`/`phone`, `code`, `verificationId`
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/verification-code.ts`
  - service: `packages/core/src/libraries/passcode.ts`
  - schema: `packages/schemas/tables/passcodes.sql`
- **Complexity**: medium

### 105. Create and Send MFA Verification Code
- **Endpoint**: `POST /api/experience/verification/mfa-verification-code`
- **Description**: Create and send MFA verification code.
- **Request**: Body: `email` or `phone`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/mfa-verification-code.ts`
  - service: `packages/core/src/libraries/passcode.ts`
  - schema: `packages/schemas/tables/passcodes.sql`
- **Complexity**: complex

### 106. Verify MFA Verification Code
- **Endpoint**: `POST /api/experience/verification/mfa-verification-code/verify`
- **Description**: Verify MFA verification code.
- **Request**: Body: `code`, `verificationId`
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/mfa-verification-code.ts`
  - service: `packages/core/src/libraries/passcode.ts`
  - schema: `packages/schemas/tables/passcodes.sql`
- **Complexity**: medium

### 107. Create Social Verification
- **Endpoint**: `POST /api/experience/verification/social/{connectorId}/authorization-uri`
- **Description**: Create social verification, get authorization URI.
- **Request**: Path: `connectorId`, Body: `state`, `redirectUri`
- **Response**: Authorization URI
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/social.ts`
  - service: `packages/core/src/libraries/social.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: complex

### 108. Verify Social Verification
- **Endpoint**: `POST /api/experience/verification/social/{connectorId}/verify`
- **Description**: Verify social verification (OAuth callback).
- **Request**: Path: `connectorId`, Body: `connectorData`
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/social.ts`
  - service: `packages/core/src/libraries/social.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: complex

### 109. Create Enterprise SSO Verification
- **Endpoint**: `POST /api/experience/verification/sso/{connectorId}/authorization-uri`
- **Description**: Create enterprise SSO verification.
- **Request**: Path: `connectorId`, Body: SSO data
- **Response**: Authorization URI
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/single-sign-on.ts`
  - service: `packages/core/src/libraries/sso-connector.ts`
  - schema: `packages/schemas/tables/sso_connectors.sql`
- **Complexity**: complex

### 110. Verify Enterprise SSO Verification
- **Endpoint**: `POST /api/experience/verification/sso/{connectorId}/verify`
- **Description**: Verify enterprise SSO verification.
- **Request**: Path: `connectorId`, Body: SSO callback data
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/single-sign-on.ts`
  - service: `packages/core/src/libraries/sso-connector.ts`
  - schema: `packages/schemas/tables/sso_connectors.sql`
- **Complexity**: complex

### 111. Create TOTP Secret
- **Endpoint**: `POST /api/experience/verification/totp/secret`
- **Description**: Create TOTP secret for MFA.
- **Request**: Auth session
- **Response**: TOTP secret + QR code URL
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/totp.ts`
  - service: `packages/core/src/libraries/sign-in-experience/mfa.ts`
  - schema: `packages/schemas/src/types/verification-records/totp-verification.ts`
- **Complexity**: medium

### 112. Verify TOTP Verification
- **Endpoint**: `POST /api/experience/verification/totp/verify`
- **Description**: Verify TOTP code.
- **Request**: Body: `code`, `verificationId`
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/totp.ts`
  - service: `packages/core/src/libraries/sign-in-experience/mfa.ts`
  - schema: `packages/schemas/src/types/verification-records/totp-verification.ts`
- **Complexity**: medium

### 113. Create WebAuthn Registration Verification
- **Endpoint**: `POST /api/experience/verification/web-authn/registration`
- **Description**: Create WebAuthn (Passkey) registration.
- **Request**: Body: user info
- **Response**: WebAuthn registration options
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/web-authn.ts`
  - service: `packages/core/src/routes/interaction/utils/webauthn.ts`
  - schema: `packages/schemas/src/types/verification-records/web-authn-verification.ts`
- **Complexity**: complex

### 114. Verify WebAuthn Registration
- **Endpoint**: `POST /api/experience/verification/web-authn/registration/verify`
- **Description**: Verify WebAuthn registration.
- **Request**: Body: WebAuthn credential
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/web-authn.ts`
  - service: `packages/core/src/routes/interaction/utils/webauthn.ts`
  - schema: `packages/schemas/src/types/verification-records/web-authn-verification.ts`
- **Complexity**: complex

### 115. Create WebAuthn Authentication Verification
- **Endpoint**: `POST /api/experience/verification/web-authn/authentication`
- **Description**: Create WebAuthn authentication.
- **Request**: Body: authentication options
- **Response**: WebAuthn authentication options
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/web-authn.ts`
  - service: `packages/core/src/routes/interaction/utils/webauthn.ts`
  - schema: `packages/schemas/src/types/verification-records/web-authn-verification.ts`
- **Complexity**: complex

### 116. Verify WebAuthn Authentication
- **Endpoint**: `POST /api/experience/verification/web-authn/authentication/verify`
- **Description**: Verify WebAuthn authentication.
- **Request**: Body: credential response
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/web-authn.ts`
  - service: `packages/core/src/routes/interaction/utils/webauthn.ts`
  - schema: `packages/schemas/src/types/verification-records/web-authn-verification.ts`
- **Complexity**: complex

### 117. Create Sign-In Passkey Authentication (with identifier)
- **Endpoint**: `POST /api/experience/verification/sign-in-passkey/authentication`
- **Description**: Create passkey sign-in with identifier.
- **Request**: Body: identifier
- **Response**: WebAuthn options
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/sign-in-passkey.ts`
  - service: `packages/core/src/routes/interaction/utils/webauthn.ts`
  - schema: `packages/schemas/src/types/verification-records/web-authn-verification.ts`
- **Complexity**: complex

### 118. Verify Sign-In Passkey Authentication
- **Endpoint**: `POST /api/experience/verification/sign-in-passkey/authentication/verify`
- **Description**: Verify passkey sign-in.
- **Request**: Body: credential response
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/sign-in-passkey.ts`
  - service: `packages/core/src/routes/interaction/utils/webauthn.ts`
  - schema: `packages/schemas/src/types/verification-records/web-authn-verification.ts`
- **Complexity**: complex

### 119. Generate Backup Codes
- **Endpoint**: `POST /api/experience/verification/backup-code/generate`
- **Description**: Generate backup codes for MFA.
- **Request**: Auth session
- **Response**: Backup codes
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/backup-code.ts`
  - service: `packages/core/src/libraries/sign-in-experience/mfa.ts`
  - schema: `packages/schemas/src/types/verification-records/backup-code-verification.ts`
- **Complexity**: medium

### 120. Verify Backup Code
- **Endpoint**: `POST /api/experience/verification/backup-code/verify`
- **Description**: Verify backup code for MFA.
- **Request**: Body: `code`
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/backup-code.ts`
  - service: `packages/core/src/libraries/sign-in-experience/mfa.ts`
  - schema: `packages/schemas/src/types/verification-records/backup-code-verification.ts`
- **Complexity**: medium

### 121. Create New Password Identity Verification
- **Endpoint**: `POST /api/experience/verification/new-password-identity`
- **Description**: Create new password identity verification.
- **Request**: Body: `identifier`, `password`
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/new-password-identity.ts`
  - service: `packages/core/src/libraries/verification.ts`
  - schema: `packages/schemas/src/types/verification-records/new-password-identity-verification.ts`
- **Complexity**: medium

### 122. Verify One-Time Token
- **Endpoint**: `POST /api/experience/verification/one-time-token/verify`
- **Description**: Verify one-time token.
- **Request**: Body: `token`
- **Response**: Verification result
- **Files**:
  - controller: `packages/core/src/routes/experience/verification/one-time-token.ts`
  - service: `packages/core/src/libraries/one-time-token.ts`
  - schema: `packages/schemas/tables/one_time_tokens.sql`
- **Complexity**: medium

### 123. Add User Profile
- **Endpoint**: `POST /api/experience/profile`
- **Description**: Add user profile during registration.
- **Request**: Body: profile data
- **Response**: Updated interaction data
- **Files**:
  - controller: `packages/core/src/routes/experience/profile.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 124. Reset User Password
- **Endpoint**: `PUT /api/experience/profile/password`
- **Description**: Reset user password during flow.
- **Request**: Body: `password`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/profile.ts`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 125. Mark MFA Enabled
- **Endpoint**: `POST /api/experience/profile/mfa/mfa-enabled`
- **Description**: Mark MFA as enabled in flow.
- **Request**: Body: MFA type
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/mfa.ts`
  - service: `packages/core/src/routes/interaction/verifications/mfa-verification.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 126. Skip MFA Binding Flow
- **Endpoint**: `POST /api/experience/profile/mfa/mfa-skipped`
- **Description**: Skip MFA binding flow.
- **Request**: Auth session
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/mfa.ts`
  - service: `packages/core/src/routes/interaction/verifications/mfa-verification.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 127. Skip MFA Suggestion
- **Endpoint**: `POST /api/experience/profile/mfa/mfa-suggestion-skipped`
- **Description**: Skip additional MFA suggestion.
- **Request**: Auth session
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/mfa.ts`
  - service: `packages/core/src/libraries/sign-in-experience/mfa.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: simple

### 128. Skip Passkey Binding
- **Endpoint**: `POST /api/experience/profile/mfa/passkey-skipped`
- **Description**: Skip passkey binding.
- **Request**: Auth session
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/mfa.ts`
  - service: `packages/core/src/libraries/sign-in-experience/mfa.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: simple

### 129. Bind Passkey
- **Endpoint**: `POST /api/experience/profile/mfa/passkey`
- **Description**: Bind passkey for sign-in.
- **Request**: Body: passkey data
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/mfa.ts`
  - service: `packages/core/src/routes/interaction/utils/webauthn.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: complex

### 130. Bind MFA Verification
- **Endpoint**: `POST /api/experience/profile/mfa`
- **Description**: Bind MFA verification by verificationId.
- **Request**: Body: verification data
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/experience/mfa.ts`
  - service: `packages/core/src/routes/interaction/verifications/mfa-verification.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: medium

### 131. Get Enabled SSO Connectors
- **Endpoint**: `GET /api/experience/sso-connectors`
- **Description**: Get enabled SSO connectors by email domain.
- **Request**: Query: `email`
- **Response**: Array of SSO connectors
- **Files**:
  - controller: `packages/core/src/routes/experience/single-sign-on.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connectors.sql`
- **Complexity**: medium

### 132. Create Sign-In Passkey Authentication (Preflight)
- **Endpoint**: `POST /api/experience/preflight/sign-in-passkey/authentication`
- **Description**: Preflight check for passkey sign-in.
- **Request**: Body: identifier
- **Response**: WebAuthn options
- **Files**:
  - controller: `packages/core/src/routes/experience/preflight.ts`
  - service: `packages/core/src/routes/interaction/utils/webauthn.ts`
  - schema: `packages/schemas/src/types/verification-records/web-authn-verification.ts`
- **Complexity**: complex

---

## DOMAIN: Organizations (36 features)

### 133. Create Organization
- **Endpoint**: `POST /api/organizations`
- **Description**: Create an organization.
- **Request**: Body: `name`, `description`, `customData`, `isMultiTenancy`
- **Response**: Created organization
- **Files**:
  - controller: `packages/core/src/routes/organization/index.ts`
  - service: `packages/core/src/queries/organization/index.ts`
  - schema: `packages/schemas/tables/organizations.sql`
- **Complexity**: simple

### 134. List Organizations
- **Endpoint**: `GET /api/organizations`
- **Description**: Get organizations with pagination.
- **Request**: Query: `page`, `page_size`, `search_params`, `roleIds`
- **Response**: Array of organizations
- **Files**:
  - controller: `packages/core/src/routes/organization/index.ts`
  - service: `packages/core/src/queries/organization/index.ts`
  - schema: `packages/schemas/tables/organizations.sql`
- **Complexity**: medium

### 135. Get Organization
- **Endpoint**: `GET /api/organizations/{id}`
- **Description**: Get organization by ID.
- **Request**: Path: `id`
- **Response**: Organization object
- **Files**:
  - controller: `packages/core/src/routes/organization/index.ts`
  - service: `packages/core/src/queries/organization/index.ts`
  - schema: `packages/schemas/tables/organizations.sql`
- **Complexity**: simple

### 136. Update Organization
- **Endpoint**: `PATCH /api/organizations/{id}`
- **Description**: Update organization.
- **Request**: Path: `id`, Body: partial org fields
- **Response**: Updated organization
- **Files**:
  - controller: `packages/core/src/routes/organization/index.ts`
  - service: `packages/core/src/queries/organization/index.ts`
  - schema: `packages/schemas/tables/organizations.sql`
- **Complexity**: simple

### 137. Delete Organization
- **Endpoint**: `DELETE /api/organizations/{id}`
- **Description**: Delete organization.
- **Request**: Path: `id`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/organization/index.ts`
  - service: `packages/core/src/queries/organization/index.ts`
  - schema: `packages/schemas/tables/organizations.sql`
- **Complexity**: simple

### 138. List Organization Users
- **Endpoint**: `GET /api/organizations/{id}/users`
- **Description**: Get organization user members.
- **Request**: Path: `id`, Query: pagination
- **Response**: Array of users with roles
- **Files**:
  - controller: `packages/core/src/routes/organization/user/index.ts`
  - service: `packages/core/src/queries/organization/user-relations.ts`
  - schema: `packages/schemas/tables/organization_user_relations.sql`
- **Complexity**: medium

### 139. Add Organization Users
- **Endpoint**: `POST /api/organizations/{id}/users`
- **Description**: Add user members to organization.
- **Request**: Path: `id`, Body: `userIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/organization/user/index.ts`
  - service: `packages/core/src/queries/organization/user-relations.ts`
  - schema: `packages/schemas/tables/organization_user_relations.sql`
- **Complexity**: simple

### 140. Replace Organization Users
- **Endpoint**: `PUT /api/organizations/{id}/users`
- **Description**: Replace all organization user members.
- **Request**: Path: `id`, Body: `userIds[]`
- **Response**: 200 OK
- **Files**:
  - controller: `packages/core/src/routes/organization/user/index.ts`
  - service: `packages/core/src/queries/organization/user-relations.ts`
  - schema: `packages/schemas/tables/organization_user_relations.sql`
- **Complexity**: simple

### 141. Delete Organization User
- **Endpoint**: `DELETE /api/organizations/{id}/users/{userId}`
- **Description**: Remove user member from organization.
- **Request**: Path: `id`, `userId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/organization/user/index.ts`
  - service: `packages/core/src/queries/organization/user-relations.ts`
  - schema: `packages/schemas/tables/organization_user_relations.sql`
- **Complexity**: simple

### 142. Assign Organization Roles to Users
- **Endpoint**: `POST /api/organizations/{id}/users/roles`
- **Description**: Assign roles to multiple organization users.
- **Request**: Path: `id`, Body: `userIds[]`, `roleIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/organization/user/role-relations.ts`
  - service: `packages/core/src/queries/organization/user-role-relations.ts`
  - schema: `packages/schemas/tables/organization_roles.sql`
- **Complexity**: medium

### 143. List Organization User Roles
- **Endpoint**: `GET /api/organizations/{id}/users/{userId}/roles`
- **Description**: Get roles for a user in an organization.
- **Request**: Path: `id`, `userId`
- **Response**: Array of roles
- **Files**:
  - controller: `packages/core/src/routes/organization/user/role-relations.ts`
  - service: `packages/core/src/queries/organization/user-role-relations.ts`
  - schema: `packages/schemas/tables/organization_roles.sql`
- **Complexity**: simple

### 144. Assign Organization Roles to User
- **Endpoint**: `POST /api/organizations/{id}/users/{userId}/roles`
- **Description**: Assign roles to a user in an organization.
- **Request**: Path: `id`, `userId`, Body: `roleIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/organization/user/role-relations.ts`
  - service: `packages/core/src/queries/organization/user-role-relations.ts`
  - schema: `packages/schemas/tables/organization_roles.sql`
- **Complexity**: simple

### 145. Replace Organization User Roles
- **Endpoint**: `PUT /api/organizations/{id}/users/{userId}/roles`
- **Description**: Replace roles for a user in an organization.
- **Request**: Path: `id`, `userId`, Body: `roleIds[]`
- **Response**: 200 OK
- **Files**:
  - controller: `packages/core/src/routes/organization/user/role-relations.ts`
  - service: `packages/core/src/queries/organization/user-role-relations.ts`
  - schema: `packages/schemas/tables/organization_roles.sql`
- **Complexity**: simple

### 146. Delete Organization User Role
- **Endpoint**: `DELETE /api/organizations/{id}/users/{userId}/roles/{organizationRoleId}`
- **Description**: Remove a role from a user in an organization.
- **Request**: Path: `id`, `userId`, `organizationRoleId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/organization/user/role-relations.ts`
  - service: `packages/core/src/queries/organization/user-role-relations.ts`
  - schema: `packages/schemas/tables/organization_roles.sql`
- **Complexity**: simple

### 147. List Organization User Scopes
- **Endpoint**: `GET /api/organizations/{id}/users/{userId}/scopes`
- **Description**: Get scopes for a user in an organization.
- **Request**: Path: `id`, `userId`
- **Response**: Array of scopes
- **Files**:
  - controller: `packages/core/src/routes/organization/user/index.ts`
  - service: `packages/core/src/libraries/scope.ts`
  - schema: `packages/schemas/tables/scopes.sql`
- **Complexity**: medium

### 148. Add Organization Applications
- **Endpoint**: `POST /api/organizations/{id}/applications`
- **Description**: Add applications to organization.
- **Request**: Path: `id`, Body: `applicationIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/organization/application/index.ts`
  - service: `packages/core/src/queries/organization/application-relations.ts`
  - schema: `packages/schemas/tables/organization_application_relations.sql`
- **Complexity**: simple

### 149. Replace Organization Applications
- **Endpoint**: `PUT /api/organizations/{id}/applications`
- **Description**: Replace organization applications.
- **Request**: Path: `id`, Body: `applicationIds[]`
- **Response**: 200 OK
- **Files**:
  - controller: `packages/core/src/routes/organization/application/index.ts`
  - service: `packages/core/src/queries/organization/application-relations.ts`
  - schema: `packages/schemas/tables/organization_application_relations.sql`
- **Complexity**: simple

### 150. List Organization Applications
- **Endpoint**: `GET /api/organizations/{id}/applications`
- **Description**: Get organization applications.
- **Request**: Path: `id`
- **Response**: Array of applications
- **Files**:
  - controller: `packages/core/src/routes/organization/application/index.ts`
  - service: `packages/core/src/queries/organization/application-relations.ts`
  - schema: `packages/schemas/tables/organization_application_relations.sql`
- **Complexity**: simple

### 151. Delete Organization Application
- **Endpoint**: `DELETE /api/organizations/{id}/applications/{applicationId}`
- **Description**: Remove organization application.
- **Request**: Path: `id`, `applicationId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/organization/application/index.ts`
  - service: `packages/core/src/queries/organization/application-relations.ts`
  - schema: `packages/schemas/tables/organization_application_relations.sql`
- **Complexity**: simple

### 152. Assign Organization Roles to Applications
- **Endpoint**: `POST /api/organizations/{id}/applications/roles`
- **Description**: Assign roles to applications in an organization.
- **Request**: Path: `id`, Body: `applicationIds[]`, `roleIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/organization/application/role-relations.ts`
  - service: `packages/core/src/queries/organization/application-role-relations.ts`
  - schema: `packages/schemas/tables/organization_role_application_relations.sql`
- **Complexity**: medium

### 153. List Organization Application Roles
- **Endpoint**: `GET /api/organizations/{id}/applications/{applicationId}/roles`
- **Description**: Get organization application roles.
- **Request**: Path: `id`, `applicationId`
- **Response**: Array of roles
- **Files**:
  - controller: `packages/core/src/routes/organization/application/role-relations.ts`
  - service: `packages/core/src/queries/organization/application-role-relations.ts`
  - schema: `packages/schemas/tables/organization_role_application_relations.sql`
- **Complexity**: simple

### 154. Assign Organization Application Role
- **Endpoint**: `POST /api/organizations/{id}/applications/{applicationId}/roles`
- **Description**: Add organization application role.
- **Request**: Path: `id`, `applicationId`, Body: `roleIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/organization/application/role-relations.ts`
  - service: `packages/core/src/queries/organization/application-role-relations.ts`
  - schema: `packages/schemas/tables/organization_role_application_relations.sql`
- **Complexity**: simple

### 155. Replace Organization Application Roles
- **Endpoint**: `PUT /api/organizations/{id}/applications/{applicationId}/roles`
- **Description**: Replace organization application roles.
- **Request**: Path: `id`, `applicationId`, Body: `roleIds[]`
- **Response**: 200 OK
- **Files**:
  - controller: `packages/core/src/routes/organization/application/role-relations.ts`
  - service: `packages/core/src/queries/organization/application-role-relations.ts`
  - schema: `packages/schemas/tables/organization_role_application_relations.sql`
- **Complexity**: simple

### 156. Delete Organization Application Role
- **Endpoint**: `DELETE /api/organizations/{id}/applications/{applicationId}/roles/{organizationRoleId}`
- **Description**: Remove organization application role.
- **Request**: Path: `id`, `applicationId`, `organizationRoleId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/organization/application/role-relations.ts`
  - service: `packages/core/src/queries/organization/application-role-relations.ts`
  - schema: `packages/schemas/tables/organization_role_application_relations.sql`
- **Complexity**: simple

### 157-168. Organization JIT (Just-In-Time) Features (12 features)
- **Endpoints**: `GET/POST/PUT/DELETE /api/organizations/{id}/jit/email-domains`, `GET/POST/PUT/DELETE /api/organizations/{id}/jit/roles`, `GET/POST/PUT/DELETE /api/organizations/{id}/jit/sso-connectors`
- **Description**: JIT provisioning for email domains, roles, and SSO connectors.
- **Files**:
  - controller: `packages/core/src/routes/organization/jit/email-domains.ts`, `packages/core/src/routes/organization/jit/index.ts`
  - service: `packages/core/src/queries/organization/email-domains.ts`, `packages/core/src/queries/organization/sso-connectors.ts`
  - schema: `packages/schemas/tables/organization_jit_email_domains.sql`, `organization_jit_roles.sql`, `organization_jit_sso_connectors.sql`
- **Complexity**: medium

---

## DOMAIN: Roles & Permissions (14 features)

### 169. List Roles
- **Endpoint**: `GET /api/roles`
- **Description**: Get roles with pagination and search.
- **Request**: Query: `page`, `page_size`, `search_params`
- **Response**: Array of roles
- **Files**:
  - controller: `packages/core/src/routes/role.ts`
  - service: `packages/core/src/queries/roles.ts`
  - schema: `packages/schemas/tables/roles.sql`
- **Complexity**: medium

### 170. Create Role
- **Endpoint**: `POST /api/roles`
- **Description**: Create a role (User or M2M type).
- **Request**: Body: `name`, `description`, `type`, `scopeIds`
- **Response**: Created role
- **Files**:
  - controller: `packages/core/src/routes/role.ts`
  - service: `packages/core/src/queries/roles.ts`
  - schema: `packages/schemas/tables/roles.sql`
- **Complexity**: medium

### 171. Get Role
- **Endpoint**: `GET /api/roles/{id}`
- **Description**: Get role by ID.
- **Request**: Path: `id`
- **Response**: Role object
- **Files**:
  - controller: `packages/core/src/routes/role.ts`
  - service: `packages/core/src/queries/roles.ts`
  - schema: `packages/schemas/tables/roles.sql`
- **Complexity**: simple

### 172. Update Role
- **Endpoint**: `PATCH /api/roles/{id}`
- **Description**: Update role.
- **Request**: Path: `id`, Body: partial role fields
- **Response**: Updated role
- **Files**:
  - controller: `packages/core/src/routes/role.ts`
  - service: `packages/core/src/queries/roles.ts`
  - schema: `packages/schemas/tables/roles.sql`
- **Complexity**: simple

### 173. Delete Role
- **Endpoint**: `DELETE /api/roles/{id}`
- **Description**: Delete role.
- **Request**: Path: `id`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/role.ts`
  - service: `packages/core/src/queries/roles.ts`
  - schema: `packages/schemas/tables/roles.sql`
- **Complexity**: simple

### 174. List Role Users
- **Endpoint**: `GET /api/roles/{id}/users`
- **Description**: Get users with this role.
- **Request**: Path: `id`
- **Response**: Array of users
- **Files**:
  - controller: `packages/core/src/routes/role.user.ts`
  - service: `packages/core/src/queries/users-roles.ts`
  - schema: `packages/schemas/tables/users_roles.sql`
- **Complexity**: simple

### 175. Assign Role to Users
- **Endpoint**: `POST /api/roles/{id}/users`
- **Description**: Assign role to users.
- **Request**: Path: `id`, Body: `userIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/role.user.ts`
  - service: `packages/core/src/queries/users-roles.ts`
  - schema: `packages/schemas/tables/users_roles.sql`
- **Complexity**: simple

### 176. Remove Role from User
- **Endpoint**: `DELETE /api/roles/{id}/users/{userId}`
- **Description**: Remove role from user.
- **Request**: Path: `id`, `userId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/role.user.ts`
  - service: `packages/core/src/queries/users-roles.ts`
  - schema: `packages/schemas/tables/users_roles.sql`
- **Complexity**: simple

### 177. List Role Applications
- **Endpoint**: `GET /api/roles/{id}/applications`
- **Description**: Get applications with this role.
- **Request**: Path: `id`
- **Response**: Array of applications
- **Files**:
  - controller: `packages/core/src/routes/role.application.ts`
  - service: `packages/core/src/queries/applications-roles.ts`
  - schema: `packages/schemas/tables/applications_roles.sql`
- **Complexity**: simple

### 178. Assign Role to Applications
- **Endpoint**: `POST /api/roles/{id}/applications`
- **Description**: Assign role to applications.
- **Request**: Path: `id`, Body: `applicationIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/role.application.ts`
  - service: `packages/core/src/queries/applications-roles.ts`
  - schema: `packages/schemas/tables/applications_roles.sql`
- **Complexity**: simple

### 179. Remove Role from Application
- **Endpoint**: `DELETE /api/roles/{id}/applications/{applicationId}`
- **Description**: Remove role from application.
- **Request**: Path: `id`, `applicationId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/role.application.ts`
  - service: `packages/core/src/queries/applications-roles.ts`
  - schema: `packages/schemas/tables/applications_roles.sql`
- **Complexity**: simple

### 180. List Role Scopes
- **Endpoint**: `GET /api/roles/{id}/scopes`
- **Description**: Get role scopes.
- **Request**: Path: `id`
- **Response**: Array of scopes
- **Files**:
  - controller: `packages/core/src/routes/role.scope.ts`
  - service: `packages/core/src/queries/roles-scopes.ts`
  - schema: `packages/schemas/tables/roles_scopes.sql`
- **Complexity**: simple

### 181. Link Scopes to Role
- **Endpoint**: `POST /api/roles/{id}/scopes`
- **Description**: Link scopes to role.
- **Request**: Path: `id`, Body: `scopeIds[]`
- **Response**: 201 Created
- **Files**:
  - controller: `packages/core/src/routes/role.scope.ts`
  - service: `packages/core/src/queries/roles-scopes.ts`
  - schema: `packages/schemas/tables/roles_scopes.sql`
- **Complexity**: simple

### 182. Unlink Scope from Role
- **Endpoint**: `DELETE /api/roles/{id}/scopes/{scopeId}`
- **Description**: Unlink scope from role.
- **Request**: Path: `id`, `scopeId`
- **Response**: 204 No Content
- **Files**:
  - controller: `packages/core/src/routes/role.scope.ts`
  - service: `packages/core/src/queries/roles-scopes.ts`
  - schema: `packages/schemas/tables/roles_scopes.sql`
- **Complexity**: simple

---

## DOMAIN: Organization Roles (13 features)

### 183-195. Organization Roles CRUD + Scope Management
- **Endpoints**: Full CRUD for organization roles + scope/resource-scope management
- **Files**:
  - controller: `packages/core/src/routes/organization-role/index.ts`
  - service: `packages/core/src/queries/organization/index.ts`
  - schema: `packages/schemas/tables/organization_roles.sql`, `organization_role_scope_relations.sql`, `organization_role_resource_scope_relations.sql`
- **Complexity**: medium

Key features:
- 183. List Organization Roles
- 184. Create Organization Role
- 185. Get Organization Role
- 186. Update Organization Role
- 187. Delete Organization Role
- 188. List Organization Role Scopes
- 189. Assign Scopes to Organization Role
- 190. Replace Scopes for Organization Role
- 191. Remove Scope from Organization Role
- 192. List Organization Role Resource Scopes
- 193. Assign Resource Scopes to Organization Role
- 194. Replace Resource Scopes for Organization Role
- 195. Remove Resource Scope from Organization Role

---

## DOMAIN: Organization Scopes (5 features)

### 196-200. Organization Scopes CRUD
- **Endpoints**: `GET/POST /api/organization-scopes`, `GET/PATCH/DELETE /api/organization-scopes/{id}`
- **Files**:
  - controller: `packages/core/src/routes/organization-scope/index.ts`
  - service: `packages/core/src/queries/organization/index.ts`
  - schema: `packages/schemas/tables/organization_scopes.sql`
- **Complexity**: simple

---

## DOMAIN: API Resources (10 features)

### 201. List API Resources
- **Endpoint**: `GET /api/resources`
- **Description**: Get API resources.
- **Files**:
  - controller: `packages/core/src/routes/resource.ts`
  - service: `packages/core/src/queries/resource.ts`
  - schema: `packages/schemas/tables/resources.sql`
- **Complexity**: medium

### 202. Create API Resource
- **Endpoint**: `POST /api/resources`
- **Description**: Create an API resource.
- **Files**:
  - controller: `packages/core/src/routes/resource.ts`
  - service: `packages/core/src/queries/resource.ts`
  - schema: `packages/schemas/tables/resources.sql`
- **Complexity**: medium

### 203. Get API Resource
- **Endpoint**: `GET /api/resources/{id}`
- **Description**: Get API resource.
- **Files**:
  - controller: `packages/core/src/routes/resource.ts`
  - service: `packages/core/src/queries/resource.ts`
  - schema: `packages/schemas/tables/resources.sql`
- **Complexity**: simple

### 204. Update API Resource
- **Endpoint**: `PATCH /api/resources/{id}`
- **Description**: Update API resource.
- **Files**:
  - controller: `packages/core/src/routes/resource.ts`
  - service: `packages/core/src/queries/resource.ts`
  - schema: `packages/schemas/tables/resources.sql`
- **Complexity**: simple

### 205. Delete API Resource
- **Endpoint**: `DELETE /api/resources/{id}`
- **Description**: Delete API resource.
- **Files**:
  - controller: `packages/core/src/routes/resource.ts`
  - service: `packages/core/src/queries/resource.ts`
  - schema: `packages/schemas/tables/resources.sql`
- **Complexity**: simple

### 206. Set API Resource as Default
- **Endpoint**: `PATCH /api/resources/{id}/is-default`
- **Description**: Set API resource as default.
- **Files**:
  - controller: `packages/core/src/routes/resource.ts`
  - service: `packages/core/src/queries/resource.ts`
  - schema: `packages/schemas/tables/resources.sql`
- **Complexity**: medium

### 207. List Resource Scopes
- **Endpoint**: `GET /api/resources/{resourceId}/scopes`
- **Description**: Get API resource scopes.
- **Files**:
  - controller: `packages/core/src/routes/resource.scope.ts`
  - service: `packages/core/src/queries/scope.ts`
  - schema: `packages/schemas/tables/scopes.sql`
- **Complexity**: simple

### 208. Create Resource Scope
- **Endpoint**: `POST /api/resources/{resourceId}/scopes`
- **Description**: Create API resource scope.
- **Files**:
  - controller: `packages/core/src/routes/resource.scope.ts`
  - service: `packages/core/src/queries/scope.ts`
  - schema: `packages/schemas/tables/scopes.sql`
- **Complexity**: simple

### 209. Update Resource Scope
- **Endpoint**: `PATCH /api/resources/{resourceId}/scopes/{scopeId}`
- **Description**: Update API resource scope.
- **Files**:
  - controller: `packages/core/src/routes/resource.scope.ts`
  - service: `packages/core/src/queries/scope.ts`
  - schema: `packages/schemas/tables/scopes.sql`
- **Complexity**: simple

### 210. Delete Resource Scope
- **Endpoint**: `DELETE /api/resources/{resourceId}/scopes/{scopeId}`
- **Description**: Delete API resource scope.
- **Files**:
  - controller: `packages/core/src/routes/resource.scope.ts`
  - service: `packages/core/src/queries/scope.ts`
  - schema: `packages/schemas/tables/scopes.sql`
- **Complexity**: simple

---

## DOMAIN: Connectors (9 features)

### 211. Create Connector
- **Endpoint**: `POST /api/connectors`
- **Description**: Create a connector instance.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/queries/connector.ts`, `packages/core/src/libraries/connector.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: medium

### 212. List Connectors
- **Endpoint**: `GET /api/connectors`
- **Description**: Get connector instances.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/queries/connector.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: simple

### 213. Get Connector
- **Endpoint**: `GET /api/connectors/{id}`
- **Description**: Get connector by ID.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/queries/connector.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: simple

### 214. Update Connector
- **Endpoint**: `PATCH /api/connectors/{id}`
- **Description**: Update connector config.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/queries/connector.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: medium

### 215. Delete Connector
- **Endpoint**: `DELETE /api/connectors/{id}`
- **Description**: Delete connector.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/queries/connector.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: simple

### 216. Test Connector
- **Endpoint**: `POST /api/connectors/{factoryId}/test`
- **Description**: Test passwordless connector.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/libraries/connector.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: complex

### 217. Get Connector Authorization URI
- **Endpoint**: `POST /api/connectors/{connectorId}/authorization-uri`
- **Description**: Get connector's authorization URI.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/libraries/connector.ts`
  - schema: `packages/schemas/tables/connectors.sql`
- **Complexity**: complex

### 218. List Connector Factories
- **Endpoint**: `GET /api/connector-factories`
- **Description**: Get connector factories.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/queries/connector.ts`
  - schema: `packages/schemas/src/types/connector.ts`
- **Complexity**: simple

### 219. Get Connector Factory
- **Endpoint**: `GET /api/connector-factories/{id}`
- **Description**: Get connector factory by ID.
- **Files**:
  - controller: `packages/core/src/routes/connector/index.ts`
  - service: `packages/core/src/queries/connector.ts`
  - schema: `packages/schemas/src/types/connector.ts`
- **Complexity**: simple

---

## DOMAIN: Sign-In Experience (6 features)

### 220. Get Sign-In Experience
- **Endpoint**: `GET /api/sign-in-exp`
- **Description**: Get default sign-in experience settings.
- **Files**:
  - controller: `packages/core/src/routes/sign-in-experience/index.ts`
  - service: `packages/core/src/queries/sign-in-experience.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: medium

### 221. Update Sign-In Experience
- **Endpoint**: `PATCH /api/sign-in-exp`
- **Description**: Update default sign-in experience settings.
- **Files**:
  - controller: `packages/core/src/routes/sign-in-experience/index.ts`
  - service: `packages/core/src/queries/sign-in-experience.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: medium

### 222. Check Password Policy
- **Endpoint**: `POST /api/sign-in-exp/default/check-password`
- **Description**: Check if password meets policy.
- **Files**:
  - controller: `packages/core/src/routes/sign-in-experience/index.ts`
  - service: `packages/core/src/libraries/sign-in-experience/index.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: medium

### 223. Upload Custom UI Assets
- **Endpoint**: `POST /api/sign-in-exp/default/custom-ui-assets`
- **Description**: Upload custom UI assets.
- **Files**:
  - controller: `packages/core/src/routes/sign-in-experience/custom-ui-assets/index.ts`
  - service: `packages/core/src/libraries/sign-in-experience/index.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: complex

---

## DOMAIN: SSO Connectors (9 features)

### 224. Create SSO Connector
- **Endpoint**: `POST /api/sso-connectors`
- **Description**: Create SSO connector.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/index.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connectors.sql`
- **Complexity**: medium

### 225. List SSO Connectors
- **Endpoint**: `GET /api/sso-connectors`
- **Description**: List SSO connectors.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/index.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connectors.sql`
- **Complexity**: simple

### 226. Get SSO Connector
- **Endpoint**: `GET /api/sso-connectors/{id}`
- **Description**: Get SSO connector.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/index.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connectors.sql`
- **Complexity**: simple

### 227. Delete SSO Connector
- **Endpoint**: `DELETE /api/sso-connectors/{id}`
- **Description**: Delete SSO connector.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/index.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connectors.sql`
- **Complexity**: simple

### 228. Update SSO Connector
- **Endpoint**: `PATCH /api/sso-connectors/{id}`
- **Description**: Update SSO connector.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/index.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connectors.sql`
- **Complexity**: medium

### 229. Set IdP Initiated Auth Config
- **Endpoint**: `PUT /api/sso-connectors/{id}/idp-initiated-auth-config`
- **Description**: Set IdP initiated auth config.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/idp-initiated-auth-config.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connector_idp_initiated_auth_configs.sql`
- **Complexity**: medium

### 230. Get IdP Initiated Auth Config
- **Endpoint**: `GET /api/sso-connectors/{id}/idp-initiated-auth-config`
- **Description**: Get IdP initiated auth config.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/idp-initiated-auth-config.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connector_idp_initiated_auth_configs.sql`
- **Complexity**: simple

### 231. Delete IdP Initiated Auth Config
- **Endpoint**: `DELETE /api/sso-connectors/{id}/idp-initiated-auth-config`
- **Description**: Delete IdP initiated auth config.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/idp-initiated-auth-config.ts`
  - service: `packages/core/src/queries/sso-connectors.ts`
  - schema: `packages/schemas/tables/sso_connector_idp_initiated_auth_configs.sql`
- **Complexity**: simple

### 232. List SSO Connector Providers
- **Endpoint**: `GET /api/sso-connector-providers`
- **Description**: List supported SSO connector providers.
- **Files**:
  - controller: `packages/core/src/routes/sso-connector/index.ts`
  - service: `packages/core/src/libraries/sso-connector.ts`
  - schema: `packages/schemas/src/types/sso-connector.ts`
- **Complexity**: simple

---

## DOMAIN: SAML Applications (12 features)

### 233. Create SAML Application
- **Endpoint**: `POST /api/saml-applications`
- **Description**: Create SAML application.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/libraries/saml-application/saml-applications.ts`
  - schema: `packages/schemas/tables/saml_application_configs.sql`
- **Complexity**: medium

### 234. Get SAML Application
- **Endpoint**: `GET /api/saml-applications/{id}`
- **Description**: Get SAML application.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/queries/saml-application/configs.ts`
  - schema: `packages/schemas/tables/saml_application_configs.sql`
- **Complexity**: simple

### 235. Update SAML Application
- **Endpoint**: `PATCH /api/saml-applications/{id}`
- **Description**: Update SAML application.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/queries/saml-application/configs.ts`
  - schema: `packages/schemas/tables/saml_application_configs.sql`
- **Complexity**: medium

### 236. Delete SAML Application
- **Endpoint**: `DELETE /api/saml-applications/{id}`
- **Description**: Delete SAML application.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/queries/saml-application/configs.ts`
  - schema: `packages/schemas/tables/saml_application_configs.sql`
- **Complexity**: simple

### 237. Create SAML Application Secret
- **Endpoint**: `POST /api/saml-applications/{id}/secrets`
- **Description**: Create SAML application secret.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/queries/saml-application/secrets.ts`
  - schema: `packages/schemas/tables/saml_application_secrets.sql`
- **Complexity**: medium

### 238. List SAML Application Secrets
- **Endpoint**: `GET /api/saml-applications/{id}/secrets`
- **Description**: List SAML application secrets.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/queries/saml-application/secrets.ts`
  - schema: `packages/schemas/tables/saml_application_secrets.sql`
- **Complexity**: simple

### 239. Delete SAML Application Secret
- **Endpoint**: `DELETE /api/saml-applications/{id}/secrets/{secretId}`
- **Description**: Delete SAML application secret.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/queries/saml-application/secrets.ts`
  - schema: `packages/schemas/tables/saml_application_secrets.sql`
- **Complexity**: simple

### 240. Update SAML Application Secret
- **Endpoint**: `PATCH /api/saml-applications/{id}/secrets/{secretId}`
- **Description**: Update SAML application secret.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/queries/saml-application/secrets.ts`
  - schema: `packages/schemas/tables/saml_application_secrets.sql`
- **Complexity**: simple

### 241. Get SAML Application Metadata
- **Endpoint**: `GET /api/saml-applications/{id}/metadata`
- **Description**: Get SAML application metadata.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/libraries/saml-application/saml-applications.ts`
  - schema: `packages/schemas/tables/saml_application_configs.sql`
- **Complexity**: complex

### 242. SAML Application Callback
- **Endpoint**: `GET /api/saml-applications/{id}/callback`
- **Description**: SAML application callback handler.
- **Files**:
  - controller: `packages/core/src/routes/saml-application/index.ts`
  - service: `packages/core/src/libraries/saml-application/saml-applications.ts`
  - schema: `packages/schemas/tables/saml_application_sessions.sql`
- **Complexity**: complex

### 243. SAML Authn (Redirect)
- **Endpoint**: `GET /api/saml/{id}/authn`
- **Description**: Handle SAML auth request (Redirect binding).
- **Files**:
  - controller: `packages/core/src/routes/saml-application/anonymous.ts`
  - service: `packages/core/src/libraries/saml-application/saml-applications.ts`
  - schema: `packages/schemas/tables/saml_application_sessions.sql`
- **Complexity**: complex

### 244. SAML Authn (POST)
- **Endpoint**: `POST /api/saml/{id}/authn`
- **Description**: Handle SAML auth request (POST binding).
- **Files**:
  - controller: `packages/core/src/routes/saml-application/anonymous.ts`
  - service: `packages/core/src/libraries/saml-application/saml-applications.ts`
  - schema: `packages/schemas/tables/saml_application_sessions.sql`
- **Complexity**: complex

---

## DOMAIN: Hooks (8 features)

### 245. List Hooks
- **Endpoint**: `GET /api/hooks`
- **Description**: Get webhooks.
- **Files**:
  - controller: `packages/core/src/routes/hook.ts`
  - service: `packages/core/src/queries/hooks.ts`
  - schema: `packages/schemas/tables/hooks.sql`
- **Complexity**: simple

### 246. Create Hook
- **Endpoint**: `POST /api/hooks`
- **Description**: Create a webhook.
- **Files**:
  - controller: `packages/core/src/routes/hook.ts`
  - service: `packages/core/src/queries/hooks.ts`
  - schema: `packages/schemas/tables/hooks.sql`
- **Complexity**: medium

### 247. Get Hook
- **Endpoint**: `GET /api/hooks/{id}`
- **Description**: Get webhook.
- **Files**:
  - controller: `packages/core/src/routes/hook.ts`
  - service: `packages/core/src/queries/hooks.ts`
  - schema: `packages/schemas/tables/hooks.sql`
- **Complexity**: simple

### 248. Update Hook
- **Endpoint**: `PATCH /api/hooks/{id}`
- **Description**: Update webhook.
- **Files**:
  - controller: `packages/core/src/routes/hook.ts`
  - service: `packages/core/src/queries/hooks.ts`
  - schema: `packages/schemas/tables/hooks.sql`
- **Complexity**: medium

### 249. Delete Hook
- **Endpoint**: `DELETE /api/hooks/{id}`
- **Description**: Delete webhook.
- **Files**:
  - controller: `packages/core/src/routes/hook.ts`
  - service: `packages/core/src/queries/hooks.ts`
  - schema: `packages/schemas/tables/hooks.sql`
- **Complexity**: simple

### 250. Get Hook Recent Logs
- **Endpoint**: `GET /api/hooks/{id}/recent-logs`
- **Description**: Get recent logs for a hook.
- **Files**:
  - controller: `packages/core/src/routes/hook.ts`
  - service: `packages/core/src/queries/hooks.ts`
  - schema: `packages/schemas/tables/hooks.sql`
- **Complexity**: medium

### 251. Test Hook
- **Endpoint**: `POST /api/hooks/{id}/test`
- **Description**: Test webhook.
- **Files**:
  - controller: `packages/core/src/routes/hook.ts`
  - service: `packages/core/src/libraries/hook/index.ts`
  - schema: `packages/schemas/tables/hooks.sql`
- **Complexity**: complex

### 252. Update Hook Signing Key
- **Endpoint**: `PATCH /api/hooks/{id}/signing-key`
- **Description**: Update signing key for a hook.
- **Files**:
  - controller: `packages/core/src/routes/hook.ts`
  - service: `packages/core/src/queries/hooks.ts`
  - schema: `packages/schemas/tables/hooks.sql`
- **Complexity**: medium

---

## DOMAIN: Configs & System (17 features)

### 253-256. Admin Console & OIDC Session Config
- **Endpoints**: `GET/PATCH /api/configs/admin-console`, `GET/PATCH /api/configs/oidc/session`
- **Files**:
  - controller: `packages/core/src/routes/logto-config/index.ts`
  - service: `packages/core/src/queries/logto-config.ts`
  - schema: `packages/schemas/tables/logto_configs.sql`
- **Complexity**: simple

### 257-259. OIDC Keys Management
- **Endpoints**: `GET /api/configs/oidc/{keyType}`, `DELETE /api/configs/oidc/{keyType}/{keyId}`, `POST /api/configs/oidc/{keyType}/rotate`
- **Files**:
  - controller: `packages/core/src/routes/logto-config/index.ts`
  - service: `packages/core/src/queries/logto-config.ts`
  - schema: `packages/schemas/src/types/oidc-config.ts`
- **Complexity**: complex

### 260-265. JWT Customizer Management
- **Endpoints**: `PUT/PATCH/GET/DELETE /api/configs/jwt-customizer/{tokenTypePath}`, `GET /api/configs/jwt-customizer`, `POST /api/configs/jwt-customizer/test`
- **Files**:
  - controller: `packages/core/src/routes/logto-config/jwt-customizer.ts`
  - service: `packages/core/src/libraries/jwt-customizer.ts`
  - schema: `packages/schemas/src/types/logto-config/jwt-customizer.ts`
- **Complexity**: complex

### 266-267. ID Token Config
- **Endpoints**: `GET/PUT /api/configs/id-token`
- **Files**:
  - controller: `packages/core/src/routes/logto-config/id-token.ts`
  - service: `packages/core/src/queries/logto-config.ts`
  - schema: `packages/schemas/src/types/oidc-config.ts`
- **Complexity**: medium

### 268. Get System Application Config
- **Endpoint**: `GET /api/systems/application`
- **Description**: Get application constants.
- **Files**:
  - controller: `packages/core/src/routes/system.ts`
  - service: `packages/core/src/queries/system.ts`
  - schema: `packages/schemas/tables/systems.sql`
- **Complexity**: simple

---

## DOMAIN: Domains (4 features)

### 269. List Domains
- **Endpoint**: `GET /api/domains`
- **Files**:
  - controller: `packages/core/src/routes/domain.ts`
  - service: `packages/core/src/queries/domains.ts`, `packages/core/src/libraries/domain.ts`
  - schema: `packages/schemas/tables/domains.sql`
- **Complexity**: simple

### 270. Create Domain
- **Endpoint**: `POST /api/domains`
- **Files**:
  - controller: `packages/core/src/routes/domain.ts`
  - service: `packages/core/src/libraries/domain.ts`
  - schema: `packages/schemas/tables/domains.sql`
- **Complexity**: complex

### 271. Get Domain
- **Endpoint**: `GET /api/domains/{id}`
- **Files**:
  - controller: `packages/core/src/routes/domain.ts`
  - service: `packages/core/src/queries/domains.ts`
  - schema: `packages/schemas/tables/domains.sql`
- **Complexity**: simple

### 272. Delete Domain
- **Endpoint**: `DELETE /api/domains/{id}`
- **Files**:
  - controller: `packages/core/src/routes/domain.ts`
  - service: `packages/core/src/queries/domains.ts`
  - schema: `packages/schemas/tables/domains.sql`
- **Complexity**: simple

---

## DOMAIN: Email Templates (6 features)

### 273. Replace Email Templates
- **Endpoint**: `PUT /api/email-templates`
- **Files**:
  - controller: `packages/core/src/routes/email-template/index.ts`
  - service: `packages/core/src/queries/email-templates.ts`
  - schema: `packages/schemas/tables/email_templates.sql`
- **Complexity**: medium

### 274. List Email Templates
- **Endpoint**: `GET /api/email-templates`
- **Files**:
  - controller: `packages/core/src/routes/email-template/index.ts`
  - service: `packages/core/src/queries/email-templates.ts`
  - schema: `packages/schemas/tables/email_templates.sql`
- **Complexity**: simple

### 275. Delete Email Templates
- **Endpoint**: `DELETE /api/email-templates`
- **Files**:
  - controller: `packages/core/src/routes/email-template/index.ts`
  - service: `packages/core/src/queries/email-templates.ts`
  - schema: `packages/schemas/tables/email_templates.sql`
- **Complexity**: simple

### 276. Get Email Template
- **Endpoint**: `GET /api/email-templates/{id}`
- **Files**:
  - controller: `packages/core/src/routes/email-template/index.ts`
  - service: `packages/core/src/queries/email-templates.ts`
  - schema: `packages/schemas/tables/email_templates.sql`
- **Complexity**: simple

### 277. Delete Email Template
- **Endpoint**: `DELETE /api/email-templates/{id}`
- **Files**:
  - controller: `packages/core/src/routes/email-template/index.ts`
  - service: `packages/core/src/queries/email-templates.ts`
  - schema: `packages/schemas/tables/email_templates.sql`
- **Complexity**: simple

### 278. Update Email Template Details
- **Endpoint**: `PATCH /api/email-templates/{id}/details`
- **Files**:
  - controller: `packages/core/src/routes/email-template/index.ts`
  - service: `packages/core/src/queries/email-templates.ts`
  - schema: `packages/schemas/tables/email_templates.sql`
- **Complexity**: medium

---

## DOMAIN: Audit Logs (2 features)

### 279. List Logs
- **Endpoint**: `GET /api/logs`
- **Files**:
  - controller: `packages/core/src/routes/log.ts`
  - service: `packages/core/src/queries/log.ts`
  - schema: `packages/schemas/tables/logs.sql`
- **Complexity**: medium

### 280. Get Log
- **Endpoint**: `GET /api/logs/{id}`
- **Files**:
  - controller: `packages/core/src/routes/log.ts`
  - service: `packages/core/src/queries/log.ts`
  - schema: `packages/schemas/tables/logs.sql`
- **Complexity**: simple

---

## DOMAIN: Custom Phrases (4 features)

### 281. List Custom Phrases
- **Endpoint**: `GET /api/custom-phrases`
- **Files**:
  - controller: `packages/core/src/routes/custom-phrase.ts`
  - service: `packages/core/src/queries/custom-phrase.ts`
  - schema: `packages/schemas/tables/custom_phrases.sql`
- **Complexity**: simple

### 282. Get Custom Phrase
- **Endpoint**: `GET /api/custom-phrases/{languageTag}`
- **Files**:
  - controller: `packages/core/src/routes/custom-phrase.ts`
  - service: `packages/core/src/queries/custom-phrase.ts`, `packages/core/src/libraries/phrase.ts`
  - schema: `packages/schemas/tables/custom_phrases.sql`
- **Complexity**: simple

### 283. Upsert Custom Phrase
- **Endpoint**: `PUT /api/custom-phrases/{languageTag}`
- **Files**:
  - controller: `packages/core/src/routes/custom-phrase.ts`
  - service: `packages/core/src/queries/custom-phrase.ts`
  - schema: `packages/schemas/tables/custom_phrases.sql`
- **Complexity**: simple

### 284. Delete Custom Phrase
- **Endpoint**: `DELETE /api/custom-phrases/{languageTag}`
- **Files**:
  - controller: `packages/core/src/routes/custom-phrase.ts`
  - service: `packages/core/src/queries/custom-phrase.ts`
  - schema: `packages/schemas/tables/custom_phrases.sql`
- **Complexity**: simple

---

## DOMAIN: Custom Profile Fields (7 features)

### 285. List Custom Profile Fields
- **Endpoint**: `GET /api/custom-profile-fields`
- **Files**:
  - controller: `packages/core/src/routes/custom-profile-fields.ts`
  - service: `packages/core/src/queries/custom-profile-fields.ts`
  - schema: `packages/schemas/tables/custom_profile_fields.sql`
- **Complexity**: simple

### 286. Create Custom Profile Field
- **Endpoint**: `POST /api/custom-profile-fields`
- **Files**:
  - controller: `packages/core/src/routes/custom-profile-fields.ts`
  - service: `packages/core/src/queries/custom-profile-fields.ts`
  - schema: `packages/schemas/tables/custom_profile_fields.sql`
- **Complexity**: simple

### 287. Get Custom Profile Field
- **Endpoint**: `GET /api/custom-profile-fields/{name}`
- **Files**:
  - controller: `packages/core/src/routes/custom-profile-fields.ts`
  - service: `packages/core/src/queries/custom-profile-fields.ts`
  - schema: `packages/schemas/tables/custom_profile_fields.sql`
- **Complexity**: simple

### 288. Update Custom Profile Field
- **Endpoint**: `PUT /api/custom-profile-fields/{name}`
- **Files**:
  - controller: `packages/core/src/routes/custom-profile-fields.ts`
  - service: `packages/core/src/queries/custom-profile-fields.ts`
  - schema: `packages/schemas/tables/custom_profile_fields.sql`
- **Complexity**: simple

### 289. Delete Custom Profile Field
- **Endpoint**: `DELETE /api/custom-profile-fields/{name}`
- **Files**:
  - controller: `packages/core/src/routes/custom-profile-fields.ts`
  - service: `packages/core/src/queries/custom-profile-fields.ts`
  - schema: `packages/schemas/tables/custom_profile_fields.sql`
- **Complexity**: simple

### 290. Batch Create Custom Profile Fields
- **Endpoint**: `POST /api/custom-profile-fields/batch`
- **Files**:
  - controller: `packages/core/src/routes/custom-profile-fields.ts`
  - service: `packages/core/src/queries/custom-profile-fields.ts`
  - schema: `packages/schemas/tables/custom_profile_fields.sql`
- **Complexity**: medium

### 291. Update Custom Profile Fields SIE Order
- **Endpoint**: `POST /api/custom-profile-fields/properties/sie-order`
- **Files**:
  - controller: `packages/core/src/routes/custom-profile-fields.ts`
  - service: `packages/core/src/queries/custom-profile-fields.ts`
  - schema: `packages/schemas/tables/custom_profile_fields.sql`
- **Complexity**: medium

---

## DOMAIN: One-Time Tokens (6 features)

### 292. List One-Time Tokens
- **Endpoint**: `GET /api/one-time-tokens`
- **Files**:
  - controller: `packages/core/src/routes/one-time-tokens.ts`
  - service: `packages/core/src/queries/one-time-tokens.ts`
  - schema: `packages/schemas/tables/one_time_tokens.sql`
- **Complexity**: simple

### 293. Create One-Time Token
- **Endpoint**: `POST /api/one-time-tokens`
- **Files**:
  - controller: `packages/core/src/routes/one-time-tokens.ts`
  - service: `packages/core/src/libraries/one-time-token.ts`
  - schema: `packages/schemas/tables/one_time_tokens.sql`
- **Complexity**: medium

### 294. Get One-Time Token
- **Endpoint**: `GET /api/one-time-tokens/{id}`
- **Files**:
  - controller: `packages/core/src/routes/one-time-tokens.ts`
  - service: `packages/core/src/queries/one-time-tokens.ts`
  - schema: `packages/schemas/tables/one_time_tokens.sql`
- **Complexity**: simple

### 295. Delete One-Time Token
- **Endpoint**: `DELETE /api/one-time-tokens/{id}`
- **Files**:
  - controller: `packages/core/src/routes/one-time-tokens.ts`
  - service: `packages/core/src/queries/one-time-tokens.ts`
  - schema: `packages/schemas/tables/one_time_tokens.sql`
- **Complexity**: simple

### 296. Verify One-Time Token
- **Endpoint**: `POST /api/one-time-tokens/verify`
- **Files**:
  - controller: `packages/core/src/routes/one-time-tokens.ts`
  - service: `packages/core/src/libraries/one-time-token.ts`
  - schema: `packages/schemas/tables/one_time_tokens.sql`
- **Complexity**: medium

### 297. Update One-Time Token Status
- **Endpoint**: `PUT /api/one-time-tokens/{id}/status`
- **Files**:
  - controller: `packages/core/src/routes/one-time-tokens.ts`
  - service: `packages/core/src/queries/one-time-tokens.ts`
  - schema: `packages/schemas/tables/one_time_tokens.sql`
- **Complexity**: simple

---

## DOMAIN: Organization Invitations (6 features)

### 298. Get Organization Invitation
- **Endpoint**: `GET /api/organization-invitations/{id}`
- **Files**:
  - controller: `packages/core/src/routes/organization-invitation/index.ts`
  - service: `packages/core/src/queries/organization/index.ts`, `packages/core/src/libraries/organization-invitation.ts`
  - schema: `packages/schemas/tables/organization_invitations.sql`
- **Complexity**: simple

### 299. Delete Organization Invitation
- **Endpoint**: `DELETE /api/organization-invitations/{id}`
- **Files**: same as above
- **Complexity**: simple

### 300. List Organization Invitations
- **Endpoint**: `GET /api/organization-invitations`
- **Files**: same as above
- **Complexity**: medium

### 301. Create Organization Invitation
- **Endpoint**: `POST /api/organization-invitations`
- **Files**: same as above
- **Complexity**: complex

### 302. Resend Invitation Message
- **Endpoint**: `POST /api/organization-invitations/{id}/message`
- **Files**: same as above
- **Complexity**: complex

### 303. Update Invitation Status
- **Endpoint**: `PUT /api/organization-invitations/{id}/status`
- **Files**: same as above
- **Complexity**: medium

---

## DOMAIN: Dashboard (3 features)

### 304. Get Total User Count
- **Endpoint**: `GET /api/dashboard/users/total`
- **Files**:
  - controller: `packages/core/src/routes/dashboard.js`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/users.sql`
- **Complexity**: simple

### 305. Get New User Counts
- **Endpoint**: `GET /api/dashboard/users/new`
- **Files**:
  - controller: `packages/core/src/routes/dashboard.js`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/src/types/dashboard.ts`
- **Complexity**: medium

### 306. Get Active User Counts
- **Endpoint**: `GET /api/dashboard/users/active`
- **Files**:
  - controller: `packages/core/src/routes/dashboard.js`
  - service: `packages/core/src/queries/user.ts`
  - schema: `packages/schemas/tables/daily_active_users.sql`
- **Complexity**: medium

---

## DOMAIN: User Assets (2 features)

### 307. Get User Asset Service Status
- **Endpoint**: `GET /api/user-assets/service-status`
- **Files**:
  - controller: `packages/core/src/routes/user-assets.ts`
  - service: `packages/core/src/utils/storage/index.ts`
  - schema: N/A (external service)
- **Complexity**: simple

### 308. Upload User Asset
- **Endpoint**: `POST /api/user-assets`
- **Files**:
  - controller: `packages/core/src/routes/user-assets.ts`
  - service: `packages/core/src/utils/storage/index.ts`
  - schema: N/A
- **Complexity**: complex

---

## DOMAIN: Captcha Provider (3 features)

### 309. Get Captcha Provider
- **Endpoint**: `GET /api/captcha-provider`
- **Files**:
  - controller: `packages/core/src/routes/captcha-provider/index.ts`
  - service: `packages/core/src/queries/captcha-providers.ts`
  - schema: `packages/schemas/tables/captcha_providers.sql`
- **Complexity**: simple

### 310. Update Captcha Provider
- **Endpoint**: `PUT /api/captcha-provider`
- **Files**: same as above
- **Complexity**: medium

### 311. Delete Captcha Provider
- **Endpoint**: `DELETE /api/captcha-provider`
- **Files**: same as above
- **Complexity**: simple

---

## DOMAIN: Verification Codes (2 features)

### 312. Request Verification Code
- **Endpoint**: `POST /api/verification-codes`
- **Files**:
  - controller: `packages/core/src/routes/verification-code.ts`
  - service: `packages/core/src/libraries/passcode.ts`
  - schema: `packages/schemas/tables/passcodes.sql`
- **Complexity**: complex

### 313. Verify Verification Code
- **Endpoint**: `POST /api/verification-codes/verify`
- **Files**:
  - controller: `packages/core/src/routes/verification-code.ts`
  - service: `packages/core/src/libraries/passcode.ts`
  - schema: `packages/schemas/tables/passcodes.sql`
- **Complexity**: medium

---

## DOMAIN: Verifications (7 features)

### 314-320. Verification APIs
- **Endpoints**: `POST /api/verifications/password`, `POST /api/verifications/verification-code`, `POST /api/verifications/verification-code/verify`, `POST /api/verifications/social`, `POST /api/verifications/social/verify`, `POST /api/verifications/web-authn/registration`, `POST /api/verifications/web-authn/registration/verify`
- **Files**:
  - controller: `packages/core/src/routes/verification/index.ts`
  - service: `packages/core/src/libraries/verification.ts`
  - schema: `packages/schemas/src/types/verification-records/*.ts`
- **Complexity**: complex

---

## DOMAIN: Account Center (2 features)

### 321. Get Account Center Settings
- **Endpoint**: `GET /api/account-center`
- **Files**:
  - controller: `packages/core/src/routes/account-center/index.ts`
  - service: `packages/core/src/queries/account-center.ts`
  - schema: `packages/schemas/tables/account_centers.sql`
- **Complexity**: simple

### 322. Update Account Center Settings
- **Endpoint**: `PATCH /api/account-center`
- **Files**: same as above
- **Complexity**: medium

---

## DOMAIN: Well-Known / Public (7 features)

### 323. Get Sign-In Experience Config
- **Endpoint**: `GET /api/.well-known/sign-in-exp`
- **Files**:
  - controller: `packages/core/src/routes/well-known/index.ts`
  - service: `packages/core/src/queries/sign-in-experience.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: medium

### 324. Get Localized Phrases
- **Endpoint**: `GET /api/.well-known/phrases`
- **Files**:
  - controller: `packages/core/src/routes/well-known/index.ts`
  - service: `packages/core/src/queries/custom-phrase.ts`, `packages/core/src/libraries/phrase.ts`
  - schema: `packages/schemas/tables/custom_phrases.sql`
- **Complexity**: medium

### 325. Get Well-Known Experience
- **Endpoint**: `GET /api/.well-known/experience`
- **Files**:
  - controller: `packages/core/src/routes/well-known/well-known.experience.ts`
  - service: `packages/core/src/queries/sign-in-experience.ts`
  - schema: `packages/schemas/tables/sign_in_experiences.sql`
- **Complexity**: medium

### 326. Get Well-Known Account Center
- **Endpoint**: `GET /api/.well-known/account-center`
- **Files**:
  - controller: `packages/core/src/routes/well-known/index.ts`
  - service: `packages/core/src/queries/account-center.ts`
  - schema: `packages/schemas/tables/account_centers.sql`
- **Complexity**: simple

### 327-329. OpenAPI JSON Endpoints
- **Endpoints**: `GET /api/.well-known/management.openapi.json`, `GET /api/.well-known/experience.openapi.json`, `GET /api/.well-known/user.openapi.json`
- **Files**:
  - controller: `packages/core/src/routes/well-known/well-known.openapi.ts`
  - schema: N/A (generated)
- **Complexity**: simple

### 330. Get Status
- **Endpoint**: `GET /api/status`
- **Files**:
  - controller: `packages/core/src/routes/status.ts`
  - service: N/A (health check)
- **Complexity**: simple

---

## DOMAIN: Subject Tokens (1 feature)

### 331. Create Subject Token
- **Endpoint**: `POST /api/subject-tokens`
- **Files**:
  - controller: `packages/core/src/routes/subject-token.ts`
  - service: `packages/core/src/queries/subject-token.ts`
  - schema: `packages/schemas/tables/subject_tokens.sql`
- **Complexity**: medium

---

## DOMAIN: Sentinel Activities (1 feature)

### 332. Bulk Delete Sentinel Activities
- **Endpoint**: `POST /api/sentinel-activities/delete`
- **Files**:
  - controller: `packages/core/src/routes/sentinel-activities.ts`
  - service: `packages/core/src/queries/sentinel-activities.ts`
  - schema: `packages/schemas/tables/sentinel_activities.sql`
- **Complexity**: simple

---

## DOMAIN: Secrets (1 feature)

### 333. Delete Secret
- **Endpoint**: `DELETE /api/secrets/{id}`
- **Files**:
  - controller: `packages/core/src/routes/secret.ts`
  - service: `packages/core/src/queries/secret.ts`
  - schema: `packages/schemas/tables/secrets.sql`
- **Complexity**: simple

---

## DOMAIN: Authn (3 features)

### 334. Hasura Auth Hook
- **Endpoint**: `GET /api/authn/hasura`
- **Files**:
  - controller: `packages/core/src/routes/authn.ts`
  - service: N/A
- **Complexity**: medium

### 335. SAML ACS (Social)
- **Endpoint**: `POST /api/authn/saml/{connectorId}`
- **Files**:
  - controller: `packages/core/src/routes/authn.ts`
  - service: `packages/core/src/libraries/social.ts`
- **Complexity**: complex

### 336. SAML ACS (SSO)
- **Endpoint**: `POST /api/authn/single-sign-on/saml/{connectorId}`
- **Files**:
  - controller: `packages/core/src/routes/authn.ts`
  - service: `packages/core/src/libraries/sso-connector.ts`
- **Complexity**: complex

---

## DOMAIN: Misc

### 337. Get Swagger JSON
- **Endpoint**: `GET /api/swagger.json`
- **Files**:
  - controller: `packages/core/src/routes/swagger/index.ts`
- **Complexity**: simple

---

## NON-API FEATURES

These features exist in the codebase but are NOT exposed via the REST API:

1. **OIDC Provider** — Full OpenID Connect provider implementation (authorization code flow, implicit flow, PKCE, device flow, token exchange). Located in `packages/core/src/oidc/`.
2. **Tenant Management** — Multi-tenant architecture with tenant pooling, database-per-tenant or schema-per-tenant isolation. Located in `packages/core/src/tenants/`.
3. **Session Management** — OIDC session handling, grant management, session extensions. Located in `packages/core/src/libraries/session/`.
4. **Passcode Delivery** — Email/SMS passcode generation, sending, rate limiting, and verification. Located in `packages/core/src/libraries/passcode.ts`.
5. **Connector Framework** — Plugin architecture for social, email, SMS, and SSO connectors. Located in `packages/connectors/`.
6. **Hook Execution Engine** — Webhook trigger system with signing, retry logic, and execution logs. Located in `packages/core/src/libraries/hook/`.
7. **Quota Enforcement** — Subscription-based quota checking for MAU, connectors, etc. Located in `packages/core/src/libraries/subscription.ts`.
8. **Cloud Connection** — Integration with Logto Cloud for billing, quota sync. Located in `packages/core/src/libraries/cloud-connection.ts`.
9. **i18n System** — Multi-language phrase loading and translation management. Located in `packages/core/src/i18n/`, `packages/phrases/`.
10. **Sentinel / Rate Limiting** — Basic sentinel for brute force protection. Located in `packages/core/src/sentinel/`.
11. **SPA Session Guard** — Middleware protecting SPA routes with session validation. Located in `packages/core/src/middleware/koa-spa-session-guard.ts`.
12. **Experience SSR** — Server-side rendering for the experience app. Located in `packages/core/src/middleware/koa-experience-ssr.ts`.
13. **Admin Console SPA Proxy** — Serves the admin console frontend in OSS mode. Located in `packages/core/src/tenants/Tenant.ts`.
14. **Demo App** — Demo application for testing authentication flows. Located in `packages/demo-app/`.
15. **Device Flow Demo** — Device authorization flow demo. Located in `packages/device-demo-app/`.
16. **Password Encryption Workers** — Argon2i password hashing via worker threads. Located in `packages/core/src/workers/`.
17. **Database Alterations** — Schema migration system for database upgrades. Located in `packages/cli/src/commands/database/alteration/`.
18. **Caching Layer** — Redis caching for well-known data, configs. Located in `packages/core/src/caches/`.
19. **Audit Logging** — Middleware for capturing audit log events. Located in `packages/core/src/middleware/koa-audit-log.ts`.
20. **Security Headers** — Helmet-based security header middleware. Located in `packages/core/src/middleware/koa-security-headers.ts`.
21. **PostHog Analytics** — Anonymous usage telemetry. Located in `packages/core/src/utils/posthog.ts`.
22. **Logto CLI** — CLI tool for database management, migrations, and project scaffolding. Located in `packages/cli/`.
23. **Experience Frontend** — React-based authentication experience app. Located in `packages/experience/`.
24. **Admin Console Frontend** — React-based admin dashboard. Located in `packages/console/`.

---

## LEARNING ROADMAP (Ordered by Complexity)

### Phase 1: Simple CRUD (Weeks 1-4)
1. Get Status (health check)
2. List Logs
3. Get Log
4. List Custom Phrases
5. Get Custom Phrase
6. Upsert Custom Phrase
7. Delete Custom Phrase
8. List Hooks
9. Create Hook
10. Get Hook
11. Update Hook
12. Delete Hook
13. List Resources
14. Create Resource
15. Get Resource
16. Update Resource
17. Delete Resource
18. List Resource Scopes
19. Create Resource Scope
20. Update Resource Scope
21. Delete Resource Scope
22. List Roles
23. Create Role
24. Get Role
25. Update Role
26. Delete Role
27. List Users
28. Create User
29. Get User
30. Update User
31. Delete User
32. List Applications
33. Create Application
34. Get Application
35. Update Application
36. Delete Application
37. List Organizations
38. Create Organization
39. Get Organization
40. Update Organization
41. Delete Organization
42. List Connectors
43. Create Connector
44. Get Connector
45. Update Connector
46. Delete Connector
47. List Organization Scopes (full CRUD)
48. List SSO Connectors (full CRUD)
49. List Domains
50. Create Domain / Get Domain / Delete Domain
51. List Email Templates (full CRUD)
52. List Custom Profile Fields (full CRUD)
53. List One-Time Tokens (full CRUD)
54. List Organization Invitations (full CRUD minus resend)
55. Dashboard metrics (count-based queries)
56. Account Center Settings (GET/PATCH)
57. System Application Config
58. Captcha Provider CRUD
59. Secrets delete endpoint

### Phase 2: Relations & Role-Based Access (Weeks 5-8)
60. List Role Users / Assign / Remove
61. List Role Applications / Assign / Remove
62. List Role Scopes / Link / Unlink
63. List User Roles / Assign / Replace / Remove
64. List Application Roles / Assign / Replace / Remove
65. Organization user management (add/remove/replace/list)
66. Organization role assignment to users
67. Application secrets management
68. User social identities management
69. User organizations listing
70. User grants management
71. User MFA verifications management
72. User personal access tokens management
73. User sessions management
74. Organization applications management
75. Organization JIT provisioning (email domains, roles, SSO connectors)
76. Application user consent scopes
77. Application user consent organizations
78. Application sign-in experience
79. Set API resource as default
80. Role-based scope resolution (get effective scopes)

### Phase 3: Authentication & Verification (Weeks 9-12)
81. Request & verify verification codes (email/SMS)
82. Password verification
83. Social connector authorization flow
84. Social login verification
85. Enterprise SSO verification flow
86. TOTP MFA setup & verification
87. Backup code generation & verification
88. WebAuthn/Passkey registration & authentication
89. Sign-in passkey authentication
90. One-time token creation & verification
91. Verification records system
92. My Account profile management
93. My Account password update
94. My Account email/phone management
95. My Account MFA management
96. My Account sessions/grants management
97. Interaction flow initialization
98. Interaction identification
99. Interaction submission
100. Experience profile management
101. Experience MFA binding flow
102. New password identity verification

### Phase 4: Advanced Features (Weeks 13-16)
103. OIDC Provider setup (authorization code, PKCE, implicit flow)
104. OIDC token exchange grant
105. OIDC device flow
106. OIDC refresh token handling
107. Multi-tenant architecture (tenant pooling, routing)
108. Session management (creation, validation, expiration)
109. JWT customizer configuration & execution (sandbox)
110. Hook execution engine with signing & retry
111. Passcode delivery system (email/SMS with rate limiting)
112. Quota & subscription enforcement
113. Domain verification with DNS records (Cloudflare integration)
114. Protected app metadata & custom domains
115. SAML application management
116. SAML authentication flow
117. SSO connector IdP initiated auth
118. Sentinel rate limiting & brute force protection
119. Audit logging middleware
120. Redis caching layer
121. i18n phrase loading & fallback
122. SPA session guard middleware
123. Security headers middleware
124. File upload & storage (S3/GCS/Azure)
125. Admin Console SPA proxy
126. PostHog analytics integration
127. Password encryption workers (Argon2i)
128. Database migration system

### Phase 5: Frontend Applications (Weeks 17-20)
129. Experience frontend (login/register/forgot-password UI)
130. Admin Console frontend (dashboard, user management)
131. Demo app for testing authentication
132. Device flow demo app
133. Console redirect proxy
134. Well-known endpoints with caching
135. Swagger/OpenAPI documentation generation
136. Custom UI assets management
137. Theme & branding configuration
138. Organization management UI
139. Connector factory browser
140. SSO connector provider catalog
