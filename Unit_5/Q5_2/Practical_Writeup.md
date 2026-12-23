# Unit 5 – Q5.2: Automated Audit Trail Using Triggers

## Aim
To create Product and Product_Audit tables, use a trigger to record product changes and define least-privilege database roles.

## Trigger behaviour
- On UPDATE, the trigger stores old and new product name, price and stock.
- On DELETE, it stores the old values and leaves new values NULL.
- Each audit row records operation type, timestamp and `current_user`.

## Roles
- `inventory_manager`: can read and update products and insert products.
- `read_only_auditor`: can read products and audit records but cannot change them.
- `product_admin`: administrative role for product and audit tables.

Run the script as a database owner/superuser to create roles and grant privileges. Role creation may be restricted on managed database services.

## Testing
The script inserts a product, updates its stock and price, deletes another product and then displays the generated audit records.

## Result
A trigger-based audit trail captures product updates and deletions with user and timestamp information.
