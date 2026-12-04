# REST API Troubleshooting & HTTP Diagnostics

## **Project Overview**

This repository documents practical REST API troubleshooting and HTTP diagnostics using browser developer tools and test API endpoints.

It covers how to inspect API requests and responses, understand HTTP status codes, investigate authentication and authorization issues, and follow a structured troubleshooting process.

## **Topics Covered**

- REST API fundamentals and HTTP methods
- Request and response headers
- HTTP status codes
- JSON request and response bodies
- Query parameters and endpoint paths
- Authentication using Bearer tokens
- Access token and refresh token behaviour
- Authentication (401) and authorization (403) errors
- Role-based permissions, scopes, and organization context
- Browser DevTools Network panel

## **Practical Scenarios**

### **Request and Response Inspection**

- Inspecting GET and POST requests
- Reviewing request headers, response headers, and payloads
- Checking Content-Type and Authorization headers
- Examining JSON responses and request timing

### **HTTP Status Code Troubleshooting**

- 200 OK — successful request
- 201 Created — resource created
- 400 Bad Request — request validation or formatting issue
- 401 Unauthorized — missing or invalid authentication
- 403 Forbidden — authenticated user lacks permission
- 404 Not Found — requested resource or endpoint not found

### **Authentication and Authorization**

- Investigating missing or invalid Bearer tokens
- Checking whether refreshed access tokens are received, stored, and used
- Investigating repeated 401 responses after token refresh
- Considering token expiration, clock skew, and session validity
- Troubleshooting missing scopes and role permissions
- Checking organization and tenant context during account switching

## **Troubleshooting Methodology**

1. Reproduce the issue and identify the affected request.
2. Inspect the request URL, method, headers, and payload.
3. Review the response status, headers, and body.
4. Compare the observed behaviour with the expected behaviour.
5. Identify possible causes using the available evidence.
6. Verify the suspected cause before recommending a resolution.

## **Tools & Technologies**

- Chrome DevTools
- REST APIs
- HTTP
- JSON
- JavaScript Fetch API
- JSONPlaceholder
- httpbin

## **Project Scope**

The scenarios use public test APIs and simulated troubleshooting cases. They demonstrate request inspection, HTTP diagnostics, and structured investigation of API behaviour.

## Practical Investigations

*   [Scenario 1: 401 Unauthorized](01-401-unauthorized-investigation.md) - Using DevTools to diagnose missing or invalid bearer tokens.
*   [Scenario 2: 403 Forbidden](02-403-forbidden-investigation.md) - Troubleshooting role-based permissions and missing scopes.
