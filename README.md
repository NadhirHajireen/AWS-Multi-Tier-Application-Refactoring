# AWS Multi-Tier Application Refactoring

![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonwebservices)
![Java](https://img.shields.io/badge/Java-Application-orange)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-Messaging-FF6600?logo=rabbitmq)

## Project overview

This project modernizes the VProfile multi-tier Java web application by replacing self-managed backend services with AWS managed services. It builds on my earlier `AWS-Multi-Tier-Application-Deployment` lift-and-shift project, reducing the need to manually provision, configure and maintain individual application and backend servers.

The approach is primarily **replatforming** (often called refactoring in the project context): the application retains its core functionality while its infrastructure is modernized.

**Region:** US East (N. Virginia), `us-east-1`  
**Completion date:** December 14, 2026  
**Project outcome:** Application build, login page, database retrieval, caching and RabbitMQ message submission demonstrated.

## Objectives

- Replace self-managed MySQL, Memcached and RabbitMQ servers with managed AWS services.
- Simplify Java application deployment using Elastic Beanstalk.
- Enable load balancing and multi-AZ application capacity.
- Retain database, cache and messaging functionality after migration.
- Support edge delivery, DNS routing and infrastructure monitoring.

## Architecture

![Enhanced AWS architecture diagram](architecture/architecture-diagram.png)

The diagram above is an enhanced and cleaned-up version of the original project architecture sketch, rebuilt for clarity using the observed deployment components. It shows the intended request flow from users through Amazon Route 53 and Amazon CloudFront into the Elastic Beanstalk application environment, as well as the managed backend services used by the application.

The diagram combines the verified application and backend infrastructure with the DNS, CDN and monitoring layers from the project design. DNS records, CloudFront distribution settings and CloudWatch alarm configuration were not independently captured. The backend services are separate application dependencies, not a sequential request chain.

## Previous vs. modernized architecture

| Layer | Previous lift-and-shift approach | Modernized approach |
|---|---|---|
| Application | Self-managed Tomcat on EC2 | Elastic Beanstalk with Tomcat on EC2 |
| Database | Self-managed MySQL on EC2 | Amazon RDS for MySQL |
| Cache | Self-managed Memcached on EC2 | Amazon ElastiCache for Memcached |
| Messaging | Self-managed RabbitMQ on EC2 | Amazon MQ for RabbitMQ |
| Load balancing and scaling | Separately configured infrastructure | Elastic Beanstalk-managed application infrastructure |
| Edge delivery | Traditional application access | CloudFront in project design |

## Technology stack and configuration

| Component | Configuration observed |
|---|---|
| RDS | `vprofile-rds`, MySQL Community, `db.t3.micro`, database `accounts`, TCP 3306, `us-east-1f` |
| ElastiCache | `vprofile-cache`, Memcached 1.6.22, `cache.t3.micro`, one node, TCP 11211 |
| Amazon MQ | `vprofile-rabbitmq`, RabbitMQ 3.13.7, `mq.m7g.medium`, single-instance broker, EBS storage |
| Elastic Beanstalk | `vprofile-beansapp-prod`, environment `Vprofile-beansapp-prod-env` |
| Runtime | Tomcat 10 with Corretto 21, 64-bit Amazon Linux 2023, platform 5.15.7 |
| Application version | `vprofile-beansapp-prod-version-1` |
| EC2 | Two running `t3.micro` instances across `us-east-1d` and `us-east-1f` |
| Build | Apache Maven; successful build in 33.566 seconds |

## Implementation

The following describes the implementation by infrastructure layer rather than claiming an exact historical command sequence.

### 1. Networking and security groups

The application and backend services are designed to communicate within the AWS VPC. Security groups control access between the tiers. The observed load balancer security group permits HTTP and HTTPS ports; the application instance security group contains HTTP and SSH rules.

| Destination | Protocol / port | Purpose |
|---|---|---|
| Load balancer | TCP 80, 443 | Web traffic |
| Application instances | TCP 80 | Web traffic from load balancer (intended source) |
| Application instances | TCP 22 | Administrative SSH |
| RDS | TCP 3306 | MySQL connectivity |
| ElastiCache | TCP 11211 | Memcached connectivity |
| Amazon MQ | TCP 5671 (AMQPS, typical) | Secure RabbitMQ messaging |

Backend inbound rules and rule source ranges were not supplied; the table describes intended connectivity for those services, not verified firewall permissions. An HTTPS security group rule alone does not establish that a TLS listener or certificate was configured.

![Load balancer security group](screenshots/load-balancer-security-group.png)

![Application instance security group](screenshots/instance-security-group.png)

### 2. Amazon RDS – database layer

Amazon RDS replaces the manually managed MySQL database server. The `accounts` database stores application user information. For a deployment of this type, the application schema and seed data are initialized before the application connects to RDS. The exact import command and engine version were not captured.

The RDS console showed the instance as **Available**, two active connections and Internet access gateway disabled at capture time. Application testing subsequently demonstrated database retrieval.

![RDS database](screenshots/rds.png)

### 3. Amazon ElastiCache – caching layer

A single-node Memcached cluster provides in-memory caching to reduce repeated database reads. The cluster was available and up to date, using a custom parameter group and subnet group. In-transit encryption was disabled in this lab configuration.

![ElastiCache cluster](screenshots/elasticache.png)

### 4. Amazon MQ – messaging layer

A managed RabbitMQ broker replaces the manually administered messaging server. The single-instance broker was running and configured with simple authentication and authorization. Application testing confirmed successful message submission. CloudWatch general logs were disabled for the broker at capture time.

![Amazon MQ broker](screenshots/amazon-mq.png)

### 5. Elastic Beanstalk – application layer

Elastic Beanstalk manages the Tomcat environment and underlying application infrastructure. It supports deploying application versions, provisioning EC2 capacity, load balancing, health reporting and automatic scaling.

The application was deployed using Tomcat 10 and Corretto 21 on Amazon Linux 2023. The environment screenshot shows the application version running, with a **Warning (one health issue)**. The specific cause was not captured; this should not be interpreted as a fully healthy environment.

![Elastic Beanstalk environment](screenshots/elastic-beanstalk.png)

### 6. EC2, load balancing and Auto Scaling

Two EC2 instances were running in separate Availability Zones, both passing all three EC2 status checks. This provides multi-AZ application capacity. An Application Load Balancer distributes requests among application instances, and Elastic Beanstalk supports managing the associated Auto Scaling group.

The scaling thresholds, minimum and maximum capacity, target group health and listener settings were not captured. EC2 status checks are not equivalent to application-level health checks.

![EC2 application instances](screenshots/ec2.png)

### 7. Application configuration, build and deployment

The application requires the managed database, cache and messaging endpoints in its configuration, together with the appropriate ports and authentication settings. Credentials should be supplied securely and never committed to version control.

A typical Maven build from the project root is:

```bash
mvn clean package
```

The resulting WAR artifact can be deployed through Elastic Beanstalk's **Upload and deploy** workflow. The build output confirms `BUILD SUCCESS` on December 14, 2026. The exact Maven invocation and artifact filename were not supplied, so the command above is illustrative.

![Successful Maven build](screenshots/maven-build.png)

### 8. DNS and content delivery

The project architecture includes Amazon Route 53 for DNS and Amazon CloudFront for edge delivery. A typical configuration points the DNS record to the CloudFront distribution, which forwards requests to the Elastic Beanstalk environment or its load balancer. Dynamic and authenticated application routes should not be indiscriminately cached; cookies, query strings and relevant headers must be handled appropriately.

The custom domain, DNS records, CloudFront origin, cache policy and TLS certificate settings were not provided. These details are therefore described conceptually rather than presented as verified deployment settings.

### 9. Monitoring

Amazon CloudWatch provides visibility into infrastructure metrics such as CPU utilization, load balancer request metrics and backend resource utilization. Elastic Beanstalk health reporting and EC2 status checks provide additional operational visibility.

The screenshots confirm EC2 status checks and RDS activity metrics, but no custom CloudWatch dashboard, alarm or log configuration was supplied. Amazon MQ general logs were disabled.

## Application testing and validation

| Test | Observed result |
|---|---|
| Maven build | Passed – BUILD SUCCESS |
| Application access | Login page rendered |
| Database retrieval / cache miss | Application reported data retrieved from DB and inserted into cache |
| Cache hit | Application reported data retrieved from cache |
| RabbitMQ | Application reported message sent successfully |
| EC2 status | Both instances passed 3/3 checks |
| Elastic Beanstalk health | Warning – one unresolved or undocumented health issue at capture time |

### Application login

![VProfile login page](screenshots/login.png)

### Database retrieval and cache population

The initial lookup demonstrates the application reporting a database read followed by insertion into Memcached.

![Database retrieval and cache miss](screenshots/database-cache-miss.png)

### Cache hit

A subsequent lookup demonstrates the application reporting retrieval from the cache instead of the database.

![Successful cache retrieval](screenshots/cache-hit.png)

### RabbitMQ integration

The application reported successful message submission to RabbitMQ. This does not independently establish downstream message consumption or delivery guarantees.

![RabbitMQ message submission](screenshots/rabbitmq-test.png)

## Key learnings

- Migrating self-managed infrastructure to AWS managed services.
- Deploying a Java application using Elastic Beanstalk and Maven.
- Integrating managed relational storage, in-memory caching and messaging.
- Understanding security group boundaries and service connectivity.
- Distinguishing instance health from application health.
- Validating cache misses, cache hits and message submission after deployment.

## Limitations and production improvements

This is a learning deployment, not a claim of production readiness. The application instances span two Availability Zones, but the cache and broker use single-node or single-instance configurations. Database Multi-AZ configuration was not verified. Further improvements include:

- Investigate and resolve the Elastic Beanstalk health warning.
- Confirm load balancer target health, scaling policies and TLS configuration.
- Restrict SSH and backend access to necessary sources only.
- Use secure secret management and enable supported encryption in transit.
- Configure appropriate backend redundancy, backups, monitoring and alarms.
- Verify CloudFront behavior for authenticated routes and test failover and scaling.

## Cost management and cleanup

Managed services and underlying compute, load balancing and networking resources can incur ongoing charges. After completing a lab, terminate the Elastic Beanstalk environment, remove unused backend resources and review DNS/CDN resources, snapshots and any remaining billable infrastructure. Cleanup status was not supplied and is not claimed here.

## Conclusion

This project demonstrates the transition from a traditional EC2-based multi-tier deployment to an AWS managed-service architecture. The application successfully demonstrated its core database, cache and messaging integrations while reducing the amount of infrastructure that must be managed directly.

## Credits

Based on the VProfile learning application and Visualpath course architecture. This repository documents my AWS implementation and validation. The original source repository and branch were not supplied.

---

*Screenshots have been redacted to reduce exposure of infrastructure identifiers and user-record information.*
