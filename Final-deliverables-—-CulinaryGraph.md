## All deliverables

| Category | Deliverable | Summary | Links |
|----------|-------------|---------|--------|
| Requirements | **Software Requirements Specification** | Functional and non-functional requirements, traceability IDs | [reports/SRS.md](../reports/SRS.md) |
| Requirements | **User scenarios & personas** | Narrative acceptance scenarios aligned with the SRS | [reports/User_Scenarios.md](../reports/User_Scenarios.md) |
| Planning | **Project plan (phases, milestones, RACI)** | Timeline, work breakdown, communication plan | [reports/ProjectPlan.md](../reports/ProjectPlan.md) |
| User docs | **User manual** | End-user guide: auth, browse, search, catalog, recipes, profile, images | [reports/USER_MANUAL.md](../reports/USER_MANUAL.md) |
| Quality | **User test notes** | Manual test scenarios and outcomes | [reports/USER_TESTS.md](../reports/USER_TESTS.md) |
| Release | **GitHub Releases** | Tagged releases (e.g. pre-release builds) | [Releases on GitHub](https://github.com/yaseminyumak/SWE-573/releases) |
| Overview | **Project overview** | Implementation and stack summary | [reports/PROJECT_OVERVIEW.md](../reports/PROJECT_OVERVIEW.md) |
| Ethics / course | **AI usage disclosure** | Where AI tools were used and how outputs were validated | [AI_USAGE.md](../AI_USAGE.md) |
| Submission | **Final report (PDF)** | Course final report (compiled submission) | [SWE573-FinalReport-YaseminYumak.pdf](../deliverables/SWE573-FinalReport-YaseminYumak.pdf) |
| UML | **Use case diagram** | Draw.io source and exported image | [`.drawio`](../reports/CulinaryGraph_UseCaseDiagram.drawio) · [PNG export](../reports/CulinaryGraph_UseCaseDiagram.drawio.png) |
| UML | **Class diagram** | Mermaid source and raster export | [Mermaid](../reports/class_diagram.mermaid) · [PNG](../reports/class_diagram.png) |
| UML | **Sequence diagram (add recipe)** | Contributor creates recipe flow | [PNG](../reports/add-recipe-sequence.png) |
| UX | **UI mock-ups** | Screen designs (PNG gallery) | [reports/mock-ups/](../reports/mock-ups/) |
| App | **Backend (Spring Boot)** | REST API, domain modules, tests | [README](../culinarygraph-backend/README.md) · [Testing guide](../culinarygraph-backend/TESTING.md) |
| App | **Frontend (React + Vite)** | SPA, routing, UI | [README](../culinarygraph-frontend/README.md) · [Testing guide](../culinarygraph-frontend/TESTING.md) |
| API | **OpenAPI 3 specification** | Machine-readable API contract (served with app as `/docs`) | [openapi.yaml](../culinarygraph-backend/src/main/resources/static/openapi.yaml) |
| Infra | **Containers & compose** | Postgres, Keycloak, backend, frontend, optional nginx | [docker/README.md](../docker/README.md) · [docker-compose.yml](../docker/docker-compose.yml) |
| Infra | **Keycloak realm & theme** | Realm export and branded login theme | [keycloak/](../docker/keycloak/) (under `docker/`) |
| Data | **Demo seed script** | Optional content seed for demos | [docker/seed-content.sh](../docker/seed-content.sh) |
| Repo | **Root README** | Clone, build, and high-level orientation | [README.md](../README.md) |

---