## Data Management Plan: Wholesale System

### 1. Summary of Data to Store:

- **Customer Information:**
  - Customer ID
  - Name
  - Contact Information
  - Billing Address
  - Shipping Address
  - Payment Information (if necessary)
  
- **Product Information:**
  - Product ID
  - Product Name
  - Description
  - Price
  - Quantity in Stock
  - Supplier Information
  
- **Order Information:**
  - Order ID
  - Customer ID
  - Order Date
  - Order Status
  - Products Ordered (link to Product Information)
  - Quantity Ordered
  - Total Order Amount

- **Supplier Information:**
  - Supplier ID
  - Supplier Name
  - Contact Information
  - Product Catalog

### 2. Entity-Relationship (ER) Diagram:

(Note: You can use a visual tool or software to create your ER Diagram and include it in your plan.)

The ER Diagram illustrates the relationships between the entities mentioned above, such as the connection between customers, products, and orders. It should define primary keys, foreign keys, and how these entities are related.

### 3. Data Security and Access Control:

To secure data, we will implement the following measures:

- **Access Control:** 
  - Role-based access control: Different user roles (e.g., admin, sales, customer support) will have varying levels of access.
  - Authentication and authorization mechanisms: Users will have to authenticate before accessing data, and their roles will determine what data they can access.

- **Encryption:**
  - Data in transit: Implement SSL/TLS for secure data transmission over the network.
  - Data at rest: Encrypt the database to protect data stored on servers.

- **Data Backup and Disaster Recovery:**
  - Regularly back up data and implement disaster recovery plans to ensure data availability and integrity.

### 4. Mapping of Functional Requirements to Data Storage:

- **Functional Requirement: Customer Management**
  - Data Storage: Customer Information
  - How it Relates: Storing customer details allows for account management, order history, and targeted marketing.

- **Functional Requirement: Product Catalog**
  - Data Storage: Product Information
  - How it Relates: Product data is essential for displaying products, managing inventory, and facilitating order placement.

- **Functional Requirement: Order Processing**
  - Data Storage: Order Information
  - How it Relates: Orders are tracked through this data, including order status, items ordered, and total order value.

- **Functional Requirement: Supplier Management**
  - Data Storage: Supplier Information
  - How it Relates: Storing supplier details is necessary for managing the supply chain and sourcing products.

By mapping functional requirements to data storage, we ensure that the information we store aligns with the project's goals and requirements.

Remember to keep this data management plan updated as your project progresses and evolves. Make sure it is accessible from your project's wiki homepage for easy reference.