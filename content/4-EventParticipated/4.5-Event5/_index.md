---
title: "Event 5"
date: 2026-11-14
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Event Recap: MEET UP

I attended the **MEET UP** community session to understand what it takes to transition an AI prototype into a production-ready enterprise system and how **Amazon Bedrock AgentCore** supports running agents securely at scale. Across four technical sessions, the speakers broke down real architecture patterns, customer case studies, and core runtime components on AWS.

### Event Information

- **Date:** November 14, 2026
- **Time:** 09:00–12:00 (UTC+7)
- **Location:** Floor 26, Bitexco Financial Tower, Ho Chi Minh City
- **Role:** Attendee

### Featured Speakers

| Speaker | Role & Organization |
| :--- | :--- |
| **Trần Phương Huyền** | AI Engineer Fresher, FPT Software. |
| **Nguyễn Lâm Anh** | AI Engineer, FCAJ. |
| **Huỳnh An Khương** | AI Engineer, FPT Software. |
| **Nguyễn Quốc Bảo** | Cloud Engineer, AWS First Cloud AI Journey. |
| **Khang Dương** | FCAJ member. |

### Attendance Objectives

1. **Prototype-to-Production Readiness:** Identify the architectural, operational, and cost requirements needed to turn an experimental AI demo into a dependable production service.
2. **Managed Agent Infrastructure:** Understand how Amazon Bedrock AgentCore simplifies session isolation, tool connectivity, identity governance, memory, and observability at scale.

### Session Highlights

#### 1. From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud — Khang Dương

- Using a restaurant analogy, the speaker compared an AI prototype to a home kitchen, enterprise AI to a restaurant chain, and the cloud to a central kitchen.
- While academic AI focuses on maximizing accuracy over a clean, static dataset, enterprise AI must generate business value continuously around the clock on live, changing data for millions of users.
- A production AI platform requires far more than a standalone model, combining data pipelines and monitoring with four architectural pillars: security through KMS, IAM, and Guardrails; elastic scalability via Lambda, Auto Scaling, and Load Balancers; reliability using health checks, retries, failover, and alarms; and cost efficiency through pay-per-use pricing, right-sizing, and caching.
- Effective AI usage pairs a capable foundation model for orchestration with smaller, lower-cost models for straightforward tasks while caching repeated queries.

#### 2. Enterprise Challenges and Amazon Bedrock AgentCore — Nguyễn Lâm Anh

- Many prototypes stall before production because engineering teams repeatedly rebuild the same foundational agent plumbing, a challenge illustrated by the Duolingo case highlighting the value of a shared agent platform.
- Developers can build agent logic directly inside an application using Strands Agents SDK by combining a model with tools such as an order lookup tool, while AgentCore Runtime executes it using managed compute, isolated sessions, and automatic scaling.
- Under this division of responsibility, AgentCore manages the underlying runtime infrastructure while the development team retains ownership of business rules, data, tools, and testing.
- The AgentCore platform spans five core pillars: Runtime, Identity, Gateway, Memory, and Observability.

#### 3. From Prototype to Production: Case Studies — Trần Phương Huyền

- Deploying agents into production introduces three primary hurdles: security and scalability, system integration and context management, and observability and evaluation.
- Cox Automotive standardized on AgentCore across Runtime, Identity, Guardrails, Memory, and Observability, moving 17 agent solutions into production out of 57 initial ideas and cutting fleet repair estimate times from 8–48 hours down to roughly 30 minutes.
- Mobileye adopted a hybrid architecture pairing on-premises ticketing with a cloud support agent querying live data through MCP, automating 66% of tickets at a 98% success rate.
- Because AI agents fail silently without throwing traditional exceptions, teams must define clear targets before building and trace plus evaluate every execution using code checks, LLM-as-a-judge, and red teaming.

#### 4. The Core of Agent: AgentCore Components — Nguyễn Quốc Bảo & Huỳnh An Khương

- **Identity:** Inbound authentication verifies the user invoking the agent while outbound authentication governs the agent accessing downstream resources on that user's behalf, passing both identities inside a Workload Access Token.
- **Gateway:** Exposes existing APIs and tools as MCP tools with built-in tool search, fine-grained access control, and private connectivity, eliminating custom point-to-point integrations for every tool.
- **Memory:** Short-term memory captures raw conversation turns, whereas long-term memory extracts user preferences, summaries, and episodic records into an encrypted, namespace-segmented vector store.
- **Observability:** Generates OpenTelemetry-compatible traces covering token usage, tool invocations, and LLM calls with direct Amazon CloudWatch integration.
- **Practical Application Architecture:** Brings together Strands multi-agent patterns including routing, sequential, parallel, and evaluator–optimizer workflows alongside the ReAct loop, RAG, human-in-the-loop approval, and Langfuse tracing.

### Key Takeaways

- **Plan Beyond the Demo:** A functioning prototype is only the starting point; security, scaling, reliability, and cost controls must be designed into the system from day one.
- **Ground Agents with Least-Privilege Access:** Agents deliver real value only when connected to live enterprise systems and data under explicit permission boundaries.
- **Trace and Grade Every Execution:** Because agents fail quietly rather than raising standard errors, teams need clear success targets upfront along with continuous logging and evaluation.

### Personal Impressions

I felt genuinely grateful that the speakers dedicated time and effort to sharing such practical, forward-looking engineering insights. Having already learned about these production patterns will help me feel much more confident and grounded when I step into large enterprises and work on complex projects in the future. As someone taking my early steps with Cloud and AWS, I was impressed by both the depth and clarity of the material, which answered many of the practical questions I had about running AI systems in the real world.

---
Checked in at the event below:

![MEET UP](/images/4-EventParticipated/4.5-Event5/check-in.webp)

