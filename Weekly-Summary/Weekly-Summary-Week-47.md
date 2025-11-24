> Reflection and accomplishments for Week 47 (Nov 17-23, 2025)

## 📋 Overview

Week 47 marked a major recovery sprint after week 46's illness setback. With 12 issues and 47 story points completed, this week successfully delivered the Backend PoC milestone that was delayed from Sprint 2. Focus was on backend infrastructure, database design, Python learning completion, and establishing automated code quality workflows.

## ✅ Completed Activities

**Backend Infrastructure:**

- Initialized FastAPI project with proper folder structure (routers, models, schemas, config)
- Implemented complete SQLAlchemy models for restaurant booking system (users, facilities, time slots, bookings)
- Configured database connection with SQLAlchemy engine, session management, and dependency injection
- Set up environment variable management using pydantic-settings
- Designed PostgreSQL database schema with ER diagram and comprehensive documentation
- Created Alembic migrations for database schema versioning
- Configured CORS middleware for secure frontend-backend communication

**Development Workflows:**

- Created GitHub Actions workflow for backend code quality (Ruff linting)
- Documented ADRs for UV package manager and Ruff linter/formatter

**Course Activities:**

- Attended mandatory "Rapportföreläsning" (report lecture) Monday 09:00-09:30
- Weekly meeting with supervisor Marcus

**Python Learning:**

- Completed Data Structures and Exceptions modules from Python course
- Solidified understanding of lists, tuples, sets, dictionaries, and error handling

**Integration & Testing:**

- Set up API client for backend communication in frontend
- Verified Docker setup with docker-compose (FastAPI, PostgreSQL, frontend integration)
- Updated documentation with setup instructions and folder structure

**Database Refactoring:**

- Added `restaurant_` prefix to booking tables to support future spa and event sections

## 💭 Reflection

This week was exactly what I needed after week 46's setback. Completing 47 story points and delivering the Backend PoC milestone felt like getting back on track. The late-night session Wednesday (11.5 hours total) was intense but productive - sometimes you just need to push through to maintain momentum.

The database design process was more complex than expected, requiring multiple iterations to get the schema right. Adding the `restaurant_` prefix early was a smart decision that will save refactoring work when spa and event sections are added later.

Setting up automated code quality checks for the backend alongside the existing frontend workflow creates consistency and catches issues early. The investment in proper tooling (UV, Ruff) is already paying off with faster development cycles.

## 🙏 Acknowledgments

Thanks to **[Mosh Hamedani](https://codewithmosh.com/)** for the Python course modules on Data Structures and Exceptions that completed my foundational Python learning.

## 🚀 Next Steps (Week 48)

Sprint 4 focuses on the Full-Stack MVP milestone: building complete restaurant booking functionality from authentication to Azure deployment. The goal is to have a live application on Azure where users can log in with Google OAuth and create restaurant bookings.

The sprint consists of 5 iterations with 21 issues (~66 story points): Foundation with mock authentication and database seeding, restaurant browsing implementation, booking creation flow, user bookings management, and finally Azure deployment with production authentication. Key deliverables include FastAPI endpoints for restaurants and bookings, React components for browsing and booking, Azure App Service deployment with Easy Auth, and comprehensive end-to-end testing on live environment.

[Back to Home](Home)
