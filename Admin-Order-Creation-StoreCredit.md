
The Store Credit Plugin allows administrators to manually apply store credit when creating an order in the **Shopware 6 Admin Panel**. This is useful when placing orders on behalf of customers and ensuring that their store credit balance is utilized correctly.  

## 1. Creating an Order with Store Credit  

To apply store credit when creating an order in the admin panel, follow these steps:  

1. Navigate to **Orders > Create Order** in the **Shopware Admin Panel**.  
2. Select the customer for whom you are creating the order.  
3. Add the desired products to the order.  
4. To apply store credit, add a **new line item** and set the name as **“Store Credit Discount”**.  
5. Specify the **amount of store credit** to be applied.  
6. The total amount will automatically adjust based on the store credit deduction.  
7. Complete the order by selecting a payment method for any remaining balance (if applicable).  

## 2. Store Credit Deduction in Admin Orders  

- The applied store credit amount is **automatically deducted** from the customer’s balance.  
- If the store credit covers the full order amount, no additional payment is needed.  
- If the store credit is **partially applied**, the remaining balance must be paid using another payment method.  
- The transaction will be **logged in the store credit history**, ensuring transparency for both admins and customers.  

By enabling store credit usage during admin order creation, the plugin allows merchants to manage customer purchases efficiently while maintaining accurate credit balances.  
