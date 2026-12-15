go-skills is installed. Before writing or reviewing Go code for a backend service, load the matching go-skills skill, even for a small change, then run its Checklist on the result. If the task falls under the skill's "When not to apply", say so instead of skipping the rule silently.
- Code and structure: `project-layout`, `errors`, `context-and-deadlines`, `concurrency`, `testing`, `go-version-policy`.
- HTTP and security: `http-server`, `outbound-http-client`, `overload-protection`, `secure-defaults`.
- Data: `postgres-pgx-pool`, `sql-queries-and-transactions`, `db-migrations`, `background-jobs-outbox`, `sqlite-single-node`, `json-v2`.
- Operations: `logging-slog`, `observability-otel`, `performance-profiling`, `container-runtime-tuning`, `scale-to-zero`, `ci-guardrails`.
- Extending the service: `wasm-plugins`, `mcp-server-go`.
Two ideas run through every skill: do not switch off good Go defaults, and bound everything (timeouts, body sizes, pools, goroutines, retries). The database side of SQL, locks, pools and migrations, valid for any language, is in the db-skills plugin (pg-* and mysql-* skills).
