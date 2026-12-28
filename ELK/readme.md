Production-Grade High-Availability ELK Stack on AWS EC2

Let's upgrade your previous four-EC2 ELK setup into a high-availability architecture across three AWS Availability Zones, without Docker or Kubernetes.

The main objective is that if one EC2 instance or one Availability Zone fails, centralized logging should continue operating, provided the remaining infrastructure has sufficient capacity.

We'll use:

3 Elasticsearch EC2 instances
2 Logstash EC2 instances
2 Kibana EC2 instances
Application EC2 instances with Filebeat
1 internal Application Load Balancer for Kibana
Multi-AZ networking, TLS, backups and monitoring

This is a practical starting architecture for a production environment. Actual EC2 sizes and storage must be determined from log volume, retention, indexing throughput and query requirements.

1. High-Availability Architecture
EC2 infrastructure
Server	Private IP	Availability Zone	Component
ES-1	10.0.1.10	AZ-A	Elasticsearch
ES-2	10.0.2.10	AZ-B	Elasticsearch
ES-3	10.0.3.10	AZ-C	Elasticsearch
LS-1	10.0.1.20	AZ-A	Logstash
LS-2	10.0.2.20	AZ-B	Logstash
KB-1	10.0.1.30	AZ-A	Kibana
KB-2	10.0.2.30	AZ-B	Kibana

Application servers run Filebeat and send logs to the Logstash instances.

All private IP addresses are examples.

Architecture flow

Application EC2 instances

↓

Filebeat on each application EC2

↓

Logstash-1 and Logstash-2

↓

Elasticsearch cluster: ES-1, ES-2, ES-3

↓

Kibana-1 and Kibana-2

↓

Internal Application Load Balancer

↓

DevOps engineers accessing Kibana

Why this is high availability

Suppose ES-1 fails.

ES-2 and ES-3 can continue operating if the cluster maintains quorum, the required shards remain available, and the surviving nodes have enough capacity.

Elasticsearch uses node redundancy, zone distribution and shard replication to support high availability.

2. AWS Networking Setup

Create a VPC:

VPC: 10.0.0.0/16


Create three private subnets:

Subnet	CIDR	Availability Zone
Private-A	10.0.1.0/24	AZ-A
Private-B	10.0.2.0/24	AZ-B
Private-C	10.0.3.0/24	AZ-C

Place Elasticsearch instances across all three subnets.

Place Logstash and Kibana instances across at least two Availability Zones.

Use:

NAT gateways or approved VPC endpoints for required outbound access
Systems Manager Session Manager for administration
Security groups for service-to-service communication
Internal load balancer for Kibana
Private DNS names for Elasticsearch and Logstash
Security groups
Source	Destination	Port
Elasticsearch SG	Elasticsearch SG	9300
Logstash SG	Elasticsearch SG	9200
Kibana SG	Elasticsearch SG	9200
Application SG	Logstash SG	5044
Internal ALB SG	Kibana SG	5601
Approved users/VPN	Internal ALB	443

Allow the required Elasticsearch administration and monitoring access through approved private paths.

Port 9300 is used for Elasticsearch node-to-node communication.

Port 9200 is used for its HTTP API.

3. Configure the Three-Node Elasticsearch Cluster

Install Elasticsearch directly on all three Ubuntu EC2 instances using the APT repository and installation commands from the previous setup.

Use the same compatible Elasticsearch version on all three nodes.

For this example:

ES-1: 10.0.1.10
ES-2: 10.0.2.10
ES-3: 10.0.3.10

Step 1: Configure ES-1

Edit:

sudo nano /etc/elasticsearch/elasticsearch.yml


Configure the cluster settings:

cluster.name: production-elk

node.name: es-node-1

node.roles:
  - master
  - data
  - ingest

network.host: 10.0.1.10

http.port: 9200

transport.port: 9300

discovery.seed_hosts:
  - 10.0.1.10
  - 10.0.2.10
  - 10.0.3.10

cluster.initial_master_nodes:
  - es-node-1
  - es-node-2
  - es-node-3

node.attr.zone: az-a

Step 2: Configure ES-2
cluster.name: production-elk

node.name: es-node-2

node.roles:
  - master
  - data
  - ingest

network.host: 10.0.2.10

http.port: 9200

transport.port: 9300

discovery.seed_hosts:
  - 10.0.1.10
  - 10.0.2.10
  - 10.0.3.10

cluster.initial_master_nodes:
  - es-node-1
  - es-node-2
  - es-node-3

node.attr.zone: az-b

Step 3: Configure ES-3
cluster.name: production-elk

node.name: es-node-3

node.roles:
  - master
  - data
  - ingest

network.host: 10.0.3.10

http.port: 9200

transport.port: 9300

discovery.seed_hosts:
  - 10.0.1.10
  - 10.0.2.10
  - 10.0.3.10

cluster.initial_master_nodes:
  - es-node-1
  - es-node-2
  - es-node-3

node.attr.zone: az-c

Important configuration requirements

These snippets show the cluster-discovery settings, not the entire Elasticsearch configuration.

Before starting the cluster:

Configure transport-layer mutual TLS on all three nodes.
Configure HTTP TLS.
Distribute trusted certificates securely.
Configure Elasticsearch security and authentication.
Ensure each node has its own persistent data directory.
Remove any previous discovery.type: single-node setting.

Transport TLS is required for production-mode multi-node Elasticsearch clusters.

For a new deployment, follow Elastic's certificate-generation procedure:

Official Elasticsearch transport TLS setup

Do not simply start the three services using the discovery snippets without completing TLS configuration.

Important: Initial cluster bootstrapping

cluster.initial_master_nodes is only for creating a brand-new cluster.

Once the cluster forms successfully, remove this setting from all three nodes.

Never reintroduce it during ordinary restarts or upgrades.

Elastic explicitly warns that incorrect reuse can result in a separate cluster being formed.

If you're migrating the existing single-node cluster rather than building a fresh one, use the node-enrollment and cluster-expansion procedure instead of bootstrapping a new cluster.

4. Start and Verify Elasticsearch

After completing security configuration, start the Elasticsearch service on all three instances:

sudo systemctl enable --now elasticsearch


Check:

sudo systemctl status elasticsearch


From an authorized Elasticsearch host, verify cluster health:

curl --cacert /etc/elasticsearch/certs/http_ca.crt \
  -u elastic \
  "https://localhost:9200/_cluster/health?pretty"


Check cluster nodes:

curl --cacert /etc/elasticsearch/certs/http_ca.crt \
  -u elastic \
  "https://localhost:9200/_cat/nodes?v"


Expected node names:

es-node-1
es-node-2
es-node-3


Verify that all three joined the same cluster.

5. Configure Elasticsearch Shard Replication

High availability requires more than three running EC2 instances.

Your Elasticsearch indices must have appropriate replicas.

For example, configure one replica:

{
  "index": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}


Apply the settings through an index template for new application-log indices.

With one replica, each primary shard has an additional copy.

Configure allocation awareness:

cluster.routing.allocation.awareness.attributes: zone


Add this to each Elasticsearch node's configuration, retaining its corresponding node.attr.zone.

For stronger zone-failure resilience, consider forced awareness and verify that the remaining nodes can serve the workload.

Example

Suppose an index has:

Primary shards: 3
Replica shards: 3
Total shard copies: 6


Elasticsearch distributes those shard copies across eligible nodes.

If ES-1 fails, replica copies on surviving nodes can be promoted.

However, availability depends on where the shard copies are placed and whether the surviving nodes have sufficient capacity.

6. Configure High-Availability Logstash

Now configure two Logstash servers.

LS-1: 10.0.1.20
LS-2: 10.0.2.20


Install Logstash on both EC2 instances.

Both servers will use the same pipeline configuration.

Logstash pipeline

File:

/etc/logstash/conf.d/application.conf


Configuration:

input {
  beats {
    port => 5044

    ssl_enabled => true

    ssl_certificate => "/etc/logstash/certs/logstash.crt"

    ssl_key => "/etc/logstash/certs/logstash.pkcs8.key"
  }
}

filter {
  if [message] {
    mutate {
      add_field => {
        "application" => "payment-service"
      }
    }
  }
}

output {
  elasticsearch {
    hosts => [
      "https://10.0.1.10:9200",
      "https://10.0.2.10:9200",
      "https://10.0.3.10:9200"
    ]

    user => "logstash_writer"

    password => "${LOGSTASH_WRITER_PASSWORD}"

    ssl_enabled => true

    ssl_certificate_authorities => [
      "/etc/logstash/certs/elasticsearch-ca.crt"
    ]

    index => "application-logs-%{+YYYY.MM.dd}"
  }
}


This example assumes:

Valid certificates have already been issued and installed.
The certificates cover the addresses used.
A dedicated logstash_writer account and role exist.
The password is stored in the Logstash keystore.
The private key is in the format required by the Beats input.

Configure the same pipeline on both Logstash instances.

Enable persistent queues

Edit:

sudo nano /etc/logstash/logstash.yml


Add:

queue.type: persisted

queue.max_bytes: 4gb


Persistent queues help protect events during restarts and temporary downstream interruptions.

They do not replicate data between Logstash servers and cannot guarantee recovery from permanent machine or disk loss.

Start Logstash:

sudo systemctl enable --now logstash


Verify:

sudo systemctl status logstash

7. Configure Filebeat Failover

This is one of the most important changes.

Previously, Filebeat sent logs to only one Logstash instance:

output.logstash:
  hosts: ["10.0.1.20:5044"]


If that server failed, ingestion would be interrupted.

Now configure both destinations.

Edit:

sudo nano /etc/filebeat/filebeat.yml


Example:

filebeat.inputs:
  - type: filestream
    id: application-logs

    enabled: true

    paths:
      - /var/log/myapp/*.log

    fields:
      service_name: payment-service
      environment: production

    fields_under_root: true

output.logstash:
  hosts:
    - "10.0.1.20:5044"
    - "10.0.2.20:5044"

  loadbalance: true

  ssl.enabled: true

  ssl.certificate_authorities:
    - "/etc/filebeat/certs/logstash-ca.crt"


Filebeat supports multiple Logstash hosts and load balancing.

What happens if LS-1 fails?
Filebeat detects that its connection to LS-1 is unavailable.
Filebeat continues attempting delivery through LS-2.
LS-2 processes incoming events.
LS-2 sends them to the Elasticsearch cluster.

This provides redundancy at the ingestion layer.

Important: Filebeat buffering and available disk space still matter during outages. The configuration does not guarantee that logs can never be lost.

Restart Filebeat:

sudo systemctl restart filebeat


Test:

sudo filebeat test output

8. Configure High-Availability Kibana

Deploy Kibana on two EC2 instances:

KB-1: 10.0.1.30
KB-2: 10.0.2.30


Install Kibana on both servers.

Configure each to connect to the Elasticsearch cluster.

Example:

server.host: "0.0.0.0"

server.port: 5601

elasticsearch.hosts:
  - "https://10.0.1.10:9200"
  - "https://10.0.2.10:9200"
  - "https://10.0.3.10:9200"

elasticsearch.ssl.certificateAuthorities:
  - "/etc/kibana/certs/elasticsearch-ca.crt"


Add the appropriate Kibana service-account authentication configuration.

For multiple Kibana instances, the encryption keys must match.

For example:

xpack.security.encryptionKey: "REPLACE_WITH_SAME_SECURE_32_PLUS_CHARACTER_KEY"

xpack.reporting.encryptionKey: "REPLACE_WITH_SAME_SECURE_REPORTING_KEY"

xpack.encryptedSavedObjects.encryptionKey: "REPLACE_WITH_SAME_SECURE_SAVED_OBJECTS_KEY"


Generate strong independent keys and store them securely.

Both Kibana instances must use the same corresponding values.

Elastic documents this requirement for load-balanced Kibana deployments.

Start both instances:

sudo systemctl enable --now kibana

9. Configure an AWS Application Load Balancer

Create an internal Application Load Balancer.

Example:

Name: elk-kibana-alb
Scheme: Internal
Listener: HTTPS 443


Create a target group:

Target type: Instance
Protocol: HTTP
Port: 5601


Register:

KB-1
KB-2


Configure health checks against an appropriate Kibana readiness endpoint, and validate that unhealthy instances are removed from routing.

For the basic setup, use:

GET /login


with a success-code matcher appropriate to the actual response.

This checks HTTP reachability, not full application readiness.

For stronger health checking, implement a dedicated authenticated health-check mechanism.

Configure an ACM certificate for the ALB HTTPS listener.

Allow Kibana port 5601 only from the ALB security group.

User access

Instead of connecting to individual Kibana instances:

http://10.0.1.30:5601


Users access an internal DNS name such as:

https://kibana.internal.example.com

Failure scenario

If KB-1 becomes unavailable:

The ALB detects an unhealthy target.
It stops routing new requests to KB-1.
Traffic is directed to KB-2.
Users can continue accessing Kibana through the same DNS name.

Existing requests may fail during the transition, so this should not be interpreted as a guarantee of zero interruption.

10. Test High Availability

A high-availability architecture should be tested, not just deployed.

Test 1: Elasticsearch node failure

Check the cluster:

curl --cacert /etc/elasticsearch/certs/http_ca.crt \
  -u elastic \
  "https://localhost:9200/_cluster/health?pretty"


Stop Elasticsearch on ES-1:

sudo systemctl stop elasticsearch


Check cluster health through ES-2.

Verify:

A master remains elected.
Required primary shards are available.
Searches continue working.
New log events can still be indexed.
Cluster health and shard allocation behave as expected.

Restart ES-1:

sudo systemctl start elasticsearch


Confirm that it rejoins the cluster.

With three master-eligible nodes, Elasticsearch can normally tolerate one unavailable voting node while maintaining quorum.

Test 2: Logstash failure

Stop LS-1:

sudo systemctl stop logstash


Generate new application logs:

echo "ERROR HA test logstash failover" \
  | sudo tee -a /var/log/myapp/application.log


Verify that Filebeat sends events through LS-2.

Check the Elasticsearch indices and Kibana Discover.

Restart LS-1 after testing.

Test 3: Kibana failure

Stop KB-1:

sudo systemctl stop kibana


Verify:

ALB target health changes.
KB-2 remains healthy.
Kibana remains accessible through the internal ALB.
Existing authentication sessions behave correctly.

Restart KB-1 after testing.

Test 4: Availability Zone failure

Conduct this only in a controlled environment with an approved recovery plan.

Simulate loss of resources in one Availability Zone.

Verify:

Elasticsearch maintains quorum.
Required shards remain available.
Logstash continues receiving logs.
Kibana remains accessible.
Monitoring detects the failure.
Recovery procedures restore redundancy.
11. Production Monitoring and Backups

High availability is incomplete without monitoring and recovery.

Monitoring

Monitor these components:

Component	Important metrics
Elasticsearch	Cluster health, JVM heap, disk, shard allocation
Logstash	Pipeline throughput, queue utilization, failures
Filebeat	Delivery failures, retries, backlog
Kibana	Availability, response errors
EC2	CPU, memory, disk, network
ALB	Healthy targets, response errors

Use CloudWatch and Elastic Stack monitoring as appropriate.

Elasticsearch backups

Configure an S3 snapshot repository for Elasticsearch.

Use an EC2 IAM role with appropriate S3 permissions.

Create a snapshot lifecycle policy and test restoration.

Important: EBS snapshots alone should not replace Elasticsearch's supported snapshot and restore process for cluster backups.

Data retention

Define retention based on your organization's requirements.

For example:

Application logs: 30 days
Security logs: 90 days
Audit logs: According to compliance requirements

These are illustrative policies, not universal recommendations.

Use Elasticsearch lifecycle management to control retention and storage growth.

12. What Happens During Failures?
Failure	Expected behavior
ES-1 fails	ES-2 and ES-3 can continue if quorum and shard availability remain
ES-2 fails	ES-1 and ES-3 can continue under the same conditions
Two ES nodes fail	The three-voter cluster normally loses quorum
LS-1 fails	Filebeat can continue sending to LS-2
LS-2 fails	Filebeat can continue sending to LS-1
KB-1 fails	ALB routes traffic to healthy KB-2
KB-2 fails	ALB routes traffic to healthy KB-1
One AZ fails	Services can continue if surviving infrastructure has adequate capacity
Elasticsearch unavailable	Logstash queues can buffer events within their configured limits
13. Important Production Improvements

For a more mature enterprise architecture, consider:

1. Dedicated Elasticsearch master nodes

For larger clusters, separate master-eligible nodes from data nodes.

2. Elasticsearch capacity planning

Size based on daily ingestion, retention, replica count, shard count and query requirements.

3. Infrastructure as Code

Use Terraform to provision:

VPC and subnets
Security groups
EC2 instances
EBS volumes
Internal ALB
IAM roles
CloudWatch alarms

Use Ansible or another configuration-management solution to install and configure the Elastic services consistently.

4. Automated recovery

Use appropriate EC2 recovery or replacement mechanisms.

For stateful Elasticsearch nodes, ensure replacement procedures preserve cluster identity and handle persistent data safely.

5. Security hardening

Use:

TLS everywhere
Secrets Manager or equivalent secret storage
Least-privilege IAM and Elasticsearch roles
Private networking
Restricted administrative access
OS patching and vulnerability management
Final Recommended Architecture

For your EC2-based ELK project:

Layer	Infrastructure	HA approach
Application	Multiple EC2 instances	Application-level redundancy
Log collection	Filebeat on each application EC2	Multiple Logstash destinations
Log processing	2 Logstash EC2	Active-active ingestion
Log storage	3 Elasticsearch EC2	Quorum and shard replication
Visualization	2 Kibana EC2	Load-balanced instances
User access	Internal ALB	Health-based routing
Storage	EBS gp3	Persistent volumes and backups
Backup	S3	Elasticsearch snapshots
Monitoring	CloudWatch + Elastic	Health and performance alerts
Interview-ready explanation

In our production environment, we deploy the ELK Stack on AWS EC2 instances across multiple Availability Zones.

We use three Elasticsearch nodes to maintain cluster quorum and provide shard replication.

We deploy two Logstash instances for high-availability log ingestion. Filebeat runs on application servers and is configured with both Logstash endpoints.

For visualization, we deploy two Kibana instances behind an internal Application Load Balancer.

We secure communication using TLS, restrict access using security groups, and configure persistent queues, Elasticsearch snapshots, monitoring and retention policies.

This architecture reduces single points of failure and allows the logging platform to continue operating during individual instance failures.

