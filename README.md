\# Palette



!\[CI](https://github.com/AAU-CTBE-SiTE/EAD-project-etsub-amha-ugr-7052-16/actions/workflows/ci.yml/badge.svg)



A microservices-based creative project and design resource management system.



\## What it will do

\- Manage creative projects from draft through review to completion

\- Organize moodboards, color palettes and design assets

\- Let designers submit work and reviewers approve it or request changes

\- Answer questions about your own projects with an AI assistant



\## Architecture

React frontend → API Gateway → microservices (auth-user, project,

design-resource, ai), with Eureka, Config Server and a database per service.



\## Current status

Added: Config Server, Eureka, API Gateway, Docker Compose and CI (not yet verified).

Planned: business services, AI assistant and frontend.



\## Quick start

1\. Copy `.env.example` to `.env` and fill in the values.

2\. Run `docker compose up --build`.



Settings are stored in the

\[config repository](https://github.com/AAU-CTBE-SiTE/EAD-project-etsub-amha-ugr-7052-16-config).



\## Author

Etsub Amha (UGR/7052/16), Enterprise Application Development, AAU

