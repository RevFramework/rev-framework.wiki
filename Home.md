### Next Workitems
 * Decorators for class properties to define field metadata (doing it seperately is annoying)
 * field list should be stored as a dictionary instead of an array. No real need for a default field order as 90% of the time users will be listing the fields in order when defining forms / views / apis.
 * rev-forms-materialui + demo project
 * IWhereQuery implementation + validation
 * CRUD with InMemory storage (singleton + non-singleton)
 * Examples for rev-model usage

### Prior to initial release:
 * Add support for NODE_ENV=production for removing developer-error checks (minimises code size)

### Stuff for rev-forms (IFieldOptions)
 * Support for readonly + hidden fields (with conditional function)
 * Radio / checkbox option for (multi-)select fields
 * Support for Size option

### Post initial release
 * Strategy to support timezones?
 * RelatedRecord and RelatedRecordList fields (for model relations)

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
* i18n

Phase 4:
* rev-model-migrations - database schema updates based on rev metadata
* rev-cli - scaffold rev-based projects (react, angular, ...), run migrations...

Sorage
* MongoDB
* MySQL
* PostgreSQL