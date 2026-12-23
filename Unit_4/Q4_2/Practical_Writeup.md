# Unit 4 – Q4.2: Normalization Case Study: 1NF to BCNF

## Aim
To identify anomalies and normalize an order relation into 1NF, 2NF, 3NF and BCNF.

## Given attributes
`Order_ID, Order_Date, Customer_ID, Customer_Name, Customer_City, Product_ID, Product_Name, Unit_Price, Quantity`

Assumptions:
- One order belongs to one customer.
- An order can contain multiple products.
- Each product has one name and unit price.
- Quantity is specific to an order-product pair.

## Functional dependencies

1. `Order_ID → Order_Date, Customer_ID`
2. `Customer_ID → Customer_Name, Customer_City`
3. `Product_ID → Product_Name, Unit_Price`
4. `(Order_ID, Product_ID) → Quantity`

Candidate key: `(Order_ID, Product_ID)`.

## Anomalies in the unnormalized design

- **Insertion anomaly:** a product cannot be recorded until it appears in an order.
- **Update anomaly:** changing a customer's city requires updating every row for that customer.
- **Deletion anomaly:** deleting the only order containing a product may also remove the only stored product details.

## Normalization steps

**1NF:** Each cell contains one atomic value. Each order-product combination is a separate row.

**2NF:** Remove partial dependencies on parts of the composite key:
- Order table: `Order_ID, Order_Date, Customer_ID, Customer_Name, Customer_City`
- Product table: `Product_ID, Product_Name, Unit_Price`
- Order_Item table: `Order_ID, Product_ID, Quantity`

**3NF:** Remove transitive dependency `Customer_ID → Customer_Name, Customer_City` from Order:
- Customer(`Customer_ID`, Customer_Name, Customer_City)
- Orders(`Order_ID`, Order_Date, Customer_ID)
- Product(`Product_ID`, Product_Name, Unit_Price)
- Order_Item(`Order_ID`, `Product_ID`, Quantity)

**BCNF check:** In each resulting relation, every non-trivial determinant is a candidate key:
- Customer: Customer_ID is key.
- Orders: Order_ID is key.
- Product: Product_ID is key.
- Order_Item: (Order_ID, Product_ID) is key.

Therefore the decomposition is in BCNF under the stated assumptions.

## Lossless join and dependency preservation

The decomposition is lossless because each split uses a common attribute that is a key of one of the decomposed relations (for example, Customer_ID in Customer and Orders). The listed functional dependencies are preserved within the resulting tables.

## Result
The original order relation is decomposed into Customer, Orders, Product and Order_Item, removing partial and transitive dependencies.
