---
title: "Event 1"
date: 2026-09-26
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event Report: The Thinking Behind Building the Bot

I attended the talkshow **The Thinking Behind Building the Bot**, co-organized by **CMC Global** and **VietAWS**, to explore how modern AI Agents move beyond generating standalone answers toward solving real software engineering and business problems. The sessions centered on how an automated bot interprets context, collaborates with development teams, and operates within clear autonomy boundaries.

### Event Information

| Date | Time | Location | Organizers | Role |
| :--- | :--- | :--- | :--- | :--- |
| Saturday, September 26, 2026 | 09:00–12:00 (UTC+7) | 26th Floor, Bitexco Financial Tower, 2 Hai Trieu Street, Saigon Ward, Ho Chi Minh City | CMC Global × VietAWS | Attendee |

### Featured Speakers

| Speaker | Role & Organization |
| :--- | :--- |
| **Bùi Nhật Trường** | Technical Leader, CMC Global. |
| **Nguyễn Gia Hưng** | Head of Solutions Architect, AWS. |

### Published Program

- **09:00–09:30 | Buildathon Kickoff:** Challenge introduction, objectives, judging criteria, AWS Cloud and GenAI overview.
- **09:30–09:45 | Ice-breaking:** Meet other participants and prepare for collaboration.
- **09:45–10:30 | Talkshow: Building a Career in Cloud & AI:** Industry perspectives, practical projects, and career opportunities.
- **10:30–10:45 | Q&A:** AWS, GenAI, careers, certifications, and challenge questions.
- **10:45–11:15 | AI Agent Challenge:** Prompt engineering, RAG, knowledge bases, and agent concepts.
- **11:15–11:20 | Closing Remarks:** Learning resources and community activities.

### Attendance Goals

1. **Agent Action Loops:** Examine how an AI Agent transitions from answering prompts to choosing tools and executing steps toward a specific goal.
2. **Cross-Timezone Teamwork:** Connect agent design to business and development workflows across different time zones, covering ticket context, progress notes, issue alerts, and controlled autonomy.
3. **Community & Career Exchange:** Participate in the AI Agent Challenge and discuss practical projects, Cloud and AI skill sets, and career growth.

### Session Highlights & Live Demo

#### Treating an AI Agent as an Engineering Teammate

Rather than viewing a bot purely as a question-answering interface, the speakers framed an AI Agent as a teammate capable of understanding context, utilizing memory, and deciding the next step. This perspective raises key architectural questions about which tasks should be delegated and how much authority the system should hold. Alongside discussions on enterprise applications, software development challenges, and an interactive bot challenge, the event offered opportunities to network with companies, exchange ideas, and join interviews.

#### Cross-Timezone Business, Development, and QA Demo

- A live demonstration walked through a workflow where business and development teams operated across separate time zones, with the business side sending tickets to an AI Agent while developers were offline.
- During off-hours, the agent processed incoming requests, logged progress notes and issues, and dispatched notifications so engineers could review the context immediately at the start of their workday, demonstrating asynchronous collaboration across teams.

### Key Takeaways

#### 1. Align Autonomy with Operational Risk

- A model's decision cannot replace proper authorization. Tool permissions must be restricted and parameters validated, while actions that modify critical data or systems require explicit approval and recovery paths, such as configuring [user confirmation for agent actions](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html).
- Turning an impressive demo into a dependable application requires evaluating task completion, failure cases, latency, and cost, as well as inspecting execution traces through [AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html) whenever behavior diverges from expectations.

#### 2. Separate Conversation Context, Memory, and RAG

- Conversation history only preserves context within an active session, whereas long-term memory requires an intentional strategy for storing and retrieving state. By contrast, RAG retrieves relevant documents to ground responses rather than recalling a user's earlier requests, as outlined in [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) and [Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html).
- When handing work back to a returning developer across time zones, the team needs the original ticket request, a record of actions taken, and open questions. Maintaining this ticket state serves a different purpose from querying reference documents, and both require independent checks on source quality and access permissions.

#### 3. Define Clear Goals and Execution Loops

- Every agent workflow needs a concrete task, measurable success criteria, permitted tools, and a stopping condition. Under [AWS agent orchestration](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-how.html), the LLM proposes the next step while application code executes the allowed tool and feeds its output back into the next iteration.
- As illustrated in the ticket handoff demo, progress notes should distinguish completed work, blockers, and the next action for the developer, while QA completion updates should include check results or clearly note what still requires verification.

### References

1. [Event program and poster](https://luma.com/8fe9vvps)
2. [CMC Global Careers: event recap](https://vn.linkedin.com/company/cmc-global-careers)
3. [AWS: What are AI Agents?](https://aws.amazon.com/what-is/ai-agents/)
4. [AWS: AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
5. [AWS: Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
6. [AWS: Agent action confirmation](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html)
7. [AWS: AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)

Checked in at the event below:

![CMC Global × VietAWS](/images/4-EventParticipated/4.1-Event1/check-in.png)
