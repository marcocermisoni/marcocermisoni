# Hi, I'm Marco Cermisoni

I graduated from the University of Insubria with an **MSc in Computer Science** (110/110 cum laude).

I'm based in Varese, Italy, and open to early-career opportunities. [Connect with me on LinkedIn](https://www.linkedin.com/in/marco-cermisoni/).

## Projects

### Securing a cloud-native personal finance application
*Master's thesis*

As part of a five-member team, I worked on the development of a cloud-native personal finance platform deployed on Kubernetes. My responsibilities included implementing the authentication service and designing the platform’s security architecture.

- **Monitoring and observability** — Designed a centralized observability system to monitor Spring Boot microservices and Kafka. Instrumented the services with OpenTelemetry and configured a unified collector to receive, process and route application metrics, logs and distributed traces. The same collector scraped Kafka metrics exposed by Prometheus-compatible exporters. Integrated centralized metrics and log storage with a private tracing backend. Built Grafana dashboards to track HTTP request rates, errors, latency, JVM runtime metrics, Kafka cluster health, topic throughput and consumer lag. Defined service-level objectives (SLOs) for each service’s availability and latency and monitored the remaining error budgets. Correlated logs with distributed traces to reconstruct request flows and investigate failures across services.

- **API protection** — Designed and implemented an application-layer intrusion detection and prevention system by integrating CrowdSec with the Istio ingress gateway. Developed a custom remediation component that synchronizes active IP bans, submits incoming requests for inspection and enforces access decisions before requests reach backend services. Configured web application firewall rules for known vulnerabilities and developed custom rules to detect server-side request forgery (SSRF) and remote code execution (RCE) attempts. Combined real-time request inspection with asynchronous access log analysis and event correlation to detect suspicious activity across multiple requests. Implemented selective remediation policies to distinguish monitoring-only alerts from threats requiring temporary IP bans, with durations based on severity and detection confidence. Integrated community threat intelligence to proactively block known malicious IP addresses.

- **Anomaly detection** — Developed a behavioral anomaly detection pipeline to identify suspicious API activity that predefined security rules might miss. Mirrored incoming requests for independent analysis without interfering with live traffic. Built a dedicated security analytics service to enrich requests with identity, device, network and behavioral data, including IP reputation, geolocation and request patterns. Used Apache Kafka to transport and retain security events and Apache Spark to aggregate them, extract behavioral features and run model inference. Generated synthetic traffic to simulate normal activity, benign anomalies and attacks. Trained and evaluated supervised and unsupervised machine learning models to detect unusual individual behavior and classify incidents based on the aggregated activity of multiple actors. Integrated suspected attack findings with CrowdSec to generate alerts for investigation without automatically blocking traffic.

### Simulating a train control and monitoring system
*Bachelor's thesis*

A Train Control and Monitoring System (TCMS) was simulated using Node-RED to reproduce the behavior of onboard subsystems, secure communications between components and evaluate the impact of sensor reporting frequency on latency.

- **Subsystem simulation** — Used JavaScript to model sensors and control logic for braking, climate control and doors. Built an operator dashboard with live readings, door controls, visual alerts and audible alarms. Combined schedules stored in PostgreSQL with simulated passenger counts to display upcoming stops and available seats.
- **Communication and security** — Connected the subsystems through an Eclipse Mosquitto broker and organized MQTT topics by subsystem and sensor. Encrypted MQTT payloads with the Rabbit stream cipher and configured TLS for separate TCP connections using certificates generated with OpenSSL.
- **Latency analysis** — Measured the delay between generating a temperature reading and displaying it on the dashboard. Compared latency distributions in Excel across six simulations lasting 30 or 60 minutes, with readings sent every 1, 5 or 10 seconds.

## Technical skills

| Area | Technologies and practices |
| --- | --- |
| **Languages** | Java, Python, JavaScript, Scala, C, C++, SQL, R |
| **Backend development** | Spring Boot, Spring WebFlux, Spring Security, FastAPI |
| **Identity and access management** | Auth0, Keycloak, OpenID Connect, JWT, role-based access control (RBAC) |
| **API security** | CrowdSec, OWASP Core Rule Set, custom WAF rules, intrusion detection and prevention |
| **Cloud infrastructure and networking** | Linux, Kubernetes, Helm, Istio, Envoy, TLS, mutual TLS (mTLS), OpenSSL |
| **Monitoring and observability** | OpenTelemetry, Grafana, Grafana Alloy, Grafana Tempo, Prometheus exporters |
| **Messaging and integration** | Apache Kafka, MQTT, Eclipse Mosquitto |
| **Industrial IoT and simulation** | Node-RED, sensor simulation, control logic, operator dashboards |
| **Data processing and machine learning** | Apache Spark (Structured Streaming, MLlib), feature engineering, anomaly detection |
| **Databases and storage** | PostgreSQL, Oracle Database, MongoDB, Redis, S3-compatible object storage |
| **Development tools** | Git, Streamlit |
| **Testing and performance analysis** | Locust, latency measurement, statistical analysis in Excel |
