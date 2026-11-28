---
title: "Event 3"
date: 2026-10-24
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Recap: MEET UP

I attended the **MEET UP** community event to explore practical approaches to building AI agents, sharing network infrastructure across AWS accounts, and automating security reviews. Across five technical sessions and live demonstrations, the speakers walked through real implementation architectures, operational trade-offs, and governance controls on AWS.

### Event Information

- **Date:** October 24, 2026
- **Time:** 09:00–12:00 (UTC+7)
- **Location:** Floor 26, Bitexco Financial Tower, Ho Chi Minh City
- **Role:** Attendee

### Featured Speakers

| Speaker | Role & Organization |
| :--- | :--- |
| **Kiệt Trần** | AI Engineer, Revve AI. |
| **Long Huỳnh** | DevSecOps, Styl Solution. |
| **Thịnh Nguyễn** | Styl Solution. |
| **Xuân An** | Leader, AWS Student Builder Group HCMUTE. |
| **Khoa Kiều** | Tech Lead, ACB. |
| **Nghi Danh** | AWS Community Builder. |

### Attendance Objectives

1. **Agent Design and Memory Control:** Examine how voice and coding agents structure conversation pipelines, isolate runtime environments, and manage context or token usage.
2. **Multi-Account AWS Networking:** Understand how organizations reuse core networking components across multiple AWS accounts without sacrificing centralized control.
3. **Automated Security Verification:** Explore how AI-assisted security tools review infrastructure code and execute penetration tests in staging environments.

### Session Highlights & Live Demonstrations

#### 1. Hear, Think, Speak: Vietnamese Voice AI

- A live demonstration showcased an AI voice interviewer conducting a three-minute Vietnamese screening call with a Cloud Engineer candidate, automatically generating a full transcript, summary, and evaluation score afterward.
- The conversation followed a structured sequence moving from initial greeting and experience review to two technical questions, candidate Q&A, and closing remarks.
- Building a reliable speech-to-text, LLM, and text-to-speech pipeline for production requires accurate Vietnamese language processing, natural interruption handling, low response latency, and safety checks before generating audio output.

#### 2. Multi-Account Sharing with AWS Resource Access Manager

- AWS Resource Access Manager enables teams to share subnets, Transit Gateways, and Route 53 Resolver rules across multiple AWS accounts so core infrastructure can be reused efficiently.
- While the resource owner retains management responsibility, access boundaries are governed through RAM permissions, IAM policies, and Service Control Policies.
- This pattern fits multi-team enterprises operating separate accounts that still require centralized network administration.

#### 3. Automated Reviews and Pentesting with AWS Continuum / Security Agent

- The session demonstrated reviewing system designs, Terraform templates, application code, and pull or merge requests on GitHub and GitLab by commenting directly on affected lines and proposing patches.
- Beyond static code analysis, the agent can run penetration tests against SIT and UAT environments using test credentials, trace exploit chains, produce attack graphs with supporting evidence, and retest once fixes are applied.
- Teams adopting these checks must factor in authentication login flows, surrounding business context, and task-hour consumption.

#### 4. Runtime Isolation and Memory in Amazon Bedrock AgentCore

- Bedrock AgentCore Runtime provides session-isolated MicroVMs alongside versioned runtimes and dedicated DEV and PROD endpoints for controlled deployment.
- Its memory architecture captures short-term interaction history while asynchronously extracting long-term knowledge in the background for reuse across future sessions.
- Supported memory strategies cover conversation summaries, user preferences, semantic facts, and episodic records detailing how specific tasks were resolved.

#### 5. Continuous Operations and Context Management in Kiro Crew

- Kiro Crew uses specialized agents to run code reviews and system health checks continuously around the clock, illustrated by a demo that gathered job-market data and rendered charts directly as chat Artifacts.
- To keep context windows manageable, Auto Compact condenses active context while the context breakdown view tracks token consumption by component, paired with periodic cleanup of outdated memories.
- Strict permission boundaries remain essential so autonomous agents cannot delete infrastructure or expose sensitive credentials and secrets.

### Key Takeaways & Personal Reflection

- **Practical Takeaways:** Effective agent systems require deliberate context and memory management to preserve useful state while controlling token spend, combined with least-privilege permissions, output verification, and retesting after security fixes.
- **Personal Impressions:** The live Vietnamese AI interview demonstration stood out for its natural conversational flow, while the Kiro Crew Q&A session was my favorite segment because it addressed practical engineering concerns around token usage, memory cleanup, and agent permission boundaries directly.

Checked in at the event below:

![MEET UP](/images/4-EventParticipated/4.3-Event3/check-in.png)