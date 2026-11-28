# Migrations

Change the schema only when the task needs it. Check the effect on production data and locks. Follow the project's migration tool, layout, review, and deployment process.

## New projects

For a new project with no migration process, use Goose as a library with pgx's `database/sql` adapter. Application code can use native pgx and `pgxpool`. Put the command in `cmd/migrate`, the runner in `internal/migration`, and SQL files in `internal/migration/sql`. Embed the SQL files in the binary. Run the command in a separate deployment step.

## Schema rules

- Use UUIDs for new entity IDs and references to those IDs. Generate IDs in the application with the project's UUID type and pass them to SQL. Leave ID defaults and generators out of the database. Keep existing ID types and public contracts unless the task is an ID migration.
- When a constraint creates an index, name the data rule and the index it needs. If there is a trade-off, explain the cost, the alternative, and the guarantee lost without the constraint.
- Add PostgreSQL comments for each new table and column. Explain the table's purpose and each column's use. For each index you create explicitly, name the query or constraint it supports in its comment. Review that comment when the query changes. A `PRIMARY KEY` or `UNIQUE` index created by the database needs no separate comment.

## Checks

Apply schema-only migrations with the real project command on a disposable database. Follow the project's test rules. Add catalog checks only when required. Test runner logic separately. For data changes, apply the migration to representative existing rows and check the resulting data.
