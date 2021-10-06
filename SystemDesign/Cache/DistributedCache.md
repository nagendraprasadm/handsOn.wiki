
## Functional Rquirements

- Should be able to put data based on String Key
- Should be able to get data based on String Key
- Should be able to remove cahce entry for a key of a tenant

## Non Functional

- Data should be consistent across nodes
- Secure
- HA
- Elastic Scalability - Auto Scaling
- Simple Configurations
- Latency
- Throughput

## MVP

- String Keys and String Values
- Maximum length of key - 200 UTF-8 characters (200 * 16 = 3200 ~ 3 KB)
- Maximum size of value - 100 kb
- 

## Estimation of Scale

- String Keys and String Values
- Number of Tenants - 100
- Max length of key - 200  UTF-8 characters (200 * 16 = 3200 ~ 3 KB) 
- Maximum size of value - 100 kb
- Total No of elements supported per tenant - 10,000
    3 * 10000 kb = 30 MB
    100 * 10000 kb = 1000 MB = 1 GB
- Total for all tenants
    30 MB * 100 -> 3000 MB -> 3 GB
    1GB * 100 -> 100 GB
    Total - 103 GB
- Hard Disk - Physical Storage - 10 GB per node should be fine but 500 GB considering everything.
- Memory per node - 16 GB
- No of Nodes - 103/16 -> 6.43 ~ 7
- CPU - 

