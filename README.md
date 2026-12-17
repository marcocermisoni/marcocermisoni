# Hi, I'm Marco Cermisoni

**MSc in Computer Science** · University of Insubria · 110/110 cum laude

I'm based in Varese, Italy. I enjoy building distributed systems and studying how they behave. My thesis projects took me from measuring message delays on a simulated train to detecting suspicious API requests in a cloud application.

I'm open to early-career opportunities. [Connect with me on LinkedIn](https://www.linkedin.com/in/marco-cermisoni/).

## Selected projects

### Securing a cloud-native personal finance application
*Master's thesis*

As part of a five-person team, I co-developed the authentication service for a platform running on Kubernetes. I independently designed and implemented three parts of its security architecture.

- **Observability** — I used OpenTelemetry and Grafana to trace requests across Spring Boot microservices and monitor Kafka traffic.
- **API protection** — I built a bridge between Istio and CrowdSec to block suspicious requests before they reached backend services.
- **Anomaly detection** — I built a pipeline with Apache Kafka and Apache Spark to analyse API traffic. On a held-out test set of 340 synthetic incidents, a random forest classifier achieved a **macro F1 score of 0.956**.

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
