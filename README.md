# Security Champion Network Portal

A coordination portal for building, measuring, and scaling security champion networks across departments.

This repository provides a production-minded PHP 8.x and MySQL 8.0 portal aligned with themes from Musaab Hasan's book, [Artificial Intelligence for Security Culture Transformation](https://www.amazon.com/Artificial-Intelligence-Security-Culture-Transformation/dp/3639876954). It translates the book's security culture transformation concepts into a working application foundation that can be extended for institutional, enterprise, and professional development contexts.

## Book Alignment

- Primary reference: **Chapter 14: Building a Culture of Cybersecurity and Resilience**
- Transformation theme: Internal advocacy, peer influence, recognition, leadership reinforcement, and culture-building networks.
- Broader framing: moving from compliance-centered activity to measurable security culture, adaptive learning, and organizational resilience.

## Core Capabilities

- Role or unit assessment intake with CSRF protection and server-side validation.
- Weighted scoring model with maturity bands.
- MySQL schema for assessments, dimension scores, initiatives, evidence, and audit records.
- Dashboard view with maturity score, assessment volume, initiative tracking, and dimension cards.
- Roadmap view for implementation workflows and improvement planning.
- JSON summary endpoint for integration with reporting tools.
- Docker-based local development environment.
- Lint and self-test scripts for maintainability.

## Assessment Dimensions

- **Champion Coverage**: Measures champion presence across functions, sites, and critical teams.
- **Mission Completion**: Tracks completion of monthly security culture missions.
- **Peer Coaching**: Measures quality and frequency of peer-to-peer support.
- **Reporting Influence**: Connects champion activity to higher-quality issue reporting.
- **Recognition Health**: Tracks whether contributions are visible and rewarded.
- **Leadership Sponsorship**: Measures executive and manager reinforcement of the network.

## Operating Workflow

- Map champion coverage against business-critical areas.
- Launch monthly missions linked to current risk priorities.
- Capture peer coaching evidence and measurable behavior outcomes.
- Recognize high-impact champions and review network health quarterly.

## Quick Start

```bash
cp .env.example .env
docker compose up --build
```

Then open:

- Application: `http://localhost:8080`
- Health endpoint: `http://localhost:8080/health`
- JSON summary: `http://localhost:8080/api/summary`

## Local Checks

```bash
php bin/lint.php
php bin/test.php
```

## Repository Structure

```text
public/              Web entry point and assets
src/                 PHP application services, repository, and support classes
config/              Portal configuration and scoring dimensions
database/            MySQL migration and seed data
docs/                Architecture, security, testing, and extension documentation
bin/                 Developer and release checks
```

## Production Notes

- Store database credentials and application secrets outside source control.
- Enforce HTTPS at the reverse proxy or load balancer.
- Use least-privilege database users.
- Route logs and audit records to approved monitoring systems.
- Review assessment data retention rules before collecting identifiable responses.

## License

MIT License. See [LICENSE](LICENSE).
