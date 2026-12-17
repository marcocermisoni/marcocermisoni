# Hi, I'm Marco Cermisoni

I graduated from the University of Insubria with an **MSc in Computer Science** (110/110 cum laude).

I'm based in Varese, Italy, and open to early-career opportunities. [Connect with me on LinkedIn](https://www.linkedin.com/in/marco-cermisoni/).

## Projects

### Securing a cloud-native personal finance application
*Master's thesis*

As part of a five-member team, I worked on the development of a cloud-native personal finance platform deployed on Kubernetes. My responsibilities included implementing the authentication service and designing the platform’s security architecture.

- **Monitoring and observability** — Instrumented Spring Boot microservices with OpenTelemetry and configured Grafana to visualise metrics, logs and distributed traces. This made it possible to follow requests across services and monitor Kafka consumer lag. Linking logs to traces made it easier to pinpoint which service caused a failed or slow request.
- **API protection** — Integrated CrowdSec with the Istio ingress gateway to inspect incoming API requests and block malicious traffic before it reached the backend services. The system also correlated activity across multiple requests to detect recurring threats and automatically applied temporary IP bans for selected alerts.
- **Anomaly detection** — Developed a pipeline using Apache Kafka and Apache Spark to analyse API traffic. Applied supervised and unsupervised machine learning techniques to identify unusual patterns in user behaviour. Enriching mirrored requests with identity, device and network data allowed the pipeline to flag suspicious behaviour in CrowdSec without interrupting live requests.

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
