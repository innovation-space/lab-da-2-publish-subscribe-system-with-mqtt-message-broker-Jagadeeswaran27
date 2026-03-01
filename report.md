# MQTT-Based Publish-Subscribe Smart Campus Monitoring System

---

## 1. Introduction

### 1.1 MQTT and Publish-Subscribe Architecture

MQTT (Message Queuing Telemetry Transport) is a lightweight, open-standard messaging protocol designed for constrained devices and low-bandwidth, high-latency, or unreliable networks. Originally developed by IBM in 1999, MQTT has since become a foundational protocol in the Internet of Things (IoT) ecosystem due to its minimal overhead and efficient message delivery mechanisms.

The publish-subscribe (pub/sub) paradigm is a messaging pattern in which message senders, known as **publishers**, do not transmit messages directly to specific receivers, known as **subscribers**. Instead, messages are categorized into **topics** and routed through an intermediary known as a **broker**. Subscribers express interest in one or more topics, and the broker ensures that published messages are delivered to all relevant subscribers. This architectural pattern enables loose coupling between components, facilitating scalability and flexibility in distributed systems.

### 1.2 Project Objectives

The primary objectives of this project are as follows:

- Demonstrate the publish-subscribe communication model using the MQTT protocol.
- Deploy a fully containerized monitoring system using Docker.
- Implement a hierarchical topic structure for organized message routing.
- Explore MQTT features including Quality of Service (QoS) levels, retained messages, and wildcard subscriptions.
- Visualize real-time sensor data through a Node-RED dashboard.

---

## 2. System Overview

### 2.1 Component Description

The system comprises the following principal components:

| Component      | Role                                                                                                      |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| **Publishers** | Simulate IoT sensors that publish temperature, humidity, and status data to MQTT topics.                  |
| **Broker**     | Eclipse Mosquitto serves as the central MQTT broker, routing messages between publishers and subscribers. |
| **Subscriber** | Node-RED acts as the subscriber, receiving messages from the broker on subscribed topics.                 |
| **Dashboard**  | Node-RED Dashboard provides a web-based interface for real-time data visualization.                       |

### 2.2 Data Flow Diagram

```
+-------------+       +-------------------+       +--------------+       +-------------+
|  Publisher   | --->  |   MQTT Broker     | --->  |  Subscriber  | --->  |  Dashboard  |
| (Sensor      |       | (Eclipse          |       | (Node-RED)   |       | (Node-RED   |
|  Simulator)  |       |  Mosquitto)       |       |              |       |  Dashboard) |
+-------------+       +-------------------+       +--------------+       +-------------+
      |                        |                          |
      |    Publish to Topic    |   Forward to Subscribers |
      +------------------------+--------------------------+

Topics:
  campus/blockA/temperature
  campus/blockA/humidity
  campus/blockA/status
```

---

## 3. Technologies Used

| Technology         | Version / Details     | Purpose                                               |
| ------------------ | --------------------- | ----------------------------------------------------- |
| Docker             | Latest                | Containerization of all system components             |
| Eclipse Mosquitto  | Official Docker Image | Lightweight MQTT message broker                       |
| Node-RED           | Official Docker Image | Flow-based programming tool for wiring IoT components |
| Node-RED Dashboard | Installed via Palette | Web-based UI for real-time data visualization         |
| MQTT Protocol      | v3.1.1 / v5.0         | Lightweight messaging protocol for IoT communication  |

### 3.1 Docker

Docker provides operating-system-level virtualization, enabling the deployment of applications within isolated containers. In this project, Docker ensures consistent and reproducible deployment of the Mosquitto broker and Node-RED runtime across different environments.

### 3.2 Eclipse Mosquitto

Mosquitto is an open-source message broker that implements the MQTT protocol. It is lightweight, suitable for deployment on low-power devices, and supports all MQTT features including QoS levels, retained messages, and wildcard subscriptions.

### 3.3 Node-RED

Node-RED is a flow-based development tool built on Node.js, providing a browser-based editor for wiring together hardware devices, APIs, and online services. It offers native support for MQTT nodes, making it an ideal platform for subscribing to broker topics and processing incoming messages.

### 3.4 Node-RED Dashboard

The Node-RED Dashboard module extends Node-RED with a set of UI nodes that enable the creation of live dashboards. It supports a variety of widgets including gauges, charts, text displays, and interactive controls.

---

## 4. Publish-Subscribe Architecture

### 4.1 Roles and Responsibilities

**Publisher:** A publisher is any entity that generates and sends messages to a specific topic on the broker. Publishers are unaware of the identity or number of subscribers. In this project, publishers simulate IoT sensors transmitting environmental data.

**Broker:** The broker is the central hub responsible for receiving all published messages, filtering them by topic, and distributing them to the appropriate subscribers. Eclipse Mosquitto fulfills this role, managing client connections, topic subscriptions, and message delivery.

**Subscriber:** A subscriber registers interest in one or more topics with the broker. Upon receiving a message on a subscribed topic, the broker forwards the message to the subscriber. Node-RED serves as the subscriber in this system, processing and visualizing incoming data.

### 4.2 Decoupling and Scalability

The publish-subscribe model introduces three dimensions of decoupling:

1. **Space Decoupling:** Publishers and subscribers do not need to know each other's network addresses or identities.
2. **Time Decoupling:** Publishers and subscribers do not need to be active simultaneously. Retained messages and persistent sessions enable asynchronous communication.
3. **Synchronization Decoupling:** Operations on both sides are not interrupted during publishing or receiving.

This decoupling enables horizontal scalability. New publishers or subscribers can be added to the system without modifying existing components. The broker handles all routing logic, allowing the system to scale independently on both the publishing and subscribing sides.

---

## 5. Topic Hierarchy

### 5.1 Topic Structure

MQTT topics are organized in a hierarchical structure using forward slashes (`/`) as level separators. The topic hierarchy implemented in this project is as follows:

```
campus/blockA/temperature
campus/blockA/humidity
campus/blockA/status
```

### 5.2 Hierarchical Design Rationale

| Topic                       | Description                                     |
| --------------------------- | ----------------------------------------------- |
| `campus/blockA/temperature` | Publishes temperature readings from Block A     |
| `campus/blockA/humidity`    | Publishes humidity readings from Block A        |
| `campus/blockA/status`      | Publishes operational status of Block A systems |

The hierarchical design follows a logical taxonomy: **location** (campus) > **specific area** (blockA) > **data type** (temperature, humidity, status). This structure offers several advantages:

- **Organization:** Topics are logically grouped, making the system intuitive to manage.
- **Granular Subscription:** Subscribers can subscribe to individual topics for specific data or use wildcards for broader subscriptions.
- **Extensibility:** Additional blocks (e.g., `campus/blockB/temperature`) or data types can be introduced without restructuring existing topics.

---

## 6. Wildcard Subscription

### 6.1 Multi-Level Wildcard (`#`)

MQTT supports wildcard characters in topic subscriptions to enable flexible message filtering. The multi-level wildcard (`#`) matches any number of levels within a topic hierarchy.

In this project, the following wildcard subscription is used:

```
campus/blockA/#
```

### 6.2 Wildcard Behavior

The subscription `campus/blockA/#` matches all topics that begin with `campus/blockA/`, regardless of the number of subsequent levels. This includes:

- `campus/blockA/temperature`
- `campus/blockA/humidity`
- `campus/blockA/status`
- `campus/blockA/sensors/light` (if such a topic were to exist)

| Wildcard | Symbol | Scope                                      | Example Subscription   |
| -------- | ------ | ------------------------------------------ | ---------------------- |
| Single   | `+`    | Matches exactly one topic level            | `campus/+/temperature` |
| Multi    | `#`    | Matches zero or more levels (must be last) | `campus/blockA/#`      |

The multi-level wildcard must always be the last character in the subscription string and must be preceded by a topic level separator. This mechanism simplifies subscriber configuration, as a single subscription can capture all data streams from a particular area without enumerating each topic individually.

---

## 7. Quality of Service (QoS)

### 7.1 QoS Levels

MQTT defines three levels of Quality of Service that govern the delivery guarantees between the publisher and the broker, as well as between the broker and the subscriber.

**QoS 0 - At Most Once:** The message is delivered at most once, with no acknowledgment from the receiver. This is the fastest delivery mode but offers no guarantee that the message was received. It is often referred to as "fire and forget."

**QoS 1 - At Least Once:** The message is guaranteed to be delivered at least once. The sender stores the message until it receives an acknowledgment (PUBACK) from the receiver. Duplicate messages may occur if acknowledgments are lost.

**QoS 2 - Exactly Once:** The message is guaranteed to be delivered exactly once through a four-step handshake process (PUBLISH, PUBREC, PUBREL, PUBCOMP). This is the most reliable but slowest delivery mode.

### 7.2 QoS Comparison Table

| QoS Level | Delivery Guarantee | Acknowledgment          | Use Case                             | Performance |
| --------- | ------------------ | ----------------------- | ------------------------------------ | ----------- |
| 0         | At most once       | None                    | Non-critical, frequent data          | Fastest     |
| 1         | At least once      | PUBACK                  | Important but tolerant of duplicates | Moderate    |
| 2         | Exactly once       | PUBREC, PUBREL, PUBCOMP | Critical, no duplicates allowed      | Slowest     |

### 7.3 QoS Assignment in This Project

| Topic                       | QoS Level | Justification                                                                                        |
| --------------------------- | --------- | ---------------------------------------------------------------------------------------------------- |
| `campus/blockA/temperature` | QoS 0     | Temperature data is published frequently; occasional loss is acceptable.                             |
| `campus/blockA/humidity`    | QoS 1     | Humidity readings are important for monitoring; at-least-once delivery ensures data availability.    |
| `campus/blockA/status`      | QoS 2     | Operational status messages are critical; exactly-once delivery prevents duplicate or missed alerts. |

---

## 8. Retained Messages

### 8.1 Retained Flag Behavior

When a message is published with the **retained flag** set to `true`, the MQTT broker stores the last message published on that topic. Any new subscriber that subscribes to the topic will immediately receive the most recently retained message, even if it was published before the subscription was established.

Key characteristics of retained messages:

- Only the **last** retained message per topic is stored by the broker.
- A retained message can be cleared by publishing an empty payload with the retained flag set.
- Retained messages are delivered to new subscribers upon subscription, providing immediate context.

### 8.2 Demonstration

The retained message functionality was demonstrated using the `campus/blockA/status` topic:

1. A publisher sends the message `"online"` to `campus/blockA/status` with the retained flag enabled.
2. The subscriber (Node-RED) is stopped or disconnected.
3. Upon restarting the subscriber and re-subscribing to `campus/blockA/status`, the retained message `"online"` is automatically received without the publisher needing to resend the message.

This behavior is particularly valuable in IoT scenarios where devices may connect and disconnect intermittently and need to receive the latest known state of a system immediately upon reconnection.

---

## 9. Dashboard Implementation

### 9.1 Dashboard Widgets

The Node-RED Dashboard was configured with the following widgets to visualize the three data streams:

| Widget       | Type  | Topic                       | Description                                                        |
| ------------ | ----- | --------------------------- | ------------------------------------------------------------------ |
| Gauge        | Gauge | `campus/blockA/temperature` | Displays current temperature as a radial gauge with min/max range. |
| Line Chart   | Chart | `campus/blockA/humidity`    | Plots humidity readings over time as a continuous line chart.      |
| Text Display | Text  | `campus/blockA/status`      | Shows the current operational status as a text string.             |

### 9.2 Message Routing with Switch Node

Node-RED's **switch node** is employed to route incoming MQTT messages to the appropriate dashboard widget based on the `msg.topic` property. Since the subscriber uses the wildcard subscription `campus/blockA/#`, all messages from Block A arrive through a single MQTT input node. The switch node inspects `msg.topic` and directs messages as follows:

- If `msg.topic` equals `campus/blockA/temperature`, the message is routed to the gauge widget.
- If `msg.topic` equals `campus/blockA/humidity`, the message is routed to the line chart widget.
- If `msg.topic` equals `campus/blockA/status`, the message is routed to the text display widget.

This approach maintains a clean and modular flow architecture, enabling easy extension for additional topics or widgets.

---

## 10. Docker Deployment

### 10.1 Deployment Commands

The following Docker commands are used to deploy the system components:

**Step 1: Create a Docker Network**

```bash
docker network create mqtt-network
```

This creates an isolated Docker network that enables inter-container communication by container name.

**Step 2: Deploy the Mosquitto MQTT Broker**

```bash
docker run -d --name mosquitto --network mqtt-network -p 1883:1883 eclipse-mosquitto
```

This command starts the Mosquitto broker in detached mode, connects it to the `mqtt-network`, and maps port 1883 (the default MQTT port) to the host.

**Step 3: Deploy Node-RED**

```bash
docker run -d --name node-red --network mqtt-network -p 1880:1880 -v node_red_data:/data nodered/node-red
```

This command starts Node-RED in detached mode, connects it to the same network, maps port 1880 for the web editor, and mounts a named volume (`node_red_data`) for persistent storage of flows and configurations.

### 10.2 Benefits of Containerization

| Benefit                   | Description                                                                     |
| ------------------------- | ------------------------------------------------------------------------------- |
| **Isolation**             | Each service runs in its own container, preventing dependency conflicts.        |
| **Reproducibility**       | Docker images ensure consistent deployment across different machines.           |
| **Portability**           | Containers can be deployed on any Docker-supported platform.                    |
| **Simplified Networking** | Docker networks provide DNS-based service discovery between containers.         |
| **Scalability**           | Services can be independently scaled by running additional container instances. |

---

## 11. Demonstration Summary

The deployed system successfully demonstrates the following MQTT concepts and capabilities:

1. **Publish-Subscribe Communication:** Multiple sensor simulations publish data to distinct topics, and Node-RED subscribes to and processes these messages in real time.
2. **Hierarchical Topic Design:** The structured topic hierarchy (`campus/blockA/<data_type>`) enables organized and extensible message routing.
3. **Wildcard Subscription:** The use of `campus/blockA/#` allows a single subscription to capture all data streams from a specific block.
4. **Quality of Service Levels:** QoS 0, 1, and 2 are applied to different topics based on the criticality of the data, demonstrating the trade-off between reliability and performance.
5. **Retained Messages:** The retained flag ensures that new subscribers receive the latest known state immediately upon connection.
6. **Real-Time Dashboard:** Node-RED Dashboard provides live visualization of sensor data through gauges, charts, and text widgets.
7. **Containerized Deployment:** Docker enables isolated, reproducible, and portable deployment of all system components.

---

## 12. Conclusion

This project demonstrates the practical application of the MQTT publish-subscribe messaging protocol in a smart campus monitoring scenario. Through the implementation of a containerized system comprising an Eclipse Mosquitto broker, simulated IoT publishers, and a Node-RED subscriber with a real-time dashboard, the project explores key MQTT features including hierarchical topic design, wildcard subscriptions, Quality of Service levels, and retained messages.

The system architecture adheres to the principles of loose coupling and modularity inherent in the publish-subscribe paradigm. Publishers and subscribers operate independently, communicating exclusively through the broker. This design enables seamless scalability, as additional sensors, data types, or monitoring locations can be integrated without modifying existing components.

The concepts and patterns demonstrated in this project are directly applicable to real-world IoT deployments, including smart buildings, industrial monitoring, environmental sensing, and campus infrastructure management. The combination of MQTT's lightweight protocol, Docker's containerization capabilities, and Node-RED's visual programming interface provides a robust and accessible framework for building scalable IoT systems.

---

_Report prepared for the Distributed Applications Laboratory._
_Date: March 2026_
