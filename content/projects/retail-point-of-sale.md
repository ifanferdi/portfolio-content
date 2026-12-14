---
{"slug":"retail-point-of-sale"}
---
I built this portfolio project to show how a retail sale moves from the checkout screen to stock records and sales reports. The cashier can see the amount due and the payment status, while store managers can review the same transaction in the back office.

The Next.js cashier screen brings the catalog, cart, checkout, and receipts into one workspace. The Express API calculates prices and eligible discounts, then records the order, payment, and stock deductions in a PostgreSQL transaction. It validates the amount tendered and calculates change for cash payments. For QRIS and virtual accounts, Midtrans supplies the payment instructions and sends status updates to the backend.

The back office brings together product and category management, scheduled promotions, order history, and a sales dashboard. Users with the appropriate permissions can filter by date and review sales trends, payment methods, and top-selling products.
