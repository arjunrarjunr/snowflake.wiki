# Definition
In Snowflake, the warehouse creation process is quite streamlined because it’s managed entirely within the cloud application layer. Unlike traditional database systems where provisioning compute might require an existing infrastructure, Snowflake makes it effortless by dynamically allocating resources as needed. Since warehouses in Snowflake aren’t physical entities but rather virtual compute clusters, their creation doesn’t immediately incur costs—you only pay for their usage when queries run.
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