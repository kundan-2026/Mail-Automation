# 📧 Invoice Processing Automation (UiPath)

This project automates the process of handling invoice-related emails. It filters emails with subjects containing "Invoice" or "Receipt", downloads attachments, and extracts key data such as sender email, invoice ID, invoice date, and invoice amount.

Each attachment is stored in a separate folder, and a unique ID is generated for every invoice to ensure proper tracking.

## 🚀 Workflow

- Fetch emails based on subject keywords  
- Download and store attachments in structured folders  
- Extract invoice details from files  
- Generate a unique invoice ID  
- Apply business rules based on invoice amount  

## 📊 Business Logic

- If Invoice Amount > 500  
  - Save in BRE (Business Rule Exception) folder  
  - Send an automated email to the sender  

- If Invoice Amount ≤ 500  
  - Save in Process folder for standard processing  

## ✅ Benefits

- Reduces manual effort  
- Improves data accuracy  
- Ensures organized storage  
- Faster processing and decision-making  

---

💡 Built using UiPath for end-to-end email automation and invoice processing.
