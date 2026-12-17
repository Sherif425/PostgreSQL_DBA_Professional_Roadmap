## PostgreSQL Tablespaces and materialized views are concepts in PostgreSQL that need some calrifications, would you elaborate on these two ?

Great! These are two important PostgreSQL concepts, especially for someone with your background in Linux administration, database administration, and Analytics Engineering.

I'll explain them from both perspectives:

- **DBA perspective:** How PostgreSQL stores and manages data.
- **Analytics Engineering perspective:** How these concepts affect analytical queries, data pipelines, and reporting.

We'll cover tablespaces first, then materialized views, and finish with practical SQL exercises.

# Part 1 — PostgreSQL Tablespaces

## 1. What is a tablespace?

A PostgreSQL tablespace is a logical name associated with a location in the filesystem where PostgreSQL can store database objects.

Let's start with a simple example.

Suppose you have a PostgreSQL server running on Linux:

```text
PostgreSQL Server
│
└── PostgreSQL Cluster
    │
    ├── analytics_db
    │   ├── raw
    │   ├── staging
    │   └── marts
    │
    └── application_db
        └── public
```

You already know that a PostgreSQL cluster contains databases, databases contain schemas, and schemas contain tables and other objects.

But where are the actual table data files stored on disk?

This is where tablespaces become relevant.

By default, PostgreSQL stores database objects inside its data directory, commonly referred to as `PGDATA`.

For example, on a Linux server, your data directory might be:

```text
/var/lib/pgsql/16/data/
```

The actual path depends on how PostgreSQL was installed and configured.

Within that directory, PostgreSQL manages its own internal storage structure.

Conceptually:

```text
/var/lib/pgsql/16/data/
│
├── base/
│   ├── ...
│
├── global/
│
├── pg_wal/
│
└── pg_tblspc/
```

Some important directories are:

| Directory | Purpose |
|---|---|
| `base/` | Contains relation files for databases using the default tablespace |
| `global/` | Contains cluster-wide system catalogs |
| `pg_wal/` | Contains PostgreSQL Write-Ahead Log files |
| `pg_tblspc/` | Contains symbolic links for user-defined tablespaces |

These are simplified descriptions; PostgreSQL has additional storage structures and rules.

Now imagine that your server has two physical storage devices:

```text
/dev/sda → Operating system and PostgreSQL installation
/dev/sdb → Fast SSD dedicated to database workloads
/dev/sdc → Large storage device for less frequently accessed data
```

You might want to place some database objects on the SSD and others on the larger storage device.

Tablespaces allow you to specify these storage locations.

**The essential idea is that a tablespace lets you control where PostgreSQL stores selected database objects without having to move the entire PostgreSQL cluster.**

---

## 2. Tablespace versus database versus schema

Let's connect this to our previous discussion.

Consider the following logical organization:

```text
PostgreSQL Cluster
│
├── Database: analytics_db
│   │
│   ├── Schema: raw
│   │   └── orders
│   │
│   ├── Schema: staging
│   │   └── stg_orders
│   │
│   └── Schema: marts
│       └── fact_orders
│
└── Database: application_db
    └── Schema: public
        └── users
```

This is the logical organization of the objects.

Now consider the physical storage:

```text
PostgreSQL Cluster
│
├── Default tablespace
│   └── Default storage location
│
├── fast_ssd
│   └── Fast SSD storage location
│
└── bulk_storage
    └── Large storage location
```

The logical organization and physical storage are related, but they are not the same thing.

For example, you could have:

```text
analytics_db
│
├── raw.orders
│   └── Stored in the default tablespace
│
├── staging.stg_orders
│   └── Stored in fast_ssd
│
└── marts.fact_orders
    └── Stored in fast_ssd
```

Notice that objects from different schemas can use the same tablespace.

Conversely, objects in the same schema can use different tablespaces.

**A schema organizes objects logically; a tablespace determines the storage location used by those objects.**

There is no requirement that each schema must have its own tablespace.

### One important qualification

A tablespace is defined at the PostgreSQL cluster level, but its contents are associated with databases and objects within those databases.

You can create a tablespace once and use it for objects in multiple databases within the same PostgreSQL cluster.

However, PostgreSQL does not let you directly query across those databases using ordinary SQL merely because they share a tablespace.

The tablespace is a storage mechanism, not a cross-database query mechanism.

---

## 3. How do you create a tablespace?

Let's assume you have a PostgreSQL server running on Rocky Linux.

You want to create a tablespace for analytical workloads.

First, prepare a dedicated directory.

For example:

```bash
sudo mkdir -p /data/postgresql/tablespaces/analytics
```

Then assign ownership to the operating-system account running PostgreSQL.

On a typical Rocky Linux installation, that account is `postgres`:

```bash
sudo chown postgres:postgres /data/postgresql/tablespaces/analytics
```

Ensure the directory has appropriate permissions and that the underlying filesystem is mounted and available.

The directory must satisfy PostgreSQL's tablespace requirements, including being empty when creating the tablespace.

Now connect to PostgreSQL as a database superuser or another appropriately privileged role.

Create the tablespace:

```sql
CREATE TABLESPACE fast_ssd
LOCATION '/data/postgresql/tablespaces/analytics';
```

This associates the logical tablespace name `fast_ssd` with that filesystem location.

You can inspect the existing tablespaces:

```sql
SELECT
    spcname AS tablespace_name,
    pg_tablespace_location(oid) AS location
FROM pg_tablespace;
```

You will see the built-in tablespaces as well as any user-defined tablespaces.

The default tablespace, `pg_default`, uses the cluster's normal database storage area. Its location is represented by an empty string in `pg_tablespace_location()`.

### Important security detail

Creating a tablespace is a privileged operation.

PostgreSQL generally requires superuser privileges to create one. A superuser can grant another role the `CREATE` privilege on an existing tablespace, allowing that role to create objects in it, subject to the relevant database permissions.

Also, PostgreSQL tablespace directories should be managed carefully. Don't manually move, delete, or modify their internal files while PostgreSQL is running.

---

## 4. How do you place a table in a tablespace?

Let's create a table in your new tablespace.

```sql
CREATE TABLE analytics.fact_sales (
    sale_id BIGINT GENERATED ALWAYS AS IDENTITY,
    sale_date DATE NOT NULL,
    product_id BIGINT NOT NULL,
    quantity INTEGER NOT NULL,
    revenue NUMERIC(14, 2) NOT NULL,
    PRIMARY KEY (sale_id)
)
TABLESPACE fast_ssd;
```

This tells PostgreSQL to create the table in `fast_ssd`.

You can also move an existing table:

```sql
ALTER TABLE analytics.fact_sales
SET TABLESPACE fast_ssd;
```

PostgreSQL moves the table's storage to the destination tablespace.

**Be careful:** Moving a table can require substantial I/O, temporary disk space, and locking. Plan the operation appropriately for production systems.

### What about indexes?

Indexes are database objects with their own physical storage.

You can place an index in a different tablespace from its table.

For example:

```sql
CREATE INDEX idx_fact_sales_sale_date
ON analytics.fact_sales (sale_date)
TABLESPACE fast_ssd;
```

Or move an existing index:

```sql
ALTER INDEX analytics.idx_fact_sales_sale_date
SET TABLESPACE fast_ssd;
```

This can be useful when different storage devices have different performance characteristics.

However, distributing tables and indexes across devices only helps when the underlying storage configuration and workload justify it.

---

## 5. Can you assign a default tablespace to a database?

Yes.

Suppose you create a database for analytics:

```sql
CREATE DATABASE analytics_db
TABLESPACE fast_ssd;
```

This sets `fast_ssd` as the database's default tablespace.

New objects created without an explicit tablespace generally use the database's default tablespace, unless another applicable setting or object-specific configuration determines otherwise.

You can inspect the database's default tablespace:

```sql
SELECT
    datname,
    dattablespace::regclass AS default_tablespace
FROM pg_database
WHERE datname = 'analytics_db';
```

A database's default tablespace does not mean that every object must reside there. Individual objects can be assigned to other tablespaces.

For example:

```sql
CREATE TABLE analytics.large_history (
    event_id BIGINT,
    event_time TIMESTAMP,
    payload JSONB
)
TABLESPACE bulk_storage;
```

The table can reside in `bulk_storage` even though the database defaults to `fast_ssd`.

### What about a schema?

PostgreSQL does not have a direct equivalent of assigning a tablespace to a schema such that every object created in that schema automatically inherits the tablespace.

You can configure tablespace defaults at the database and role level, and you can specify tablespaces for individual objects. A role's `default_tablespace` setting can override the database default for objects created by that role.

For example:

```sql
ALTER ROLE analytics_user
SET default_tablespace = 'fast_ssd';
```

This sets a default for that role's future sessions.

It does not move existing objects.

You should verify that the role has the necessary permissions on the tablespace and that the database configuration meets your requirements.

---

## 6. When should a DBA use tablespaces?

Let's examine realistic situations.

### Scenario A: Separate high-performance storage

Suppose your PostgreSQL server runs an application with heavy index lookups.

You have:

- A general-purpose disk for the operating system and ordinary database files.
- A high-performance SSD for frequently accessed indexes.

You might put selected indexes on the SSD.

However, you should measure the workload before making this decision. Modern storage systems may already provide sufficient performance without manually distributing indexes.

### Scenario B: Large historical tables

Suppose your analytical database contains five years of transaction history.

Recent transactions are queried frequently, while older records are rarely accessed.

You could place selected historical tables on a different storage volume.

However, **tablespaces do not automatically implement data tiering**. PostgreSQL will not move old records to slower storage simply because they are old.

You must explicitly design and manage the storage arrangement.

Partitioning, archival policies, and tablespaces may work together, depending on your requirements.

### Scenario C: Disk-capacity management

Suppose the filesystem containing your PostgreSQL data directory is almost full, but another mounted filesystem has plenty of capacity.

A tablespace can allow selected new objects to use the additional filesystem.

However, tablespaces do not automatically relocate existing objects, and they do not eliminate the need to monitor disk capacity.

The filesystem holding `PGDATA` still needs enough free space for other PostgreSQL operations, and the destination filesystem must also be monitored.

### Scenario D: Separating workloads

You could place selected large tables and indexes on storage with different performance characteristics.

This can help you manage storage capacity and I/O placement.

However, tablespaces alone do not isolate workloads, provide independent resource limits, or guarantee that one workload will not affect another.

### My recommendation for you

Given your Linux and PostgreSQL DBA background, I would learn tablespaces thoroughly but avoid introducing them into every PostgreSQL deployment.

For many applications, the default tablespace is sufficient.

Use custom tablespaces when you have a specific storage-management objective, a measured performance requirement, or a clear infrastructure constraint.

---

# Part 2 — PostgreSQL Materialized Views

Now let's move to the second concept.

Materialized views are especially useful for Analytics Engineering because they let you persist the results of queries.

## 7. First, understand an ordinary view

Suppose your e-commerce database contains a `sales.orders` table.

```sql
CREATE TABLE sales.orders (
    order_id BIGINT PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    order_date DATE NOT NULL,
    amount NUMERIC(12, 2) NOT NULL
);
```

You want to report daily revenue.

You create a view:

```sql
CREATE VIEW analytics.daily_revenue AS
SELECT
    order_date,
    SUM(amount) AS total_revenue
FROM sales.orders
GROUP BY order_date;
```

Now you can query it:

```sql
SELECT *
FROM analytics.daily_revenue;
```

The view looks like a table to the user, but an ordinary PostgreSQL view generally stores the query definition rather than a separate persisted copy of the query's result.

When you query the view, PostgreSQL expands its definition into the surrounding query and plans and executes the resulting query.

For example:

```sql
SELECT *
FROM analytics.daily_revenue
WHERE order_date >= DATE '2026-01-01';
```

PostgreSQL executes the underlying query as part of processing your request.

The optimizer may push filters into the underlying query where appropriate, so the exact amount of work depends on the query, available indexes, statistics, and execution plan.

**An ordinary view stores a query definition, not a separately maintained copy of its results.**

This is why an ordinary view generally reflects changes to its underlying data when you query it again.

---

## 8. What is a materialized view?

A materialized view stores the result of a query.

Let's use the same daily-revenue example.

```sql
CREATE MATERIALIZED VIEW analytics.daily_revenue_mv AS
SELECT
    order_date,
    SUM(amount) AS total_revenue
FROM sales.orders
GROUP BY order_date;
```

PostgreSQL executes the query and stores its results as a materialized database object.

You can query it:

```sql
SELECT *
FROM analytics.daily_revenue_mv;
```

Conceptually, the difference is:

**Ordinary view**

```text
Query
  |
  v
Execute underlying query
  |
  v
Return results
```

**Materialized view**

```text
Underlying tables
  |
  v
Execute query to build materialized view
  |
  v
Store the results
  |
  v
Subsequent queries read stored results
```

The second approach can reduce the cost of repeatedly executing an expensive query.

But there is an important trade-off: the stored results can become outdated.

PostgreSQL does not automatically update a materialized view every time its underlying tables change.

---

## 9. Let's demonstrate the difference

Imagine the source table contains:

| order_id | order_date | amount |
|---:|---|---:|
| 1 | 2026-12-01 | 100.00 |
| 2 | 2026-12-01 | 200.00 |
| 3 | 2026-12-02 | 150.00 |

Your ordinary view returns:

| order_date | total_revenue |
|---|---:|
| 2026-12-01 | 300.00 |
| 2026-12-02 | 150.00 |

Your materialized view initially returns the same results.

Now insert a new order:

```sql
INSERT INTO sales.orders
VALUES (
    4,
    101,
    DATE '2026-12-01',
    50.00
);
```

What happens?

### Query the ordinary view

```sql
SELECT *
FROM analytics.daily_revenue
ORDER BY order_date;
```

The result now includes:

| order_date | total_revenue |
|---|---:|
| 2026-12-01 | 350.00 |
| 2026-12-02 | 150.00 |

The underlying query is evaluated against the current source data.

### Query the materialized view

```sql
SELECT *
FROM analytics.daily_revenue_mv
ORDER BY order_date;
```

The materialized view still contains the previously stored results:

| order_date | total_revenue |
|---|---:|
| 2026-12-01 | 300.00 |
| 2026-12-02 | 150.00 |

Why?

Because the materialized view was populated before the new order was inserted.

Its stored data does not automatically change when the source table changes.

This behavior is intentional.

A materialized view trades automatic freshness for the ability to reuse persisted query results.

---

## 10. How do you refresh a materialized view?

PostgreSQL provides the `REFRESH MATERIALIZED VIEW` command.

Run:

```sql
REFRESH MATERIALIZED VIEW analytics.daily_revenue_mv;
```

PostgreSQL re-executes the materialized view's defining query and replaces its stored results.

Now:

```sql
SELECT *
FROM analytics.daily_revenue_mv
ORDER BY order_date;
```

The new order is included, so the first day's revenue is now 350.00.

The important sequence is:

```text
1. Insert new source data.
2. Existing materialized view remains unchanged.
3. Refresh the materialized view.
4. PostgreSQL recomputes its results.
5. Subsequent queries see the refreshed data.
```

### Does PostgreSQL refresh materialized views automatically?

No. PostgreSQL does not provide automatic incremental maintenance of ordinary materialized views when source tables change.

You must schedule or trigger refreshes yourself, using a suitable orchestration mechanism.

For example, a scheduled job might run:

```sql
REFRESH MATERIALIZED VIEW analytics.daily_revenue_mv;
```

You could schedule the refresh through an appropriate job scheduler or include it in a data pipeline.

But the refresh strategy should account for the cost of rebuilding the results, the required freshness, and the workload on the database.

---

## 11. A very important DBA detail: concurrent refreshes

A standard refresh:

```sql
REFRESH MATERIALIZED VIEW analytics.daily_revenue_mv;
```

can block concurrent readers of the materialized view while the refresh operation runs.

For some applications, that is acceptable.

For a reporting system that must remain readable during refreshes, PostgreSQL supports:

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY
    analytics.daily_revenue_mv;
```

This allows concurrent `SELECT` operations on the materialized view to continue while the refresh proceeds.

However, there is a requirement:

**The materialized view must have a qualifying unique index that uses only column names and includes all rows.**

For our example:

```sql
CREATE UNIQUE INDEX uq_daily_revenue_mv_date
ON analytics.daily_revenue_mv (order_date);
```

This works because the materialized view contains one row per `order_date`.

You can now run:

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY
    analytics.daily_revenue_mv;
```

A few important qualifications:

- The materialized view must already be populated.
- The unique index must meet PostgreSQL's requirements for concurrent refresh.
- A concurrent refresh cannot be used inside a transaction block.
- Concurrent refresh generally requires more work than a standard refresh and is not automatically faster.
- Only one refresh can run at a time for a particular materialized view.

For your DBA work, the distinction is important: concurrent refresh helps maintain read availability, but it does not make the refresh operation free or eliminate its resource requirements.

---

# Part 3 — When should you use a materialized view?

Let's compare ordinary views and materialized views.

| Characteristic | Ordinary view | Materialized view |
|---|---|---|
| Stores the query definition | Yes | Yes |
| Stores query results separately | No | Yes |
| Automatically reflects source-table changes when queried | Yes | No |
| Can reduce repeated computation | Sometimes, through query design and optimization, but it does not persist the result | Yes, when the stored result avoids expensive repeated computation |
| Requires refresh | No | Yes, to update its stored results |
| Can have indexes on its stored results | No ordinary indexes on the view itself | Yes |
| Storage overhead for persisted results | No separate result storage | Yes |
| Useful for expensive aggregations | Sometimes | Often |
| Useful when fresh data is essential | Often | Only with an appropriate refresh strategy |

Now let's explore three real-world use cases.

### Use case A: Expensive analytical aggregations

Suppose you have a `fact_sales` table with hundreds of millions of rows.

Your BI dashboard repeatedly calculates:

```sql
SELECT
    product_id,
    SUM(quantity) AS total_quantity,
    SUM(revenue) AS total_revenue
FROM marts.fact_sales
GROUP BY product_id;
```

If this aggregation is expensive and repeatedly requested, a materialized view may help:

```sql
CREATE MATERIALIZED VIEW marts.product_sales_summary AS
SELECT
    product_id,
    SUM(quantity) AS total_quantity,
    SUM(revenue) AS total_revenue
FROM marts.fact_sales
GROUP BY product_id;
```

You can index it:

```sql
CREATE UNIQUE INDEX uq_product_sales_summary
ON marts.product_sales_summary (product_id);
```

The BI tool can query the stored summary rather than recomputing the aggregation every time.

However, whether this improves performance depends on the query plans, source-table design, refresh frequency, and size of the stored result.

### Use case B: Dashboards that tolerate some delay

Suppose your business dashboard does not need second-by-second accuracy.

Refreshing the materialized view every 15 minutes might be acceptable.

Your pipeline could:

1. Load new transactions.
2. Transform the data.
3. Refresh the materialized view.
4. Allow the dashboard to read the refreshed results.

The dashboard might show data that is up to 15 minutes old, depending on the refresh schedule and pipeline execution.

The correct interval depends on the business's freshness requirements, not merely on what PostgreSQL allows.

### Use case C: Repeatedly joining expensive datasets

Suppose your reporting query joins several large tables and performs multiple aggregations.

You could persist the results in a materialized view and index the resulting columns.

This can simplify downstream queries and reduce repeated computation.

But it introduces another consideration: the materialized view becomes an additional data product that must be monitored, refreshed, and validated.

You should treat it as part of your data pipeline rather than as a set-and-forget performance trick.

---

# Part 4 — Materialized views versus dbt tables and incremental models

Since you're studying Analytics Engineering, this distinction is especially valuable.

At first glance, these concepts may seem similar because they all involve persisted data.

However, they serve somewhat different purposes.

| Feature | PostgreSQL materialized view | dbt table materialization | dbt incremental materialization |
|---|---|---|---|
| Stores results physically | Yes | Yes | Yes |
| Defined by a query or model | Yes | Yes | Yes |
| Automatically updated when source tables change | No | No | No |
| Typical rebuild behavior | Full refresh of stored results | Generally rebuilds the model's table when dbt runs | Processes selected new or changed records according to the model's logic |
| Incremental processing built into the mechanism | No | No | Yes, through the configured incremental strategy and model logic |
| Requires a pipeline or refresh mechanism | Yes | Yes | Yes |

A few nuances are important.

First, a PostgreSQL materialized view stores a query definition and its result, and PostgreSQL provides a dedicated refresh command.

Second, a dbt table is a physical table built by running a model. dbt manages its lifecycle through the configured materialization and execution process.

Third, dbt incremental models can process only selected records when properly configured. They require appropriate filtering and merge or insert logic, and they must handle late-arriving data and updates according to the model's requirements.

A PostgreSQL materialized view does not automatically become incremental simply because you refresh it regularly.

### Which should you use?

For a small reporting query in PostgreSQL, a materialized view may be a simple and effective solution.

For a larger Analytics Engineering project using dbt, I would generally consider:

- **Views:** For lightweight transformations or models that should reflect current source data.
- **Tables:** For transformations whose results should be persisted and rebuilt when the model runs.
- **Incremental models:** For large datasets where processing only new or changed records can reduce computation.
- **Materialized views:** For PostgreSQL-managed persisted query results that benefit from explicit refresh operations.

These options are not mutually exclusive. You can use materialized views in a PostgreSQL system that also uses dbt, provided you define ownership, refresh ordering, and data dependencies clearly.

---

# Part 5 — Can tablespaces and materialized views work together?

Yes. In fact, this is a useful way to connect both concepts.

Suppose your reporting workload relies on an expensive materialized view.

You can create it in a specific tablespace:

```sql
CREATE MATERIALIZED VIEW analytics.daily_revenue_mv
TABLESPACE fast_ssd
AS
SELECT
    order_date,
    SUM(amount) AS total_revenue
FROM sales.orders
GROUP BY order_date;
```

The materialized view's stored data is placed in `fast_ssd`.

You can also create its index in that tablespace:

```sql
CREATE UNIQUE INDEX uq_daily_revenue_mv_date
ON analytics.daily_revenue_mv (order_date)
TABLESPACE fast_ssd;
```

Now the logical and physical organization work together:

```text
PostgreSQL Cluster
│
└── analytics_db
    │
    └── analytics schema
        │
        └── daily_revenue_mv
            │
            ├── Stored results → fast_ssd
            │
            └── Unique index → fast_ssd
```

The materialized view determines **what data is persisted**.

The tablespace determines **where the stored data is located**.

These are separate concerns, and PostgreSQL lets you configure both.

One qualification: a materialized view's defining query does not determine the tablespace used by its source tables. The tablespace specified for the materialized view applies to its own stored result, not to the underlying tables it reads.

Also, putting a materialized view on faster storage does not automatically make its refresh faster. Refresh performance depends on the underlying query, source-table access, CPU, memory, I/O, indexing, and other factors.

---

# Part 6 — A practical lab

Let's finish with a hands-on exercise that combines these concepts.

You can perform the materialized-view exercises in your existing PostgreSQL environment. The tablespace exercise requires a suitable filesystem directory and sufficient privileges.

## Lab A: Compare a view and a materialized view

Create a test schema:

```sql
CREATE SCHEMA IF NOT EXISTS lab;
```

Create a source table:

```sql
CREATE TABLE lab.orders (
    order_id BIGINT PRIMARY KEY,
    order_date DATE NOT NULL,
    amount NUMERIC(12, 2) NOT NULL
);
```

Insert sample data:

```sql
INSERT INTO lab.orders
    (order_id, order_date, amount)
VALUES
    (1, DATE '2026-12-01', 100.00),
    (2, DATE '2026-12-01', 200.00),
    (3, DATE '2026-12-02', 150.00);
```

Create an ordinary view:

```sql
CREATE VIEW lab.daily_revenue AS
SELECT
    order_date,
    SUM(amount) AS total_revenue
FROM lab.orders
GROUP BY order_date;
```

Create a materialized view:

```sql
CREATE MATERIALIZED VIEW lab.daily_revenue_mv AS
SELECT
    order_date,
    SUM(amount) AS total_revenue
FROM lab.orders
GROUP BY order_date;
```

Query both:

```sql
SELECT *
FROM lab.daily_revenue
ORDER BY order_date;
```

```sql
SELECT *
FROM lab.daily_revenue_mv
ORDER BY order_date;
```

Both should initially return the same results.

### Your first task

Insert a new order:

```sql
INSERT INTO lab.orders
VALUES (
    4,
    DATE '2026-12-01',
    50.00
);
```

Then query both objects again.

Record the results and explain why they differ.

### Your second task

Refresh the materialized view:

```sql
REFRESH MATERIALIZED VIEW lab.daily_revenue_mv;
```

Query it again.

Explain what changed and why.

### Your third task

Create a unique index:

```sql
CREATE UNIQUE INDEX uq_daily_revenue_mv_date
ON lab.daily_revenue_mv (order_date);
```

Then try:

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY lab.daily_revenue_mv;
```

Observe the result and explain why the unique index is required.

---

## Lab B: Explore tablespaces

This exercise requires PostgreSQL superuser privileges or appropriate tablespace privileges, as well as operating-system access to a valid directory.

First, inspect your current tablespaces:

```sql
SELECT
    spcname,
    pg_tablespace_location(oid) AS location
FROM pg_tablespace;
```

Next, identify the default tablespace for your database:

```sql
SELECT
    datname,
    dattablespace::regclass AS default_tablespace
FROM pg_database
WHERE datname = current_database();
```

If you have permission to create a tablespace and have prepared an appropriate directory, create one:

```sql
CREATE TABLESPACE lab_space
LOCATION '/path/to/your/tablespace_directory';
```

Replace the example path with a real, empty directory that PostgreSQL can access. Do not use a directory inside an actively managed PostgreSQL data directory unless you have deliberately designed and validated that storage arrangement.

Now create a table:

```sql
CREATE TABLE lab.orders_in_tablespace (
    order_id BIGINT PRIMARY KEY,
    order_date DATE NOT NULL,
    amount NUMERIC(12, 2) NOT NULL
)
TABLESPACE lab_space;
```

Inspect the table's assigned tablespace:

```sql
SELECT
    schemaname,
    tablename,
    tablespace
FROM pg_tables
WHERE schemaname = 'lab'
  AND tablename = 'orders_in_tablespace';
```

An important detail: the `tablespace` column in `pg_tables` can be `NULL` when the table uses its database's default tablespace. Therefore, a `NULL` value does not mean the table has no physical storage location.

You can inspect the actual relation's tablespace assignment through PostgreSQL's catalogs:

```sql
SELECT
    n.nspname AS schema_name,
    c.relname AS relation_name,
    COALESCE(
        NULLIF(t.spcname, ''),
        'database default'
    ) AS assigned_tablespace
FROM pg_class AS c
JOIN pg_namespace AS n
    ON n.oid = c.relnamespace
LEFT JOIN pg_tablespace AS t
    ON t.oid = c.reltablespace
WHERE n.nspname = 'lab'
  AND c.relname = 'orders_in_tablespace';
```

You should see `lab_space` as the assigned tablespace.

If you don't have permission to create tablespaces on your local system, you can still complete the materialized-view lab and inspect the built-in tablespaces. There is no need to modify your production database or filesystem just to learn the concepts.

---

# Final summary

Let's consolidate everything.

| Concept | What it is | Primary purpose |
|---|---|---|
| Database | A logical database within a PostgreSQL cluster | Separates database-level namespaces and configuration |
| Schema | A namespace within a database | Organizes database objects and supports access control |
| Tablespace | A logical name associated with a physical storage location | Controls where database objects are stored |
| View | A stored query definition | Provides a reusable query interface |
| Materialized view | A stored query definition plus persisted results | Avoids repeatedly computing certain query results |

The two most important distinctions to remember are:

**Tablespace = physical storage organization.**

**Materialized view = persisted query results.**

For your DBA work, tablespaces are most useful when you have a concrete storage-management requirement.

For your Analytics Engineering work, materialized views are particularly useful when you need to accelerate repeated, expensive queries and can tolerate the maintenance and freshness trade-offs.

And one final DBA principle: **never assume that a feature improves performance simply because it exists.** Measure the workload, understand the execution plan, and determine whether the feature solves an actual problem before introducing it into production.