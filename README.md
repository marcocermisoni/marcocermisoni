# Hi, I'm Marco Cermisoni

I graduated from the University of Insubria with an **MSc in Computer Science** (110/110 cum laude).

I'm based in Varese, Italy, and open to early-career opportunities. [Connect with me on LinkedIn](https://www.linkedin.com/in/marco-cermisoni/).

## Projects

### Securing a cloud-native personal finance application
*Master's thesis*

As part of a five-member team, I worked on the development of a cloud-native personal finance platform deployed on Kubernetes. My responsibilities included implementing the authentication service and designing the platform’s security architecture.

- **Monitoring and observability** — Instrumented Spring Boot microservices with OpenTelemetry and configured Grafana Alloy to collect application telemetry and Kafka metrics. Built Grafana dashboards to track HTTP errors, request latency and Kafka consumer lag, and defined service-level objectives for availability and latency. Linked logs in Grafana Cloud to distributed traces in a private Grafana Tempo instance to investigate slow or failed requests across services.
- **API protection** — Built a custom authorisation component for the Istio ingress gateway to enforce IP bans and inspect incoming requests with CrowdSec AppSec before they reached backend services. Added custom rules to block attempts at server-side request forgery and remote code execution. Configured CrowdSec to analyse gateway logs and correlate OWASP Core Rule Set matches across requests, triggering temporary IP bans only for selected alerts.
- **Anomaly detection** — Built a pipeline with Apache Kafka and Apache Spark to analyse API traffic mirrored by Istio. Enriched requests with identity, device and network data, then used supervised and unsupervised models to flag unusual request sequences. At the incident level, trained a random forest on synthetic traffic to distinguish normal activity, benign anomalies and attacks. Only suspected attacks generated CrowdSec alerts, with no automatic IP bans.

### Simulating a train control and monitoring system
*Bachelor's thesis*

I built a **Node-RED** simulation of a train's onboard systems, including braking, climate control and passenger information. The subsystems exchanged messages over **MQTT**, and an operator dashboard displayed their status in real time.

To study how reporting frequency affected latency, I varied the interval between temperature readings from the climate control system and measured message delays in 30- and 60-minute simulations.

## Technical skills

| Area | Technologies |
| --- | --- |
| Languages | Java, Scala, C, C++, SQL |
| Backend and messaging | Spring Boot, Apache Kafka, MQTT |
| Data processing and storage | Apache Spark, PostgreSQL, Oracle Database, MongoDB, Redis |
| Infrastructure and tools | Linux, Git, Kubernetes, Istio, OpenTelemetry, Grafana |
