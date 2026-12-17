# Hi, I'm Marco Cermisoni

I graduated from the University of Insubria with an **MSc in Computer Science** (110/110 cum laude).

I'm based in Varese, Italy, and open to early-career opportunities. [Connect with me on LinkedIn](https://www.linkedin.com/in/marco-cermisoni/).

## Projects

### Securing a cloud-native personal finance application
*Master's thesis*

As part of a five-member team, I worked on the development of a cloud-native personal finance platform deployed on Kubernetes. My responsibilities included implementing the authentication service and designing the platform’s security architecture.

- **Monitoring and observability** — Designed a centralized observability system to monitor Spring Boot microservices and Kafka. Instrumented the services with OpenTelemetry and configured a unified collector to receive application metrics, logs and distributed traces. The same collector scraped Kafka metrics from Prometheus-compatible endpoints. JMX Prometheus Exporter exposed broker and controller metrics, while Kafka Exporter exposed topic and consumer group metrics. Built Grafana dashboards to track HTTP errors, request latency, runtime metrics, Kafka cluster health, topic throughput and consumer lag. Defined service-level objectives for availability and latency and linked logs to traces to investigate failures across services.
- **API protection** — Designed and implemented an application-layer intrusion detection and prevention system by integrating CrowdSec with the Istio ingress gateway. Developed a custom remediation component that synchronizes active IP bans with CrowdSec, submits incoming requests for inspection and enforces access decisions before requests reach backend services. Combined real-time request inspection with asynchronous analysis of access logs to detect threats across multiple requests. Developed custom security rules and detection scenarios to identify malicious activity and automatically enforce temporary IP bans based on threat severity and detection confidence.
- **Anomaly detection** — Developed a behavioral anomaly detection pipeline to identify suspicious API activity that predefined security rules might miss. Mirrored incoming requests for independent analysis without interfering with live traffic and enriched them with identity, device, network and behavioral data. Used Apache Kafka and Apache Spark to process events and extract behavioral features. Combined supervised and unsupervised machine learning techniques to detect unusual individual behavior and distinguish benign anomalies from potential attacks at the incident level. Integrated the findings with CrowdSec to generate alerts for further investigation.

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
