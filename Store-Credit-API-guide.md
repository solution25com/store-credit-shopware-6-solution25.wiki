
This section provides an overview of the available API endpoints for managing store credit in our plugin. These endpoints allow you to retrieve, add, deduct, and refund store credit for customers efficiently.  

---

##  API Endpoints  

###  Get Store Credit Balance  
**Path:** `/store-api/store-credit/balance/{customer_id}`  
**Method:** `GET`  
**Purpose:** Fetches the current store credit balance of a specific customer.  

***

###  Add Store Credit 
**Path:** ` /store-api/store-credit/add `  
**Method:** `POST `  
**Request Body:**

```bash
- customer_id (string, required)
- amount (float, required)
- reason (string, optional)
```

***

###  Deduct Store Credit
**Path:** `  /store-api/store-credit/deduct  `  
**Method:** `POST `  
**Request Body:**


```bash
- customer_id (string, required)
- amount (decimal, required)
- order_id (string, optional)
```

***

###  Refund to Store Credit
**Path:** `  /store-api/store-credit/add  `  
**Method:** `POST `  
**Request Body:**


```bash
- order_id (string, required)
- amount (decimal, required)
- reason (string, optional).
```




