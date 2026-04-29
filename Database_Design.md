Part 2: Database Design

1. Schema Design

Main Tables

companies
Column	Type	Constraints
id	BIGINT	PK
name	VARCHAR(150)	NOT NULL
email	VARCHAR(150)	UNIQUE
created_at	TIMESTAMP	DEFAULT NOW

warehouses
Column	Type	Constraints
id	BIGINT	PK
company_id	BIGINT	FK → companies.id
name	VARCHAR(150)	NOT NULL
address	TEXT	
created_at	TIMESTAMP	DEFAULT NOW

Relationship: One company → Many warehouses

products

Column	Type	Constraints
id	BIGINT	PK
company_id	BIGINT	FK → companies.id
name	VARCHAR(150)	NOT NULL
sku	VARCHAR(100)	UNIQUE NOT NULL
price	DECIMAL(10,2)	NOT NULL
product_type	VARCHAR(50)	
created_at	TIMESTAMP	DEFAULT NOW

inventory
Column	Type	Constraints
id	BIGINT	PK
product_id	BIGINT	FK → products.id
warehouse_id	BIGINT	FK → warehouses.id
quantity	INT	DEFAULT 0
updated_at	TIMESTAMP	

Unique Constraint: (product_id, warehouse_id)

(One product can exist in many warehouses)

suppliers
Column	Type	Constraints
id	BIGINT	PK
name	VARCHAR(150)	NOT NULL
email	VARCHAR(150)	
phone	VARCHAR(20)	
product_suppliers
Column	Type	Constraints
id	BIGINT	PK
product_id	BIGINT	FK
supplier_id	BIGINT	FK
lead_time_days	INT	
cost_price	DECIMAL(10,2)	

(Many products ↔ Many suppliers)

inventory_transactions
Column	Type	Constraints
id	BIGINT	PK
product_id	BIGINT	FK
warehouse_id	BIGINT	FK
change_type	VARCHAR(30)	IN / OUT / ADJUSTMENT
quantity_changed	INT	
created_at	TIMESTAMP	

(Tracks stock changes)

product_bundles
Column	Type	Constraints
id	BIGINT	PK
parent_product_id	BIGINT	FK → products.id
child_product_id	BIGINT	FK → products.id
quantity	INT	NOT NULL

(Bundle products)

2. Relationships
Company → Many Warehouses
Company → Many Products
Product → Many Warehouses (via inventory)
Product ↔ Suppliers (many-to-many)
Product → Inventory Transactions
Product ↔ Product (Bundles)

3. Missing Requirements / Questions to Ask Product Team
Is SKU globally unique or unique per company?
Can one supplier serve multiple companies?
Can warehouse be inactive / archived?
Are negative stocks allowed temporarily?
Should bundles reduce child stock automatically?
Need expiry/batch tracking?
Need purchase orders & sales orders?
Should price vary company-wise or warehouse-wise?
Need soft delete?
Need user roles / permissions?

4. Design Decisions
Why separate inventory table?

Because same product can be stored in multiple warehouses with different quantities.

Why inventory_transactions table?

For audit trail and stock movement history.

Why product_suppliers bridge table?

One product can have multiple suppliers.

Why bundles table?

Supports combo products/kits.

Why DECIMAL for price?

Accurate currency storage.

5. Indexes
products(sku) UNIQUE
inventory(product_id, warehouse_id) UNIQUE
warehouses(company_id)
inventory(quantity)
inventory_transactions(created_at)