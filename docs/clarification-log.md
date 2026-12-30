**CLIENT CLARIFICATION LOG**

Daily Essentials · Sprint 0 · 29 December 2026

**Completed client responses**

The client has reviewed the clarification items and approves the proposed decisions below. These answers form an official extension of the Daily Essentials Inventory and Sales Management System requirements.

| **ID**  | **Problem / clarification**                                                    | **Client answer**                                                                                                                                                                                                                                              |
|---------|--------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Q01** | Navigation gives employees Inventory, but their permissions do not mention it. | Approved. Employees may view inventory records and stock levels in read-only mode. They cannot create, edit, or reverse inventory adjustments. Only the owner may adjust stock.                                                                                |
| **Q02** | Login and roles are missing from the development order.                        | Approved. Implement simulated login and role-based access in Sprint 1, before relying on role-specific navigation and permissions.                                                                                                                             |
| **Q03** | Unclear whether a sale creates an inventory movement.                          | Approved. Every completed sale must automatically create an inventory movement with movement type Sale, linked to the relevant product and transaction.                                                                                                        |
| **Q04** | Editing stock in the product form would bypass history.                        | Approved. Stock quantity may be entered when a product is first created. After creation, stock may be changed only through the Inventory module or a completed checkout. Do not provide a general stock-edit field in the product edit form.                   |
| **Q05** | A correction could mean a new count or a difference.                           | Approved. The owner enters the newly counted physical quantity. The system calculates the adjustment difference as counted quantity minus current recorded quantity and records the movement in inventory history.                                             |
| **Q06** | TransactionItems does not store the category at time of sale.                  | Approved. Add categoryName to TransactionItems so the category at the time of sale is preserved for historical reporting, even if the product's category is renamed later.                                                                                     |
| **Q07** | Store settings have no entity in the data model.                               | Approved. Add a Settings table in IndexedDB for business settings. LocalStorage must be used only for lightweight interface preferences, specifically theme and sidebar state.                                                                                 |
| **Q08** | Categories have no management feature.                                         | Approved. The owner may add and rename categories. Categories cannot be deleted in version 1.                                                                                                                                                                  |
| **Q09** | Users have no management feature; plaintext passwords are discouraged.         | Approved. Provide two seeded demonstration accounts: one Owner and one Employee. Store demo password values as hashes rather than plaintext. This is simulated local authentication only and must not be represented as production-grade security.             |
| **Q10** | Permanent deletion of never-sold products is unstated.                         | Approved. Products may be archived and unarchived only. Permanent product deletion will not be available in version 1, regardless of sales history.                                                                                                            |
| **Q11** | Currency is configurable, but prices are defined in PHP.                       | Approved. Philippine Peso (PHP) is the only supported currency in version 1. Currency selection will not be configurable.                                                                                                                                      |
| **Q12** | Day and week are undefined.                                                    | Approved. Use device local time configured for Asia/Manila. A week runs Monday through Sunday. Daily, weekly, and monthly reporting must follow this local-time convention.                                                                                    |
| **Q13** | Unclear whether out-of-stock counts as low stock.                              | Approved. Display low-stock and out-of-stock counts separately. Out-of-stock means quantity is zero. Low-stock means quantity is greater than zero and at or below the minimum-stock threshold. Archived products are excluded from both counts.               |
| **Q14** | Restore could replace or merge.                                                | Approved. Restore replaces all existing application data only after the backup passes validation and the user explicitly confirms the replacement. If validation fails or the user cancels, the existing data must remain unchanged. Do not merge backup data. |
| **Q15** | Notification preferences and indicator are undefined.                          | Approved. Provide one on/off setting for stock notifications. When enabled, the notification badge counts both low-stock and out-of-stock active products. When disabled, stock notifications are suppressed.                                                  |
| **Q16** | Employees see today’s sales but not detailed reports.                          | Approved. Keep today's total sales visible on the employee dashboard. Hide the Sales Reports section and prevent employee access to detailed reports.                                                                                                          |
| **Q17** | VAT and discounts are not mentioned.                                           | Approved. VAT calculations and discounts are excluded from version 1. Do not add VAT or discount fields or calculations to checkout or reports.                                                                                                                |
| **Q18** | No printer or paper size is given.                                             | Approved. Use the browser's print function and format the receipt for an 80 mm thermal receipt layout.                                                                                                                                                         |
| **Q19** | Backup is required at every closing, but only the owner has access to it. | Approved. Backup is owner-only. The owner does the closing export and copies it off the computer. |

# Risk acceptance and backup requirement

I acknowledge and accept the risk that business records are stored in one browser. Clearing site data or losing the computer may result in permanent loss of those records. The business must export a backup at every store closing.

The application must make the export and restore functions accessible. The restore process must validate the backup and require confirmation before replacing existing data. A failed or cancelled restore must leave the current data unchanged.

# Client approval

| **Approved by** | Daily Essentials Business Owner                                                                                   |
|-----------------|-------------------------------------------------------------------------------------------------------------------|
| **Date**        | 29 December 2026                                                                                                  |
| **Decision**    | All 19 proposed decisions are approved and must be incorporated into the system specification before development. |

**Client signature:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Date signed:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

*Implementation note: This completed clarification log supplements the original project specification. Where an item in the original specification is ambiguous or conflicts with these approved answers, follow the client answer recorded in this document.*
