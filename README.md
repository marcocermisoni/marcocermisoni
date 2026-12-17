# Hi, I'm Marco Cermisoni

I graduated from the University of Insubria with an **MSc in Computer Science** (110/110 cum laude).

I'm based in Varese, Italy, and open to early-career opportunities. [Connect with me on LinkedIn](https://www.linkedin.com/in/marco-cermisoni/).

## Projects

### Securing a cloud-native personal finance application
*Master's thesis*

As part of a five-member team, I worked on the development of a cloud-native personal finance platform deployed on Kubernetes. My responsibilities included implementing the authentication service and designing the platform’s security architecture.

- **Observability and monitoring** — Centralised metrics, logs and distributed traces with OpenTelemetry and Grafana. Dashboards track service availability, latency and Kafka health, while trace-linked logs make it possible to follow a request across microservices and pinpoint where it failed.
- **Application-layer protection** — Integrated CrowdSec with Istio to block malicious requests before they reach backend services and detect threats that emerge across multiple requests. For selected threats, the system automatically enforces temporary IP bans, with the duration determined by threat severity and detection confidence.
- **Security analytics** — Developed a Kafka and Spark pipeline that analyses mirrored API traffic independently of live requests. The pipeline enriches requests with identity, device and network data, then applies supervised and unsupervised machine learning to detect unusual behaviour across request sequences. Findings generate alerts in CrowdSec for review.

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
