# Vistula Task Manager Extended

Task & Category Manager built with HTML, CSS, Vue 3 (CDN), GitHub Pages, and Supabase.

## Student Information

- **Student ID:** 71571
- **Application URL:** https://vistula-team-project-71571.github.io/vistula-task-manager-extended/

## Database Structure & Relationship

- **`categories`**: `id` (`BIGINT`, PK), `name` (`TEXT`, `NOT NULL`, `UNIQUE`)
- **`tasks`**: `id` (`BIGINT`, PK), `title` (`TEXT`, `NOT NULL`), `description` (`TEXT`), `completed` (`BOOLEAN`, default `false`), `category_id` (`BIGINT`, FK → `categories.id`)
- **Relationship:** One-to-many (`1:N`) — each category has many tasks; each task references one category via `category_id`.

## Example REST API Requests

- `GET /rest/v1/categories?select=*`
- `POST /rest/v1/categories` — `{"name": "University"}`
- `GET /rest/v1/tasks?select=*,categories(name)`
- `GET /rest/v1/tasks?category_id=eq.1`
- `GET /rest/v1/tasks?completed=eq.false`
- `PATCH /rest/v1/tasks?id=eq.1` — `{"category_id": 2}`

## Team Collaboration (Merged Pull Requests)

- **Incoming PR (73888 → 71571):** https://github.com/vistula-team-project-71571/vistula-task-manager-extended/pull/1
- **Outgoing PR (71571 → 73888):** https://github.com/vistula-team-project-73888/vistula-task-manager-extended/pull/1
