
![alt text](image.png)
OpenShift Monitoring Using Prometheus, Grafana, and Blackbox Exporter
1. Project Overview

In this project, we have 20 microservices deployed in OpenShift.

We want to implement centralized monitoring using:

Prometheus: Collects and stores metrics.
Grafana: Visualizes metrics through dashboards.
Blackbox Exporter: Checks microservice and API availability.
ServiceMonitor: Configures Prometheus to scrape application metrics.
Probe: Configures Blackbox Exporter monitoring through Prometheus Operator.
Alertmanager: Sends notifications when alerts fire.
API Gateway: Optionally provides centralized API routing and HTTP metrics.
Monitoring Requirements
Monitor whether all 20 microservices are running.
Check whether important APIs are responding successfully.
Monitor HTTP 4xx and 5xx errors.
Monitor API response times.
Monitor CPU and memory utilization.
Monitor pod restarts.
Create centralized Grafana dashboards.
Configure alerts for application failures.
2. Monitoring Architecture
Application Availability Monitoring
20 Microservices (OpenShift)
          |
          v
Blackbox Exporter
          |
          v
Prometheus
          |
          v
Grafana


Actual working: Prometheus requests probes from Blackbox Exporter. Blackbox Exporter calls the configured microservice endpoints and returns the results for Prometheus to collect.

HTTP Error Monitoring
20 Microservices
       |
       v
Application / API Gateway Metrics
       |
       v
Prometheus
       |
       v
Grafana

Infrastructure Monitoring
OpenShift Nodes and Pods
          |
          v
OpenShift Monitoring Stack
          |
          v
Prometheus
          |
          v
Grafana

Alerting
Prometheus Alerting Rules
          |
          v
Alertmanager
          |
          v
Email / Microsoft Teams / Slack

3. Prometheus Setup in OpenShift

OpenShift provides a built-in Prometheus monitoring stack.

Instead of installing another Prometheus instance, we can enable User Workload Monitoring to collect application metrics.

Step 1: Check monitoring components
oc get pods -n openshift-monitoring

Step 2: Enable User Workload Monitoring
oc edit configmap cluster-monitoring-config \
  -n openshift-monitoring


Add the following setting under data.config.yaml:

enableUserWorkload: true


Preserve any existing monitoring configuration.

Step 3: Verify
oc get pods -n openshift-user-workload-monitoring


Result: OpenShift-managed Prometheus can monitor eligible application workloads.

4. What Is Blackbox Exporter?

Blackbox Exporter checks whether configured endpoints are responding correctly.

For example:

Payment Service → HTTP 200 → Healthy
Order Service   → HTTP 200 → Healthy
User Service    → Timeout  → Unhealthy


It exposes:

probe_success


Values:

1: Probe succeeded.
0: Probe failed.

Blackbox Exporter supports HTTP, HTTPS, TCP, DNS, and other supported probes.

Important

Blackbox Exporter checks selected endpoints.

It does not collect the HTTP status codes of every real customer request.

5. Install Blackbox Exporter in OpenShift

Blackbox Exporter must be deployed separately.

It does not need to be installed inside every microservice.

Step 1: Create namespace
oc new-project monitoring-tools

Step 2: Create blackbox.yml
modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      method: GET
      valid_status_codes:
        - 200
      preferred_ip_protocol: ip4


Create the ConfigMap:

oc create configmap blackbox-config \
  --from-file=blackbox.yml \
  -n monitoring-tools

Step 3: Create Blackbox Deployment

File: blackbox-deployment.yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: blackbox-exporter
  namespace: monitoring-tools
spec:
  replicas: 1
  selector:
    matchLabels:
      app: blackbox-exporter
  template:
    metadata:
      labels:
        app: blackbox-exporter
    spec:
      containers:
        - name: blackbox-exporter
          image: quay.io/prometheus/blackbox-exporter:latest
          args:
            - --config.file=/etc/blackbox/blackbox.yml
          ports:
            - name: http
              containerPort: 9115
          volumeMounts:
            - name: config
              mountPath: /etc/blackbox
              readOnly: true
      volumes:
        - name: config
          configMap:
            name: blackbox-config


Deploy:

oc apply -f blackbox-deployment.yaml


Verify:

oc get pods -n monitoring-tools


Production: Use an approved, pinned image version or digest and configure resources, security, and availability.

Step 4: Create Blackbox Service

File: blackbox-service.yaml

apiVersion: v1
kind: Service
metadata:
  name: blackbox-exporter
  namespace: monitoring-tools
spec:
  selector:
    app: blackbox-exporter
  ports:
    - name: http
      port: 9115
      targetPort: http


Apply:

oc apply -f blackbox-service.yaml


Internal endpoint:

http://blackbox-exporter.monitoring-tools.svc:9115

6. Test Blackbox Exporter

Forward the port:

oc port-forward \
  -n monitoring-tools \
  svc/blackbox-exporter 9115:9115


In another terminal:

curl -G http://localhost:9115/probe \
  --data-urlencode "module=http_2xx" \
  --data-urlencode "target=http://payment-service.production.svc:8080/actuator/health"


Expected metric for a successful probe:

probe_success 1


If the probe fails:

probe_success 0


Check application availability, endpoint configuration, DNS, authentication, and NetworkPolicy rules if the probe fails.

7. Configure Prometheus to Monitor Microservices

Where supported by the OpenShift user workload monitoring configuration, create a Probe resource.

File: microservice-probe.yaml

apiVersion: monitoring.coreos.com/v1
kind: Probe
metadata:
  name: microservice-health
  namespace: monitoring-tools
spec:
  jobName: microservice-health
  interval: 30s
  module: http_2xx

  prober:
    url: blackbox-exporter.monitoring-tools.svc:9115

  targets:
    staticConfig:
      static:
        - http://payment-service.production.svc:8080/actuator/health
        - http://order-service.production.svc:8080/actuator/health
        - http://user-service.production.svc:8080/actuator/health


Apply:

oc apply -f microservice-probe.yaml


Verify:

oc get probe -n monitoring-tools


Add the remaining microservice endpoints to the target list.

Note: Verify that your OpenShift version supports and selects these Probe resources. Creating a Probe alone does not guarantee collection.

How it works
Prometheus requests a probe.
Blackbox Exporter calls the configured API.
The API returns an HTTP response.
Blackbox Exporter reports success or failure.
Prometheus stores the metrics.
Grafana visualizes the results.
8. What Is ServiceMonitor?

ServiceMonitor is a Kubernetes custom resource used by Prometheus Operator.

It defines:

Which Kubernetes Service to monitor.
Which port to scrape.
Which metrics endpoint to access.
How frequently to collect metrics.
Example
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: payment-monitor
  namespace: production
spec:
  selector:
    matchLabels:
      app: payment-service
  endpoints:
    - port: http
      path: /actuator/prometheus
      interval: 30s


Apply:

oc apply -f payment-servicemonitor.yaml


The matching Kubernetes Service must have the label:

app: payment-service


Its Service port must be named:

name: http


Difference:

ServiceMonitor: Configures scraping of metrics exposed by Services.
Probe: Configures synthetic checks of endpoints through a prober such as Blackbox Exporter.
9. Application Metrics Using Spring Boot

For Spring Boot microservices, add:

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>


Configure application.properties:

management.endpoints.web.exposure.include=health,info,prometheus,metrics
management.endpoint.prometheus.enabled=true
management.metrics.tags.application=payment-service


Metrics endpoint:

/actuator/prometheus


Health endpoint:

/actuator/health


Application metrics can include:

HTTP request counts
HTTP 4xx and 5xx responses
Request duration
JVM memory usage
JVM thread counts

Important: Keep management endpoints appropriately secured and accessible only to authorized systems.

10. What Is an API Gateway?

An API Gateway provides a centralized entry point for microservices.

Example:

https://api.company.com

API Path	Microservice
/users	User Service
/payments	Payment Service
/orders	Order Service
/products	Product Service

API Gateway responsibilities can include:

API routing
Authentication
Authorization
Rate limiting
Request logging
HTTP metrics
API Gateway vs Load Balancer
API Gateway	Load Balancer
Routes requests to APIs	Distributes traffic across instances
Can handle authentication	Primarily handles traffic distribution
Can enforce rate limits	Can perform health checks
Can collect API metrics	Can provide traffic metrics

Some Layer 7 load balancers and ingress controllers also provide path-based routing.

Is an API Gateway mandatory?

No.

OpenShift already provides Services and Routes.

For example:

oc expose svc payment-service -n production


Check:

oc get routes -n production


Use an API Gateway when centralized API management is required.

You do not need to install a new API Gateway only for Prometheus monitoring.

11. How to Monitor HTTP 4xx and 5xx Errors

Blackbox Exporter cannot count all real application requests.

To monitor HTTP errors, collect request metrics from:

Spring Boot Actuator and Micrometer
An API Gateway
Service mesh telemetry
Example PromQL: HTTP 5xx error rate

For Spring Boot metrics:

sum by (application) (
  rate(
    http_server_requests_seconds_count{
      status=~"5.."
    }[5m]
  )
)

HTTP 4xx error rate
sum by (application) (
  rate(
    http_server_requests_seconds_count{
      status=~"4.."
    }[5m]
  )
)

Total request rate
sum by (application) (
  rate(
    http_server_requests_seconds_count[5m]
  )
)


These queries assume the metric names and labels exist in your application.

12. Install Grafana in OpenShift

Grafana can be deployed using:

An approved Grafana Operator
Helm
Kubernetes manifests

Example Helm installation:

helm repo add grafana https://grafana.github.io/helm-charts

helm repo update


Create namespace:

oc new-project grafana-monitoring


Install:

helm install grafana grafana/grafana \
  --namespace grafana-monitoring \
  --set persistence.enabled=true \
  --set persistence.size=10Gi


This is a basic example. Production deployment requires an OpenShift-compatible security configuration, approved storage, authentication, TLS, and resource limits.

Verify:

oc get pods -n grafana-monitoring

13. Connect Grafana to OpenShift Prometheus

OpenShift-managed monitoring data can be queried through Thanos Querier.

Example endpoint:

https://thanos-querier.openshift-monitoring.svc.cluster.local:9091


Create a Grafana monitoring service account:

oc create serviceaccount grafana-reader \
  -n grafana-monitoring


For broad cluster monitoring read access:

oc adm policy add-cluster-role-to-user \
  cluster-monitoring-view \
  -z grafana-reader \
  -n grafana-monitoring


Generate a temporary token for testing:

oc create token grafana-reader \
  -n grafana-monitoring


In Grafana:

Open Connections → Data sources.
Add a Prometheus data source.
Configure the Thanos Querier URL.
Configure bearer-token authentication.
Configure trusted TLS certificates.
Click Save & test.

For production, use approved credential management and token rotation rather than relying on a manually generated temporary token.

14. Grafana Dashboard Configuration

Create a centralized dashboard for all 20 microservices.

Recommended Panels
Panel	Purpose
Microservice Health	Shows healthy and unhealthy services
HTTP 4xx Errors	Shows client-error rates
HTTP 5xx Errors	Shows server-error rates
Request Rate	Shows requests per second
Response Time	Shows API latency
CPU Usage	Shows container CPU usage
Memory Usage	Shows container memory consumption
Pod Restarts	Identifies restarting containers
Microservice Health Query
probe_success{job="microservice-health"}


Configure Grafana value mappings:

1 → Healthy
0 → Unhealthy


Also handle missing metrics as an unknown or no-data condition.

HTTP 5xx Query
sum by (application) (
  rate(
    http_server_requests_seconds_count{
      status=~"5.."
    }[5m]
  )
)

JVM Memory Query
sum by (application) (
  jvm_memory_used_bytes{area="heap"}
)

15. Configure Alerts

Recommended alerts:

Alert	Example Condition
Microservice Down	Probe fails continuously for 2 minutes
High HTTP 5xx	Error percentage exceeds 5% for 5 minutes
High CPU	CPU utilization exceeds an agreed threshold
High Memory	Memory usage approaches configured limits
Pod Restart	Unexpected restart activity
High Latency	Response time exceeds the service SLO

These are example thresholds and should be adjusted for production requirements.

Example PrometheusRule
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: microservice-alerts
  namespace: monitoring-tools
spec:
  groups:
    - name: microservice-health
      rules:
        - alert: MicroserviceDown
          expr: probe_success{job="microservice-health"} == 0
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "Microservice health check failed"
            description: "Target {{ $labels.instance }} is failing."


Apply:

oc apply -f microservice-alerts.yaml


Verify that the OpenShift monitoring stack selects the rule and that user workload alert routing is enabled.

16. Production Best Practices

For organization-level monitoring:

Use OpenShift-managed Prometheus where appropriate.
Deploy Blackbox Exporter centrally.
Monitor all 20 microservices using reusable Probe configurations.
Use application or gateway metrics for HTTP error monitoring.
Keep monitoring endpoints internal and secured.
Use dedicated service accounts and least-privilege RBAC.
Configure TLS and secure credential management.
Use persistent storage and appropriate retention settings.
Configure resource requests and limits.
Use multiple replicas where high availability is required.
Store monitoring configurations in Git.
Deploy configurations using Helm or GitOps.
Maintain centralized Grafana dashboards.
Configure alert routing and ownership.
Avoid high-cardinality metric labels such as raw user IDs or unique request IDs.
17. Troubleshooting Commands
Check Prometheus
oc get pods -n openshift-monitoring

Check user workload monitoring
oc get pods -n openshift-user-workload-monitoring

Check Blackbox Exporter
oc get pods -n monitoring-tools

Check Blackbox logs
oc logs -n monitoring-tools deploy/blackbox-exporter

Check Probe resources
oc get probe -A

Check ServiceMonitor resources
oc get servicemonitor -A

Check Grafana
oc get pods -n grafana-monitoring

Check application pods
oc get pods -n production

Check application Services
oc get svc -n production

18. Real Production Scenario

Suppose Payment Service has three pods:

payment-service-1   Running
payment-service-2   Running
payment-service-3   Running


All pods are running.

However, customers are receiving HTTP 500 errors.

What happens?

OpenShift monitoring:

Shows that the pods are running.

Blackbox Exporter:

Checks the health endpoint.

If the health endpoint responds successfully:

probe_success = 1


Application metrics:

Record actual HTTP 500 responses from customer requests.

Prometheus:

Collects both health-check and application metrics.

Grafana:

Shows increased HTTP 5xx errors for Payment Service.

Alertmanager:

Sends a notification when the configured error-rate threshold is exceeded.

Key Learning

A running pod does not guarantee that every application API is working.

That is why we monitor both availability and application errors.

19. Interview Questions and Answers
Q1. How did you set up Prometheus and Grafana in OpenShift?

"We used OpenShift's built-in Prometheus monitoring stack and enabled User Workload Monitoring.

We deployed Blackbox Exporter to check microservice health endpoints.

For application metrics, we configured ServiceMonitor resources to collect HTTP request counts, errors, and response times.

We installed Grafana using Helm and connected it to OpenShift's monitoring backend through Thanos Querier.

Then we created dashboards and configured alerts for application failures and high error rates."

Q2. How did you monitor 20 microservices?

"We configured health probes for all 20 microservices using Blackbox Exporter.

Prometheus collected the probe results every 30 seconds.

We created a centralized Grafana dashboard showing which microservices were healthy or unhealthy.

We also collected application metrics to monitor HTTP errors, request rates, and response times."

Q3. What is the difference between ServiceMonitor and Blackbox Exporter?

"ServiceMonitor configures Prometheus to scrape metrics exposed by Kubernetes Services.

Blackbox Exporter actively tests endpoints and reports whether they respond correctly.

For Blackbox Exporter, we can use a Probe resource to configure the checks."

Q4. Can we monitor microservices without modifying application code?

"Yes. We can monitor CPU, memory, pod health, and API availability without changing application code.

For HTTP request metrics, we can use an existing API Gateway, service mesh, or supported auto-instrumentation.

For custom business metrics, application instrumentation is generally required."

Q5. What is the difference between API Gateway and Load Balancer?

"An API Gateway manages and routes API requests and can provide authentication, rate limiting, and monitoring.

A load balancer primarily distributes traffic across available application instances.

Both can provide routing capabilities, depending on the product."

Q6. How does Prometheus collect metrics?

"Prometheus primarily uses a pull-based mechanism.

It periodically scrapes metrics endpoints exposed by applications and exporters.

ServiceMonitor and Probe resources help configure which targets should be monitored."

Q7. How did you monitor HTTP 500 errors?

"We collected HTTP request metrics from the applications or API Gateway.

These metrics included HTTP status codes and request counts.

Prometheus collected the metrics, and Grafana displayed HTTP 5xx error rates using PromQL queries."

Q8. How did you configure alerts?

"We created Prometheus alerting rules for service unavailability and high error rates.

When alert conditions were met, Alertmanager routed notifications to the responsible teams."

20. Final Interview Answer to Memorize

"In our project, we had around 20 microservices deployed in OpenShift.

For monitoring, we used OpenShift's built-in Prometheus stack and enabled User Workload Monitoring.

We deployed Blackbox Exporter to check whether our microservice health endpoints were responding correctly.

For HTTP errors and response times, we collected application or API Gateway metrics using Prometheus.

We configured ServiceMonitor and Probe resources for metrics collection and availability checks.

Then we deployed Grafana using Helm and connected it to OpenShift's monitoring backend through Thanos Querier.

We created centralized dashboards to monitor microservice availability, HTTP 4xx and 5xx errors, request rates, response times, CPU, memory, and pod restarts.

Finally, we configured alerts to notify our team when services became unavailable or error rates increased."

Quick Revision
Component	Remember
OpenShift	Runs microservices
Prometheus	Collects and stores metrics
Grafana	Displays dashboards
Blackbox Exporter	Checks API availability
ServiceMonitor	Configures metrics scraping
Probe	Configures synthetic endpoint checks
API Gateway	Manages and routes API traffic
Load Balancer	Distributes traffic
Alertmanager	Sends alert notifications
Micrometer	Exposes Spring Boot application metrics
One-Line Summary

OpenShift runs the applications → Blackbox Exporter checks availability → Application/Gateway exposes HTTP metrics → Prometheus collects metrics → Grafana displays dashboards → Alertmanager sends alerts.

Official References
OpenShift Monitoring
https://github.com/prometheus/blackbox_exporter
Prometheus Multi-Target Exporter Guide
OpenShift Routes and Load Balancing

README note: This is a reference architecture and implementation guide. Adjust the manifests, permissions, endpoints, image versions, and monitoring configuration to match your organization's OpenShift environment before deploying to production.