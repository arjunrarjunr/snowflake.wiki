# Definition
In Snowflake, the warehouse creation process is quite streamlined because it’s managed entirely within the cloud application layer. Unlike traditional database systems where provisioning compute might require an existing infrastructure, Snowflake makes it effortless by dynamically allocating resources as needed. Since warehouses in Snowflake aren’t physical entities but rather virtual compute clusters, their creation doesn’t immediately incur costs—you only pay for their usage when queries run.


# Virtual Warehouse Sizes

Warehouse Size | Compute Resources | Credits per Hour
-- | -- | --
X-Small | 1 compute cluster | 1 credit
Small | 2 compute clusters | 2 credits
Medium | 4 compute clusters | 4 credits
Large | 8 compute clusters | 8 credits
X-Large | 16 compute clusters | 16 credits
2X-Large | 32 compute clusters | 32 credits
3X-Large | 64 compute clusters | 64 credits
4X-Large | 128 compute clusters | 128 credits
5X-Large | 256 compute clusters | 256 credits
6X-Large | 512 compute clusters | 512 credits


<h3><strong>Key Considerations</strong></h3>
<ul>
<li><strong>Scaling</strong>: Warehouses can be resized dynamically to accommodate workload demands.</li>
<li><strong>Billing</strong>: Snowflake uses <strong>per-second billing</strong> (with a 60-second minimum), ensuring cost efficiency.</li>
<li><strong>Performance</strong>: Larger warehouses improve query execution speed but may not always enhance data loading performance.</li>
</ul>





# Scaling
Aspect | Horizontal Scaling (Scaling Out) | Vertical Scaling (Scaling Up)
-- | -- | --
Definition | Adds more compute clusters to handle increased workload demands | Increases the size of an individual warehouse for better performance
How it Works | Activates additional clusters dynamically based on query load | Upgrades compute resources (CPU, memory) within a single warehouse
Concurrency Handling | Improves concurrency by distributing queries across multiple clusters | Limited concurrency improvement; focuses more on query speed
Performance Impact | Reduces query queuing and optimizes workload distribution | Speeds up individual queries but does not prevent queuing in high demand
Warehouse Resizing | Supports multi-cluster warehouses to auto-scale based on demand | Allows manual resizing of warehouse tiers (e.g., X-Small → 2X-Large)
Best Use Cases | Ideal for handling high concurrent user queries or varying workloads | Best for running resource-intensive queries faster
Cost Considerations | Costs depend on activated clusters; dynamic scaling optimizes spend | Costs increase with larger warehouses; may be less cost-efficient for concurrency
Snowflake Feature Used | Multi-cluster warehouses with Auto-Scaling | Warehouse resizing through Snowflake console or SQL commands

# Example SQL Snippets
```sql
USE ROLE SYSADMIN;

CREATE
OR ALTER WAREHOUSE EXERCISE_WH 
WITH 
WAREHOUSE_SIZE = XSMALL 
MIN_CLUSTER_COUNT = 1 
MAX_CLUSTER_COUNT = 3 
AUTO_SUSPEND = 600 
AUTO_RESUME = TRUE 
INITIALLY_SUSPENDED = TRUE
COMMENT = 'LEARNING WH CREATION';

DESC WAREHOUSE EXERCISE_WH;

SHOW WAREHOUSES;

ALTER WAREHOUSE EXERCISE_WH RESUME;

ALTER WAREHOUSE EXERCISE_WH SUSPEND;

ALTER WAREHOUSE EXERCISE_WH SET MAX_CLUSTER_COUNT = 5;

DROP WAREHOUSE EXERCISE_WH;
```