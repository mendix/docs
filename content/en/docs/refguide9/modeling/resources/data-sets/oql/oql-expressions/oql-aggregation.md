---
title: "OQL Aggregation"
url: /refguide9/oql-aggregation/
---


Aggregations perform specific calculations on the values of the retrieved column(s). The following aggregate functions are possible:

{{< expandable-table >}}

| Expression | Description |
| --- | --- |
| AVG | Average |
| COUNT | Count |
| MAX | Maximum |
| MIN | Minimum |
| SUM | Sum |

{{< /expandable-table >}}

When you are using an aggregate expression in the `SELECT` clause, all expressions in the `SELECT` clause have to be either an aggregation *or* part of the `GROUP BY` clause of the query.
