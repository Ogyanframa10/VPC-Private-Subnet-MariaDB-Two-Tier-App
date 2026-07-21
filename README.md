# AWS Two-Tier VPC Lab — Private-Subnet Database Architecture

A hands-on build of a production-pattern two-tier network on AWS: a public-facing web server and a database with zero direct exposure to the internet.

## Architecture

```mermaid
flowchart TB
    Internet((Internet))
    IGW[Internet Gateway]
    NAT[NAT Gateway]
    subgraph VPC["VPC"]
        subgraph PublicSubnet["Public Subnet"]
            Web["EC2 Web Server<br/>Nginx · SG: web-sg"]
        end
        subgraph PrivateSubnet["Private Subnet"]
            DB["EC2 Database<br/>MariaDB · SG: db-sg<br/>No public IP"]
        end
    end
    Internet <--> IGW --> Web
    Web -->|outbound only| NAT --> Internet
    Web -->|SSH + MySQL 3306, via db-sg| DB
```

## Stack
AWS VPC (custom, 2 AZs, NAT gateway) · EC2 · Nginx · MariaDB · Security Groups (SG-to-SG referencing)
