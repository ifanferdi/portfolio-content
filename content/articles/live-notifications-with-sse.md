---
{"slug":"live-notifications-with-sse","title":"Sending live notifications with server-sent events","summary":"Pushing notification updates to open clients without repeated polling.","categorySlug":"architecture","publishedAt":"2026-11-14","projectSlugs":[]}
---
## Streaming updates

Clients keep one connection open while the service pushes notification events as they happen, so the page updates without polling the API again.
