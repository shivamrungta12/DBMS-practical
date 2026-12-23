# Unit 5 – Q5.3: Database Backup, Recovery & Relational-to-NoSQL Mapping

## Aim
To back up and restore a PostgreSQL e-commerce database, verify the restored data and represent order data as a MongoDB document.

## 1. Create the sample PostgreSQL database

Create the database from a terminal:

```bash
createdb -U postgres dbms_ecommerce_backup_demo
```

Then connect to `dbms_ecommerce_backup_demo` in pgAdmin or `psql` and execute `Unit_5_Q5_3.sql`. The script creates the tables and inserts customers, orders and order items.

## 2. Logical backup using pg_dump

Run these commands in a system terminal (not in pgAdmin Query Tool):

```bash
pg_dump -U postgres -F c -d dbms_ecommerce_backup_demo -f ecommerce_backup.dump
```

The `-F c` option creates a custom-format archive.

## 3. Restore using pg_restore

Create a separate empty database, then restore:

```bash
createdb -U postgres dbms_ecommerce_restore_demo
pg_restore -U postgres -d dbms_ecommerce_restore_demo ecommerce_backup.dump
```

If the database already exists and you want to replace its objects, use a clean test database or carefully review `--clean` before running it.

## 4. Verify before and after restoration

Run the verification queries in the SQL file against both databases. Compare customer, order and order-item counts and inspect selected order rows. Expected counts are 2 customers, 2 orders and 3 order items.

## 5. Relational-to-NoSQL mapping

A MongoDB document can embed the order's line items because they are usually read together with the order. Customer identity can be stored as a reference (`customer_id`) to avoid duplicating customer profile data across many orders.

Example MongoDB document:

```javascript
{
  _id: 1001,
  orderDate: ISODate("2026-12-01T00:00:00Z"),
  customerId: 1,
  items: [
    { productId: 501, productName: "Keyboard", quantity: 1, unitPrice: 1200.00 },
    { productId: 502, productName: "Mouse", quantity: 2, unitPrice: 600.00 }
  ]
}
```

This is an illustrative document. It can be inserted into a MongoDB collection named `orders`.

## Result
The practical demonstrates logical backup, restoration, record-count verification and a document-oriented representation of order data.
