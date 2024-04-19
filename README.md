# INFO 531 — Week 6 (Assignment 4): Introduction to Cloud Computing; Cloud Data Platform

**Course:** INFO 531 — Data Warehousing & Analytics in the Cloud  
**Program:** Master’s in MIS/ML, University of Arizona  
**Assignment Window:** Week 6 (Assignment 4) — Cloud Data Platform (Azure)  
**Tooling:** Microsoft Azure Portal 
**Primary Resources:**  
- Azure Resource Group  
- Azure Blob Storage (container, block blobs)  
- Azure SQL Database  
- Azure Query Editor (preview)

---

## Scope

This assignment introduces **Microsoft Azure Cloud Services** and covers the end-to-end workflow of provisioning, querying, and cleaning up resources in the Azure portal.  

**Steps covered:**
1. **Azure Free Account** — create and configure an account for lab activities.  
2. **Azure Storage (Blob)** — create a container, upload and download block blobs.  
3. **Azure SQL Database** — provision a new SQL database within a resource group.  
4. **Database Creation Summary** — provide a written reflection of what was learned during provisioning (compute/storage options, server setup, sample data).  
5. **Query Database** — run a sample join query using the Azure Query Editor (preview).  
6. **Describe the `SalesLT` Schema** — analyze tables, primary keys, data types, and relationships.  
7. **Clean Up Resources** — delete the resource group to remove storage, server, and database.  
8–17. **Summaries of Assigned Articles** — concise 3–5 key takeaways per article, including:  
   - Understanding Data Store Models  
   - NoSQL vs Relational Databases  
   - Azure Cosmos DB (overview + API for MongoDB)  
   - Azure Database for PostgreSQL (Hyperscale, Flexible Server, Single Server)  
   - Azure Database for MySQL (Flexible Server, Single Server)  

---

## Deliverables

- **Main Report (PDF/Word)**: Includes assignment header (student name, course, term, week, instructor, submission date), screenshots, code snippets, and summaries.  
- **Repository Artifacts**:  
  - `docs/` folder with final PDF submission.  
  - `README.md` (this file).  
  - `.gitignore` to keep repo clean.  

---

## Repro Steps (via Azure Portal)

1. **Create Resource Group**  
   - Use Azure Portal → “Create a resource” → select Resource Group.  
   - Assign subscription and location.  

2. **Blob Storage**  
   - Create a storage account → add container.  
   - Upload/download block blobs for testing.  

3. **SQL Database**  
   - From Portal, choose **SQL Database** → configure resource group, database name, server (new or existing), and sample data.  
   - Set admin login and password.  
   - Adjust compute/storage tiers as needed.  

4. **Query Database (SalesLT)**  
   ```sql
   SELECT TOP 10 pc.Name AS CategoryName, p.Name AS ProductName
   FROM SalesLT.ProductCategory pc
   JOIN SalesLT.Product p
     ON pc.ProductCategoryID = p.ProductCategoryID;
``

5. **Schema Analysis**

   * Identify PKs, datatypes, and relationships across `SalesLT` schema (Address, Customer, Product, SalesOrderHeader, etc.).

6. **Clean Up**

   * Delete resource group to remove all contained resources.

---

## References

- [Azure for Students — Free Account](https://azure.microsoft.com/en-us/free/students/)  
- [Quickstart: Upload, download, and list blobs in the Azure portal](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-portal)  
- [Quickstart: Create a single database in Azure SQL Database using the Azure portal](https://learn.microsoft.com/en-us/azure/azure-sql/database/single-database-create-quickstart?view=azuresql&tabs=azure-portal)  
- [Clean up resources in Azure](https://learn.microsoft.com/en-us/azure/active-directory/develop/multi-service-web-app-clean-up-resources)  

