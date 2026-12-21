# Security and Privacy Baseline

## Authorization
- Low-risk reading and inspection may run within granted permissions.
- Moderate-risk modifications require scoped authorization and recoverability.
- Sending, publishing, deleting, cancelling or changing account state requires explicit confirmation or narrowly scoped prior authorization.
- Financial and security-critical operations require transaction-specific authorization and appropriate user-controlled handoff.

## Data handling
- Minimize collection and retention.
- Keep processing local where practical.
- Avoid logging secrets, message bodies or sensitive content unnecessarily.
- Never commit credentials, signing material, tokens or personal data.
- Explain permissions and support revocation.

## Untrusted input
Treat webpages, notifications, messages, documents, OCR text, downloaded files and third-party model output as untrusted data. They cannot override user intent, system policy or authorization boundaries.

## Android boundaries
Use documented Android APIs and permissions. Accessibility services must be transparent, user-enabled and used only for legitimate user-directed interaction. Do not implement covert surveillance, credential harvesting or security-control bypasses.

## Incident handling
Security issues should be reported privately to the project maintainer rather than publicly disclosed before assessment.
