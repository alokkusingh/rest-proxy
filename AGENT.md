# Agent Guide

## Scope
- This Java 17 Spring Boot service bridges REST requests to MQTT and depends on the `mqtt-proxy` artifact.
- The MQTT request/response topic examples and payload shape are documented in `README.md`.

## Development
- Build with `./mvnw clean package` and run focused tests with `./mvnw test`.
- Preserve the REST-to-MQTT request/response contract and check compatibility with `mqtt-proxy` and the service that handles each request.
- Keep broker URLs, credentials, certificates, and private keys outside source control. Do not publish artifacts or connect to a live broker unless explicitly authorized.