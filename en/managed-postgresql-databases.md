# Multiple Databases in PostgreSQL

Inside a PostgreSQL instance, more databases can be opened next to the main database the instance was created with. Each extra database has its own user and password, and that user can reach only its own database. Extra databases share the instance's plan, backups and connections, so applications that should be kept apart can each get a database of their own without a new instance for each.

> **Note:** Extra databases are available to every organization. If the **Databases** card says "Creating more databases is not available for your organization. The existing ones keep working.", opening new databases has been turned off for your organization: the databases already opened keep working, and you can open a [support ticket](support-tickets.md) to ask about it.

---

## How It Works

Each extra database is opened together with a user of the same name, and that user owns the database: a database opened as `reports` has the username `reports`. Komuta generates the password.

The databases are closed to each other:

- An extra database's user can connect only to its own database; it can connect neither to the main database nor to the other extra databases.
- The main database's user can't connect to the extra databases.

An extra database's user owns its database: it can create schemas, tables, indexes, views, functions and triggers, run any data operation and use the pre-installed extensions. It can't create roles or databases, and it isn't the server's superuser. The [pre-installed extensions](managed-postgresql.md#pre-installed-extensions) come installed in extra databases too.

### What's separate, what's shared

- **Each database's own:** its data, its username and password, its read-only users, and its query statistics on the **Insights** tab.
- **Shared by the instance:** the plan (CPU, memory and disk), the connection address and port, network access (access mode and IP allowlist), server connections, backups and restores, query limits, monitoring and alerts.

Because the disk is shared, all databases switch to read-only mode together when disk usage reaches the threshold (see [Disk Layout and Fill State](managed-postgresql.md#disk-layout-and-fill-state)).

Extra databases aren't billed separately; the instance's plan and price stay the same.

### How many databases can be opened?

An instance holds at most **5** databases, the main one included. The counter in the header of the **Databases** card (for example `2 / 5`) shows how many are open and the limit. The limit is worked out from the plan and is 5 on every plan today. Once the limit is reached, one has to be deleted before a new one can be opened.

### How connections are shared

Applications reach the database through a connection pool (see [Connection and Memory Limits](managed-postgresql.md#connection-and-memory-limits)). While there's only one database, the pool isn't split and the main database uses all of it. When a second database is opened, Komuta splits the pool's server connections evenly between the databases and gives every database the same upper limit. A busy database can't use up the others' connections this way: once a database reaches its limit, its new transactions wait in the pool until one of its own connections frees up.

Each database's share gets smaller as databases are opened and larger as they're deleted. The card shows each database's current share, and the create dialog shows the current share and what it drops to with the new database. On single-server plans, the most server connections one database can use at once:

| Plan RAM | 1 database | 2 databases | 3 databases | 4 databases | 5 databases |
|---|---|---|---|---|---|
| 512 MB | 20 | 18 | 12 | 9 | 7 |
| 1 GB | 30 | 23 | 15 | 11 | 9 |
| 2 GB and above | 55–86 | 43 | 28 | 21 | 17 |

At 2 GB and above, a single database's share is between 55 and 86 depending on the plan's vCPU count. These numbers are lower than the database connection limit in the [Connection and Memory Limits](managed-postgresql.md#connection-and-memory-limits) table, because part of that limit is set aside for the superuser and the platform's own connections. On high-availability plans the pool is split across two servers, so the values differ (with two or more databases, up to two connections lower); the card and the create dialog show the exact number.

The limit on client connections that applications can open isn't split; the clients of all databases share it. When the plan changes, the shares are worked out again from the new plan's connections.

> **Warning:** The moment the first extra database is opened, the main database's share gets smaller too; on a 2 GB single-server plan, for example, it drops from 55–86 to 43 server connections. The create dialog shows both numbers before you open the database. If the main database runs many transactions at the same time, take this into account before opening the first extra database.

---

## Opening a Database

1. On the instance's **Overview** tab, click **Create database** on the **Databases** card.
2. Type the database's name in the **Name** field. The database's user gets the same name, and it can't be changed later.
3. The note at the bottom of the dialog shows the most connections each database can use at once with this database added. Click **Create**.

Once the database is open, its connection details are shown in a dialog (see [Connecting](#connecting)).

To open a database:

- The instance must be **Active**. Otherwise the card says "A new database can be created while the service is running."
- No dump import may be running on the instance.
- You need **Edit** permission on the instance. Everyone with **Read** permission sees the list and the databases' sizes; showing connection details, resetting the password and deleting also need **Edit** (see [Organizations and Team Members](organizations-team.md)).

### Naming rules

- 2–31 characters; only lowercase letters, digits and underscores (`_`).
- The first character must be a letter, the last a letter or a digit.
- A name can't be used if a database or user with that name already exists on the instance, the main database's name and username included. If you type the name of a database in the list, the dialog says "This service already has a database with this name." and **Create** stays disabled. If the name belongs to a user (the main database's user, for example), "A database or user with this name already exists on this instance. Choose another name." appears after **Create**.
- PostgreSQL's and the platform's own names can't be used: `postgres`, `template0`, `template1`, `app`, `public`, `all`, `user`, `none`, `replication`, `samerole`, `samegroup`, `sameuser`, `current_user`, `current_role`, `session_user`, `streaming_replica`, nor names that start with a platform prefix such as `pg_`, `cnpg_`, `komuta_` and `documentdb`. The dialog then says "This name is reserved by the platform. Choose another one."

These rules are narrower than the main database's naming rule (see [Name, Version, and Database](managed-postgresql.md#2-name-version-and-database)).

---

## Connecting

When the database is opened, or when its row's **Connection** button is clicked, the host, port, database name, username and password are shown along with ready-made connection strings. The host and port are the same as the main database's; the database name and the username are the extra database's name. If the instance has a private network path, the private network address is among the connection strings too.

An extra database's password is stored, so its connection details can be shown again from the list at any time. The connection address and encryption rules are the same as for the main database (see [Connection Address](managed-postgresql.md#connection-address)).

---

## Resetting the Password

**Reset password** on the database's row generates a new password for its user and shows the new connection details.

- Applications that connect with the old password can't open new connections until they get the new one. Open connections aren't cut at once; still move the applications to the new password right away.
- The reset is refused if a Stack's services use this database (see [Connecting from a Stack](#connecting-from-a-stack)).
- The password can't be reset while a dump import is running on the instance.

The main database's **Rotate database password** doesn't change the extra databases' passwords; each extra database's password is reset from its own row. That operation restarts the connection pool, though, so the extra databases' open connections drop as well; since their passwords haven't changed, the applications connected to them can reconnect with their own passwords (see [Password Rotation](managed-postgresql.md#password-rotation)). While a Stack service is bound to any of the instance's databases, rotating the main password is refused as well.

---

## Deleting

Click **Delete** on the database's row, type the database's name in the dialog and click **Delete database**. The database, its data, its user and its read-only users are deleted, and every client connected to this database is cut off at once. The query statistics collected for this database on the **Insights** tab are deleted too, and the database's connection share goes back to the remaining databases.

To delete:

- The instance must have a backup completed within the last 26 hours. The only way to bring a deleted database back is restoring from a backup taken before the deletion. Without one, the message "No backup has completed in the last day, so this database could not be brought back after deletion. Take a backup and try again." appears: take a backup with **Backup now** on the **Operations** tab and try again once it completes.
- No Stack's services may be using this database (see [Connecting from a Stack](#connecting-from-a-stack)).
- The instance must be **Active**, **Suspended** or **Upgrade Failed**. A database can't be deleted while a plan change, restore or setup is in progress, or while a dump import is running.

The main database can't be deleted on its own; it's deleted only together with the instance (see [Deletion](managed-postgresql.md#deletion)).

> **Warning:** Deletion can't be undone. A deleted database comes back only by restoring the instance to a point before the deletion, and a restore creates a new instance (see [Backups and Restoring](#backups-and-restoring)).

---

## Backups and Restoring

Backups are per instance: the daily full backup and the continuous WAL archive cover all databases together (see [Backups](managed-postgresql.md#backups)). A single database isn't backed up separately and isn't restored on its own.

A [restore](managed-postgresql.md#restoring) creates a new instance and brings back all databases as they were at the chosen point, with their data and users. The copy's address differs from the source's; take the extra databases' connection details from the copy's own **Databases** card.

The extra databases' passwords are carried over to the copy from the source. The copy doesn't know the password of a database that no longer exists on the source, because it was deleted later, or of one whose password was reset after the point you go back to. That database's connection details fail with "The password of this database is not stored, for example after a restore. Reset the password to get a new one."; until the password is reset, the console's write mode, the query plan on the **Insights** tab and imports into that database stop with the same error. Get a new password on the copy with **Reset password**.

---

## Choosing the Database

While the instance has an extra database, a **Database** picker appears on the screens below. The picker shows the main database with "(main)" after its name, and it's selected to begin with.

| Screen | What the choice does |
|---|---|
| **Query** tab | Queries and the schema list run in the chosen database. The console is still read-only by default; while **Write mode** is on, statements run as the chosen database's own user (see [SQL Console](managed-postgresql.md#sql-console)). |
| **Insights** tab | The health snapshot, slow queries, **Reset stats** and the query plan belong to the chosen database. The **Active queries** list shows the whole instance; its **Database** column says which database each query runs in. |
| **Overview** → **Read-only access** | A user created with **Create user** reads only the chosen database. At most 3 read-only users can be open on an instance at once; this count is the total across all databases. |
| **Operations** → **Import database…** | The import goes into the chosen database (see [Importing into an extra database](#importing-into-an-extra-database)). |

### Importing into an extra database

[Importing a database](managed-postgresql.md#importing-a-database), from a URL or from a PostgreSQL server, works on extra databases too:

- The chosen database is dropped and rebuilt from the source; its existing data is permanently deleted. The other databases aren't touched.
- To confirm, you type that database's name.
- The imported objects are owned by that database's own user.

On every import while the instance has an extra database, even when the target is the main database:

- WAL archiving stops for the whole instance while the import runs; no database can be restored to a point inside that window. When the import ends, even if it fails, Komuta starts a new full backup; every point after that backup completes can be restored again.
- While the import runs, no database can be opened or deleted, and no password can be reset.

---

## Copying a Database

**Copy** on a database's row copies that database, as it is when the copy starts, into a new database. The copy can go into the same instance or into another PostgreSQL instance; this is how you get, for example, a test database filled with real data, or move a database to another instance. The main database can be copied too.

1. On the source instance's **Overview** tab, click **Copy** on the row of the database on the **Databases** card.
2. In **Copy into**, choose the instance that gets the copy: this instance, or another running PostgreSQL instance in the same region on the same or a newer PostgreSQL version.
3. Type the new database's name in **New database name**. The [naming rules](#naming-rules) of opening a database apply; the dialog suggests the source's name followed by `_copy`.
4. Click **Copy database**.

The copy always goes into a new database: it's opened with a user of the same name, and Komuta generates its password. An existing database can't be overwritten with a copy; to replace a database's contents, use [Importing into an extra database](#importing-into-an-extra-database).

To copy:

- Both instances must be **Active**, and you need **Edit** permission on both.
- The instance that gets the copy must be able to open one more database (see [How many databases can be opened?](#how-many-databases-can-be-opened)), and no dump import may be running on it.
- No import may be running into the source database.

### What happens during the copy

The copy runs in the background, and its progress is shown in the panel that opens; the copy is also listed among the imports on the **Operations** tab of the instance that gets it. Large databases can take tens of minutes.

1. **Check:** the source database is read, and the same compatibility check as for a dump import runs (see [Compatibility Report](managed-postgresql.md#compatibility-report)).
2. **Review:** if the check finds nothing to review, the copy goes on by itself. Otherwise it waits in the panel for you to review the findings and confirm; blocking findings stop it. If it isn't confirmed within 4 hours, it fails.
3. **Write:** the copy is loaded into the new database. When it ends, the new database's connection details are on the **Databases** card of the instance that got it.

### Effect on the source

- The source stays online; applications keep reading and writing it. Changes made after the copy starts aren't in the copy.
- While the source is being read, statements that change the structure of its tables (migrations: `ALTER TABLE`, `DROP TABLE` and the like) can't take the lock they need. Such a statement waits up to the plan's lock wait limit (see [Query Timeouts](managed-postgresql.md#query-timeouts)) and then fails; during that wait, other queries on the same table queue behind it. Run migrations on the source before or after the copy.

### Effect on the instance that gets the copy

- The new database takes one of the instance's database slots, and each database's connection share drops as when a database is opened (see [How connections are shared](#how-connections-are-shared)).
- The [import notes](#importing-into-an-extra-database) apply: while the copy is written, no database on the instance can be restored to a point inside that window, and a new full backup starts when the copy ends. While the copy runs, no database can be opened or deleted on the instance, and no password can be reset.

### If the copy fails or is canceled

- **Failed:** the new database stays, empty. Retry the copy from the panel; the source is read again, and this time the copy waits for you to review the check before it is written. Or delete the new database from the **Databases** card.
- **Canceled:** the new database is left as it was at that moment, possibly partly loaded; a copy that was to have its personal data masked is emptied instead (see [Copying with personal data masked](#copying-with-personal-data-masked)). A canceled copy can't be retried; delete the database if you don't need it.

### Copying with personal data masked

A copy for development, testing, an outside team or an AI tool shouldn't hold real customers' data. With **Mask personal data** turned on in the copy dialog, the copy's personal data is replaced with fake values of the same shape before anyone can open it.

1. Turn on **Mask personal data** in the copy dialog. The free scan starts by itself.
2. The scan reads a sample from each table of the source database and lists the columns that hold personal data, table by table, with the kind of data. The scan only reads and shows no values. Tables that are busy during the scan or go past its limit are left out of the list; the copy still reads and masks them.
3. Choose for each column: **Mask** (the default), **Keep as is** or **Empty**. A copy takes up to 40 columns kept or emptied.
4. Optionally, keep your team's accounts real so they can sign in to the copy (see [Keeping accounts real](#keeping-accounts-real)).
5. Click **Copy database**. The copy panel shows a **Personal data masked** badge.

If the scan can't run or finds no personal data in its sample, the copy still passes through masking; the copy finds the columns again itself.

**Empty** is offered for text and JSON columns only. The value is removed; a column that can't be left empty gets empty text or `{}`, and a column that must be unique gets `cleared_<code>`.

**What replaces what**

| Data | Value in the copy |
|---|---|
| E-mail | A fake address such as `first.last.<code>@example.com`. If an e-mail column is too narrow for that form, the whole copy uses `u<code>@example.com`; in a column narrower than 29 characters the address is cut to the column's width. |
| Phone | Another number of the same shape; the country and operator codes are kept, the last 7 digits change |
| National ID (T.C. kimlik no) | For 11-digit numbers, another number with valid check digits; other IDs keep only their shape |
| IBAN | For Turkish IBANs, another IBAN with the same bank code and valid check digits; other IBANs keep only their shape |
| Card number | Another number that passes the Luhn check |
| First name, last name, full name | Fake Turkish names |
| Username | `user_<code>`; a fake e-mail if it is an e-mail address |
| Address | A fake address such as `<Neighborhood> Mah. <n>. Sk. No: <n> <district>/<city>` |
| Birth date | A date moved up to 6 months earlier or later |
| IP address | Another IPv4 address; IPv6 addresses move into the private `fd00::/8` range |
| Password, key, token | `masked_<code>` |
| Text and JSON mentioning personal data | E-mail addresses, Turkish mobile numbers, Turkish IBANs, card numbers and national IDs inside them change |

**The copy stays usable**

- The same value gets the same fake value in every table of the copy, so relations between tables, foreign keys and joins keep working. Columns joined by a foreign key are masked alike, even one the scan didn't list; if one of them is emptied, all of them are.
- A unique column stays unique. Phone and card numbers, national IDs and Turkish IBANs stay valid, so the application's validation works with the fake data too. A name or address column that must be unique gets a value such as `<kind>_<code>` instead of a fake name.
- Table triggers don't run during masking; nothing is written to audit tables.

**No real data stays in the copy**

- Nobody can connect to the new database until masking ends.
- Each masked table is written once, masked, before its indexes are built; materialized views are filled from the masked rows and statistics are gathered again, so old values don't linger in tables, indexes or statistics.
- The instance's WAL isn't archived while the copy is written, so the real rows don't reach the WAL archive. They stay in the instance's own WAL files for a short while, until those files are reused.
- Each copy is masked with a new random key that isn't stored anywhere. A masked value can't be turned back into the real one, and two copies of the same source get different fake values.
- If masking fails for any reason, or the copy is canceled, the new database is emptied. If it can't be emptied right then, it stays closed to everyone and emptying is tried again; nothing is left unmasked.

**Limits**

- Names written inside prose, landline and foreign phone numbers and non-Turkish IBANs aren't found; such text columns can be cleared with **Empty**.
- Large objects are copied as they are; the dialog shows how many the database holds.
- Columns set to **Keep as is** arrive with their source values.
- If a column set to **Keep as is** is joined by a foreign key to a column that is masked, the copy fails; keep both or mask both.
- Masking adds time in proportion to the number of masked rows. While it runs, the instance that gets the copy needs free disk for one more copy of the largest masked table (its rows, without indexes). In a measurement, a table of one million rows and 290 MB with its indexes needed 135 MB more than a copy without masking, and masking wrote about 240 MB of WAL. If there isn't enough room, the copy fails.
- If the instance's scheduled full backup runs while the copy is written, that backup may hold the new database unmasked. Such a backup is deleted when its retention period ends.
- A `CHECK` constraint that rejects the fake values, or a materialized view whose query fails on them, fails the copy.

### Keeping accounts real

In a fully masked copy nobody can sign in: every e-mail address and username is fake. Under **Keep accounts real** in the copy dialog, choose the accounts that stay as they are, so your team signs in to the copy with their own accounts. This is optional.

- **E-mail domain:** write your company's domain, such as `company.com`, and click **Add**. A row stays real when every address it holds, in the e-mail and username columns the scan found, is at one of the domains. Up to 10 domains. Public mail providers such as gmail.com, outlook.com or yandex.com, with their country domains, can't be kept, because your customers use them too; keep those accounts by key instead.
- **Rows by key:** choose a table and write values of its primary key separated by commas, such as your test users' ids. The tables the scan found personal data in are offered, when their primary key is a single column. Up to 50 keys in all, each up to 128 characters.

**What stays real**

- The kept accounts' e-mail addresses, usernames, phone numbers, national IDs, IBANs and card numbers, in their own rows and wherever the same value appears in the copy.
- The rows that are theirs alone, such as their orders and addresses: a row that points to a kept account by a foreign key stays real when it points to no other person and holds no other person's e-mail, username or national ID. A row that also names someone else is masked.
- Their password hash, so they sign in to the copy with their production password. Tokens, reset codes, one-time passwords and passwords stored as plain text are masked.
- Text columns mentioning personal data, and columns set to **Empty**, are masked or emptied for kept accounts too.

**Counted before the copy starts**

As soon as there is a rule, the dialog counts on the source how many accounts (**Accounts**) and rows (**Rows kept**) the rules keep, with each table and how many of its rows belong to a kept account. The count only reads and shows no values. A copy keeps at most 100 accounts and 10,000 rows; when the rules keep more, the dialog says so and the copy can't be started. The copy counts again before it masks: if the rules keep more by then, the copy fails and its new database is emptied. On a database with very many tables, the dialog counts the first 150 tables with account columns; the copy counts them all.

The copy panel lists the kept domains and how many rows were kept by key under **Accounts kept real**.

**Using the same choices next time**

The dialog remembers what the last masked copy of each database chose: its domains, keys and column choices. When masking is turned on, **Use the same choices** applies them again. A choice that names a column or key column no longer in the database is left out, and the dialog says how many were.

---

## Connecting from a Stack

A service in a Stack manifest connects to an extra database with the `database` field under `valueFrom.addon`:

```yaml
services:
  - name: reports-api
    env:
      - name: DATABASE_URL
        sensitive: true
        valueFrom:
          addon: { name: shop-db, property: connectionString, database: reports }
```

- Without `database`, or with the main database's name, the main database is bound.
- With the name of an extra database, `database`, `user`, `password` and `connectionString` come from that database and its user; `host` and `port` are the instance's.
- Only for PostgreSQL. The managed service can be under `addons` or `uses.addons`.
- A Stack doesn't open databases: the database must already be open in the console. An extra database of a managed service created in the same plan can't be bound; the plan refuses it with `ADDON_DATABASE_NOT_OPENED`. Apply the managed service first, open the database in the console, then add the service.
- On a service the Stack already runs, adding, changing or removing this binding can't be applied in place and blocks the plan; the database is chosen when the service is first created.

Once a Stack service is bound to an extra database, that database can't be deleted and its password can't be reset until no Stack service uses it; the console says which services use it: "Services read this database through a Stack: …. Deleting it or giving it a new password would disconnect them; remove those variables from the services, or delete the services, first. Nothing was changed." Meanwhile the main database's password can't be rotated either. The protection starts when the service's step finishes; don't delete a database or reset its password while an apply that binds it is running.

During the apply, the service's step can stop with these errors:

| Code | Meaning and what to do |
|---|---|
| `ADDON_DATABASE_NOT_FOUND` | The managed service has no database with this name. Open the database in the console, then apply again. |
| `ADDON_DATABASE_INVALID` | The name is neither the main database's name nor a valid extra database name. Fix the name in the manifest. |
| `ADDON_DATABASE_PASSWORD_UNKNOWN` | The database's password isn't stored (for example after a restore). Reset the password in the console, then apply again. The reset is refused while other Stack services use this database. |
| `ADDON_DATABASE_CHANGED` | The database was deleted or its password was reset while the service was being created; the service wasn't started and the values it holds don't work. Delete the service, then apply again. |
| `ADDON_DATABASE_NOT_READABLE` | The databases couldn't be read for a moment. The step is retried a few times on its own. |
| `ADDON_DATABASE_NOT_AVAILABLE` | The managed service's databases can't be read. Open a support ticket. |

For the manifest fields and validation messages, see [komuta.yaml Manifest Reference](stack-manifest-reference.md).

---

## Frequently Asked Questions

### Are extra databases billed separately?

No. Extra databases share the instance's plan, and the instance's price stays the same. If more CPU, memory or disk is needed, the instance's plan is upgraded (see [Plan Change](managed-postgresql.md#plan-change)).

### Can an extra database's user read the main database?

No. An extra database's user can connect only to its own database, and the main database's user can't connect to the extra databases. If a tool or a person only needs to read, create a read-only user for that database on the **Read-only access** card.

### Can I restore a single database?

Not on its own. Backups and restores are per instance: a restore creates a new instance that holds all databases as they were at the chosen point.

### Can a database be renamed?

No; the name is also the database's username. If another name is needed, [copy the database](#copying-a-database) into one with the new name, move the applications to it, and delete the old one.

### Does opening a second database affect the main database?

Opening a database doesn't restart PostgreSQL and doesn't touch the main database's data. What changes is the connection share: the server connections the main database can use at once shrink with the split (see [How connections are shared](#how-connections-are-shared)). Because the connection pool's setting changes, the pool may be renewed once at that moment; applications that can reopen a dropped connection aren't affected.
