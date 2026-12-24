 Acceptance Criteria
 US-01: Admin Login
- Given the administrator is on the login page
- When valid username and password are entered
- Then the system should allow the administrator to access the dashboard.

 US-02: Manage Products
- Given the administrator is logged in
- When valid grocery product details are entered
- Then the system should add the new product successfully.

US-03: View Products
- Given the customer opens the grocery system
- When the customer selects the View Products option
- Then available grocery products with their prices should be displayed.

US-04: Manage Inventory
- Given the inventory manager is logged in
- When the stock quantity is updated
- Then the system should display the updated inventory details.

US-05: Low Stock Notification
- Given a product has reached its minimum stock level
- When the system checks inventory
- Then a low-stock notification should be displayed.

 US-06: Generate Bill
- Given the cashier has selected grocery products
- When the cashier clicks the Generate Bill button
- Then the system should generate a bill with product details and total amount.

 US-07: Manage Suppliers
- Given the store owner is logged in
- When valid supplier details are entered
- Then the system should save the supplier information successfully.

US-08: View Sales Reports
- Given the store owner is logged in
- When the owner opens the sales report section
- Then daily sales details and total sales amount should be displayed.

US-09: Record Payments
- Given the cashier has generated a customer bill
- When the customer makes a payment
- Then the system should record the payment successfully.

 US-10: View Purchase History
- Given the customer has completed previous purchases
- When the customer opens the purchase history section
- Then the system should display previous purchase details.
