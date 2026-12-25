# Security policy

## Reporting a vulnerability

Email **info@citestamp.com** with what you found and how to reproduce it. Please don't open a public issue for a vulnerability.

You'll get a reply within 10 business days. If the report holds up, we'll tell you what we plan to do and when. Please give us up to 90 days to fix it before you disclose it publicly. We'll credit you in the fix notes if you'd like.

## What this covers

- The hosted MCP server at `https://mcp.citestamp.com/mcp`
- The files in this repository
- The CiteStamp site and API at `citestamp.com`

The server is read-only and answers without a login by design, so anonymous access to the tools is expected behaviour and doesn't need a report. Rate limits apply to anonymous callers.

## Testing

Please keep testing light: no denial-of-service attempts, no automated scanning at volume, and no attempts to reach other people's accounts or data. Use your own account and test data.

The same contact is published at `https://citestamp.com/.well-known/security.txt`.
