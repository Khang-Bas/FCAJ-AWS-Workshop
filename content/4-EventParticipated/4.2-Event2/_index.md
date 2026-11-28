---
title: "Event 2"
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Recap: AWS Cloud Day and AI

I attended **AWS Cloud Day and AI** to examine how cloud architecture, data modernization, and agentic AI come together in real enterprise production environments. Combining engineering principles from the main keynote with insights across specialized technical sessions, this report highlights the design decisions required to build AI-enabled systems that remain reliable, governable, and cost-effective at scale.

### Event Information

| Field | Details |
| :--- | :--- |
| Location | Floor 26, Bitexco Financial Tower, Ho Chi Minh City. |
| Date | Tuesday, September 29, 2026. |
| Time | 8:00 AM - 5:00PM. |
| Role | Attendee. |

### Published Program

According to the schedule published on the AWS Cloud and AI Day Hanoi page, the main sessions took place across the following time slots:

| Time | Activity |
| :--- | :--- |
| 07:30 - 09:00 | Guest reception, check-in, and Expo area opening. |
| 09:00 - 10:15 | Main Keynote session. |
| 10:15 - 11:00 | Break, networking, and Expo tour. |
| 11:00 - 12:05 | Morning breakout sessions. |
| 12:05 - 13:10 | Lunch, networking, and Expo tour. |
| 13:10 - 14:50 | Afternoon breakout sessions, part 1. |
| 14:50 - 15:20 | Mid-afternoon break and Expo tour. |
| 15:20 - 17:00 | Afternoon breakout sessions, part 2. |
| 17:00 | Event closing. |


### Featured Speakers

Speakers from the keynote and the 39 program sessions, grouped by organization:

- **Amazon / Keynote:** **Dr. Werner Vogels** – Chief Technology Officer and Vice President, Amazon (Keynote)
- **AWS – Solutions Architects:** **Phuc Nguyen**, **Diep Nguyen Hoang**, **Dzung Ha**, **Khoi Phan**, **Quan Phuong**, **Trung Nguyen**, **Thanh Dang**, **Taiki Dang**, **Hien**
- **AWS – Senior / Specialist Solutions Architects:** **Thi Nguyen**, **Lai Trung Hieu**, **Huy Tran** – Senior Solutions Architect; **Trung Tri Nguyen** – Analytics Specialist Solutions Architect; **Toan Huynh** – Specialist Solutions Architect
- **AWS – Customer / Account Management:** **Hung Hoang**, **Linh Pham** – Senior Customer Solutions Manager; **Luu Thuy Linh** – Account Manager; **Tan Huynh**, **Trung Nguyen** – Technical Account Manager
- **AWS Professional Services:** **Thanh Nguyen** – Senior Delivery Consultant
- **VPBank:** **Thai Hong Pham** – Head of Enterprise Data Architect; **Yen Trinh** – Application Platform Engineer
- **Techcom Securities (TCBS):** **Đoàn Thế Long** – Senior Manager, Software Engineering
- **Vietnam International Bank (VIB):** **Tuan Le** – Head of AI Center; **Hoang Nguyen** – AWS Cloud Engineer
- **TechX Corporation:** **Ngô Mạnh Hà** – CEO
- **Techcom Life:** **Pham Tan Anh Khoa** – Head of Technology Governance & Delivery; **Vu Quang Tam** – Project Manager, AI Initiatives
- **G-AsiaPacific Vietnam:** **Vo Xuan Minh Tuan** – Senior Solutions Architect; **Phạm Thị Hồng Hạnh** – Cloud Consultant
- **FCAJ:** **Phuong Nguyen Huu** – Cloud Engineering; **Bui Huy Hoang** – Data Engineer
- **VinUni:** **Nguyen Duc Manh** – AI Researcher
- **Canon Vietnam:** **Dinh Ngoc Hieu** – System Administrator
- **SoftwareOne Việt Nam:** **Nguyen Huu Toan** – Solution Architect
- **eCloudvalley:** **Vu Gia Khanh** – Solution Architect Lead
- **Cloud Kinetics:** **Dung Luong Tien** – Cloud Engineer
- **Katalon:** **Vu Bui** – Technical Director
- **NTQ Solution:** **Phạm Minh Quang** – DevOps Engineer
- **Renova Cloud:** **Nguyễn Thái Bình** – Head of DevOps
- **Datadog:** **Bang Truong** – Sales Engineer
- **Vingroup:** **Kha Văn** – Cloud Infrastructure Security Specialist
- **GoTymeX:** **Nguyễn Trung Trực** – Senior Platform Engineer; **Huỳnh Văn Toán** – Platform Lead

### Attendance Objectives

1. **Workload-Driven Systems Thinking:** Examine how workload access patterns shape architectural decisions and operational excellence.
2. **End-to-End AI Lifecycle:** Analyze how modern data foundations, agent orchestration, and AI-assisted development fit across the software delivery lifecycle.
3. **Production Governance & Ownership:** Connect real enterprise deployments with trade-offs in reliability, security, cost efficiency, and engineering accountability.

### Keynote Insights: Systems Thinking and the Renaissance Developer

#### Matching Data Stores to Workload Patterns

Reflecting on a major historical database outage at Amazon, the keynote demonstrated the risks of forcing a single database technology to handle every access pattern. Simple key-value lookups and complex relational queries impose fundamentally different demands, an insight that directly shaped the creation of Dynamo. Rather than defaulting to familiar tools, engineers must justify storage selections using concrete query patterns, consistency needs, scaling behavior, and failure characteristics.

#### Engineering and Measuring for Failure

Averages and medians often conceal slow outlier requests, making tail latency a critical metric for user experience. Specifically, P99.9 defines the latency threshold covering roughly 99.9% of observed requests rather than measuring service availability percentage. Turning resilience from an assumption into a verified capability requires fault isolation, tested failover paths, documented recovery runbooks, GameDay drills, and a clear understanding of how downstream dependencies behave during disruptions.

#### Evolving into the Renaissance Developer

Modern software engineering demands a Renaissance Developer mindset rooted in curiosity, systems thinking, ownership, T-shaped technical breadth, and clear communication. Even as AI tools accelerate code generation, engineers must still understand business goals, articulate architectural trade-offs, and evaluate system-wide blast radius. Every AI-generated output requires thorough review for accuracy, security, and edge cases before reaching production.

### Core Technical Tracks and Enterprise Use Cases

#### 1. Modern Data Foundations for Enterprise Analytics and AI

- **Large-Scale Warehouse Consolidation:** VPBank shared its journey migrating over 600 TB of data from legacy warehouses onto an Amazon Redshift analytics platform integrated with a lakehouse architecture, balancing cross-team data sharing against duplication, query performance, and governance controls.
- **Open Lakehouse Governance:** Technical sessions underscored Amazon S3, Apache Iceberg, and open data catalogs as foundational layers, noting that data freshness, lineage, quality, and access permissions directly determine whether an AI agent can retrieve trustworthy evidence.

#### 2. AI-Assisted Software Lifecycle and Independent Verification

- **Accelerating Delivery with Kiro and AI-DLC:** TCBS presented its adoption of Kiro and AI-DLC, achieving a 26% reduction in development time in its deployment while extending AI support across requirements, architecture design, testing, documentation, and delivery rather than focusing solely on code generation.
- **Spec-Driven Quality Assurance:** Defining explicit specifications and acceptance criteria keeps AI outputs aligned with business intent, reinforced by Katalon's software quality showcase on independently validating AI-generated artifacts and preserving traceable verification records.

#### 3. Agentic Architectures, Orchestration, and Developer Context

- **Frameworks vs. Managed Runtimes:** Deep dives into agent harnesses, Strands, LangGraph, and Bedrock AgentCore contrasted framework-level control flow with managed services handling tool execution, state persistence, memory, and observability.
- **Balancing Multi-Agent Complexity:** Combining ReAct loops, MCP tools, retrieval pipelines, and specialized sub-agents connects reasoning to external systems, though adding extra agents introduces coordination overhead and latency that must be justified by task complexity.
- **Codebase Knowledge Servers:** Integrating MCP with codebase Knowledge Servers equips coding assistants with AWS architectural guidance and service dependency graphs to assess downstream impact before applying changes.

#### 4. Platform Engineering, GitOps, and Workload Modernization

- **Governed GitOps Workflows:** Vinamilk demonstrated combining AI-assisted infrastructure operations with GitOps on Amazon EKS and Argo CD using human approval gates and temporary credentials, complemented by IaC sessions reviewing generated Terraform and OpenTofu changes via pull requests to prevent configuration drift.
- **Standardized Internal Platforms:** Case studies covered migrating NestJS and Angular workloads from EC2 and PM2 onto EKS with FluxCD for Git-backed rollbacks, alongside building an EKS Internal Developer Platform using Backstage, Crossplane, and Terragrunt to standardize multi-account provisioning and eliminate TicketOps.
- **Hybrid and Legacy Modernization:** Sessions on EKS Hybrid Nodes and AWS Transform detailed containerization strategies, SQL Server and .NET modernization, and phased migration-wave planning supported by dependency, compatibility, and cutover checks.

#### 5. Identity-Centric Security and Bounded Agent Autonomy

- **Short-Lived Workload Identity:** Security sessions linked IAM, AWS STS, short-lived session credentials, and identity context to enforce least-privilege access across services and accounts, going beyond simply removing static access keys.
- **Evidence-Based Access and Security Agents:** Defense-in-depth practices combined data protection, continuous evaluations, policy guardrails, and human sign-off so agent permissions expand only with verified evidence. Additional sessions examined AWS DevOps Agent landing-zone read access, compliance, and hidden costs alongside AWS Security Agent for organization-tailored security reviews and on-demand penetration testing.

#### 6. GenAI Cost Governance and Full-Stack Observability

- **Model Routing and Spend Controls:** Amazon Bedrock cost-optimization sessions addressed token growth from long prompts, repetitive agent loops, and traffic bursts, recommending routing requests to models matched to task complexity alongside actionable budget limits and near-real-time kill switches.
- **Holistic Monitoring and Storage Tiering:** Operational monitoring expanded traditional latency, error, traffic, and saturation metrics to include inference cost, safety, and response quality, while Amazon S3 tiering discussions emphasized aligning lower-cost storage classes with retrieval latency, access frequency, and recovery SLAs.

#### 7. Industry Applications and Evidence-Driven Operations

- **Insurance and Enterprise Knowledge Hubs:** TechcomLife illustrated cloud-native insurance architectures, while Amazon Quick Suite and Enterprise Knowledge Hub sessions demonstrated connecting fragmented enterprise data to governed actions through custom agents, knowledge bases, prompts, skills, and deep research workflows.
- **Graph Fraud Detection and Industrial Data Fabrics:** Fraud analytics sessions combined Apache Iceberg, Amazon Athena, Amazon Neptune knowledge graphs, XGBoost, and GraphRAG to uncover connected fraud rings, while manufacturing tracks unified SCADA, Historian, and MES telemetry through an Industrial Data Fabric.
- **AI-Assisted Incident Response:** GoTymeX showcased using AWS DevOps Agent to correlate APM traces, Datadog metrics, and infrastructure signals across accounts, and TechX's Xora workflow paired incident context with human-controlled remediation, reinforcing that root-cause hypotheses still require concrete evidence and post-recovery verification.

### Key Takeaways

- **Anchor Decisions in Workload Needs:** Establish access patterns, quality thresholds, and business constraints before selecting storage engines, foundation models, or multi-agent topologies.
- **Preserve Engineering Ownership:** Maintain human accountability over requirements, code reviews, test evidence, and rollback strategies even when AI accelerates implementation.
- **Engineer Production Readiness Holistically:** Treat data governance, workload identity, fault tolerance, observability, and cost controls as an integrated operating system.
- **Evaluate Real Business Value:** Measure success through task completion, dependable recovery, delivery quality, and cost per useful outcome rather than raw code generation speed.

Checked in at the event below:

![AWS Cloud Day and AI](/images/4-EventParticipated/4.2-Event2/check-in.png)