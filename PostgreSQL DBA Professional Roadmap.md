# PostgreSQL DBA Professional Roadmap

Dec 7, 2026 · @SHERIF MOHAMED

## Plan at a glance

A working DBA level is reachable in about 24 weeks at 8–10 hours per week: roughly 30% reading, 70% hands-on labs. Learn on PostgreSQL 18 (most production systems) and track PostgreSQL 19, released 19 Nov 2026 ([announcement](https://postgresql.org/about/news/postgresql-19-released-3449)).

| Phase | Weeks | Outcome you can demonstrate |
| --- | --- | --- |
| 1. Foundations | 1–2 | Install a cluster, use psql fluently, model and query data |
| 2. Internals | 3–5 | Explain MVCC, WAL, vacuum and the buffer cache, and read their stats |
| 3. Administration | 6–8 | Run a cluster: config, roles, maintenance, upgrades |
| 4. Backup & restore | 9–11 | Restore to any point in time and prove it with a drill |
| 5. High availability | 12–15 | Build a 3-node Patroni cluster and survive a failover |
| 6. Programming | 16–18 | Write functions, procedures, triggers, views and scheduled jobs |
| 7. Performance | 19–21 | Find and fix the top slow queries with evidence |
| 8. Security | 22 | Harden a cluster: auth, TLS, RLS, auditing |
| Capstone | 23–24 | Deliver a documented production-grade platform |

Lab setup: one laptop with Docker or 3 small VMs (Rocky/Ubuntu), plus a sample database such as Pagila or the demo "airlines" DB from Postgres Professional. Keep a personal runbook (Git repo) of every command you learn.

## Personalized plan — Sherif

The plan shrinks the basics and front-loads internals plus a parallel Patroni/etcd troubleshooting track, because you already run Patroni in critical projects.

**Profile:** 25+ years in IT, system administrator and MySQL DBA. Has deployed Patroni clusters (3 etcd VMs, 3 PostgreSQL/Patroni VMs, 2 HAProxy VMs) in two large projects by following guides. Goal: design, deploy and maintain PostgreSQL for critical systems, and diagnose etcd/Patroni failures with confidence.

**Lab:** 3 Rocky Linux 9 VMs (pg1, pg2, pg3), no Docker. PostgreSQL 18 from the PGDG repo. From week 3, etcd + Patroni + PostgreSQL co-located on all 3 nodes; HAProxy on pg1 for the lab.

**Work repo:** [Sherif425/PostgreSQL\_DBA\_Professional\_Roadmap](https://github.com/Sherif425/PostgreSQL_DBA_Professional_Roadmap)

| Weeks | Main track | Patroni / etcd track |
| --- | --- | --- |
| 1 | PostgreSQL for MySQL DBAs: manual install on pg1, data directory, processes, MVCC lab (Assignment 1) | — |
| 2 | Object model vs MySQL: cluster, database, schema, tablespace, roles; PostgreSQL-only data types; views vs materialized views | — |
| 3–5 | Phase 2 Internals: MVCC, vacuum, WAL, checkpoints, buffers, locks | etcd fundamentals: Raft, leader election, quorum math, `etcdctl endpoint health/status`, member management, compaction, defrag, DB size quota, reading etcd logs |
| 6–8 | Phase 3 Administration on pg1, then on the cluster | Patroni internals: the DCS, leader key and TTL, `loop_wait`, `retry_timeout`, bootstrap, dynamic vs local config, `patronictl`, REST API endpoints |
| 9–11 | Phase 4 Backup & restore: pgBackRest on the Patroni cluster, PITR drills | Failure modes: etcd quorum loss and what the primary does (`failsafe_mode`), network partitions, `maximum_lag_on_failover`, `pg_rewind`, watchdog |
| 12–15 | Phase 5 HA: synchronous replication, HAProxy health checks via the Patroni REST API, PgBouncer, DR replica | Monthly chaos drills: kill etcd nodes, partition the network, fill disks, break replication |
| 16–18 | Phase 6 Programming (focus on PL/pgSQL vs MySQL stored programs) | Incident reviews from your real projects |
| 19–21 | Phase 7 Performance | Patroni + monitoring: alert rules for leader changes, lag, etcd health |
| 22 | Phase 8 Security (TLS for etcd, Patroni REST API and PostgreSQL) | — |
| 23–24 | Capstone on the 3 VMs | Final failover and restore exam |

**Three-layer troubleshooting method** (used in every HA incident): check etcd first (`etcdctl endpoint status --cluster -w table`, `journalctl -u etcd`), then Patroni (`patronictl list`, `curl http://node:8008/patroni`, `journalctl -u patroni`), then PostgreSQL (server log, `pg_stat_replication`). Build a timeline across all three logs before concluding.

**Suggested repo layout** (never commit passwords or keys; use `.example` files):

- `README.md` — progress table and links
- `journal/week-01.md`, `week-02.md` … — weekly entries
- `labs/phase-NN/` — SQL scripts, commands and findings per phase
- `configs/` — sanitized `postgresql.conf`, `pg_hba.conf`, `patroni.yml`, etcd config
- `runbook/` — daily checks, failover, restore, incident triage

**Assignments:**

- [ ] Assignment 1 (issued 7 Dec 2026): manual PostgreSQL 18 install on pg1 + MVCC / VACUUM lab, report the 5 sizes and answer the 4 questions

## Phase 1 — Foundations (weeks 1–2)

Goal: be comfortable inside a cluster before touching its internals.

- Install from the PGDG repositories (apt/dnf), then with Docker; learn `initdb`, `pg_ctl`, systemd units and the data directory layout (`base/`, `global/`, `pg_wal/`, `pg_xact/`).
- psql mastery: `\d` family, `\x`, `\timing`, `\watch`, `\gexec`, `.psqlrc`, `\copy`.
- Cluster → database → schema → object hierarchy; `search_path`; templates.
- SQL depth: joins, CTEs (incl. recursive), window functions, `UPSERT`, `MERGE`, `RETURNING`, `LATERAL`.
- Data types: numeric vs float, `timestamptz`, `jsonb`, arrays, ranges, `uuid` (`uuidv7()` since PG 18), enums, domains, generated columns.
- Constraints: PK, FK, unique, check, exclusion; identity columns vs sequences.
- Roles and privileges basics: `CREATE ROLE`, `GRANT`, default privileges, `pg_hba.conf` structure.

Lab: load Pagila, write 20 queries of rising difficulty, and solve the [PG Exercises](https://pgexercises.com) set.

Checkpoint: explain to your mentor the difference between a cluster, a database and a schema, and rebuild a dropped table from a `pg_dump` of one schema.

## Phase 2 — Internal architecture and how it drives maintenance (weeks 3–5)

Every routine DBA task traces back to one internal mechanism. Learn each mechanism together with the view that exposes it and the maintenance decision it drives.

| Internal component | What to understand | Observe it with | Maintenance it drives |
| --- | --- | --- | --- |
| Process model | Postmaster, backends (one per connection), checkpointer, background writer, WAL writer, autovacuum launcher/workers, I/O workers (PG 18+) | `pg_stat_activity`, `ps` | Connection limits, why a pooler (PgBouncer) is needed |
| Memory | `shared_buffers`, `work_mem`, `maintenance_work_mem`, `wal_buffers`, OS page cache | `pg_buffercache`, `EXPLAIN (ANALYZE, BUFFERS)` | Memory sizing, avoiding OOM and spills to disk |
| Storage layout | 8 KB pages, heap tuples, tuple header (xmin/xmax, ctid), TOAST, FSM and visibility map, forks | `pageinspect`, `pg_relation_size` | Bloat estimation, table/index size planning |
| MVCC & transactions | Snapshots, isolation levels, dead tuples, hint bits, commit log | `pg_stat_user_tables.n_dead_tup`, `pg_locks` | Why long transactions and idle-in-transaction sessions are dangerous |
| VACUUM & freezing | Dead-tuple cleanup, visibility map, 32-bit XID wraparound, freezing, autovacuum thresholds | `pg_stat_progress_vacuum`, `age(datfrozenxid)` | Autovacuum tuning, wraparound prevention, bloat removal (`REPACK` in PG 19, `pg_repack` before) |
| WAL | Write-ahead log records, LSNs, full-page writes, segments, archiving | `pg_waldump`, `pg_stat_wal`, `pg_current_wal_lsn()` | Crash recovery, PITR, replication, disk sizing of `pg_wal` |
| Checkpoints | Dirty-buffer flushing, `checkpoint_timeout`, `max_wal_size` | `pg_stat_checkpointer` (PG 17+), logs | I/O smoothing, recovery-time targets |
| Query processing | Parser → rewriter → planner → executor; statistics and cost model; join and scan types | `EXPLAIN`, `pg_stats` | `ANALYZE` scheduling, extended statistics, plan stability (`pg_plan_advice` in PG 19) |
| Locking | Table-level lock modes, row locks, lightweight locks, deadlocks | `pg_locks`, `pg_blocking_pids()`, wait events | Safe DDL in production (`lock_timeout`, `CONCURRENTLY`) |
| Catalogs | `pg_class`, `pg_attribute`, `pg_index`, `pg_namespace`, OIDs and relfilenodes | Direct catalog queries | Writing your own monitoring and audit scripts |

Core reading: [The Internals of PostgreSQL](https://www.interdb.jp/pg/) (Suzuki, free online) and [PostgreSQL Internals](https://postgrespro.com/community/books/internals) (Rogov, free PDF). Read one chapter, then reproduce it in the lab.

Lab: create bloat on purpose (mass `UPDATE`), watch it with `pageinspect` and `pgstattuple`, then remove it; force a checkpoint and read WAL with `pg_waldump`; simulate a lock queue behind an `ALTER TABLE`.

Checkpoint: draw the life of an `UPDATE` from client to disk, naming every process and file involved.

## Phase 3 — Administration (weeks 6–8)

Goal: own a cluster day to day with checklists, not guesswork.

- Configuration: `postgresql.conf`, `postgresql.auto.conf` (`ALTER SYSTEM`), `pg_settings` (context: reload vs restart), `include_dir`; baseline tuning with PGTune, then by measurement.
- Authentication: `pg_hba.conf` rules, SCRAM-SHA-256 (md5 is deprecated and now warns), peer/cert auth, OAuth (PG 18+).
- Roles: login vs group roles, predefined roles (`pg_monitor`, `pg_read_all_data`, `pg_maintain`), least privilege, ownership and `REASSIGN OWNED`.
- Logging: `log_line_prefix`, `log_min_duration_statement`, `log_lock_waits`, `log_autovacuum_min_duration`, `log_checkpoints`; analyze with pgBadger.
- Maintenance: autovacuum tuning per table, `VACUUM`/`ANALYZE` schedules, `REINDEX CONCURRENTLY`, bloat monitoring, `REPACK` (PG 19) or `pg_repack`.
- Space management: tablespaces, `pg_wal` growth causes (archiving failure, stale replication slots), disk alerts.
- Extensions: `pg_stat_statements`, `pgstattuple`, `pg_buffercache`, `pg_cron`, `pg_partman`, `pgaudit`, PostGIS awareness.
- Upgrades: minor (binary swap, restart) vs major (`pg_upgrade --link`, logical replication for near-zero downtime); read release notes for incompatibilities.
- Connection pooling: PgBouncer modes (session/transaction), sizing `max_connections`.

Daily / weekly / monthly checklist to build in your runbook:

1. Daily: backups succeeded, replication lag, disk and WAL usage, long-running and idle-in-transaction sessions, errors in logs.
2. Weekly: top queries from `pg_stat_statements`, bloat and unused indexes, autovacuum activity, XID age.
3. Monthly: restore drill, minor-version patching, capacity trend review, role and privilege audit.

Lab: upgrade a populated PG 17 cluster to 18 with `pg_upgrade`, then repeat via logical replication and compare downtime.

Checkpoint: hand your mentor the runbook and execute one item live.

## Phase 4 — Backup & restore (weeks 9–11)

A backup plan is defined by two numbers agreed with the business, RPO (data you may lose) and RTO (time to recover), and is only real once a restore has been tested.

| Method | Tool | Granularity | Best for | Limits |
| --- | --- | --- | --- | --- |
| Logical | `pg_dump` / `pg_restore` (custom or directory format, `-j` parallel), `pg_dumpall --globals-only` | Database, schema, table | Small DBs, migrations, object-level restore | Slow for large DBs; no PITR |
| Physical base backup | `pg_basebackup` (incremental since PG 17 + `pg_combinebackup`) | Whole cluster | Seeding replicas, simple full backups | Needs WAL to be consistent |
| Continuous archiving + PITR | `archive_command` / `archive_library`, `restore_command`, `recovery_target_time` | Any point in time | Production systems | Must monitor archiving |
| Backup managers | [pgBackRest](https://pgbackrest.org), [Barman](https://pgbarman.org), WAL-G | Cluster + PITR | Production standard: full/diff/incremental, compression, encryption, S3/Azure/GCS, retention | Learning curve |
| Snapshots | LVM/ZFS/cloud volume snapshots | Cluster | Very large DBs, fast clone | Must be crash-consistent; still needs WAL |

Reference plan template (adapt to your RPO/RTO):

1. pgBackRest with a dedicated repository host plus an offsite S3 copy (3-2-1 rule).
2. Weekly full, daily differential, continuous WAL archiving (RPO ≈ minutes).
3. Retention: 4 full backups plus all WAL between them; encrypted repository.
4. Logical `pg_dump` of critical schemas nightly for object-level recovery.
5. Monitoring: alert on archive failures (`pg_stat_archiver`), backup age and repository space.
6. Monthly restore drill to a scratch server, timed against the RTO; quarterly PITR drill to a chosen timestamp.
7. Run `pgbackrest verify` and `pg_amcheck` / data checksums (default on in PG 18) to detect silent corruption.
8. Document the restore procedure step by step so any on-call engineer can follow it.

Lab: drop a table at 10:15, then recover the cluster to 10:14 with PITR; restore one table from a logical dump; rebuild a replica from a pgBackRest backup.

Checkpoint: perform a timed PITR in front of your mentor using only your written procedure.

## Phase 5 — High availability & replication (weeks 12–15)

PostgreSQL ships the replication building blocks; automatic failover comes from external tooling, with Patroni as the de-facto standard on VMs and CloudNativePG on Kubernetes.

Building blocks to master first:

- Streaming (physical) replication: hot standby, `primary_conninfo`, replication slots, `hot_standby_feedback`, lag views (`pg_stat_replication`, `pg_stat_wal_receiver`).
- Synchronous vs asynchronous commit: `synchronous_standby_names` (FIRST/ANY quorum), `synchronous_commit` levels and their latency cost.
- Cascading replicas, delayed standbys (`recovery_min_apply_delay`) as protection against human error.
- Logical replication: publications/subscriptions, row filters and column lists, failover slots (PG 17+), sequence replication (PG 19); used for upgrades, migrations and partial copies.
- Promotion and rejoin: `pg_promote()`, timelines, `pg_rewind`.

| Option | Type | When to choose it |
| --- | --- | --- |
| [Patroni](https://patroni.readthedocs.io) + etcd + HAProxy/PgBouncer | Automatic failover with consensus store | Default choice for VMs and bare metal |
| [CloudNativePG](https://cloudnative-pg.io) | Kubernetes operator | PostgreSQL running on Kubernetes |
| repmgr | Replication manager with failover daemon | Simpler setups; less robust split-brain protection |
| pg\_auto\_failover | Monitor-based failover | Small 2–3 node clusters |
| Managed services (RDS/Aurora, Azure Flexible Server, Cloud SQL) | Provider-handled HA | When operations are outsourced; learn their limits |
| Multi-master (EDB PGD, pgEdge, Citus for sharding) | Distributed / scale-out | Geo-distributed writes or horizontal scale; added complexity |

Key concepts to be able to defend: split-brain and fencing, quorum, RPO/RTO per topology, client routing (virtual IP, HAProxy, `target_session_attrs=read-write` in libpq), and DR across data centers.

Lab: build 3 nodes with Patroni + etcd + HAProxy; kill the primary, measure failover time and data loss; reinstate the old primary with `pg_rewind`; add a delayed standby in a second "site".

Checkpoint: run a chaos session where your mentor breaks things and you recover.

## Phase 6 — Server-side programming (weeks 16–18)

PostgreSQL has no "events" object like MySQL or SQL Server Agent: scheduling is done with the `pg_cron` extension, DDL events with event triggers, and async signals with LISTEN/NOTIFY.

| Object | Learn | Typical DBA use | Watch out for |
| --- | --- | --- | --- |
| Functions | `CREATE FUNCTION` in SQL and PL/pgSQL; `RETURNS TABLE`/`SETOF`; volatility (`IMMUTABLE`/`STABLE`/`VOLATILE`); `STRICT`, `PARALLEL SAFE`; `SECURITY DEFINER` + fixed `search_path` | Reusable logic, functional indexes, monitoring helpers | Wrong volatility breaks indexes and plans |
| Procedures | `CREATE PROCEDURE`, `CALL`, `COMMIT`/`ROLLBACK` inside the body, `INOUT` params | Batch jobs: purge or archive in committed chunks | Cannot be called inside an outer transaction block if they commit |
| PL/pgSQL depth | Variables, `%TYPE`/`%ROWTYPE`, loops, cursors, dynamic SQL with `EXECUTE format()`, exceptions and `GET STACKED DIAGNOSTICS`, `RAISE` | All of the above | SQL injection in dynamic SQL; exception blocks cost subtransactions |
| Triggers | `BEFORE`/`AFTER`/`INSTEAD OF`, row vs statement level, `NEW`/`OLD`, transition tables, `WHEN` conditions | Audit trails, `updated_at`, data validation, history tables | Hidden cost on writes; cascading triggers |
| Event triggers | `ddl_command_start`, `ddl_command_end`, `sql_drop`, `table_rewrite`, `login` (PG 17+) | Block DDL in production, log schema changes | A broken login trigger can lock users out |
| Views | Simple and updatable views, `WITH CHECK OPTION`, `security_barrier`, `security_invoker` | Hide columns, stable API over changing tables | Dependency chains block `ALTER TABLE` |
| Materialized views | `CREATE MATERIALIZED VIEW`, `REFRESH ... CONCURRENTLY` (needs unique index) | Reporting and dashboards | Stale data; refresh cost; schedule refresh with `pg_cron` |
| Scheduled jobs | [pg\_cron](https://github.com/citusdata/pg_cron): `cron.schedule()`, `cron.job_run_details` | Nightly MV refresh, partition maintenance, purges | Runs on the primary only; monitor failures |
| LISTEN / NOTIFY | Channels, payloads | Cache invalidation, lightweight queues | Not durable |

Also learn: other PL languages (PL/Python, PL/Perl, PL/v8 awareness), unit testing with pgTAP, debugging with `plpgsql_check` and `RAISE NOTICE`, and keeping database code in version control with migrations (Flyway, Liquibase, Sqitch).

Lab: build an audit system: a generic trigger writing `jsonb` diffs to an audit table, an event trigger logging all DDL, a procedure that purges audit rows older than 90 days in 10k-row committed batches, a nightly `pg_cron` job running it, and a materialized view summarising activity per user.

Checkpoint: code review with your mentor focused on security (`SECURITY DEFINER`, injection) and performance (trigger overhead measured with `pgbench`).

## Phase 7 — Performance tuning & monitoring (weeks 19–21)

Tune by evidence: measure, change one thing, measure again.

- Query analysis: `EXPLAIN (ANALYZE, BUFFERS)`, reading plan nodes, row-estimate errors; visualise with [explain.dalibo.com](https://explain.dalibo.com) or [explain.depesz.com](https://explain.depesz.com); `auto_explain` for production.
- Workload view: `pg_stat_statements` (top total time, mean time, calls), wait events in `pg_stat_activity`, `pg_stat_io` (PG 16+).
- Indexing: B-tree, GIN, GiST, BRIN, hash; multicolumn order, partial, covering (`INCLUDE`), expression indexes; finding unused and duplicate indexes; HypoPG for what-if tests.
- Statistics: `default_statistics_target`, per-column targets, extended statistics (`CREATE STATISTICS`) for correlated columns.
- Partitioning: range/list/hash, partition pruning, `pg_partman` for time series, detaching old partitions instead of `DELETE`.
- Server tuning: memory parameters, `effective_cache_size`, `random_page_cost` on SSD, parallel query settings, `io_method` (PG 18), checkpoint and WAL tuning, Linux settings (huge pages, swappiness, filesystem, I/O scheduler).
- Benchmarking: `pgbench` with custom scripts; before/after reports.
- Monitoring stack: Prometheus + `postgres_exporter` + Grafana, or pgwatch, pganalyze, Percona PMM; alerting on lag, XID age, connections, disk, locks, replication slots.

Lab: take the 10 slowest queries from a `pgbench` or Pagila workload and cut total time by 50% with documented changes.

Checkpoint: present a before/after performance report to your mentor.

## Phase 8 — Security & compliance (week 22)

- Network and auth: listen only where needed, strict `pg_hba.conf`, SCRAM everywhere, TLS with `hostssl` and client certificates, LDAP/Kerberos/OAuth integration.
- Privileges: revoke `CREATE` on `public` (default since PG 15), separate owner/app/read-only roles, no superuser for applications.
- Row-level security (`CREATE POLICY`) and column privileges for multi-tenant data.
- Auditing with `pgaudit`; log connections and DDL.
- Encryption: TLS in transit, disk/volume encryption at rest, `pgcrypto` for column-level needs; encrypted backups.
- Patching cadence for CVEs: apply minor releases promptly; follow the [security page](https://www.postgresql.org/support/security/).
- Compliance awareness: CIS PostgreSQL Benchmark, GDPR data masking (`anon` extension).

Lab: harden a default install against the CIS Benchmark and document each deviation.

## Additional topics for a professional DBA

These separate a senior DBA from an operator; add them after the core phases or alongside the capstone.

- Automation & infrastructure as code: Ansible roles for install/config, Terraform for cloud instances, Bash/Python scripting for checks.
- PostgreSQL on Kubernetes: CloudNativePG, storage classes, backups to object storage.
- Cloud managed PostgreSQL: RDS/Aurora, Azure Flexible Server, Cloud SQL — parameter groups, what you lose (superuser, file access), cost tuning.
- Migrations to PostgreSQL: Oracle/SQL Server → PostgreSQL with ora2pg, AWS DMS, pgloader; PL/SQL to PL/pgSQL conversion. High demand in the job market.
- Zero-downtime schema changes: `lock_timeout`, `CREATE INDEX CONCURRENTLY`, adding `NOT NULL` via `NOT VALID` constraints, batching backfills.
- Corruption handling: data checksums, `amcheck`/`pg_amcheck`, recovering from a corrupted page, `zero_damaged_pages` as a last resort.
- Incident response: triage playbooks for "database is slow", disk full, XID wraparound warnings, replication broken; writing postmortems.
- Capacity planning: growth forecasting, connection and IOPS budgets, archiving and data-retention policies.
- Connection pooling and proxies at scale: PgBouncer, PgCat/Odyssey, HAProxy health checks.
- Scale-out: read replicas, sharding with Citus, partition-wise joins.
- Specialised extensions: PostGIS (geospatial), TimescaleDB (time series), pgvector (AI embeddings and vector search).
- Version upgrade strategy: staying within the 5-year support window, testing incompatibilities (e.g. PG 19 disables JIT by default and removes RADIUS auth).
- Soft skills: on-call discipline, change management, documentation, explaining trade-offs to developers and management.
- Certifications (optional, useful for CVs): EDB PostgreSQL Associate / Professional, Postgres Professional certification.

## Resources

Use the official documentation as the primary reference; use books and courses to give it structure.

| Resource | Type | Covers phases | Cost |
| --- | --- | --- | --- |
| [PostgreSQL Documentation](https://www.postgresql.org/docs/current/) — especially Parts III (Server Administration) and VII (Internals) | Official docs | All | Free |
| [Postgres Professional courses](https://postgrespro.com/education/courses): DBA1, DBA2, DBA3, QPT, DEV1, DEV2 | Video + slides + labs | 2–7 | Free |
| [The Internals of PostgreSQL](https://www.interdb.jp/pg/) — H. Suzuki | Online book | 2 | Free |
| [PostgreSQL Internals](https://postgrespro.com/community/books/internals) — E. Rogov | Book (PDF) | 2, 7 | Free |
| PostgreSQL Administration Cookbook — Riggs & Ciolli (Packt, latest edition) | Book | 3–5 | Paid |
| Mastering PostgreSQL — H.-J. Schönig (Packt, latest edition) | Book | 3–7 | Paid |
| PostgreSQL Query Optimization — Dombrovskaya, Novikov, Bailliekova (Apress, 2nd ed.) | Book | 7 | Paid |
| The Art of PostgreSQL — D. Fontaine | Book | 1, 6 | Paid |
| [pgBackRest user guide](https://pgbackrest.org/user-guide.html) | Tool docs | 4 | Free |
| [Patroni documentation](https://patroni.readthedocs.io) | Tool docs | 5 | Free |
| [Planet PostgreSQL](https://planet.postgresql.org) | Blog aggregator (Cybertec, Crunchy Data, EDB, depesz, pganalyze) | All | Free |
| [Postgres.FM](https://postgres.fm) | Weekly podcast | 3–7 | Free |
| [PG Exercises](https://pgexercises.com) | Interactive SQL practice | 1 | Free |

Community: the [PostgreSQL mailing lists](https://www.postgresql.org/list/) (pgsql-general, pgsql-admin, pgsql-performance), the PostgreSQL Slack and Discord, r/PostgreSQL, and conferences such as PGConf.EU and PGDay events (talks are published on YouTube).

## Mentoring plan

Pair the roadmap with a mentor (a senior DBA at work, a contact from a local [PostgreSQL User Group](https://www.postgresql.org/community/user-groups/), or a paid coach) and meet on a fixed rhythm.

- Weekly 45-minute 1:1: review the lab you did, one question you could not answer, and next week's goal.
- Phase-end checkpoint (every 2–4 weeks): a live demo of the checkpoint task listed in each phase; the mentor signs off before you move on.
- Monthly "break it" session: the mentor injects a failure (full disk, killed primary, dropped table, runaway query) and you recover while talking through your reasoning.
- Shadowing: sit in on real on-call incidents or change windows whenever possible.
- Learning journal: after each week, write 5 lines — what you learned, what broke, what to revisit.
- Give back from month 4: answer questions on the mailing lists or Slack, or write short blog posts; teaching exposes gaps fast.

### Capstone (weeks 23–24)

Deliver a production-grade platform and present it as you would to a hiring panel:

- [ ] 3-node Patroni cluster with HAProxy and PgBouncer
- [ ] pgBackRest with offsite repository, a documented and timed PITR drill
- [ ] Prometheus/Grafana monitoring with alerts for lag, XID age, disk, archiving and locks
- [ ] Hardened configuration (SCRAM, TLS, least-privilege roles, pgaudit)
- [ ] Audit and maintenance code: triggers, event trigger, purge procedure, `pg_cron` jobs, materialized view
- [ ] Major-version upgrade performed with minimal downtime
- [ ] Runbook covering daily checks, failover, restore and incident triage

Success looks like: you can recover any failure in the runbook without notes, explain each internal mechanism behind it, and justify every configuration value you set.

## Learning journal

One row per week; keep the detailed entry in `journal/week-NN.md` in the repo and link it here. The mentor sign-off column is filled at each phase checkpoint.

| Week | Dates | What I learned | What broke / confused me | To revisit | Mentor sign-off |
| --- | --- | --- | --- | --- | --- |
| 1 | 7–13 Dec 2026 | Baseline: MVCC — `DELETE` leaves dead tuples; `VACUUM` makes space reusable but does not shrink the file; partitioning is the design fix | Warm-up answer assumed the size drops after WAL/checkpoint flush (incorrect) | Results of Assignment 1 | Pending |
| 2 | 14–20 Dec 2026 |  |  |  |  |
| 3 | 21–27 Dec 2026 |  |  |  |  |
| 4 | 28 Dec 2026 – 3 Jan 2027 |  |  |  |  |

Weekly entry template (copy into the repo):

```markdown
# Week NN — <dates>
## Learned (5 lines max)
## Lab done (commands, results, link to labs/)
## What broke and how I fixed it
## Open questions for my mentor
## Next week's goal
```
