# ContextForge Error Code Catalog

## Purpose

Define standardized, machine-readable error codes for all
ContextForge workflows and client applications.

Error codes allow callers to handle failures programmatically
without interpreting human-readable messages.

## Naming Conventions

- Use uppercase snake case (`UPPER_SNAKE_CASE`).
- Use descriptive, stable identifiers.
- Return appropriate HTTP status codes.
- Never reuse an error code for an unrelated failure.
- Return JSON null for `errorCode` on successful execution.

## Standard Response Contract

All handled workflow responses use the following structure:

```json
{
  "success": false,
  "statusCode": 502,
  "errorCode": "PLEX_LOOKUP_FAILED",
  "message": "Unable to query the Plex movie catalog.",
  "correlationId": "183"
}
```

| Field | Type | Description |
|---|---|---|
| success | Boolean | Operation outcome |
| statusCode | Number | HTTP response status |
| errorCode | String or Null | Machine-readable error identifier |
| message | String | Human-readable result |
| correlationId | String | Parent orchestrator execution ID |

Workflows may include additional domain-specific response fields.

## Common Error Codes

These codes are reserved for use across ContextForge workflows.

| Error Code | HTTP Status | Description |
|---|---:|---|
| INVALID_INPUT | 400 | Missing or invalid input |
| UNKNOWN_COMMAND | 400 | Unrecognized command |
| UNAUTHORIZED | 401 | Authentication failed |
| FORBIDDEN | 403 | Insufficient permissions |
| RESOURCE_NOT_FOUND | 404 | Requested resource does not exist |
| INTERNAL_ERROR | 500 | Unexpected internal execution failure |
| DEPENDENCY_FAILURE | 502 | External service operation failed |
| SERVICE_UNAVAILABLE | 503 | Service temporarily unavailable |
| DEPENDENCY_TIMEOUT | 504 | External service timed out |

## CF-00 — ContextForge Orchestrator

| Error Code | HTTP Status | Description |
|---|---:|---|
| INTERNAL_ERROR | 500 | Unexpected child workflow execution failure |

The orchestrator is responsible for command routing,
authentication, correlation ID generation, unexpected child
workflow failure handling, and HTTP response delivery.

Authentication and other platform-level failures occurring
before workflow execution may use n8n's native error responses.

## CF-01 — Add Song to CheckOut

| Error Code | HTTP Status | Category | Description |
|---|---:|---|---|
| INVALID_SONG_INPUT | 400 | INVALID_INPUT | Missing or invalid song title |
| GOOGLE_SHEETS_WRITE_FAILED | 502 | DEPENDENCY_FAILURE | Unable to append song to Google Sheets |

## CF-02 — Plex Movie Lookup

| Error Code | HTTP Status | Category | Description |
|---|---:|---|---|
| INVALID_MOVIE_INPUT | 400 | INVALID_INPUT | Missing or invalid movie title |
| MOVIE_NOT_FOUND | 404 | RESOURCE_NOT_FOUND | OMDb could not identify the requested movie |
| PLEX_LOOKUP_FAILED | 502 | DEPENDENCY_FAILURE | Unable to query the Plex movie catalog |
| OMDB_LOOKUP_FAILED | 502 | DEPENDENCY_FAILURE | Unable to retrieve movie information from OMDb |
| EMAIL_DELIVERY_FAILED | 502 | DEPENDENCY_FAILURE | Unable to send the movie report email |

A movie not present in the personal Plex library is a valid
lookup result, not an error condition.

## Successful Execution

Successful operations return HTTP 200 with a null error code.

```json
{
  "success": true,
  "statusCode": 200,
  "errorCode": null,
  "message": "Operation completed successfully.",
  "correlationId": "184"
}
```

## Error Handling Standards

All ContextForge child workflows should:

1. Validate input before accessing external dependencies.
2. Explicitly handle external dependency failures.
3. Return standardized error responses.
4. Preserve the original correlation ID.
5. Provide meaningful, human-readable messages.
6. Prevent internal exception details from reaching callers.
7. Avoid reporting dependency failures as valid empty results.
8. Report success only after required operations have succeeded.

## Security

Error responses must never expose:

- API keys or authentication tokens
- Passwords or secrets
- Internal server addresses
- Local filesystem paths
- Stack traces
- Raw external service error payloads

Detailed diagnostics should remain within authorized
execution logs.

## Testing Requirements

Each new error code must be tested before release.

Verify:

- Correct HTTP status code
- Correct machine-readable error code
- Appropriate human-readable message
- Correlation ID preservation
- Correct success flag
- Absence of sensitive diagnostic information
- Restoration of normal operation after failure testing

## Catalog Maintenance

When implementing a new workflow:

1. Review existing error codes for applicability.
2. Define domain-specific codes where necessary.
3. Associate domain-specific codes with common error categories.
4. Update this catalog and the workflow documentation.
5. Test all new response paths.
6. Commit the documentation with the workflow changes.

Error codes are part of the ContextForge public application
contract. Renaming or removing an existing code may introduce
a breaking change for client applications.

## Revision History

| Version | Description |
|---|---|
| 0.1.0 | Initial orchestrator and Google Sheets error codes |
| 0.2.0 | Added Plex, OMDb and Gmail error codes |
