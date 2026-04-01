# Database Console MVP Design

## 1. Product Goal

Build a local, developer-facing web database console that lets a single user log in, manage MySQL data sources, browse database metadata, preview table data, execute one SQL statement at a time, and review SQL execution history.

This MVP is meant to be a controllable internal tool, not a production-grade shared database platform. The design intentionally optimizes for clarity, fast delivery, and clean module boundaries so a future coordinator agent can delegate work to backend, frontend, database, and testing subagents.

## 2. Scope

### In Scope

- Single-user login with a minimal local account model
- Manual CRUD for MySQL data sources
- Database and table browsing for a selected data source
- Table structure inspection
- Table data preview with pagination
- SQL workspace for executing one statement at a time
- Support for query and mutation SQL, including DDL and DML
- Unified execution result display
- SQL history for recent statements

### Out of Scope

- Team collaboration and multi-role permissions
- Multi-database support beyond MySQL
- Batch SQL scripts and multi-statement execution
- Import/export, charts, dashboards, or monitoring
- SSH tunnels or network proxying
- Audit approval workflows
- Production hardening for shared deployment

## 3. Target Runtime

- Deployment mode: local single-machine deployment
- Primary user: developer using the tool for personal work
- Managed database type: MySQL only in MVP
- Execution mode: backend-proxied JDBC access only

## 4. System Structure

The system is split into a Spring Boot backend and a Vue 3 frontend.

### Backend Responsibilities

- Persist platform data in a dedicated system database
- Authenticate the local user
- Manage data source definitions
- Open target MySQL connections dynamically from saved configuration
- Query metadata for schemas, tables, columns, and table previews
- Execute one SQL statement and normalize the response structure
- Record SQL history

### Frontend Responsibilities

- Render login flow and basic route protection
- Manage data source CRUD flows
- Display database navigation tree and table details
- Provide SQL editor and result panels
- Render SQL history

### Separation Rule

The frontend never connects to MySQL directly. All metadata lookup, SQL execution, and result normalization happen in the backend.

## 5. Data Model

The platform uses a dedicated system database separate from all managed target databases.

### `sys_user`

- `id`
- `username`
- `password_hash`
- `nickname`
- `status`
- `created_at`
- `updated_at`

This table supports MVP login. A single seeded admin user is enough for the first release.

### `db_source`

- `id`
- `name`
- `host`
- `port`
- `database_name`
- `username`
- `password_encrypted`
- `remark`
- `created_at`
- `updated_at`

This table stores target MySQL connection information. Passwords must be reversibly encrypted, not plain text.

### `sql_history`

- `id`
- `db_source_id`
- `sql_text`
- `sql_type`
- `execute_status`
- `error_message`
- `affected_rows`
- `execution_time_ms`
- `executed_at`

This table stores recent execution records. Result sets are not persisted in MVP.

## 6. Core Flows

### Login

1. User opens the application and sees the login page.
2. Frontend submits username and password to the backend.
3. Backend validates the password hash from `sys_user`.
4. Backend returns a login token and basic user info.
5. Frontend stores login state and routes to the main workspace.

### Data Source Management

1. User creates or edits a MySQL data source.
2. Backend validates required fields and persists the record to `db_source`.
3. Password is encrypted before storage.
4. MVP save success means configuration is stored, not that connectivity has been tested.

### Metadata Browsing

1. User selects a data source.
2. Backend creates a JDBC connection using the stored configuration.
3. Backend returns schema list, table list, table columns, and table preview data through dedicated APIs.
4. Frontend renders a navigation tree and detail panels.

### SQL Execution

1. User chooses a data source and enters one SQL statement.
2. Backend validates that only one statement is being executed.
3. Backend executes the statement against the selected data source.
4. Backend returns either:
   - column metadata plus result rows for queries, or
   - success state plus affected rows for updates and DDL
5. Backend records the execution in `sql_history`.
6. Frontend renders the result and refreshes recent history.

## 7. API Groups

- `/api/auth/*`
  - login
  - logout
  - current user
- `/api/datasources/*`
  - list
  - detail
  - create
  - update
  - delete
- `/api/db-meta/*`
  - schemas
  - tables
  - columns
  - preview
- `/api/sql/*`
  - execute
  - history

## 8. Response Model

SQL execution must use a normalized response model so the frontend can render different statement types consistently.

Recommended fields:

- `success`
- `statementType`
- `message`
- `affectedRows`
- `columns`
- `rows`
- `executionTimeMs`

## 9. Non-Functional Constraints

- MySQL only
- Local single-user use only
- No direct database access from the browser
- No high-concurrency requirement
- No full protection against destructive SQL
- System database and managed target databases must stay isolated

## 10. Risks

### Destructive SQL

The MVP intentionally allows mutation and DDL statements. This makes the tool powerful but unsafe for shared or production use.

### Secrets Handling

Target database passwords must never be stored in plain text. The encryption key must be provided through backend configuration, not hardcoded in source.

### Result Shape Variability

Different SQL categories produce different raw JDBC outputs. The backend must normalize them before returning them to the frontend.

## 11. Planned Agent Decomposition

When implementation begins, the work should be split into focused subagents:

- `architect-agent`: own spec, plan, interfaces, integration decisions
- `backend-agent`: own Spring Boot, MyBatis-Plus, auth, data source, metadata, SQL execution APIs
- `frontend-agent`: own Vue 3, TypeScript, routing, pages, result rendering
- `db-agent`: own system schema DDL, seed data, metadata SQL rules
- `test-agent`: own API verification, frontend smoke tests, end-to-end validation

The coordinator agent should assign tasks by module boundary and validate each completed task against this design.
