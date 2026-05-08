# Class Diagram
![database image](https://files.catbox.moe/9ftoaq.png)

This document explains the rationale behind the entity design of the supermarket web application database. For each entity, it covers: why the entity exists, how it was modelled, the relationships it participates in, and an explanation of its primary and foreign keys.

# Entity Justifications 

This part of the document will explain the rational behind the entity design for the supermarket web application database. For each entity, it will cover; why the entity exists, how the entity was modelled, the relationships with the entity, its usage of primary and secondary keys.

## 1.1 Customers

### Why this entity exists

The customers entity is the central entity in the system. Every transaction, cart, and order must be traceable back to an authenticated user. Storing customers as a dedicated entity allows the system to maintain purchase history, manage authentication, and personalise the shopping experience without duplicating personal data across other tables.

### How it is modelled

The entity was modelled by identifying the minimum personal information needed to identify and contact a user: name, email (used for login/notifications), and phone. The created at timestamp supports analytics such as customer lifetime value and cohort analysis.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Auto incremented integer uniquely identifying each customer. Used as the anchor FK across orders, addresses, and cart. |
| `email` | Unique constraint | Natural candidate key — no two accounts can share an email, enforced at the DB level. |


## 1.2 Addresses

### Why this entity exists

Addresses are separated from customers rather than stored as columns on the customers table. This is because a customer may have multiple delivery addresses (home, work, etc.) and orders must permanently record the delivery address at the time of purchase, even if the customer later updates or deletes that address.

### How it was modelled

A separate table with a FK back to customers allows a one-to-many relationship. The is_default boolean flags the preferred address shown at checkout, avoiding the need to query order history to infer preference.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for the address record. |
| `customer_id` | Foreign Key (FK) → customers.id | Links each address to its owner. Enforces that addresses cannot exist without a customer. |


## 1.3 Categories

### Why this entity exists

A categories entity organises products into a navigable taxonomy (e.g. Food > Dairy > Cheese). Without it, filtering and browsing would require string matching on product names, which is unscalable.

### How it was modelled

The table uses a self-referencing FK (parent_category_id) to support unlimited nesting of subcategories without requiring multiple category tables. A null parent_category_id indicates a top-level category.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for each category node. |
| `parent_category_id` | Foreign Key (FK) → categories.id (self-ref) | Enables hierarchical category trees. Null for root-level categories. |

## 1.4 Suppliers

### Why this entity exists

Tracking suppliers separately from products allows the business to manage procurement relationships, contact vendors for restocking, and run supplier-level reporting (e.g. total spend per supplier, products by supplier). It also keeps product records clean — supplier contact details do not belong on a product row.

### How it was modelled

An entity containing only the contact information needed for procurement. Products then reference suppliers via FK, making the many-to-one relationship between products and their source explicit.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK uniquely identifying each supplier. |

## 1.5 Products

### Why this entity exists

Products are the catalogue of items available for purchase. A dedicated table enables rich metadata storage (description, image, pricing) and allows the same product to appear in multiple orders and carts without data duplication. The is_active flag supports soft-deletion — products can be delisted without destroying historical order records that reference them.

### How it was modelled

The entity sits at the intersection of categories and suppliers, holding FKs to both. Price is stored here as the current listed price; order_items stores a snapshot of the price at purchase time, which means the two can safely diverge over time.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for each product in the catalogue. |
| `category_id` | Foreign Key (FK) → categories.id | Places the product within the category hierarchy for browsing and filtering. |
| `supplier_id` | Foreign Key (FK) → suppliers.id | Links the product to its procurement source. |

## 1.6 Inventory

### Why this entity exists

Inventory tracking is separated from the products table to respect the single responsibility principle. A product describes what is sold; inventory describes how much of it is available. Keeping them separate allows inventory to be updated frequently (on every order, every delivery) without touching the stable product metadata.

### How it was modelled

A strict one-to-one relationship with products is enforced via a unique FK on product_id. The reorder_level field enables automated low-stock alerts — when quantity_in_stock falls below this threshold, a restock notification can be triggered.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for the inventory record. |
| `product_id` | Foreign Key (FK) → products.id (unique) | One-to-one link ensuring every product has exactly one inventory record. |

## 1.7 Employees

### Why this entity exists

Employees are tracked so that order processing can be audited — each order records which employee picked and dispatched it. This supports accountability, performance reporting, and dispute resolution (e.g. identifying who handled a damaged delivery).

### How it was modelled

A minimal entity capturing identity and role. The role field allows different permission levels (picker, manager, admin) to be enforced in the application layer.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for each employee record. |
| `email` | Unique constraint | Ensures no two employee accounts share a login credential. |

## 1.8 Orders

### Why this entity exists

Orders are the transactional record of a customer committing to a purchase. A dedicated orders table allows the system to track the full lifecycle of a purchase (pending, confirmed, dispatched, delivered, cancelled) independently of the cart, and to associate a payment and a specific delivery address with each transaction.

### How it was modelled

The table aggregates FKs from customers, addresses, and employees, making it a hub entity. total_amount is stored denormalised for query performance — recalculating it from order_items on every read would be expensive at scale.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK uniquely identifying each order. |
| `customer_id` | Foreign Key (FK) → customers.id | Links the order to the customer who placed it. |
| `address_id` | Foreign Key (FK) → addresses.id | Captures the delivery address at time of order; preserved even if the customer later changes their addresses. |
| `employee_id` | Foreign Key (FK) → employees.id | Records which employee processed the order for audit and accountability. |

## 1.9 Order_items

### Why this entity exists

A single order can contain multiple products in varying quantities. Order_items is the junction table that resolves the many-to-many relationship between orders and products. Without it, there would be no normalised way to store line-item detail.

### How this was modelled

Each row represents one product line within an order. unit_price is stored as a snapshot of the price at the time of purchase — this is critical because products.price can change at any time, and historical order records must remain accurate.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for each line item. |
| `order_id` | Foreign Key (FK) → orders.id | Groups line items under their parent order. |
| `product_id` | Foreign Key (FK) → products.id | Identifies which product was purchased on this line. |

## 1.10 Payments

### Why this entity exists

Payments are tracked separately from orders because the payment lifecycle (pending, completed, failed, refunded) is independent of the order lifecycle. Separating them also allows for future extensibility — for example, split payments or partial refunds — without restructuring the orders table.

### How it was modelled

A one-to-one relationship with orders is implemented (each order has at most one payment record). The method field records the payment channel (card, PayPal, cash on delivery) and status tracks the payment state machine.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for each payment transaction. |
| `order_id` | Foreign Key (FK) → orders.id | Links the payment to the order it settles. |

## 1.11 Cart

### Why this entity exists

The cart entity persists a customer's in-progress shopping session. Storing the cart in the database rather than only in a browser session means the basket survives across devices and browser restarts — a standard expectation in modern e-commerce.

### How it was modelled

A one-to-one relationship with customers ensures each customer has exactly one active cart. The updated_at timestamp enables the application to prompt returning users ('You left items in your basket 3 days ago') and to purge abandoned carts after a configured period.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for the cart record. |
| `customer_id` | Foreign Key (FK) → customers.id (unique) | One-to-one link ensuring each customer has at most one active cart. |

## 1.12 Cart Items

### Why this entity exists

Like order_items, cart_items is a junction table resolving the many-to-many relationship between a cart and products. It stores the quantity of each product a customer intends to purchase before they commit to an order.

### How it was modelled

Each row links a product to a cart with a quantity. Notably, no price is stored here — the current product price is always read from products.price at checkout time, ensuring the customer always sees up-to-date pricing.

| Column | Key Type | Purpose |
|--------|----------|---------|
| `id` | Primary Key (PK) | Surrogate integer PK for each cart line item. |
| `cart_id` | Foreign Key (FK) → cart.id | Groups cart items under their parent cart. |
| `product_id` | Foreign Key (FK) → products.id | Identifies which product the customer has added. |

# Relationship Between Entities

The table below summarises every relationship in the schema, its cardinality, and the design rationale.

## Customers -> Addresses

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `customers` → `addresses` | One-to-Many | A customer can register multiple delivery addresses. `addresses.customer_id` references `customers.id`. This allows the checkout flow to present a saved address list. |


## Customers -> Orders

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `customers` → `orders` | One-to-Many | A customer can place many orders over time. `orders.customer_id` references `customers.id`, enabling full purchase history per customer. |

## Customers -> Cart

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `customers` → `cart` | One-to-One | Each customer has exactly one active cart. `cart.customer_id` is a unique FK to `customers.id`, enforcing this constraint at the database level. |


## Addresses -> Orders

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `addresses` → `orders` | One-to-Many | A saved address can be the delivery target for multiple orders. The address is snapshotted by reference at order time, preserving historical accuracy. |

## Categories -> Products

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `categories` → `products` | One-to-Many | Each product belongs to one category; a category can contain many products. `products.category_id` references `categories.id`. |

## Categories -> Categories (Self Referencing)

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `categories` → `categories` | Self-referencing (One-to-Many) | A category can have a parent category, enabling subcategory trees. `categories.parent_category_id` references `categories.id`. A null value indicates a root-level category. |

## Suppliers -> Products

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `suppliers` → `products` | One-to-Many | One supplier can provide many products. `products.supplier_id` references `suppliers.id`, supporting procurement tracking. |

## Products -> Inventory

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `products` → `inventory` | One-to-One | Every product has exactly one inventory record tracking stock levels. `inventory.product_id` is a unique FK to `products.id`. |

## Orders -> Order_Items

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `orders` → `order_items` | One-to-Many | Each order contains one or more line items. `order_items.order_id` references `orders.id`. Together they fully describe what was purchased. |

## Products -> order_Items

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `products` → `order_items` | One-to-Many | A product can appear across many orders. `order_items.product_id` references `products.id`, with `unit_price` snapshotted at purchase time. |

## Order -> Payments

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `orders` → `payments` | One-to-One | Each order is settled by at most one payment record. `payments.order_id` references `orders.id`, and the payment status tracks the transaction lifecycle independently. |

## Employees -> Orders

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `employees` → `orders` | One-to-Many | An employee can process many orders. `orders.employee_id` references `employees.id`, supporting accountability and performance tracking. |

## Cart -> Cart_Items

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `cart` → `cart_items` | One-to-Many | A cart contains one or more cart item rows. `cart_items.cart_id` references `cart.id`. |

## Products -> Cart_Items

| Relationship | Cardinality | Justification |
|-------------|-------------|---------------|
| `products` → `cart_items` | One-to-Many | A product can be in many customers' carts simultaneously. `cart_items.product_id` references `products.id`. |

# Key Design Principles

## 3.1 Surrogate vs Natural Keys

Every table uses a surrogate integer id as its primary key rather than a natural key (such as email or product name). Surrogate keys are stable — they never change even if the business data they represent changes (e.g. a customer updates their email). This prevents cascading FK updates across the schema.

## 3.2 Price Snapshotting

order_items.unit_price stores the price at the time of purchase rather than referencing products.price. This is intentional: product prices fluctuate, but historical order records must remain accurate. cart_items deliberately omits a price column — the current price is always fetched fresh at checkout.

## 3.3 Soft Deletion

products.is_active enables products to be delisted without deleting their rows. Deleting a product row would cascade-break any order_items rows referencing it, destroying purchase history. The active flag allows the catalogue to hide discontinued items while keeping the data intact.

## 3.4 Separation of concerns

Inventory is separated from products, payments from orders, and addresses from customers. Each pair follows the principle that descriptive metadata (what a thing is) should be stored separately from operational state (how much, what happened, where it goes). This makes each table simpler to update and query independently.

## 3.5 Self-referencing categories

The categories table references itself via parent_category_id. This adjacency list pattern supports an unlimited depth of subcategory nesting (e.g. Food > Dairy > Cheese > Cheddar) without requiring additional tables for each level.
