# Cù Bảo Tiệp · Java Backend Developer

I build REST APIs with **Java, Spring Boot, and PostgreSQL**. I’m based in Ho Chi Minh City and looking for an entry-level backend role. I’ve completed my Information Technology coursework at UTH and am awaiting graduation review.

## [MIMP — Multi-Industry Management Platform](https://github.com/TiepCB-lab/multi-industry-management-platform)

MIMP is a two-person demo project for restaurants, billiards venues, and karaoke businesses. Several businesses share one application, and each can run multiple branches.

I worked on the Spring Boot backend and connected its REST APIs to the React interface. My contributions included JWT authentication, session revocation, and role-based access to staff and branch data.

One question I tested was **what happens if a staff member changes the branch ID in an API request?** The backend checks the user’s branch membership. I added PostgreSQL integration tests for unauthorized branch access and for permissions that change during an active session.

[Architecture](https://github.com/TiepCB-lab/multi-industry-management-platform/blob/main/docs/architecture/00-overview.md) · [Access control tests](https://github.com/TiepCB-lab/multi-industry-management-platform/blob/main/backend/src/test/java/com/multiindustry/platform/modules/identity/AuthenticationLifecyclePostgresTest.java) · [Run the tests](https://github.com/TiepCB-lab/multi-industry-management-platform/blob/main/docs/testing.md)

## Other projects

- **[BTRepoLens AI](https://github.com/TiepCB-lab/btrepolens-ai)** — I built a local Spring Boot assistant that reads GitHub issues and pull requests. It drafts issues with Spring AI and waits for the user’s approval before publishing them.
- **[BTMailLens AI](https://github.com/TiepCB-lab/BTMailLens-AI)** — I built a FastAPI service that syncs Gmail on a schedule with read-only access, classifies messages, and suggests follow-up actions.

## Tools I use

| Area | Technologies |
| --- | --- |
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA, Python, FastAPI, PHP |
| Data | SQL, PostgreSQL, MySQL, Flyway |
| Testing and builds | JUnit, MockMvc, Maven, Docker Compose, GitHub Actions |
| Frontend integration | React, TypeScript |
