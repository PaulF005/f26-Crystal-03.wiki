# Data Initialization

**Project:** Knowledge Is Power (KIP)  
**Authors:**
- Csrthom044 – Rachel Thomas
- RetroNuva10 – Benjamin Keckley
- Parselangua - Marshall Hoar


## 1. Overview

KIP uses JHipster, Docker, MySQL, and Liquibase to manage its development database.

- **JHipster:** Generates application entities and supporting code.
- **Docker/MySQL:** Hosts the development database.
- **Liquibase:** Creates database tables, manages relationships, and loads initial data.
- **CSV files:** Contain educational content, questions, answers, and game scenarios.

Liquibase tracks completed migrations in the `DATABASECHANGELOG` table. Previously executed changesets do not normally run again.

---

## 2. Starting the Development Environment

### Start MySQL

```bash
docker compose -f src/main/docker/mysql.yml up -d
```

Verify the container is running:

```bash
docker ps
```

### Start Spring Boot

**Windows:**

```powershell
.\gradlew.bat bootRun
```

**macOS/Linux:**

```bash
./gradlew bootRun
```

The backend normally runs at:

`http://localhost:8080/`

### Verify the Current Git Version

Before testing or modifying database files:

```bash
git branch --show-current
git status -sb
git fetch origin
git log -1 --oneline
git log -1 --oneline origin/main
```

`git fetch` updates remote references without merging changes into the local branch.

Compare commit IDs before assuming the local code is current. Also review untracked files before staging changes.

---

## 3. JHipster and Liquibase

The application's entity definitions are maintained in:

`jhipster-jdl.jdl`

When entity regeneration is necessary:

```bash
jhipster import-jdl jhipster-jdl.jdl --force --skip-fake-data --skip-client
```

### Command Options

| Option | Purpose |
|---|---|
| `--force` | Overwrites affected generated files |
| `--skip-fake-data` | Skips fake-data generation |
| `--skip-client` | Skips Angular client generation |

**Warning:** Back up or commit changes before regeneration. These options do not guarantee protection of every customized file.

### Liquibase Configuration

The master changelog is located at:

`src/main/resources/config/liquibase/master.xml`

Individual changelogs must be included in this file for Liquibase to process them.

The documented development configuration uses:

```yaml
liquibase:
  contexts: dev, faker
```

Check both:

- `src/main/resources/config/application-dev.yml`
- `gradle/liquibase.gradle`

These configurations may use different Liquibase contexts.

**Important:** Modifying an existing CSV file does not automatically reload its contents. Liquibase records completed changesets and normally skips them on subsequent startups.

---

## 4. Backend Changes and Database Dependencies

KIP uses **JHipster** to generate application components based on defined entities and relationships. These include Java domain classes, repositories, REST controllers, and Liquibase database changelogs.

Because the application contains both generated and customized code, **not every backend change requires a database update**.

### When Backend Changes Affect the Database

| Type of Change | Database Impact |
|---|---|
| Modifying Java service logic | Usually no schema change |
| Updating REST controllers or API endpoints | Usually no schema change |
| Changing repository queries | May affect how data is retrieved or modified |
| Adding or modifying entity fields | May require a Liquibase migration |
| Changing entity relationships | May require foreign-key or schema updates |
| Modifying CSV seed data | Requires an appropriate migration to update existing records |
| Changing game logic | May require verification of existing database records and relationships |

### Understanding JHipster's Role

JHipster generates application code and database migration files from entity definitions.

However, **changes made directly to Java classes do not automatically update the MySQL database schema**.

Likewise, modifying an existing CSV file does not automatically reload its contents. Liquibase tracks executed changesets through the `DATABASECHANGELOG` table.

As development progresses, manually customized code, JDL definitions, Liquibase changelogs, and database records must remain consistent.

### Recommended Verification

When backend changes are introduced:

1. **Identify the scope:** Determine whether the change affects application logic, entity structure, or stored data.
2. **Review dependencies:** Check whether existing database tables, columns, or relationships are referenced.
3. **Verify migrations:** If the schema or initialization data changes, confirm that the necessary Liquibase changesets are included.
4. **Test functionality:** Confirm that affected application features work with the current database state.
5. **Communicate discrepancies:** Document unexpected differences and coordinate with the team before modifying or resetting database records.

**Important:** A successful application startup does not necessarily confirm that all database-dependent features function correctly.

Backend changes should be evaluated according to their dependencies, even when no schema migration is required.

---

## 5. CSV Formatting and Relationships

CSV files use semicolons (`;`) to separate columns.

Example:

```csv
id;text;correct;terminal_resolution;next_stage_id
34001;"Check mirrors and find a safe gap.";true;NULL;32002
```

The Liquibase `loadData` configuration must specify:

```xml
separator=";"
```

### Empty Fields and NULL Values

Adjacent semicolons indicate empty fields.

For example:

```text
POSITIVE;;;33002
```

In the Branching Narrative answer CSV, this represents a terminal resolution, two empty fields, and a question ID.

An empty string and a database `NULL` are not necessarily equivalent.

In Branching Narrative, terminal resolutions determine whether a scenario ends.

- Continuing answers require a null terminal resolution.
- Completed scenarios use values such as `POSITIVE` or `NEGATIVE`.

Verify generated SQL to confirm that CSV NULL markers are interpreted correctly.

### Foreign-Key Relationships

Related records must exist before dependent records can reference them.

For example, a concept may reference a topic or legal content record.

Branching Narrative introduced a circular dependency:

- A scenario references its starting stage.
- A stage references its scenario.

The migration addresses this by temporarily allowing a null starting stage, inserting the scenario and stages, updating the reference, and restoring the NOT NULL constraint.

Incorrect initialization order can cause foreign-key constraint errors.

---

## 6. Validating Database Changes

Before applying a migration, validate the changelog.

**Windows:**

```powershell
.\gradlew.bat liquibaseValidate
```

**macOS/Linux:**

```bash
./gradlew liquibaseValidate
```

### Check Pending Changesets

```powershell
.\gradlew.bat liquibaseStatus
```

### Generate a SQL Preview

```powershell
.\gradlew.bat liquibaseUpdateSql *> liquibase-sql-preview.txt
```

Review the preview for:

- Unexpected changesets or duplicate records
- Invalid foreign-key references
- Incorrect NULL values
- Unintended schema modifications

**A successful validation or SQL preview does not guarantee that the migration will execute successfully.**

During Branching Narrative integration, the Gradle Liquibase context initially selected older `faker` changesets instead of the intended migration.

Always verify which changesets will execute before updating the database.

---

## 7. Verifying Database Initialization

Connect to the local MySQL database:

```powershell
docker exec -it kip-mysql-1 mysql -u root -p kip
```

### Check Tables and Record Counts

```sql
SHOW TABLES;

SELECT COUNT(*) FROM topic;
SELECT COUNT(*) FROM concept;
SELECT COUNT(*) FROM question;
SELECT COUNT(*) FROM answer;
SELECT COUNT(*) FROM scenario;
SELECT COUNT(*) FROM stage;
```

### Check Executed Migrations

```sql
SELECT ID, AUTHOR, FILENAME, EXECTYPE
FROM DATABASECHANGELOG
ORDER BY DATEEXECUTED DESC, ORDEREXECUTED DESC;
```

Verify that expected records and referenced IDs exist.

Record counts can differ depending on the database state, current branch, and executed changesets.

### Data Discrepancies and Verification

During development, database tables may contain different record counts or values depending on the current Git branch, applied Liquibase changesets, and local database state.

When discrepancies are identified:

1. **Verify the environment:** Confirm the current branch, database connection, and application configuration.
2. **Review migration history:** Check `DATABASECHANGELOG` to determine which changesets have executed.
3. **Compare expected and actual data:** Review table records, CSV sources, and foreign-key relationships.
4. **Identify the cause:** Determine whether differences result from pending migrations, initialization order, or changes to source data.
5. **Coordinate before modifying:** Discuss discrepancies with the team before resetting tables, modifying migrations, or reloading data.

**Note:** Differences in local database records do not necessarily indicate an application defect. They should be evaluated against the expected database state for the current development version.

Database changes should be documented and verified to maintain consistency across development environments.

---

## 8. Troubleshooting and Best Practices

| Issue | Recommended Check |
|---|---|
| Missing tables or data | Check Liquibase logs, contexts, and `DATABASECHANGELOG` |
| Foreign-key errors | Verify referenced records and initialization order |
| CSV import errors | Check semicolons, column names, NULL values, and IDs |
| MySQL connection errors | Verify Docker and the MySQL container |
| Login problems | Check backend logs, authentication, and database connectivity |
| Angular proxy errors | Confirm the Spring Boot backend is running |
| Liquibase lock errors | Check for active migrations before clearing a stale lock |

### Database Resets

The `liquibaseDropAll` command deletes database objects and their data.

**Only use it on a confirmed disposable local database when a complete reset is intended.**

Never use it casually on a shared database.

### Git and Pull Requests

Before committing database changes, review the staged files:

```bash
git diff --cached --name-only
```

For a pull request into the team's main branch:

- **Base:** `main`
- **Compare:** Your feature branch

Include the relevant CSV files, Liquibase changelog, and `master.xml` when the migration must load automatically.

Exclude temporary troubleshooting scripts, backups, and SQL previews unless they are intentionally part of the contribution.

---

## 9. Final Recommendations

Before merging database-related changes:

1. Verify the current Git branch and code version.
2. Confirm required database records and relationships.
3. Validate Liquibase and inspect pending changesets.
4. Review generated SQL before applying migrations.
5. Test database initialization and application functionality separately.
6. Document what passed, failed, or remains untested.
7. Communicate database discrepancies before making potentially destructive changes.

**Key Takeaway:** Successful database initialization requires correct schema relationships, properly formatted CSV files, correctly configured Liquibase changesets, and verification of the resulting database state.

Maintaining consistency between JHipster-generated components, customized backend functionality, and database records is a shared development responsibility.
