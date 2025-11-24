> Risk tracking for Week 48 (Nov 24-30, 2025)

| Risk                                                                                     | Probability | Impact | Mitigation / Plan B                                                                  |
| ---------------------------------------------------------------------------------------- | ----------- | ------ | ------------------------------------------------------------------------------------ |
| Ambitious sprint with 21 issues and ~66 story points - risk of not completing everything | **H**       | **H**  | Prioritize iterations 0-3 (MVP core), defer Azure deployment if needed               |
| First time deploying to Azure App Service - unfamiliar platform                          | **M**       | **H**  | Start Azure setup early in week, follow Microsoft docs, allocate buffer time         |
| Azure Easy Auth configuration complexity - never done before                             | **H**       | **M**  | Test with simple example first, use supervisor's recommendation, document steps      |
| Complex booking availability logic - prevent double bookings and validate capacity       | **M**       | **H**  | Write logic on paper first, add comprehensive validation, test edge cases            |
| Frontend authentication state management across components                               | **M**       | **M**  | Use React Context or TanStack Query for global state, test auth flow early           |
| GitHub Actions deployment workflow setup - first time automating Azure deployment        | **M**       | **M**  | Start with manual deployment first, then automate, test in separate branch           |
| Database seeding in production Azure PostgreSQL - risk of data issues                    | **L**       | **M**  | Test seed script locally first, make idempotent, verify data after seeding           |
| Integration issues between frontend and backend booking flow                             | **M**       | **H**  | Test each iteration immediately, use health endpoint for debugging, incremental work |

[Back to Home](Home)
