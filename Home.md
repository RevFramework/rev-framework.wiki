## Next Workitems
 * FieldTypes + Validation
 * CRUD with InMemory storage (singleton + non-singleton)

## High Level Plan

Possible rev components

Phase 1:
* rev-core - models, validation, storage
* rev-forms-redux - redux-form-based view engine for rev models
* rev-api - rest api server plugins for Hapi (+ express?)

Phase 2:
* rev-model-auth - access control for rev models

Phase 3:
* rev-admin - auto-generated admin interface for CRUD on rev models (Hapi)

Phase 4:
* rev-model-migrations - database schema updates based on rev metadata
* rev-cli - scaffold rev-based projects (react, angular, ...), run migrations...

Sorage
* MongoDB
* MySQL
* PostgreSQL