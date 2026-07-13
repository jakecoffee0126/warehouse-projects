# Difference Between a Dimension Table and a Fact Table

The easiest way to understand the difference is to think about a **shopping receipt**.

- **Fact table** = The receipt itself. It records what happened.
- **Dimension tables** = Information about the things on the receipt, such as the customer, products, and store.

---

# Dimension Table (Describes Things)

A dimension table contains descriptive information (attributes).

## Customer Dimension

| CustomerID | Name | City | Age |
|------------|------|------|-----|
| 101 | Alice | Kansas City | 30 |
| 102 | Bob | Chicago | 45 |

## Product Dimension

| ProductID | ProductName | Category | Brand |
|-----------|-------------|----------|-------|
| 1 | iPhone | Phone | Apple |
| 2 | Galaxy | Phone | Samsung |

These tables answer questions like:

- Who is the customer?
- What product is it?
- Which city?
- What category?

---

# Fact Table (Records Events)

The fact table stores measurements and references to dimensions.

## Sales Fact

| SaleID | DateKey | CustomerID | ProductID | Quantity | SalesAmount |
|--------|----------|------------|-----------|----------|-------------|
| 1001 | 20260708 | 101 | 1 | 2 | 2000 |
| 1002 | 20260708 | 102 | 2 | 1 | 900 |

The fact table answers questions like:

- What happened?
- When did it happen?
- How many?
- How much money?

---

# Think of It Like This

Imagine you're running Amazon.

## Fact Table = Transactions

| CustomerID | ProductID | Quantity | Total |
|------------|-----------|----------|-------|
| 101 | 1 | 2 | 2000 |

This tells you:

> Customer **101** bought **Product 1**, quantity **2**, total **$2,000**.

But it doesn't tell you who Customer 101 is or what Product 1 is.

### Customer Dimension

| CustomerID | Name | State |
|------------|-------|--------|
| 101 | Alice | Missouri |

### Product Dimension

| ProductID | Product |
|------------|----------|
| 1 | iPhone |

Now you can understand the complete story:

> Alice from Missouri bought 2 iPhones for $2,000.

---

# Main Differences

| Fact Table | Dimension Table |
|------------|-----------------|
| Stores business events | Stores descriptive information |
| Usually very large (millions or billions of rows) | Usually much smaller |
| Contains numeric measures | Mostly contains text and attributes |
| References dimension tables using foreign keys | Has primary keys |
| Used for calculations (SUM, COUNT, AVG) | Used for filtering and grouping |

---

# Example SQL

Suppose you want to answer:

> **How much did each customer spend?**

```sql
SELECT
    c.Name,
    SUM(f.SalesAmount) AS TotalSpent
FROM SalesFact f
JOIN CustomerDim c
    ON f.CustomerID = c.CustomerID
GROUP BY c.Name;
```

The **fact table** provides the **SalesAmount**, while the **dimension table** provides the **customer name**.

---

# Easy Memory Trick

## Fact = Numbers 📊

Things you can calculate.

- Sales
- Revenue
- Quantity
- Profit
- Cost

## Dimension = Description 🏷️

Things you use to describe or categorize.

- Customer
- Product
- Store
- Employee
- Date
- Country

---

# Star Schema (Most Common Data Warehouse Design)

```text
                 Customer Dimension
                        |
                        |
Product Dimension -- Sales Fact -- Date Dimension
                        |
                        |
                 Store Dimension
```

- The **fact table** sits in the center because it records every business event.
- The **dimension tables** surround it and provide descriptive information for reporting and analysis.

This design is called a **Star Schema**, one of the most common data modeling patterns used in data engineering and data warehouses.