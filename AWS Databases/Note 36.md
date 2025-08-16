
## Summary of Databases & Analytics Section

- **Relational Databases - OLTP:** RDS & Aurora (SQL)
- **Differences between Multi-AZ, Read Replicas, Multi-Region**
- **In-memory Database:** ElastiCache
- **Key/Value Database:** DynamoDB & DAX (DynamoDB cache mechanism)
- **Warehouse - OLAP:** Redshift (SQL)
- **Hadoop Cluster:** EMR
- **Athena:** Query data on Amazon S3
- **QuickSight:** Serverless dashboard to your data
- **DocumentDB:** "Aurora for MongoDB" (JSON - NoSQL Database)
- **Amazon QLDB:** Financial Transactions Ledger (immutable journal, cryptographically verifiable)
-  **Glue:** Managed ETL(Extract Transform Load) and Data Catalog Service
- **Database Migration:** DMS
- **Neptune:** Graph Database
- **Timestream:** Time-series database


---

### 1. **Amazon RDS**

- Managed relational database
    
- Supports MySQL, PostgreSQL, Oracle, SQL Server, MariaDB
    
- Features: Multi-AZ (high availability), Read Replicas (read scaling)
    

### 2. **Amazon Aurora**

- High-performance managed relational DB
    
- Compatible with MySQL & PostgreSQL
    
- Aurora Serverless: auto scale & pause/resume
    

### 3. **Amazon DynamoDB**

- Fully managed NoSQL key-value and document DB
    
- Millisecond latency, serverless scaling
    
- Supports Global Tables for multi-region replication
    

### 4. **Amazon ElastiCache**

- In-memory cache service
    
- Supports Redis & Memcached
    
- Use to reduce DB load & speed up applications
    

### 5. **Amazon Redshift**

- Petabyte-scale data warehouse
    
- Supports fast OLAP queries
    
- Redshift Spectrum: query S3 data without loading
    

### 6. **Amazon Athena**

- Serverless, interactive query service
    
- Run SQL on data stored in S3
    
- Integrates with AWS Glue Data Catalog
    

### 7. **AWS Glue**

- Serverless ETL service
    
- Extract, transform, load data for analytics
    
- Maintains centralized metadata (Glue Data Catalog)
    

### 8. **Amazon EMR**

- Managed Hadoop and Spark clusters
    
- Big data processing and analytics
    

### 9. **Amazon Timestream**

- Managed time-series database
    
- Optimized for IoT, operational applications
    

### 10. **Amazon Neptune**

- Fully managed graph database
    
- Supports Gremlin & SPARQL query languages
    

### 11. **Amazon DocumentDB**

- Managed document database
    
- Compatible with MongoDB workloads
    

### 12. **AWS Database Migration Service (DMS)**

- Migrate databases to AWS with minimal downtime
    
- Supports homogeneous & heterogeneous migrations
    

### 13. **Amazon Managed Blockchain**

- Create and manage blockchain networks
    
- Supports Hyperledger Fabric & Ethereum
    

### 14. **Amazon Redshift Spectrum**

- Query exabytes of data in S3 without loading
    
- Extends Redshift querying capabilities
    

### 15. **DynamoDB Accelerator (DAX)**

- Fully managed, in-memory cache for DynamoDB
    
- Improves read performance
    

### 16. **Amazon Aurora Global Database**

- Multi-region replication for Aurora
    
- Low latency global reads
    

### 17. **Multi-AZ Deployment (RDS)**

- High availability with automatic failover
    
- Sync standby replica in another AZ
    

### 18. **Read Replicas (RDS)**

- Scale read operations
    
- Asynchronous replication
    

### 19. **Amazon QuickSight**

- BI and data visualization service
    
- Creates interactive dashboards
    

### 20. **Amazon Redshift RA3 nodes**

- Advanced Redshift nodes
    
- Separate compute & storage for cost efficiency


