# PostgreSQL Schemas vs. MySQL Databases and Schemas

## Introduction

In PostgreSQL, one database can contain multiple schemas. In MySQL, **database** and **schema** are effectively synonyms. The most useful way to understand the difference is to examine why PostgreSQL separates databases from schemas, what problems that separation solves, and when to use each level in a real production environment.

---

## 1. Understand the hierarchy

### MySQL: Database = Schema

Imagine a MySQL server hosting an e-commerce application:

```text
MySQL Server
│
├── ecommerce
│   ├── customers
│   ├── orders
│   ├── products
│   └── payments
│
├── analytics
│   ├── daily_sales
│   └── customer_metrics
│
└── inventory
    ├── warehouses
    └── stock_movements
```

Each database contains its tables and other database objects.

```sql
CREATE DATABASE ecommerce;
```

In MySQL, this is equivalent to:

```sql
CREATE SCHEMA ecommerce;
```

You can access a table using its fully qualified name:

```sql
SELECT *
FROM ecommerce.customers;
```

Here, `ecommerce` identifies the database (or schema), and `customers` identifies the table.

**Key point:** MySQL doesn't provide PostgreSQL's separate, general-purpose schema namespace inside each database. Its database name already serves that purpose.

### PostgreSQL: Database → Schema → Table

PostgreSQL introduces another organizational level:

```text
PostgreSQL Server (Cluster)
│
├── ecommerce_db
│   ├── sales
│   │   ├── customers
│   │   ├── orders
│   │   └── payments
│   │
│   ├── inventory
│   │   ├── products
│   │   ├── warehouses
│   │   └── stock_movements
│   │
│   ├── analytics
│   │   ├── daily_sales
│   │   └── customer_metrics
│   │
│   └── public
│       └── application_settings
│
└── reporting_db
    ├── public
    │   └── reports
    └── finance
        └── monthly_revenue
```

Here, `ecommerce_db` is a database containing multiple schemas. Each schema can contain tables and other objects, including views, functions, and data types.

Create a database:

```sql
CREATE DATABASE ecommerce_db;
```

Connect to it, then create schemas:

```sql
CREATE SCHEMA sales;
CREATE SCHEMA inventory;
CREATE SCHEMA analytics;
```

Create tables:

```sql
CREATE TABLE sales.customers (
    customer_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL
);

CREATE TABLE inventory.products (
    product_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    quantity INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE analytics.daily_sales (
    sales_date DATE PRIMARY KEY,
    total_revenue NUMERIC(14, 2) NOT NULL
);
```

You can query a table with its schema-qualified name:

```sql
SELECT *
FROM sales.customers;
```

The two-part name identifies the schema and table. The database is selected when you connect to PostgreSQL, for example:

```bash
psql -d ecommerce_db
```

You don't normally include the database name in a PostgreSQL table reference.

**Important:** PostgreSQL schemas are organizational namespaces, not separate databases. Objects in different schemas can interact, subject to permissions and other database rules.

---

## 2. Why does PostgreSQL support multiple schemas?

### Benefit 1: Organize objects by application domain

Imagine a business application with these components:

- Sales
- Inventory
- Finance
- Human resources
- Analytics

Putting everything into one schema can work, but the organization becomes less intuitive as the application grows:

```text
ecommerce_db
└── public
    ├── customers
    ├── orders
    ├── payments
    ├── products
    ├── warehouses
    ├── employees
    ├── payroll
    ├── daily_sales
    └── monthly_revenue
```

Alternatively, group objects by business domain:

```text
ecommerce_db
├── sales
│   ├── customers
│   ├── orders
│   └── payments
├── inventory
│   ├── products
│   └── warehouses
├── hr
│   ├── employees
│   └── payroll
└── analytics
    ├── daily_sales
    └── monthly_revenue
```

This gives the database a clearer logical structure. DBAs can identify which domain owns a table, developers can find objects more easily, and documentation becomes easier to understand.

#### Why not create a separate database for every domain?

You could create `sales_db`, `inventory_db`, `hr_db`, and `analytics_db`. However, that introduces additional separation and potentially more operational complexity.

When schemas belong to the same database, ordinary SQL queries can join tables across schemas:

```sql
SELECT
    c.customer_id,
    p.payment_id,
    p.amount
FROM sales.customers AS c
JOIN sales.payments AS p
    ON p.customer_id = c.customer_id;
```

You can also join tables from different schemas:

```sql
SELECT
    o.order_id,
    p.product_name
FROM sales.orders AS o
JOIN inventory.products AS p
    ON p.product_id = o.product_id;
```

Both schemas must belong to the database to which the session is connected, and the role must have the necessary privileges.

**Practical lesson:** Use schemas to organize related components that need to work together within one database. Use separate databases when you need a stronger boundary between workloads or applications.

### Benefit 2: Avoid naming conflicts across applications

Imagine a PostgreSQL database hosts two applications:

1. An e-commerce application.
2. A customer-support application.

Both applications need a table called `users`. You cannot create two ordinary tables with the same name in the same schema, but you can put them in separate schemas:

```sql
CREATE SCHEMA ecommerce;
CREATE SCHEMA support;
```

```sql
CREATE TABLE ecommerce.users (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);

CREATE TABLE support.users (
    user_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(100) NOT NULL
);
```

Query them independently:

```sql
SELECT * FROM ecommerce.users;
SELECT * FROM support.users;
```

Although both tables are named `users`, PostgreSQL distinguishes them by their schema-qualified names.

The conceptual identity is:

```text
database.schema.object
```

For ordinary table access, the database is already determined by the connection, so you generally write:

```text
schema.table
```

This can reduce naming conflicts without requiring a separate database for each application. However, schemas do not provide complete application isolation: permissions, connections, resource consumption, and other operational concerns still matter.

### Benefit 3: Implement logical permission boundaries

Schemas can help DBAs organize objects according to their business purpose and access requirements.

For example:

| Team | Responsibility | Typical access |
|---|---|---|
| Sales | Customer orders | Read and modify sales data |
| Analytics | Business reporting | Read business data |
| Inventory | Product and stock management | Modify inventory data |

Create schemas and roles:

```sql
CREATE SCHEMA sales;
CREATE SCHEMA inventory;
CREATE SCHEMA analytics;

CREATE ROLE sales_app LOGIN;
CREATE ROLE inventory_app LOGIN;
CREATE ROLE analytics_app LOGIN;
```

Grant schema access:

```sql
GRANT USAGE ON SCHEMA sales TO sales_app;
GRANT USAGE ON SCHEMA inventory TO inventory_app;
GRANT USAGE ON SCHEMA analytics TO analytics_app;
```

`USAGE` allows a role to access objects in a schema when it also has the necessary privileges on those objects. It does **not** automatically grant permission to read or modify tables.

Grant the sales application privileges on existing tables:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA sales
TO sales_app;
```

Grant the analytics application read-only access to existing sales tables:

```sql
GRANT USAGE ON SCHEMA sales TO analytics_app;

GRANT SELECT
ON ALL TABLES IN SCHEMA sales
TO analytics_app;
```

These commands apply to existing tables. To handle future tables, configure default privileges for the role that creates them. For example, if `sales_owner` creates future tables:

```sql
ALTER DEFAULT PRIVILEGES
FOR ROLE sales_owner
IN SCHEMA sales
GRANT SELECT ON TABLES TO analytics_app;
```

This configures the default `SELECT` privilege for tables subsequently created by `sales_owner` in the `sales` schema.

**Important distinction:** A schema is not a security boundary by itself. Protection comes from privileges and ownership. A role with sufficient privileges can access objects across multiple schemas in the same database.

### Benefit 4: Separate raw, staging, and reporting data

Schemas are especially useful for Data Engineering and Analytics Engineering workflows.

Imagine building an ETL pipeline that loads data from an e-commerce application into PostgreSQL:

```text
analytics_db
├── raw
│   ├── customers
│   ├── orders
│   └── payments
├── staging
│   ├── stg_customers
│   ├── stg_orders
│   └── stg_payments
├── marts
│   ├── dim_customers
│   ├── dim_products
│   ├── fact_orders
│   └── fact_payments
└── reporting
    ├── daily_revenue
    └── monthly_sales
```

Each schema represents a logical layer of the pipeline.

#### The `raw` schema

Contains data as it arrives from the source system:

```sql
CREATE SCHEMA raw;

CREATE TABLE raw.orders (
    order_id BIGINT,
    customer_id BIGINT,
    order_date TIMESTAMP,
    amount NUMERIC(12, 2)
);
```

The raw layer aims to preserve source data and its ingestion history according to the pipeline's design.

#### The `staging` schema

Contains cleaned and standardized data:

```sql
CREATE SCHEMA staging;

CREATE TABLE staging.stg_orders AS
SELECT
    order_id,
    customer_id,
    order_date::DATE AS order_date,
    amount
FROM raw.orders
WHERE order_id IS NOT NULL;
```

This illustrates a transformation, not a complete production staging strategy. A real pipeline may also need incremental loading, duplicate handling, validation, lineage, and careful data-type management.

#### The `marts` schema

Contains business-oriented models, such as a fact table with order-level measures and foreign keys to customer and product dimensions:

```sql
CREATE SCHEMA marts;
```

#### The `reporting` schema

Contains views or tables designed for BI tools and business consumers:

```sql
CREATE SCHEMA reporting;

CREATE VIEW reporting.daily_revenue AS
SELECT
    order_date,
    SUM(amount) AS total_revenue
FROM marts.fact_orders
GROUP BY order_date;
```

This example assumes that `marts.fact_orders` has `order_date` and `amount` columns.

A BI application can query:

```sql
SELECT *
FROM reporting.daily_revenue;
```

**For Analytics Engineering, schemas provide a convenient way to represent `raw → staging → marts → reporting` inside one PostgreSQL database.**

You could use separate databases for these layers, but that introduces additional boundaries and data-movement considerations. For larger systems, separate databases or platforms may be appropriate for workload isolation, security, scaling, or operational reasons.

### Benefit 5: Support parallel application versions or migrations

Schemas can help when an application is evolving:

```text
application_db
├── app_v1
│   ├── customers
│   └── orders
└── app_v2
    ├── customers
    └── orders
```

Both versions can have tables with the same names:

```sql
SELECT * FROM app_v1.orders;
SELECT * FROM app_v2.orders;
```

This can be useful for:

- Comparing old and new data models.
- Testing migrations.
- Running validation queries.
- Developing a replacement application.
- Managing a controlled transition between versions.

Schemas alone do not provide version isolation. If both schemas contain copies of the same business data, a process is needed to keep them consistent or deliberately allow them to diverge. Application deployments also require attention to data migration, compatibility, permissions, and rollback procedures.

Think of schemas as an organizational tool that can support versioning strategies—not as a complete version-control mechanism.

---

## 3. PostgreSQL's `search_path`

PostgreSQL can search multiple schemas automatically.

Suppose the database contains:

```text
ecommerce_db
├── sales
│   └── orders
└── inventory
    └── products
```

Normally, you access the table with a schema-qualified name:

```sql
SELECT * FROM sales.orders;
```

Set the schema search path:

```sql
SET search_path TO sales, inventory;
```

PostgreSQL now searches `sales` first and `inventory` second when resolving unqualified object names. You can query:

```sql
SELECT * FROM orders;
```

Inspect the current setting:

```sql
SHOW search_path;
```

The default is commonly:

```text
"$user", public
```

The `$user` entry refers to a schema matching the current database role, if one exists.

You can configure a default search path for a role:

```sql
ALTER ROLE analytics_app
SET search_path TO analytics, public;
```

This becomes the setting for new sessions for that role, subject to other connection settings.

### Why search-path ordering matters

Suppose both schemas contain a table named `orders`:

```text
sales.orders
inventory.orders
```

With this path:

```sql
SET search_path TO sales, inventory;
```

the query:

```sql
SELECT * FROM orders;
```

resolves to `sales.orders`.

If you change the path:

```sql
SET search_path TO inventory, sales;
```

the same query resolves to `inventory.orders`.

The SQL text has not changed, but the referenced table has.

This can cause bugs and can introduce security risks if untrusted users can create objects in schemas that appear in another user's search path.

For production code, explicitly qualifying important table references can make queries easier to reason about:

```sql
SELECT * FROM sales.orders;
```

The search path is convenient, but it should be configured deliberately.

---

## 4. PostgreSQL vs. MySQL: A direct comparison

| Feature | PostgreSQL | MySQL |
|---|---|---|
| Database contains schemas | Yes | Database and schema are synonymous |
| Database contains tables | Through schemas | Yes, directly within the database/schema namespace |
| Multiple schemas in one database | Yes | No separate schema level |
| Same table name in different schemas of one database | Yes | Use different databases for the equivalent namespace separation |
| Schema-level privileges | Yes | Database/schema-level privileges are available |
| Table-level privileges | Yes | Yes |
| Query across schemas in the same database | Yes | Queries can reference different databases on the same server, subject to privileges |
| Ordinary cross-database joins | Not directly through ordinary SQL | Supported between accessible databases on the same server |
| Configurable schema search path | Yes | Uses the selected database and object qualification rules; no equivalent PostgreSQL-style schema search path |
| Schema-based logical organization | Yes | Usually achieved with separate databases/schemas |

MySQL also provides useful privilege granularity. It would be incorrect to conclude that MySQL lacks meaningful access control simply because it does not provide a separate schema level.

The principal difference is **how the namespace and database boundaries are modeled**.

---

## 5. Why not use separate PostgreSQL databases instead?

Consider a company with three business domains: Sales, Inventory, and Analytics.

### Design A: One database, multiple schemas

```text
PostgreSQL Cluster
└── company_db
    ├── sales
    ├── inventory
    └── analytics
```

### Design B: Multiple databases

```text
PostgreSQL Cluster
├── sales_db
├── inventory_db
└── analytics_db
```

Neither design is universally superior. The choice depends on how strongly you need to separate the workloads.

| Consideration | One database, multiple schemas | Multiple databases |
|---|---|---|
| Logical organization | Excellent | Excellent |
| Ordinary SQL joins across domains | Straightforward | Not directly available through ordinary cross-database SQL |
| Schema-level access control | Yes | Database-level separation plus object privileges |
| Independent database ownership and configuration | Less separation | Greater separation |
| Independent database backup and restore | Not at the individual-schema level with ordinary database backup/restore workflows | More straightforward at the database level |
| Connection configuration | One database connection can access permitted schemas | Clients select the appropriate database |
| Isolation between applications | Logical separation | Stronger database-level separation, but not complete resource or security isolation |
| Operational complexity | Often simpler for closely related domains | Can be higher, depending on architecture |

A few qualifications are important:

1. **Schemas do not isolate resource consumption.** Applications using different schemas in the same database still share the database's underlying server resources.
2. **Schemas are not independent backup units in PostgreSQL's ordinary `pg_dump` database-backup workflow.** You can use options such as `pg_dump --schema=sales` to export a schema's objects, but a schema-only dump is not necessarily a self-contained backup of all dependencies.
3. **Separate databases in the same PostgreSQL cluster are not equivalent to separate servers.** They still share the cluster's PostgreSQL instance and hardware resources.

### Practical recommendation

- Use **one database with multiple schemas** when the domains belong to the same application or analytical platform, need to interact frequently, and benefit from shared database-level management.
- Consider **separate databases** when you need clearer database-level separation, independent database-level backup and restore operations, or different database configuration and operational requirements.
- Consider **separate PostgreSQL clusters or servers** when you need stronger workload isolation, independent availability boundaries, or independent scaling.

The right choice depends on your isolation requirements—not simply on how many business domains exist.

---

## 6. Applying schemas to an Analytics Engineering project

For a PostgreSQL-based analytics platform using dbt, a useful starting point is one database named `analytics_db`:

```text
analytics_db
├── raw
│   └── Source data
├── staging
│   └── Cleaned and standardized data
├── intermediate
│   └── Reusable transformation models
├── marts
│   ├── dim_customers
│   ├── dim_products
│   ├── fact_orders
│   └── fact_payments
└── reporting
    ├── daily_sales
    └── monthly_revenue
```

This organization corresponds naturally to a transformation pipeline.

### How dbt fits in

dbt models are commonly materialized as views or tables in database schemas, depending on configuration. You can configure different groups of models to use different schemas—for example, `staging` for staging models and `marts` for business-facing models.

A model's logical folder does **not** automatically determine its PostgreSQL schema; the actual schema depends on dbt configuration and materialization behavior.

A possible responsibility split is:

- The ingestion process writes to `raw`.
- dbt transforms data in `staging`, `intermediate`, and `marts`.
- BI tools query `reporting` or approved views in `marts`.
- Analysts receive read-only access to relevant schemas.

This provides a clear structure without requiring a separate database for every transformation layer.

Later, you can apply similar logical-organization principles in a cloud warehouse such as Amazon Redshift, while accounting for that platform's specific implementation and operational trade-offs.

---

## 7. Hands-on exercise

Use a local PostgreSQL environment to explore schemas through SQL execution.

### Step 1: Create a test database

Run this from an existing database connection:

```sql
CREATE DATABASE schema_lab;
```

Connect to it:

```bash
psql -d schema_lab
```

If you use a graphical client, open a connection or query tab against `schema_lab`.

### Step 2: Create two schemas

```sql
CREATE SCHEMA sales;
CREATE SCHEMA inventory;
```

### Step 3: Create identically named tables

```sql
CREATE TABLE sales.products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(100)
);
```

```sql
CREATE TABLE inventory.products (
    product_id INTEGER PRIMARY KEY,
    product_name VARCHAR(100)
);
```

Both statements should succeed because PostgreSQL treats `sales.products` and `inventory.products` as different objects.

### Step 4: Insert different data

```sql
INSERT INTO sales.products
VALUES
    (1, 'Laptop'),
    (2, 'Monitor');
```

```sql
INSERT INTO inventory.products
VALUES
    (1, 'Keyboard'),
    (2, 'Mouse');
```

### Step 5: Query each schema

```sql
SELECT * FROM sales.products;
```

```sql
SELECT * FROM inventory.products;
```

Observe that the tables have the same structure and primary-key values but contain different data.

### Step 6: Explore the search path

```sql
SHOW search_path;
```

Then run:

```sql
SET search_path TO sales, inventory;
```

Query the unqualified table name:

```sql
SELECT * FROM products;
```

**Question:** Which table does PostgreSQL return?

Next, reverse the order:

```sql
SET search_path TO inventory, sales;
```

Run the same query again:

```sql
SELECT * FROM products;
```

**Question:** Why did the results change even though the query remained identical?

### Step 7: Inspect the schemas

```sql
SELECT
    table_schema,
    table_name
FROM information_schema.tables
WHERE table_schema IN ('sales', 'inventory')
ORDER BY table_schema, table_name;
```

This shows how PostgreSQL represents the distinction between schemas and tables.

---

## 8. Final takeaways

Your intuition about MySQL is reasonable: its simpler database/schema model is convenient and works well for many applications.

PostgreSQL introduces a separate schema layer because it provides additional flexibility for organizing objects, avoiding naming conflicts, managing access, and building multiple logical components within one database.

Remember:

- **MySQL:** Database and schema are synonyms.
- **PostgreSQL:** A database contains schemas, and schemas contain tables and other objects.
- **PostgreSQL schemas:** Provide logical organization and namespace separation, with access controlled through privileges.
- **PostgreSQL databases:** Provide a stronger organizational boundary than schemas, including separation of ordinary SQL query namespaces and database-level backup/restore workflows.
- **Schemas are not automatically a performance optimization.** Putting tables into separate schemas does not inherently make queries faster. Their primary value is organizational, administrative, and access-control flexibility.

For Data Engineering and Analytics Engineering, become comfortable with PostgreSQL schemas early. They are particularly useful for separating raw data, staging transformations, analytical models, and reporting objects.

## Further reading

- [PostgreSQL Documentation: Schemas](https://www.postgresql.org/docs/current/ddl-schemas.html)
- [MySQL Reference Manual: Glossary](https://dev.mysql.com/doc/refman/8.4/en/glossary.html)
