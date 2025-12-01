> Risk tracking for Week 49 (Dec 1-7, 2025)

| Risk                                                                                | Probability | Impact | Mitigation / Plan B                                                                |
| ----------------------------------------------------------------------------------- | ----------- | ------ | ---------------------------------------------------------------------------------- |
| Large sprint with 12 issues and ~47 story points - risk of incomplete deliverables  | **H**       | **H**  | Prioritize core booking flow first, defer end-to-end testing if needed             |
| Terraform for Azure infrastructure - adapting to Azure provider specifics           | **L**       | **M**  | Leverage existing Terraform knowledge, reference Azure provider docs, test locally |
| Azure Easy Auth integration complexity - parsing headers and user management        | **H**       | **M**  | Keep mock auth working in parallel, test header parsing early, document flow       |
| Booking logic validation - prevent double-bookings and enforce capacity constraints | **M**       | **H**  | Rely on database constraints first, add service-level validation, test edge cases  |
| GitHub Actions deployment to Azure - automating complex deployment pipeline         | **M**       | **M**  | Start with manual deployment, automate incrementally, test in dev branch first     |
| Frontend booking modal step 3 completion - API integration and error handling       | **M**       | **M**  | Test with mock data first, handle errors gracefully, add loading states            |
| Database seeding in production Azure environment - data consistency risk            | **L**       | **M**  | Test seed script locally, make idempotent, verify after deployment                 |
| Time pressure to complete before Christmas break - limited weeks remaining          | **M**       | **H**  | Focus on MVP features only, document as you go, plan realistic scope               |

[Back to Home](Home)
