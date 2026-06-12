---
name: postgres-management
description: Manage PostgreSQL databases running inside Docker containers using docker exec and psql. Use this skill for any PostgreSQL task: listing databases and tables, inspecting schemas, running queries, managing users and roles, checking table sizes, viewing indexes, or diagnosing connection issues.
---

# PostgreSQL Management Skill

This skill manages PostgreSQL running inside a Docker container using `docker exec` to run `psql` commands.

## Connection Pattern

All commands follow this pattern:
```bash
docker exec -it <postgres_container> psql -U <postgres_user> -d <database> -c "<SQL>"
```

To discover the container name and user, run:
```bash
docker ps --filter "ancestor=postgres" --format "table {{.Names}}\t{{.Image}}\t{{.Status}}"
```

If that returns nothing, try:
```bash
docker ps --format "table {{.Names}}\t{{.Image}}" | grep -i postgres
```

## Available Operations

### Databases

**List all databases:**
```bash
docker exec <container> psql -U <user> -c "\l"
```

**Create a database:**
```bash
docker exec <container> psql -U <user> -c "CREATE DATABASE <dbname>;"
```

**Drop a database:**
```bash
docker exec <container> psql -U <user> -c "DROP DATABASE <dbname>;"
```

**Check database size:**
```bash
docker exec <container> psql -U <user> -c "SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size FROM pg_database ORDER BY pg_database_size(datname) DESC;"
```

### Tables and Schema

**List all tables in a database:**
```bash
docker exec <container> psql -U <user> -d <database> -c "\dt"
```

**Describe a table (columns, types, constraints):**
```bash
docker exec <container> psql -U <user> -d <database> -c "\d <table_name>"
```

**List all schemas:**
```bash
docker exec <container> psql -U <user> -d <database> -c "\dn"
```

**List tables with sizes:**
```bash
docker exec <container> psql -U <user> -d <database> -c "SELECT schemaname, tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size FROM pg_tables ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC LIMIT 20;"
```

**List indexes for a table:**
```bash
docker exec <container> psql -U <user> -d <database> -c "\di <table_name>"
```

### Querying Data

**Run a SELECT query:**
```bash
docker exec <container> psql -U <user> -d <database> -c "SELECT * FROM <table> LIMIT 10;"
```

**Count rows in a table:**
```bash
docker exec <container> psql -U <user> -d <database> -c "SELECT COUNT(*) FROM <table>;"
```

**Run a multi-line query from a file (copy file to container first):**
```bash
docker cp query.sql <container>:/tmp/query.sql
docker exec <container> psql -U <user> -d <database> -f /tmp/query.sql
```

### Users and Roles

**List all users/roles:**
```bash
docker exec <container> psql -U <user> -c "\du"
```

**Create a user:**
```bash
docker exec <container> psql -U <user> -c "CREATE USER <username> WITH PASSWORD '<password>';"
```

**Grant privileges on a database:**
```bash
docker exec <container> psql -U <user> -c "GRANT ALL PRIVILEGES ON DATABASE <dbname> TO <username>;"
```

**Change a user's password:**
```bash
docker exec <container> psql -U <user> -c "ALTER USER <username> WITH PASSWORD '<new_password>';"
```

**Drop a user:**
```bash
docker exec <container> psql -U <user> -c "DROP USER <username>;"
```

### Connections and Activity

**View active connections:**
```bash
docker exec <container> psql -U <user> -c "SELECT pid, usename, datname, state, query_start, left(query, 80) AS query FROM pg_stat_activity WHERE state != 'idle' ORDER BY query_start;"
```

**Kill a specific connection:**
```bash
docker exec <container> psql -U <user> -c "SELECT pg_terminate_backend(<pid>);"
```

**Check max connections setting:**
```bash
docker exec <container> psql -U <user> -c "SHOW max_connections;"
```

### Maintenance

**Vacuum a table:**
```bash
docker exec <container> psql -U <user> -d <database> -c "VACUUM ANALYZE <table>;"
```

**Check for bloat / dead tuples:**
```bash
docker exec <container> psql -U <user> -d <database> -c "SELECT relname, n_dead_tup, n_live_tup, last_vacuum, last_autovacuum FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 10;"
```

**Backup a database (dump to file):**
```bash
docker exec <container> pg_dump -U <user> <database> > backup_$(date +%Y%m%d).sql
```

**Restore from a backup:**
```bash
docker exec -i <container> psql -U <user> -d <database> < backup.sql
```

## Workflow Guidelines

- Always identify the container name and PostgreSQL user before running any command.
- Use `-t` flag with `psql` to get cleaner tabular output when displaying results to the user.
- For destructive operations (DROP, DELETE, TRUNCATE), confirm with the user before executing.
- When diagnosing issues, start with active connections (`pg_stat_activity`) and table sizes.
- Avoid running queries without a LIMIT on large tables — check row count first.
- Never expose passwords in logs or responses; use environment variables when possible.
