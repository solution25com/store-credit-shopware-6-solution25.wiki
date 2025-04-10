# Using Store Credit at Checkout  

The Store Credit Plugin seamlessly integrates with the **Shopware 6 checkout process**, allowing customers to use their available store credit as a payment method. Store credit can be applied **partially or fully** during checkout, and any remaining balance can be covered by another payment method.  

## 1. Applying Store Credit at Checkout  
Customers can choose to use store credit when finalizing their purchase. The option appears alongside other payment methods if they have a **sufficient balance**.  

### How it works:  
1. The customer adds products to their cart and proceeds to checkout.  
2. If they have available store credit, an option to **apply store credit** appears.  
3. Customers can choose to:  
   - Use **full store credit** if the balance covers the total amount.  
   - Use **partial store credit**, paying the remaining amount with another payment method.  
4. The total payable amount updates accordingly.  
5. Once the order is placed, the used store credit is deducted from the customer’s balance.  

![426110675-de20299f-99f8-465a-8b20-2ef934cacabe](https://github.com/user-attachments/assets/10fcd7ce-981c-4720-8a84-3d112adfdc02)


## 2. Admin Order Creation with Store Credit  
When creating an order manually in the **Shopware Admin Panel**, admins can apply store credit on behalf of the customer.  

### Steps to use store credit in manual order creation:  
1. Navigate to **Orders > Create Order** in the Shopware Admin Panel.  
2. Add the desired products to the order.  
3. To apply store credit, add a new **line item** with the name **“Store Credit Discount”** and specify the amount.  
4. The total amount updates accordingly, and the order can be placed.  

## 3. Store Credit Deduction & Order Processing  
- The applied store credit is **automatically deducted** from the customer’s account.  
- If the store credit covers the full order amount, no additional payment is required.  
- If store credit is only **partially applied**, the remaining balance must be paid using an alternative payment method.  

By integrating store credit into checkout, the plugin provides a **flexible payment option**, enhancing customer experience while encouraging repeat purchases. 
