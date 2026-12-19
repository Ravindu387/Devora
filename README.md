

\# Devora



\### Intelligent Software Engineering \& DevOps Platform



\*\*Build smarter. Engineer better.\*\*



!\[Java](https://img.shields.io/badge/Java-25-orange)

!\[Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.1-6DB33F)

!\[React](https://img.shields.io/badge/React-Frontend-61DAFB)

!\[TypeScript](https://img.shields.io/badge/TypeScript-3178C6)

!\[Maven](https://img.shields.io/badge/Maven-Build-C71A36)

!\[Status](https://img.shields.io/badge/Status-In%20Development-yellow)



\## Overview



Devora is an intelligent software engineering and DevOps

management platform designed to unify the software development

lifecycle within a centralized workspace.



The platform aims to help software development teams manage

projects, collaborate effectively, monitor applications,

automate engineering workflows, and leverage artificial

intelligence to improve software quality and productivity.



Devora is being developed as a full-stack, enterprise-oriented

portfolio project with an emphasis on maintainability,

scalability, security, and modern software engineering practices.



\## Project Vision



To create a unified engineering ecosystem that connects

developers, project managers, QA engineers, and DevOps teams

through intelligent tools and automated workflows.



\## Planned Core Features



| Module | Description |

|--------|-------------|

| Devora Workspace | Project, task, and sprint management |

| Devora Code | Repository integration and AI-assisted code review |

| Devora Flow | Engineering workflow automation |

| Devora Deploy | CI/CD pipeline and deployment management |

| Devora Pulse | Application health and performance monitoring |

| Devora Shield | Security and vulnerability management |

| Devora AI | Intelligent engineering copilot |

| Devora Insights | Engineering analytics and reporting |



\## Technology Stack



\### Backend



\- Java 25 LTS

\- Spring Boot 4.2.1

\- Spring Boot Actuator

\- Maven and Maven Wrapper

\- Jakarta Bean Validation

\- Lombok

\- JUnit

\- Mockito



\### Frontend



\- React

\- TypeScript

\- Vite

\- ESLint



\### Planned Technologies



\- PostgreSQL

\- Spring Data JPA

\- Hibernate

\- Spring Security

\- JWT and OAuth 2.0

\- Flyway

\- Tailwind CSS

\- Redis

\- RabbitMQ

\- WebSocket

\- Spring AI

\- Docker

\- GitHub Actions



\## Architecture



Devora follows a monorepo structure, with independently

managed frontend and backend applications.



The planned backend architecture is a modular monolith

inspired by Clean Architecture, SOLID principles, and

Domain-Driven Design.



```mermaid

flowchart TD

&#x20;   U\[Users] --> F\[React Frontend]

&#x20;   F -->|REST API| B\[Spring Boot Backend]

&#x20;   B --> S\[Security Layer - Planned]

&#x20;   S --> A\[Application Modules - Planned]

&#x20;   A --> D\[Domain Layer - Planned]

&#x20;   D --> I\[Infrastructure Layer - Planned]

&#x20;   I --> P\[(PostgreSQL - Planned)]

&#x20;   I --> R\[(Redis - Planned)]

&#x20;   A --> AI\[AI Integration - Planned]

&#x20;   A --> G\[GitHub Integration - Planned]

```



\## Repository Structure



```text

Devora/

├── Devora-Backend/

│   ├── .mvn/

│   ├── src/

│   │   ├── main/

│   │   └── test/

│   ├── mvnw

│   ├── mvnw.cmd

│   └── pom.xml

│

├── Devora-Frontend/

│   ├── public/

│   ├── src/

│   ├── package.json

│   └── vite.config.ts

│

├── .gitignore

└── README.md

```



\## Getting Started



\### Prerequisites



Ensure the following tools are installed:



\- Java Development Kit 25

\- Node.js 24

\- npm

\- Git



Maven does not need to be installed separately because

the backend includes Maven Wrapper.



\### 1. Clone the Repository



Copy the repository HTTPS URL from GitHub.



```bash

git clone <repository-url>

cd devora

```



\### 2. Run the Backend



```powershell

cd Devora-Backend

.\\mvnw.cmd spring-boot:run

```



Default backend URL:



http://localhost:8080



Health check endpoint:



http://localhost:8080/actuator/health



Expected response:



```json

{

&#x20; "status": "UP"

}

```



\### 3. Run the Frontend



Open a separate terminal from the repository root.



```bash

cd Devora-Frontend

npm install

npm run dev

```



Default frontend URL:



http://localhost:5173



\## Build and Testing



\### Backend



Run compilation, automated tests, packaging, and verification:



```powershell

cd Devora-Backend

.\\mvnw.cmd clean verify

```



\### Frontend



```bash

cd Devora-Frontend

npm run build

npm run lint

```



\## Development Roadmap



\- \[x] Development environment setup

\- \[x] Spring Boot backend initialization

\- \[x] Maven Wrapper configuration

\- \[x] Initial backend build and testing

\- \[x] React and TypeScript frontend initialization

\- \[x] GitHub repository setup

\- \[ ] Frontend architecture and design system

\- \[ ] PostgreSQL database integration

\- \[ ] Authentication and authorization

\- \[ ] Organization and team management

\- \[ ] Project management

\- \[ ] Task and sprint management

\- \[ ] GitHub repository integration

\- \[ ] Bug and issue tracking

\- \[ ] Real-time collaboration

\- \[ ] Automated testing center

\- \[ ] CI/CD management

\- \[ ] Application monitoring

\- \[ ] AI-assisted code intelligence

\- \[ ] AI engineering copilot

\- \[ ] Architecture visualization

\- \[ ] Security and performance optimization

\- \[ ] Docker containerization

\- \[ ] Cloud deployment



\## Engineering Principles



Devora is being developed with the following principles:



\- Clean and maintainable code

\- Separation of concerns

\- SOLID principles

\- Modular architecture

\- Secure API design

\- Automated testing

\- Responsive and accessible interfaces

\- Continuous integration

\- Comprehensive documentation

\- Incremental development



\## Git Workflow



The project uses descriptive branches and conventional

commit messages.



Examples:



```text

feature/authentication

feature/project-management

feature/github-integration

fix/api-validation

docs/update-readme

```



Commit examples:



```text

feat: implement user authentication

fix: resolve API validation issue

refactor: improve project service architecture

docs: update API documentation

test: add authentication integration tests

```



\## Project Status



Devora is currently in active development.



The initial full-stack project foundation has been

established. Advanced features and integrations will

be implemented incrementally throughout the development

roadmap.



\## Security



Sensitive credentials, API keys, passwords, and environment

configuration must not be committed to the repository.



\## License



A software license has not yet been selected.



\---



\*\*DEVORA\*\*



Build smarter. Engineer better.



