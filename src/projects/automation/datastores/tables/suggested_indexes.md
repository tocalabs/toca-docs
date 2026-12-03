# Suggested Index Changes

A query that filters or sorts on a column without an :docs-link[Index]{id="projects/automation/datastores/tables/index"} has to read every row of the table, which gets slower as the table grows. **Suggested index changes** checks the queries saved in your activities, app pages and views against a table's indexes and tells you:

- which indexes to add, and the queries each one would speed up;
- which queries no index can help, and why;
- which of the table's indexes nothing uses, so they can be removed.

## Opening the report

Select the wand (**Suggest index changes**) in the toolbar of:

- a table's **Indexes** tab, for the queries against that table;
- a view's **Config** tab, for the view's own filter and joins and the queries against the view. A view has no indexes of its own, so it is checked against the indexes of each table it reads.

The report opens beside this documentation. Select **Check again** to run it again, for example after changing a query.

> Only queries in activities and app pages you have access to are checked. The report isn't available for tables in an external datastore, as their indexes belong to that database.

## What is checked

The report reads the filters and sorts saved in:

- automation actions in activities, such as `Get Table Data` with a query;
- app actions on app pages;
- views: their own filter, joins and the queries run against them.

Each one is listed with where it was found, and a link that opens the action or app page.

## Reading the report

### The table's figures

At the top of a table's section:

| Figure | Meaning |
| :--- | :--- |
| **queries checked** | How many saved queries were checked. |
| **rows in the table** | The database's estimate of how many rows the table holds, which sizes and build times are worked out from. It can be some way off for a small table or one that has changed recently. |
| **read by full scans** | How many rows have been read by scanning the whole table, which is what an index saves. |
| **inserted**, **updated**, **deleted** | How many rows have been written. Every write has to update each index too, so a table written to much more than it is read gains less from an extra index. |

The figures count from when the database last started.

### Recommended indexes

Each recommendation shows the index's columns and, where the database can say:

- its estimated size;
- how long it would take to build;
- how often the queries it would serve have run, and the time the database spent on them. This counts every query against the table, not only saved ones.

Recommendations are listed **Busiest first**: the index that would serve the queries the database spends the most time on comes first.

Expand a recommendation to see each query it serves, how the database reads the table for it now, and how many rows it would read with the index. For example, `Full table scan, ~120K rows -> ~15 rows, already in order`.

> A warning beside **With this index** means the index would still match so much of the table that the database is likely to scan the whole table anyway. An index on a column with more distinct values, or a query that narrows the rows further, would help more.

### How the index is chosen

A recommended index puts the columns compared for equality (`=`) first, then either the columns the query sorts by or a single column compared with a range (`>`, `<`, `BETWEEN`, `LIKE 'abc%'`). An index can't serve a range and a sort at once. A query that joins its conditions with `OR` needs an index for each side, which the database combines.

### Columns that need a different data type

Long text and binary columns (`TEXT` and `BLOB` types) can't be indexed. When a recommendation needs one, it suggests changing the column to `VARCHAR` or `VARBINARY`, sized to hold the longest value already in the column. If the longest value is too long for an index, or the column holds JSON, the column can't be indexed and the recommendation can't be created from here; filter on a shorter column instead, or copy the value you filter on into a column of its own.

## Creating a recommended index

Select **Review and create** on a recommendation. This opens the **Create Recommended Index** dialog, filled in with the recommendation, so you can change its name, columns, type or uniqueness before selecting **Create Index**.

If a column's data type has to change first, the dialog shows its suggested data type and length, which you can adjust. The column is changed before the index is created.

> Changing a column's data type copies the whole table, and writes to the table wait until it has finished. The dialog says how long that is likely to take. Building the index itself happens online, so the table can still be read and written while it is built. Change data types on a large table at a quiet time.

You need write access to the table to create or remove indexes. Without it the report is read only.

## Unindexable queries

Some queries can't be helped by any index. They are listed under **Unindexable queries** with the reason, for example:

- a `LIKE` that starts with a wildcard, such as `LIKE '%smith'`;
- a comparison that can't use an index;
- a sort that mixes ascending and descending columns;
- one side of an `OR` that filters on nothing an index can use, so every row is read;
- a filter on a column of a related table, or on a column a view computes;
- a query that neither filters nor sorts on a column of the table.

Rewriting the query, for example to match the start of a value rather than the middle, is usually the way to speed these up.

## Indexes nothing uses

A table's own report also lists the indexes that could be removed. Every index takes space and slows every insert, update and delete, so an index nothing reads is a cost with no benefit.

| Kind | Meaning |
| :--- | :--- |
| `Unused` | No saved query uses it, and the database has recorded no reads of it. |
| `Redundant` | Its columns are the first columns of another index, which serves every query it could. |

Select **Remove** to delete the index. Saved queries aren't the only things that read a table, so where the database isn't counting index reads the report says so: check that nothing else filters on the index before removing it.

The primary key, unique indexes, indexes a relationship needs and full-text indexes are never listed, as they do more than speed up queries. An index created outside Toca isn't in the table's settings, so it can't be removed from here.
