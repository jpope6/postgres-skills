# PostgreSQL Skills

Expert agent skills for PostgreSQL database schema design, query optimization, migration safety, and scaling.

## Skills

| Skill | Description |
|-------|-------------|
| postgresql-schema-management | Schema design, query optimization, migration safety, and scaling. Covers production patterns from high-scale deployments. |

## Install

### From GitHub (after pushing)

```bash
# Install all skills from this repo
npx skills add YOUR_USERNAME/postgres-skills

# Install only the PostgreSQL schema management skill
npx skills add YOUR_USERNAME/postgres-skills --skill postgresql-schema-management

# Install to Cursor specifically
npx skills add YOUR_USERNAME/postgres-skills --skill postgresql-schema-management -a cursor
```

Replace `YOUR_USERNAME` with your GitHub username.

### From local path

```bash
npx skills add ./postgres-skills --skill postgresql-schema-management
```

## Publish to skills.sh

1. Create a new GitHub repository
2. Push this folder to the repo
3. skills.sh indexes public GitHub repos automatically

Your skill will appear at `https://skills.sh/YOUR_USERNAME/postgres-skills/postgresql-schema-management`
