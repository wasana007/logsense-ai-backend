# LogSenseAI Backend - CLAUDE.md

## Project Overview

LogSenseAI is an event-driven system for real-time log monitoring and AI error analysis.
Java 21, Spring Boot 3, Kafka, PostgreSQL, Elasticsearch, Ollama (llama3.2), React frontend.

## Architecture - DO NOT BREAK THIS

Client (React) -> POST /api/v1/logs -> LogController -> Kafka (key = correlationId)
-> LogConsumerService / PayrollLogConsumer -> AgentService -> ToolRouter
-> DbTool / KafkaTool / OllamaTool -> LogStorageService
-> PostgreSQL (PENDING -> COMPLETED / FAILED) + Elasticsearch -> WebSocket /topic/logs -> React

## Critical Rules

1. NEVER change Kafka topic names: `payroll-log-events`, `payroll-events` without asking.
2. NEVER change correlationId logic. It is used for ordering, idempotency, and tracking.
3. NEVER log or expose JWT secret, OAuth2 client secret, employeeId, or payroll data in logs.
4. NEVER filter out WARN / ERROR / DEBUG to only INFO. INFO is intentionally excluded from AI analysis.
5. System is at-least-once delivery. Always handle duplicates via correlationId.
6. Auth flow: Spring Boot is OAuth2 Login server, issues own JWT. React uses Bearer token only. Do NOT switch to session
   cookies.
7. AgentService must always have fallback to OLLAMA_ANALYZE if LLM returns invalid JSON or unknown tool.

## Tech Stack

- Java 21, Spring Boot 3, Spring Security, Spring Data JPA
- Kafka + Zookeeper
- PostgreSQL, Elasticsearch 8
- Ollama - llama3.2
- Docker + Docker Compose, Swagger UI

## Commands

- Start infra: `docker compose up -d`
- Run backend: `./mvnw spring-boot:run`
- Build: `./mvnw clean package`
- Test: `./mvnw test`

## How to Work

- Before changing code, explain impact on Kafka flow, DB status, and WebSocket.
- Always run `./mvnw test` after changes.
- If changing AgentService / ToolRouter, also update README prompt example.
- Keep layered architecture: Controller -> Service -> Consumer -> Agent -> Storage. No direct DB access from Controller.
- Write code in English, comments in English. User speaks Thai, but code/docs stay in English/Norwegian as in repo.