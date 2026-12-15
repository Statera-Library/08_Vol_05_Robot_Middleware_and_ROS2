<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-library.github.io/#repo-08_vol_05_robot_middleware_and_ros2)
- [Statera Library Portal](https://statera-library.github.io/)
<!-- PAI-SG-LINKS:END -->

# Robot Middleware and ROS 2

## About This Volume

**Robot Middleware and ROS 2** examines the software infrastructure that connects distributed robotic components into a coherent, observable, and maintainable physical system. Modern robots combine embedded controllers, sensor drivers, perception modules, localization, planning, motion control, safety supervision, AI inference, and fleet or mission services. Their integration requires more than exchanging messages: interfaces must define data types, timing, ownership, reliability, security, operational states, and fault responses. Across twelve chapters, this volume introduces the ROS 2 execution model, Data Distribution Service (DDS), node organization, communication patterns, real-time considerations, SROS2 security, lifecycle management, deployment practices, and applications to autonomous mobile robots, Physical AI systems, and legged robots. It places middleware within a layered architecture where modularity and interoperability complement, but do not replace, deterministic low-level control and independently assessed protective functions.

**Chapter 01 — ROS 2 Fundamentals** explains the architectural transition from ROS 1 to ROS 2, including the movement away from dependence on a centralized ROS Master toward DDS-backed distributed discovery. The chapter reviews nodes, topics, services, actions, packages, workspaces, interfaces, client libraries, and the ROS middleware abstraction. It considers why modular robotics software must accommodate many processes, computers, and devices whose availability changes during normal operation. Discovery, namespaces, remapping, parameters, and execution boundaries help teams manage such systems without binding every component to a specific hardware product. The chapter also emphasizes that adoption of ROS 2 does not automatically establish production readiness. Hardware support, end-to-end timing, error recovery, configuration control, software maintenance, and integration testing must still be engineered for the robot and its intended environment.

**Chapter 02 — DDS Middleware** develops the data-centric publish-subscribe foundation beneath much of ROS 2. DDS, standardized by the Object Management Group, defines typed topics, participants, data writers, and data readers that can exchange information through a logically shared global data space rather than a single application-level message broker. The chapter discusses discovery, transport behavior, domain isolation, and the practical implications of DDS Quality of Service (QoS) settings such as reliability, durability, history depth, deadlines, liveliness, and lifespan. QoS policies establish a communication contract between publishers and subscribers and should be selected according to each information stream. A high-rate camera feed, motor status stream, transient map announcement, and safety-relevant status message can require different delivery behaviors. Interoperability, resource consumption, network topology, and vendor-specific middleware behavior require verification on the actual deployment platform.

**Chapter 03 — ROS 2 Node Architecture** explores how to decompose robot functionality into coherent nodes, processes, executors, and reusable components. It discusses node responsibilities, public interfaces, callback execution, composition, dependency management, and approaches to isolating faulty functions. The source manuscript introduces managed Lifecycle Nodes with explicit Unconfigured, Inactive, Active, and Finalized states. This structure can separate construction and configuration from authorized operation, which is especially useful for controllers, sensors, localization modules, and other dependent services. The architecture should also specify how nodes react to missing parameters, incompatible device firmware, interrupted communication, invalid sensor input, or startup in an unexpected state. Good node boundaries reduce coupling while allowing resource-sharing and low-latency communication where justified by measurement.

**Chapter 04 — ROS 2 Communication** examines topics, services, and actions as complementary interaction patterns. Topics support asynchronous publication of typed streams such as camera images, laser scans, inertial measurements, odometry, or motion states. Services provide request-response operations for bounded transactions, while actions represent longer-running tasks that benefit from feedback and cancellation. The chapter considers message and interface definitions, publisher-subscriber decoupling, callback groups, executor scheduling, interface versioning, and communication between processes or computing nodes. Timestamping, frame conventions, and the age of data are critical when sensor observations inform physical commands. Appropriate QoS configuration, queue depth, timeout behavior, and overload policies help prevent a robot from acting on stale information. Communication APIs should express the intent and timing requirements of each exchange, not merely its serialized data structure.

**Chapter 05 — ROS 2 Real-Time** investigates where a distributed middleware framework fits within systems that require predictable execution. ROS 2 offers useful mechanisms for real-time-oriented design, but an ordinary ROS 2 node running on a general-purpose Linux distribution is not inherently hard real-time. The chapter discusses bounded latency, jitter, callback scheduling, memory allocation, executor behavior, operating-system scheduling, middleware overhead, and the effects of network traffic. It distinguishes high-rate, tightly constrained servo and protection loops from more variable workloads such as navigation, perception, logging, or learned policy inference. Where necessary, motor-current and joint-level control can remain on dedicated MCUs or real-time controllers while ROS 2 communicates higher-level commands and state. Performance should be assessed with traceable worst-case measurements under representative loads instead of relying on average callback execution times.

**Chapter 06 — ROS 2 Security** describes the SROS2 framework and its relationship to the underlying DDS Security mechanisms. The chapter addresses identity creation, certificates, trust anchors, authentication, encryption, access-control policies, and management of security artifacts used by distributed robot processes. It explains how participants can be authorized to publish, subscribe, or otherwise interact only through approved communication interfaces. Security design must encompass deployment as well as runtime behavior: keys need secure storage and rotation, policies need lifecycle management, and compromised nodes must not be implicitly trusted because they share a robot network. The chapter considers multi-robot environments, remote maintenance, data confidentiality, command integrity, and the relationship between cyber incidents and physical consequences. DDS Security support and correct configuration must be verified for the selected RMW implementation and production environment.

**Chapter 07 — ROS 2 Lifecycle Management** goes deeper into managed node states and transitions, including configuration, activation, deactivation, cleanup, shutdown, and error processing. In a complex robot, a running process is not proof that the corresponding subsystem is calibrated, connected, or ready to perform its physical function. Lifecycle control allows a supervisor to enforce prerequisites and sequence startup across sensors, localization, navigation, controllers, and dependent AI services. The chapter discusses transition callbacks, state reporting, recovery, configuration changes, and coordination with system-level mission states. A practical design should define what happens if a sensor fails during activation, an actuator becomes unavailable during operation, or a parameter update requires reconfiguration. Lifecycle transitions should be tested as operational events, including interrupted initialization and repeated restart cycles.

**Chapter 08 — ROS 2 Deployment and DevOps** addresses the engineering work needed to turn a development workspace into a reproducible fleet or product release. It examines containerization, ROS distribution and operating-system compatibility, Dockerfile practices, dependency management with package tools, workspace builds, continuous integration, testing, logging, and release configuration. Container images can reduce differences between development machines, test systems, edge computers, and deployed robots, but they do not eliminate hardware-driver dependencies or solve real-time scheduling problems by themselves. The chapter considers target CPU architecture, base-image provenance, version pinning, device permissions, networking, GPU access, update safety, and rollback requirements. Production deployment should preserve compatibility among firmware, robot descriptions, calibration data, ROS packages, middleware settings, and AI runtimes while allowing engineers to reproduce a specific deployed configuration.

**Chapter 09 — ROS 2 for AMR** develops a layered software architecture for autonomous mobile robots. The source manuscript describes hardware-facing components for motors, encoders, brakes, battery systems, LiDAR, cameras, inertial sensors, and protective devices. It introduces robot descriptions and geometric frames, including URDF and tf2 transformations across map, odom, base, and sensor coordinate systems. The chapter considers how ros2_control, localization, obstacle perception, route planning, navigation, diagnostics, and fleet interfaces connect through explicit software boundaries. AMR navigation depends on consistent timestamps, calibrated geometry, correct coordinate conventions, and appropriately configured message reliability. The chapter also emphasizes separation of autonomous navigation decisions from the deterministic drive-controller and independently implemented safety functions. Deployment requires verification under realistic traffic, network loss, localization degradation, and unexpected obstacle conditions.

**Chapter 10 — ROS 2 for Physical AI** examines the integration of learned perception, multimodal reasoning, world models, and robot policies with established robotics interfaces. The manuscript places AI inference in a modular layer connected to sensing, preprocessing, state estimation, decision integration, planning, and physical execution rather than replacing DDS, ROS 2, or deterministic motor control. Cameras, LiDAR, radar, IMU, and joint-state information may require synchronized timestamps, coordinate transformations, normalization, and tensor preparation before reaching a model. Specialized inference nodes can perform semantic understanding, object detection, scene interpretation, prediction, or policy generation. The chapter considers GPU scheduling, data freshness, inference latency, bounded action interfaces, monitoring, and graceful fallback when a model is unavailable or uncertain. Responsible integration requires validation of model outputs against the real machine's physical and safety constraints.

**Chapter 11 — ROS 2 for Legged Robots** studies software coordination for robots whose movement depends on intermittent contacts, balance, joint dynamics, and rapid state estimation. Humanoids and quadrupeds require accurate synchronization among joint encoders, inertial sensors, contact measurements, perception, and control states. The chapter explains why high-frequency torque, position, and current loops often reside on dedicated real-time processors or drive controllers, while ROS 2 supports supervisory coordination, gait planning, mapping, perception, diagnostics, and AI inference. It examines contact-dependent state transitions, time alignment, locomotion state estimation, command freshness, network fault responses, and interactions between motion objectives and whole-body behavior. The middleware architecture must allow new perception and planning capabilities without allowing variable-latency work to destabilize low-level motion. The robot's actual control performance and fault response must be established through hardware testing.

**Chapter 12 — ROS 2 Case Studies** synthesizes the preceding design patterns through representative integration scenarios. The opening case in the source manuscript considers a production-oriented indoor AMR stack based on ROS 2 Humble, with sensing, localization, navigation, drive control, safety supervision, diagnostics, and fleet connectivity organized into managed subsystems. It highlights the value of standardized hardware interfaces, accurate robot models, carefully configured QoS, and explicit startup and failure recovery. Broader case-study methodology can compare different robotics platforms according to compute resources, communication demands, lifecycle requirements, maintenance processes, and operational constraints. A meaningful implementation study should identify the target software version, device configuration, message contracts, execution topology, measured communication behavior, acceptance tests, and known limitations. Illustrative architectures should not be mistaken for evidence that a particular field deployment has achieved certified safety or validated commercial reliability.

Together, the twelve chapters establish a design methodology for distributed robot software: define subsystem boundaries, specify message contracts and timing assumptions, select middleware policies, allocate critical control paths appropriately, supervise lifecycle states, secure communication, and manage reproducible releases. An architecture should document its failure modes and recovery behavior just as carefully as its normal message flow. Practical tests should include delayed or missing sensor data, node restarts, high CPU or network utilization, security configuration errors, broken dependencies, and partial hardware failures. The effectiveness of ROS 2 is determined by how well these system-level responsibilities are integrated and validated, not simply by the number of nodes or packages deployed.

Within the **Statera Library** and **Physical AI Spider Grid (PAI-SG)**, ROS 2 provides a modular interface layer connecting intelligent capabilities to deployed robotic platforms. **Edge AI** supports local perception and execution under robot-specific timing and power constraints; **On-Premise AI** supports simulation, system integration, model development, and engineering validation; **Cloud AI** supports shared knowledge and fleet-scale lifecycle analysis. These are complementary roles. Robot middleware does not by itself guarantee deterministic timing, dependable cybersecurity, safe human interaction, or regulatory compliance. This volume is a technical educational and engineering reference grounded in its chapter manuscripts, not a declaration of certified field performance.

---

## Chapter Directory

- [Chapter 01 — ROS 2 Fundamentals](Chapter_01_ROS2_Fundamentals/)
- [Chapter 02 — DDS Middleware](Chapter_02_DDS_Middleware/)
- [Chapter 03 — ROS 2 Node Architecture](Chapter_03_ROS2_Node_Architecture/)
- [Chapter 04 — ROS 2 Communication](Chapter_04_ROS2_Communication/)
- [Chapter 05 — ROS 2 Real-Time](Chapter_05_ROS2_Real_Time/)
- [Chapter 06 — ROS 2 Security](Chapter_06_ROS2_Security/)
- [Chapter 07 — ROS 2 Lifecycle Management](Chapter_07_ROS2_Lifecycle_Management/)
- [Chapter 08 — ROS 2 Deployment and DevOps](Chapter_08_ROS2_Deployment_and_DevOps/)
- [Chapter 09 — ROS 2 for AMR](Chapter_09_ROS2_for_AMR/)
- [Chapter 10 — ROS 2 for Physical AI](Chapter_10_ROS2_for_Physical_AI/)
- [Chapter 11 — ROS 2 for Legged Robots](Chapter_11_ROS2_for_Legged_Robots/)
- [Chapter 12 — ROS 2 Case Studies](Chapter_12_ROS2_Case_Studies/)

---

# Statera Working Group — Physical AI Knowledge Initiative

## About This Working Group

The **Statera Working Group** is an open technical knowledge initiative dedicated to building systematic engineering knowledge around **Physical AI, autonomous robotics, embodied intelligence, robot software, AI infrastructure, and intelligent mobility systems**.

Repositories in the Statera Library are organized as technical manuscripts, conceptual studies, and reference architectures linking foundational knowledge with practical engineering. Coordinated by **Richard Minsoo Go**, the initiative encourages interdisciplinary collaboration, reproducible experimentation, and reliable implementation of intelligent robotic systems.

---

## Physical AI Spider Grid (PAI-SG)

![Physical AI Spider Grid](assets/Spider_Grid.png)

The **Physical AI Spider Grid (PAI-SG)** integrates intelligent physical systems with **Edge AI**, **On-Premise AI**, and **Cloud AI**. Edge AI provides local sensing, inference, and physical execution; On-Premise AI supports development, simulation, and system validation; Cloud AI supports collective research knowledge and lifecycle intelligence. ROS 2 and DDS enable modular communication among robotic functions while appropriately designed real-time controllers, cybersecurity controls, and protective systems handle requirements that messaging alone cannot satisfy.

---

## Global Collaboration

The Statera Working Group welcomes researchers, robotics engineers, ROS 2 and DDS specialists, AI and control-system developers, universities, and industry organizations interested in technical knowledge exchange and joint research for dependable Physical AI systems.

---

## Research, Contribution, and Donation

These manuscripts are provided for technical education, research, and engineering collaboration. Research partnerships, constructive technical contributions, sponsorship, and donations that support the initiative are welcome.

---

## Contact

**Richard Minsoo Go**  
Statera Working Group

**Personal / Research Contact:**  
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

**Professional / Business Contact (Hills Robotics):**  
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

**LinkedIn:**  
[Richard Minsoo Go](https://www.linkedin.com/in/ACoAAE9zpOEBysVwMVitPiTSBZFTYakIHHJ9yEo)

---

**Physical AI Spider Grid (PAI-SG)**  
*Connecting Physical Intelligence — From Edge to Collective Intelligence — For a Smarter Real World*

**Many Robots · One Intelligence · A Smarter Tomorrow**
