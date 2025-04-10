
The Store Credit Plugin allows administrators to issue **full or partial refunds** as store credit instead of traditional monetary refunds. This provides flexibility for both the store and the customer, ensuring a smoother return process.  

## 1. Processing a Refund as Store Credit  
When handling a return, admins can choose to **refund the order amount as store credit** instead of cash or other payment methods.  

### Steps to issue a refund as store credit:  
1. Navigate to **Orders > Overview** in the **Shopware 6 Admin Panel**.  
2. Select the order that requires a refund.  
3. Click on the **Returns** option and at the return status  choose **Refund as Store Credit**.  
4. Enter the **refund amount** (full or partial).  
5. Confirm the refund. The refunded amount will be **added to the customer’s store credit balance**. 
 
![426119084-2e7d99ec-0e29-4b90-a995-bd8f25840645](https://github.com/user-attachments/assets/7a2a7d63-9fe7-4386-8855-3b5c9b0e999f)


## 2. Full Refunds  
A **full refund** transfers the entire order amount to the customer’s store credit balance.  
- The **order status** will be updated accordingly.  
- The customer can use the full refunded amount for future purchases.  
- The refund transaction will be recorded in the **store_credit_history** table for tracking.  

## 3. Partial Refunds  
A **partial refund** allows refunding only a portion of the order amount as store credit.  
- The customer retains the remaining balance from the original order.  
- This is useful when only certain items are returned, or a partial refund is necessary due to a dispute.  
- Like full refunds, the refunded amount is logged in the **store_credit_history** table.  

## 4. Refund Processing & Transaction Logging  
- When a refund is processed as store credit, it is automatically reflected in the customer’s account.  
- Every transaction is logged for **transparency and tracking**.  
- Admins can review all store credit refunds in the **Customer’s Store Credits** under the **View History** section.  

By offering both full and partial refunds as store credit, businesses can encourage repeat purchases while providing customers with a convenient refund option.  
