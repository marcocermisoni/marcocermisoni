# Hi, I'm Marco Cermisoni

I graduated from the University of Insubria with an **MSc in Computer Science** (110/110 cum laude).

I'm based in Varese, Italy, and open to early-career opportunities. [Connect with me on LinkedIn](https://www.linkedin.com/in/marco-cermisoni/).

## Projects

### Securing a cloud-native personal finance application
*Master's thesis*

As part of a five-member team, I worked on the development of a cloud-native personal finance platform deployed on Kubernetes. My responsibilities included implementing the authentication service and designing the platform’s security architecture.

- **Monitoring and observability** — Designed a centralized observability system to monitor Spring Boot microservices and Kafka. Instrumented the services with OpenTelemetry and configured a unified collector to receive, process and route application metrics, logs and distributed traces. The same collector scraped Kafka metrics exposed by Prometheus-compatible exporters. Integrated centralized metrics and log storage with a private tracing backend. Built Grafana dashboards to track HTTP request rates, errors, latency, JVM runtime metrics, Kafka cluster health, topic throughput and consumer lag. Defined service-level objectives (SLOs) for availability and latency for each service and monitored the remaining error budgets. Correlated logs with distributed traces to reconstruct request flows and investigate failures across services.
- **API protection** — Designed and implemented an application-layer intrusion detection and prevention system by integrating CrowdSec with the Istio ingress gateway. Developed a custom remediation component that synchronizes active IP bans, submits incoming requests for inspection and enforces access decisions before requests reach backend services. Configured web application firewall rules for known vulnerabilities and developed custom rules to detect server-side request forgery (SSRF) and remote code execution (RCE) attempts. Combined real-time request inspection with asynchronous access log analysis and event correlation to detect suspicious activity across multiple requests. Implemented selective remediation policies to distinguish monitoring-only alerts from threats requiring temporary IP bans, with durations based on severity and detection confidence. Integrated community threat intelligence to proactively block known malicious IP addresses.
- **Anomaly detection** — Developed a behavioral anomaly detection pipeline to identify suspicious API activity that predefined security rules might miss. Mirrored incoming requests for independent analysis without interfering with live traffic. Built a dedicated security analytics service to enrich requests with identity, device, network and behavioral data, including IP reputation, geolocation and request patterns. Used Apache Kafka to transport and retain security events and Apache Spark to aggregate them, extract behavioral features and run model inference. Generated synthetic traffic to simulate normal activity, benign anomalies and attacks. Trained and evaluated supervised and unsupervised machine learning models to detect unusual individual behavior and classify incidents based on the aggregated activity of multiple actors. Integrated suspected attack findings with CrowdSec to generate alerts for investigation without automatically blocking traffic.

### Simulating a train control and monitoring system
*Bachelor's thesis*

I built a **Node-RED** simulation of a train's onboard systems, including braking, climate control and passenger information. The subsystems exchanged messages over **MQTT**, and an operator dashboard displayed their status in real time.

To study how reporting frequency affected latency, I varied the interval between temperature readings from the climate control system and measured message delays in 30- and 60-minute simulations.

## Technical skills

| Area | Technologies and practices |
| --- | --- |
| **Languages** | Java, Python, Scala, C, C++, SQL |
| **Backend development** | Spring Boot, Spring WebFlux, Spring Security, FastAPI |
| **Identity and access management** | Auth0, Keycloak, OpenID Connect, JWT, Role-based access control (RBAC) |
| **API security** | CrowdSec, OWASP Core Rule Set, custom WAF rules, intrusion detection and prevention |
| **Cloud infrastructure and networking** | Linux, Kubernetes, Helm, Istio, Envoy, Mutual TLS (mTLS) |
| **Monitoring and observability** | OpenTelemetry, Grafana, Grafana Alloy, Grafana Tempo, Prometheus exporters |
| **Messaging and integration** | Apache Kafka, MQTT, Node-RED |
| **Data processing and machine learning** | Apache Spark (Structured Streaming, MLlib), feature engineering, anomaly detection |
| **Databases and storage** | PostgreSQL, Oracle Database, MongoDB, Redis, S3-compatible object storage |
| **Development and testing tools** | Git, Streamlit, Locust |
