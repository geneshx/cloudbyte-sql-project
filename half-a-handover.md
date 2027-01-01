# CloudByte handover

The eleven tables of `cloudbyte`, one heading each, in the order `schema.sql` declares them: every column, what it holds, and the query that proved it. I hold half A, and map the three tables both halves share and my own four; the other half's four carry their heading and nothing else.

## staff

*12 rows.* `SELECT count(*) FROM staff;`

| column | what it holds | the query that proved it |
|---|---|---|
| `username` | each member of staff's first name in lower case, from `alice` to `leo`, on all 12 rows | `SELECT min(username), max(username), count(*) FROM staff;` |
| `department` | the department each person works in: `Engineering` 4, `Marketing` 3, `Operations` 5 | `SELECT department, count(*) FROM staff GROUP BY department ORDER BY department;` |
| `started_on` | the date each person started, from 2020-02-03 to 2024-07-15 | `SELECT min(started_on), max(started_on), count(*) FROM staff;` |

## customers

*43 rows.* `SELECT count(*) FROM customers;`

| column | what it holds | the query that proved it |
|---|---|---|
| `customer_id` | a number for each customer, from 1 to 43, on all 43 rows | `SELECT min(customer_id), max(customer_id), count(*) FROM customers;` |
| `company_name` | the customer's company name, written out, such as `Acme GmbH` and `Brandt Logistik` | `SELECT company_name FROM customers ORDER BY customer_id LIMIT 5;` |
| `city` | the city the customer is in: 28 different values over the 43 rows, the same city sometimes spelt more than one way, such as `Berlin` and `berlin` | `SELECT city, count(*) FROM customers GROUP BY city ORDER BY city;` |
| `country` | a two-letter country code: `AT` 1, `CH` 1, `DE` 40, `SE` 1 | `SELECT country, count(*) FROM customers GROUP BY country ORDER BY country;` |
| `signed_on` | the date the customer signed up, from 2023-01-17 to 2025-04-08 | `SELECT min(signed_on), max(signed_on), count(*) FROM customers;` |
| `plan` | the plan the customer is on: `basic` 16, `enterprise` 9, `standard` 18 | `SELECT plan, count(*) FROM customers GROUP BY plan ORDER BY plan;` |
| `status` | whether the customer is still a customer: `active` 38, `churned` 5 | `SELECT status, count(*) FROM customers GROUP BY status ORDER BY status;` |
| `contact_1_email` | the email address of the customer's first contact, filled on 41 of the 43 rows | `SELECT count(*) FILTER (WHERE contact_1_email <> '') AS has_1, count(*) FILTER (WHERE contact_2_email <> '') AS has_2, count(*) FILTER (WHERE contact_3_email <> '') AS has_3 FROM customers;` |
| `contact_2_email` | the email address of a second contact, filled on 29 of the 43 rows | `SELECT count(*) FILTER (WHERE contact_1_email <> '') AS has_1, count(*) FILTER (WHERE contact_2_email <> '') AS has_2, count(*) FILTER (WHERE contact_3_email <> '') AS has_3 FROM customers;` |
| `contact_3_email` | the email address of a third contact, filled on 2 of the 43 rows. A fourth contact has nowhere to go, until somebody adds a `contact_4_email` column | `SELECT count(*) FILTER (WHERE contact_1_email <> '') AS has_1, count(*) FILTER (WHERE contact_2_email <> '') AS has_2, count(*) FILTER (WHERE contact_3_email <> '') AS has_3 FROM customers;` |

## pricing

*5 rows.* `SELECT count(*) FROM pricing;`

| column | what it holds | the query that proved it |
|---|---|---|
| `instance_type` | the five types of instance, one row each: `cb.gpu`, `cb.large`, `cb.medium`, `cb.small`, `cb.xlarge` | `SELECT instance_type, count(*) FROM pricing GROUP BY instance_type ORDER BY instance_type;` |
| `rate_eur_hour` | what one hour of the type costs in euros, from 0.024 to 0.740 | `SELECT min(rate_eur_hour), max(rate_eur_hour), count(*) FROM pricing;` |

## instances

*404 rows.* `SELECT count(*) FROM instances;`

| column | what it holds | the query that proved it |
|---|---|---|
| `instance_id` | a number for each instance, from 1001 to 1404, on all 404 rows | `SELECT min(instance_id), max(instance_id), count(*) FROM instances;` |
| `customer_ref` | a customer number, from 1 to 46 | `SELECT min(customer_ref), max(customer_ref), count(*) FROM instances;` |
| `region` | the AWS region the instance runs in: `eu-central-1` 138, `eu-north-1` 141, `eu-west-1` 125 | `SELECT region, count(*) FROM instances GROUP BY region ORDER BY region;` |
| `instance_type` | the instance's type, one of the five in `pricing`: `cb.gpu` 91, `cb.large` 87, `cb.medium` 65, `cb.small` 77, `cb.xlarge` 84 | `SELECT instance_type, count(*) FROM instances GROUP BY instance_type ORDER BY instance_type;` |
| `launched_on` | the date the instance started, from 2024-01-01 to 2025-10-02 | `SELECT min(launched_on), max(launched_on), count(*) FROM instances;` |
| `terminated_on` | the date the instance was shut down, from 2024-03-29 to 2025-12-27, filled on 76 of the 404 rows; the rest are still running | `SELECT min(terminated_on), max(terminated_on), count(*), count(terminated_on) FROM instances;` |

## usage_daily

*180660 rows.* `SELECT count(*) FROM usage_daily;`

| column | what it holds | the query that proved it |
|---|---|---|
| `usage_id` | a number for each reading, from 1 to 180660, on all 180660 rows | `SELECT min(usage_id), max(usage_id), count(*) FROM usage_daily;` |
| `instance_id` | the instance the reading is for, from 1001 to 1404, the same range as `instances.instance_id` | `SELECT min(instance_id), max(instance_id), count(*) FROM usage_daily;` |
| `day` | the day of the reading, from 2024-01-01 to 2025-12-31 | `SELECT min(day), max(day), count(*) FROM usage_daily;` |
| `hours` | the hours the instance ran that day, from −20 to 24 | `SELECT min(hours), max(hours), count(*) FROM usage_daily;` |
| `cost_eur` | the instance's running cost that day in euros, from −9.6200 to 17.7600, filled on 177669 of the 180660 rows | `SELECT min(cost_eur), max(cost_eur), count(*), count(cost_eur) FROM usage_daily;` |

July 2025 has no rows in `usage_daily`: June 2025 has 10067 and August 2025 has 10735, but July 2025 has 0.

`SELECT count(*) FILTER (WHERE day BETWEEN DATE '2025-06-01' AND DATE '2025-06-30') AS jun_2025, count(*) FILTER (WHERE day BETWEEN DATE '2025-07-01' AND DATE '2025-07-31') AS jul_2025, count(*) FILTER (WHERE day BETWEEN DATE '2025-08-01' AND DATE '2025-08-31') AS aug_2025 FROM usage_daily;`

## invoices

*854 rows.* `SELECT count(*) FROM invoices;`

| column | what it holds | the query that proved it |
|---|---|---|
| `invoice_id` | a number for each invoice, from 5001 to 5854, on all 854 rows | `SELECT min(invoice_id), max(invoice_id), count(*) FROM invoices;` |
| `customer_ref` | a customer number, from 1 to 43 | `SELECT min(customer_ref), max(customer_ref), count(*) FROM invoices;` |
| `period_month` | the first day of the month the invoice bills, from 2024-01-01 to 2025-12-01 | `SELECT min(period_month), max(period_month), count(*) FROM invoices;` |
| `issued_on` | the date the invoice was sent, from 2024-02-05 to 2026-01-05 | `SELECT min(issued_on), max(issued_on), count(*) FROM invoices;` |
| `status` | whether the invoice is paid: `open` 174, `overdue` 151, `paid` 529 | `SELECT status, count(*) FROM invoices GROUP BY status ORDER BY status;` |
| `total_eur` | the invoice's total in euros, from 12.97 to 2338.73 | `SELECT min(total_eur), max(total_eur), count(*) FROM invoices;` |

## invoice_lines

*3811 rows.* `SELECT count(*) FROM invoice_lines;`

| column | what it holds | the query that proved it |
|---|---|---|
| `line_id` | a number for each line, from 20001 to 23811, on all 3811 rows | `SELECT min(line_id), max(line_id), count(*) FROM invoice_lines;` |
| `invoice_id` | the invoice the line belongs to, from 5001 to 5854, the same range as `invoices.invoice_id` | `SELECT min(invoice_id), max(invoice_id), count(*) FROM invoice_lines;` |
| `line_desc` | what the line bills, written out: an instance type and an instance number, such as `cb.medium compute, instance 1007` | `SELECT line_desc FROM invoice_lines ORDER BY line_id LIMIT 5;` |
| `qty` | the hours billed on the line, from 400 to 744 | `SELECT min(qty), max(qty), count(*) FROM invoice_lines;` |
| `trn_amt_3` | the line's amount in euro cents, `qty` hours at the hourly rate of one of the five instance types: 2.40 cents an hour on 601 lines, 4.80 on 524, 9.60 on 880, 19.20 on 831 and 74.00 on 975, five rates that cover every line | `SELECT round(trn_amt_3 * 1.0 / qty, 2) AS cents_per_unit, count(*) FROM invoice_lines WHERE qty > 0 GROUP BY cents_per_unit ORDER BY cents_per_unit;` |
| `vat_rate` | the VAT rate on the line, `0.190` on all 3811 lines | `SELECT vat_rate, count(*) FROM invoice_lines GROUP BY vat_rate ORDER BY vat_rate;` |

## contacts

*Half B's table: the other side maps it.*

## tickets

*Half B's table: the other side maps it.*

## ticket_notes

*Half B's table: the other side maps it.*

## portal_hits

*Half B's table: the other side maps it.*

## Relationships

| relationship | rows with no match | the query that counted them |
|---|---|---|
| `instances.customer_ref` → `customers.customer_id` | 6 | `SELECT count(*) AS orphan_instances FROM instances i LEFT JOIN customers c ON c.customer_id = i.customer_ref WHERE c.customer_id IS NULL;` |
| `invoices.customer_ref` → `customers.customer_id` | 0 | `SELECT count(*) AS orphan_invoices FROM invoices i LEFT JOIN customers c ON c.customer_id = i.customer_ref WHERE c.customer_id IS NULL;` |
| `usage_daily.instance_id` → `instances.instance_id` | 0 | `SELECT count(*) AS orphan_usage FROM usage_daily u LEFT JOIN instances i ON i.instance_id = u.instance_id WHERE i.instance_id IS NULL;` |
| `invoice_lines.invoice_id` → `invoices.invoice_id` | 0 | `SELECT count(*) AS orphan_lines FROM invoice_lines l LEFT JOIN invoices i ON i.invoice_id = l.invoice_id WHERE i.invoice_id IS NULL;` |

```sql
ALTER TABLE instances ADD CONSTRAINT fk_instances_customer
  FOREIGN KEY (customer_ref) REFERENCES customers (customer_id);
```

```text
ERROR:  insert or update on table "instances" violates foreign key constraint "fk_instances_customer"
DETAIL:  Key (customer_ref)=(44) is not present in table "customers".
```

```sql
SELECT instance_id, customer_ref FROM instances WHERE customer_ref = 44;
```

| instance_id | customer_ref |
|---|---|
| 1399 | 44 |
| 1400 | 44 |
