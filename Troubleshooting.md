
## Store credit does not appear at checkout  
- Check that the **Store Credit Refund Type** is enabled in the plugin settings.  
- Ensure the customer has a **sufficient store credit balance** available.  

## Refunds are not processed as store credit  
- Confirm that the refund option is set to **Store Credit** when issuing a return.  
- Look for potential conflicts with other plugins that manage refunds.  

## Store credit balance is not updating  
- Make sure scheduled tasks are running by executing the following commands:  

  ```bash
  bin/console scheduled-task:register  
  bin/console scheduled-task:run  
  bin/console messenger:consume  

* Verify that transactions are being recorded in the store credit history database.

## Admins are unable to adjust store credit
* Ensure the administrator has the correct permissions to modify customer store credit.
* Check if API calls responsible for credit adjustments are functioning correctly.

## Orders are not applying store credit during checkout
* Confirm that there are no restrictions preventing store credit usage for the selected products.
* Make sure the applied store credit does not exceed the per-order limit set in the configuration.
