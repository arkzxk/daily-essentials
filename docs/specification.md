> Where this differs from [clarification-log.md](clarification-log.md), the log applies.

**DAILY ESSENTIALS**

Inventory and Sales Management System

**CLIENT REQUIREMENTS DOCUMENT**

| **Document detail** | **Description**                                              |
|---------------------|--------------------------------------------------------------|
| Version             | 1.0                                                          |
| Business            | Daily Essentials                                             |
| Business type       | Small retail / neighborhood convenience store                |
| Location            | General Trias, Cavite, Philippines                           |
| Store size          | One physical store with approximately 2–3 employees          |
| Application type    | Frontend-only, single-store web application                  |
| Primary stack       | React + TypeScript                                           |
| Data persistence    | IndexedDB for business records; LocalStorage for UI settings |

*Prepared from the business owner's perspective*

# 1. Business Overview

Business name: Daily Essentials

Business type: Small retail / neighborhood convenience store

Business location: General Trias, Cavite, Philippines

Business size: One physical store with approximately 2–3 employees.

We currently use notebooks and spreadsheets to record sales and monitor inventory. This causes difficulty monitoring current stock, errors when calculating sales, limited visibility into products that need restocking, and time-consuming preparation of daily sales reports.

The business wants to replace these manual processes with a centralized application.

# 2. Project Objectives

- Centralize product and inventory records.

- Simplify sales recording.

- Automatically update inventory after successful transactions.

- Provide accurate sales summaries.

- Help identify products that require restocking.

- Make historical business records accessible.

# 3. User Roles and Permissions

The application will have two user roles. Authentication will be simulated because the project is frontend-only. Role-based access is intended to demonstrate the application workflow and is not a security boundary.

| **Role** | **Responsibilities**                                                                                   |
|----------|--------------------------------------------------------------------------------------------------------|
| Owner    | Full access to dashboard, products, inventory, sales, transactions, reports, and application settings. |
| Employee | View dashboard, products and stock quantities; process sales; and view transaction history.            |

## 3.1 Owner permissions

- Access dashboard.

- Manage products.

- Manage inventory.

- Process sales.

- View transaction history.

- View sales reports.

- Manage application settings.

## 3.2 Employee permissions

- View dashboard.

- View products and stock quantities.

- Process sales.

- View transaction history.

- Employees cannot delete or archive products, modify business settings, or access detailed business reports.

# 4. Functional Requirements

## 4.1 Dashboard

The dashboard should provide an overview of the store's current performance.

Required information:

- Total products.

- Total inventory quantity.

- Today's total sales.

- Number of transactions today.

- Low-stock product count.

- Recent transactions.

- Sales overview chart.

Expected behavior:

- Sales statistics should update after transactions.

- Low-stock counts should reflect current inventory.

- Recent transactions should display the latest recorded purchases.

- Charts should use actual locally stored transaction data.

## 4.2 Product Management

The owner should be able to manage the store's product catalog.

| **Field**      | **Description**                            |
|----------------|--------------------------------------------|
| Product ID     | Automatically generated unique identifier. |
| Product name   | Name of the product.                       |
| SKU            | Unique product code.                       |
| Category       | Product classification.                    |
| Selling price  | Price per unit in PHP.                     |
| Cost price     | Purchase cost per unit.                    |
| Stock quantity | Available inventory.                       |
| Minimum stock  | Low-stock threshold.                       |
| Status         | Active or archived.                        |

Required features:

- Add a product.

- Edit product information.

- Search products.

- Filter by category.

- Sort product records.

- View product details.

- Archive a product.

Business rules:

1.  Product names and SKUs are required.

2.  SKUs must be unique.

3.  Selling price must be greater than zero.

4.  Stock quantity cannot be negative.

5.  Products with existing transaction records should be archived instead of permanently deleted.

6.  Archived products cannot be included in new sales.

## 4.3 Inventory Management

The inventory module should allow the owner to monitor stock levels and manually record stock adjustments.

Required features:

- View current inventory.

- Add incoming stock.

- Record damaged or expired products.

- Record manual stock corrections.

- View inventory movement history.

- Identify low-stock and out-of-stock products.

Stock status rules:

| **Condition**                                                      | **Status**   |
|--------------------------------------------------------------------|--------------|
| Quantity = 0                                                       | Out of Stock |
| Quantity is greater than 0 and less than or equal to Minimum Stock | Low Stock    |
| Quantity is greater than Minimum Stock                             | In Stock     |

Every inventory adjustment should generate a movement record containing:

- Product.

- Movement type.

- Quantity changed.

- Previous stock.

- Updated stock.

- Date and time.

- Reason or remarks.

- Employee who recorded the movement.

## 4.4 Sales and Checkout

Employees should be able to process customer purchases quickly.

Required features:

- Search products.

- Add products to cart.

- Increase or decrease item quantities.

- Remove items from cart.

- Automatically calculate subtotal.

- Calculate total amount.

- Enter customer payment.

- Calculate change.

- Complete transaction.

- Generate a printable receipt.

Example transaction:

| **Product**   | **Quantity** | **Unit price** | **Subtotal** |
|---------------|--------------|----------------|--------------|
| Bottled Water | 2            | ₱20.00         | ₱40.00       |
| Potato Chips  | 1            | ₱35.00         | ₱35.00       |
| Soap          | 2            | ₱30.00         | ₱60.00       |
| TOTAL         | 5            |                | ₱135.00      |

Customer payment: ₱200.00

Change: ₱65.00

Checkout business rules:

7.  Products with insufficient stock cannot be checked out.

8.  Payment must be equal to or greater than the total.

9.  Inventory should only be deducted after successful checkout.

10. Each completed transaction must receive a unique transaction number.

11. The receipt should contain the transaction number, date, purchased items, quantities, prices, total, payment, and change.

12. Cancelled or abandoned carts must not affect inventory.

## 4.5 Transaction History

The owner and employees should be able to review previous sales.

Required information:

- Transaction number.

- Date and time.

- Items purchased.

- Total amount.

- Amount paid.

- Change.

- Employee who processed the transaction.

Required features:

- Search by transaction number.

- Filter by date.

- View transaction details.

- Print receipt.

For this version, completed transactions cannot be edited or deleted. Refunds and transaction reversals are outside the initial project scope.

## 4.6 Sales Reports

The owner should be able to understand how the store is performing.

Required reports:

- Daily sales.

- Weekly sales.

- Monthly sales.

- Total number of transactions.

- Best-selling products.

- Sales by product category.

- Estimated gross profit.

Required calculations:

**Total sales = Sum of completed transaction totals**

**Estimated gross profit = Sum of \[(selling price − cost price) × quantity sold\]**

Reports should support date filtering. Transaction item records should preserve the selling price and cost price at the time of sale so historical reports remain accurate if a product's current prices are later changed.

## 4.7 Application Settings

The owner should be able to configure:

- Store name.

- Store address.

- Store contact number.

- Currency (default: PHP).

- Low-stock notification preferences.

These settings should be saved locally.

# 5. Application Navigation

| **Navigation item** | **Access**         |
|---------------------|--------------------|
| Dashboard           | Owner and Employee |
| Products            | Owner and Employee |
| Inventory           | Owner and Employee |
| Point of Sale       | Owner and Employee |
| Transactions        | Owner and Employee |
| Sales Reports       | Owner only         |
| Settings            | Owner only         |

The sidebar should be collapsible. The application should also include a user profile section, current date and time, logout button, and notification indicator.

# 6. Data Model and Local Database Design

Use Dexie.js with IndexedDB for structured business records. The following entities are proposed:

| **Entity**         | **Proposed fields**                                                                                           |
|--------------------|---------------------------------------------------------------------------------------------------------------|
| Products           | id; name; sku; categoryId; sellingPrice; costPrice; stockQuantity; minimumStock; status; createdAt; updatedAt |
| Categories         | id; name; description                                                                                         |
| Transactions       | id; transactionNumber; employeeId; totalAmount; amountPaid; change; createdAt                                 |
| TransactionItems   | id; transactionId; productId; productName; quantity; sellingPrice; costPrice; subtotal                        |
| InventoryMovements | id; productId; movementType; quantityChanged; previousStock; newStock; reason; createdAt; employeeId          |
| Users              | id; name; username; password; role; status                                                                    |

User records and passwords are only for simulated local authentication. Do not store real passwords or sensitive credentials in plaintext.

Important implementation detail: Checkout should use an IndexedDB transaction to save the sale, its items, and stock deductions together. This prevents partially saved transactions if something fails.

LocalStorage should be reserved for lightweight application preferences such as theme selection and sidebar state. IndexedDB should hold products, transactions, transaction items, and inventory movements.

# 7. Suggested Project Structure

> src/  
> ├── assets/  
> ├── components/  
> │ ├── common/  
> │ ├── layout/  
> │ ├── forms/  
> │ └── tables/  
> ├── pages/  
> │ ├── Dashboard/  
> │ ├── Products/  
> │ ├── Inventory/  
> │ ├── POS/  
> │ ├── Transactions/  
> │ ├── Reports/  
> │ └── Settings/  
> ├── hooks/  
> ├── services/  
> │ ├── database/  
> │ ├── inventory/  
> │ ├── sales/  
> │ └── reports/  
> ├── types/  
> ├── utils/  
> ├── context/  
> ├── routes/  
> └── App.tsx

# 8. Suggested Technology Stack

| **Technology**  | **Purpose**                               |
|-----------------|-------------------------------------------|
| React           | User interface development                |
| TypeScript      | Type safety                               |
| Vite            | Development environment and build tooling |
| Tailwind CSS    | Styling                                   |
| React Router    | Navigation                                |
| Dexie.js        | IndexedDB management                      |
| Recharts        | Charts and analytics                      |
| React Hook Form | Form management                           |
| Zod             | Input validation                          |
| Lucide React    | Icons                                     |

These are suggestions, not mandatory requirements. Alternative libraries may be used if they are compatible with React and TypeScript and meet the requirements.

# 9. Non-Functional Requirements

## 9.1 Usability

- Simple and understandable interface.

- Consistent navigation.

- Clear validation messages.

- Confirmation dialogs for destructive actions.

## 9.2 Performance

- Smooth navigation.

- Efficient product searching.

- Avoid unnecessary component re-rendering.

## 9.3 Responsiveness

- Desktop-first design.

- Usable on tablets.

- Mobile-compatible layouts where practical.

## 9.4 Reliability

- Data persists after refreshing or closing the browser.

- Checkout operations should be atomic.

- Handle missing or corrupted local data gracefully.

- Include an option to export and import business data as a JSON backup.

## 9.5 Security Limitations

- Simulated login and role restrictions are not real security.

- Data is stored in the browser and is accessible to someone with sufficient access to that browser.

- There is no multi-device synchronization.

# 10. Out-of-Scope Features

The initial version does not require:

- Online payment integration.

- Real SMS notifications.

- Cloud database.

- Multi-branch management.

- Supplier management.

- Barcode scanner integration.

- Customer loyalty programs.

- Online shopping.

- Real employee authentication.

- Tax filing or official accounting integration.

These features may be considered future enhancements.

# 11. Acceptance Criteria

The project will be considered complete when the following conditions are met:

- [ ] A user can log in using the simulated owner or employee account.

- [ ] The owner can add, edit, search, and archive products.

- [ ] The owner can record incoming and outgoing inventory movements.

- [ ] A user can process a sale containing multiple products.

- [ ] The system calculates totals, payments, and change correctly.

- [ ] Stock automatically decreases after a successful checkout.

- [ ] The completed transaction appears in transaction history.

- [ ] A user can view and print a transaction receipt.

- [ ] Dashboard statistics reflect actual transaction records.

- [ ] Sales reports calculate totals and estimated gross profit correctly.

- [ ] Data remains available after refreshing the browser.

- [ ] A user can export and restore a local data backup.

- [ ] Employees cannot access owner-only interface features.

# 12. Development Priorities

The application should be developed incrementally in the following order:

13. Project setup and application layout.

14. Local database and sample data.

15. Product management.

16. Inventory management.

17. Point of Sale.

18. Transaction history and receipts.

19. Dashboard.

20. Sales reports.

21. Settings and backup functionality.

22. Testing and refinement.

# 13. Final Client Expectations

I want you to approach this as a real development project. I do not expect everything to be completed immediately. I would rather have a properly functioning application than a beautiful interface with buttons that do not work.

Please include realistic sample products and transactions so the application can be tested without manually entering everything.

Build the database and business logic before spending too much time polishing the dashboard. Dashboard figures should reflect real operations and stored records, not hardcoded numbers.

# End of Client Specification

This document serves as the initial development brief for the Daily Essentials Inventory and Sales Management System. Any proposed changes to scope, behavior, or technical approach should be reviewed against these requirements.
