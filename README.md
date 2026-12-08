# Scalable Web Application with ALB and Auto Scaling

A highly available EC2-based web application on AWS. Compute and database run in private subnets across two Availability Zones, behind an Application Load Balancer protected by AWS WAF.

## Architecture

![Diagram](SAA.png)

1. Route 53 directs users to the ALB, where WAF inspects each request.
2. The ALB forwards traffic to EC2 instances in an Auto Scaling group.
3. The instances connect to RDS MySQL using credentials from Secrets Manager.
4. CloudFront serves static files from a private S3 bucket.
5. Administrators access instances through Session Manager, without SSH or a bastion host.

## AWS Services

| Service | Role |
|---|---|
| VPC | Public, app and database subnets, one NAT Gateway per zone |
| EC2 + Auto Scaling | Web servers (min 2, desired 2, max 6) |
| ALB + WAF | Load balancing and protection against common web attacks |
| CloudFront + S3 | Static asset caching |
| RDS MySQL Multi-AZ | Database with automatic failover |
| Route 53 | Alias records and health checks |
| Systems Manager | Secure instance access |
| CloudWatch + SNS | Dashboard, alarms and email alerts |

## Network and Security

VPC `10.0.0.0/16` in `us-east-1`:

| Tier | Zone A | Zone B | Allowed inbound |
|---|---|---|---|
| Public | 10.0.1.0/24 | 10.0.2.0/24 | 80, 443 from the internet |
| App | 10.0.11.0/24 | 10.0.12.0/24 | 80 from the ALB |
| Database | 10.0.21.0/24 | 10.0.22.0/24 | 3306 from the app tier |

NACLs add subnet-level filtering, including rules for return traffic.

## Deployment Steps

1. Create the VPC, subnets, Internet Gateway, NAT Gateways, route tables, Security Groups and NACLs.
2. Create the Multi-AZ RDS instance with credentials managed in Secrets Manager.
3. Create a Launch Template with an IAM role for Systems Manager and secret access.
4. Create the target group, ALB with an HTTPS listener (ACM certificate) and Auto Scaling group.
5. Attach a WAF web ACL with AWS managed rules to the ALB.
6. Create the S3 bucket and CloudFront distribution with Origin Access Control.
7. Add Route 53 records, then the CloudWatch alarms and SNS subscription.

## Scaling and Monitoring

- **Target tracking:** keeps average CPU at 50%.
- **Step scaling:** adds 1 instance at 70% CPU and 2 at 85%.
- **Alarms:** high CPU, unhealthy targets, 5XX errors and low database storage.

## Testing

| Test | Expected result |
|---|---|
| Terminate an instance | A replacement launches |
| Generate CPU load | The group scales out |
| Reboot RDS with failover | The database reconnects |
| Send a script injection request | WAF blocks it with 403 |

## Cleanup

Delete the resources after the demo to stop charges, especially NAT Gateways, the ALB, RDS and WAF.

## Author

**Rawda Essam**
