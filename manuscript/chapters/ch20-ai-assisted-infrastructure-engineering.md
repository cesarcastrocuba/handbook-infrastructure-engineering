← [19. Diagnosing Infrastructure](ch19-diagnosing-infrastructure.md) · [Contents](../../README.md) · [21. Infrastructure for Self-Hosted Models and Agents](ch21-infrastructure-for-self-hosted-models-and-agents.md) →

<a id="sec-ai-assisted-infrastructure"></a>

# 20. AI-Assisted Infrastructure Engineering

Coding agents now write infrastructure code, upgrade modules and fix drift. Infrastructure code is unusual among code: a small change can delete a database or open a network to the internet. So agents need the same pipeline as people, plus guardrails of their own. This chapter covers agents that write infrastructure code, the review of their changes and tool servers for clouds and clusters. It then covers guardrails for agents with infrastructure access and how to measure the effect. It closes with an agent working inside the retailer’s infrastructure pipeline.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Engineers already use coding agents on infrastructure repositories, with no agreed rules.
> - Routine module upgrades and drift fixes pile up in the backlog.
> - Agents are proposed that would hold cloud credentials.
> - Reviewers approve large generated diffs without reading the plan.
> - Nobody knows whether agents save time or add risk.

> [!TIP]
>
> ### Key Takeaway
>
> Agents can draft infrastructure changes well when they work in sandboxes, through the same pull requests, plans and policy checks as people. Reviews focus on the plan, not only the diff. Tool servers give agents controlled, mostly read-only access to clouds and clusters. Agents never hold standing rights to apply changes. Measure merged work, review effort and incidents, not just volume.

<a id="sec-agents-write-iac"></a>

## 20.1 Agents That Write Infrastructure Code

Coding agents can do much routine infrastructure work. This section describes what fits and how they work. <a href="#fig-20-1">Figure 20.1</a> follows an agent from task to pull request inside a sandbox.



<a id="fig-20-1"></a>

![An agent’s path from task to pull request, inside a sandbox with read-only context](../../assets/diagrams/rendered/ch20-agentflow.png)

*Figure 20.1: An agent’s path from task to pull request, inside a sandbox with read-only context*



<a id="sec_20_1_1"></a>

### 20.1.1 Tasks That Suit Agents

**Definition.** Tasks that suit agents are well-defined, repetitive infrastructure changes with clear checks.

**Purpose.** Choosing them first gives value with low risk.

**What it includes.** Module and provider version upgrades. Fixes for policy findings. Drift written back into code. Adding tags and labels. Documentation of modules. Tests for existing modules.

**Why it is needed.** Open-ended design tasks need human judgement. Start agents on tasks whose result a pipeline can check.

<a id="sec_20_1_2"></a>

### 20.1.2 Delegation Levels

**Definition.** Delegation levels describe how much of a task an agent performs, from suggestions in an editor to complete pull requests.

**Purpose.** They match autonomy to risk.

**What it includes.** Inline suggestions. Changes in an engineer’s session. Background agents that open pull requests. Scheduled agents for routine upgrades. The *AI Software Engineering Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation) (From Assistance to Delegation), describes the levels.

**Why it is needed.** A background agent produces many pull requests. Review capacity, not agent capacity, becomes the limit.

<a id="sec_20_1_3"></a>

### 20.1.3 Context for Infrastructure Agents

**Definition.** Context for infrastructure agents is the information they need to change code correctly: modules, standards, conventions and current state.

**Purpose.** Good context gives correct changes; poor context gives plausible errors.

**What it includes.** Repository instructions. Module documentation. Naming and tagging standards. Read-only plans showing current state. Past changes as examples. The *AI Software Engineering Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases) (Context Engineering for Codebases), covers the practice.

**Why it is needed.** An agent that cannot see current state guesses. Give it read-only plans, not live credentials. Plans and state can contain secrets, so mask sensitive values before an agent reads them.

<a id="sec_20_1_4"></a>

### 20.1.4 Sandboxes for Agents

**Definition.** Agent sandboxes are isolated environments where agents check out code, run tools and tests without access to production.

**Purpose.** They contain mistakes and attacks.

**What it includes.** MicroVMs or containers per task. Network allow lists. Repository-scoped tokens. Time limits. Clean-up after each task. <a href="ch04-virtualization-in-practice.md#sec-virtualization">Chapter 4</a> describes the retailer’s sandbox service.

**Why it is needed.** An agent run on an engineer’s laptop inherits that engineer’s credentials. Run agents in sandboxes.

<a id="sec_20_1_5"></a>

### 20.1.5 Instructions and Standards

**Definition.** Agent instructions are files in repositories that tell agents how to work there: commands, conventions and limits.

**Purpose.** They make agents follow the same rules as people.

**What it includes.** Build and test commands. Module conventions. Forbidden changes such as protection flags. Required plan output in pull requests. Owners to request review from.

**Why it is needed.** Rules that live only in people’s heads are invisible to agents. Write them down; people benefit too.

**Example.** From year 2 the retailer’s coding agents opened pull requests from the microVM sandbox service, as <a href="ch04-virtualization-in-practice.md#sec-virtualization">Chapter 4</a> described. Infrastructure repositories gained agent instruction files in year 3.

<a id="tbl-20-1"></a>



Table 20.1: Market examples of coding agents (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Coding agents | <span data-product="claude-code">Claude Code</span>, <span data-product="github-copilot-coding-agent">GitHub Copilot cloud agent</span>, <span data-product="openai-codex">OpenAI Codex</span>, <span data-product="gemini-cli">Gemini CLI</span> | Where they run, models and integrations |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The agent with the engineer’s keys. An engineer runs an agent locally with administrator credentials loaded. The agent “fixes” a failing plan by applying it. Run agents in sandboxes with no apply rights.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which infrastructure tasks agents may take.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Suggestions only, in editors | Teams starting out | Low risk; little time saved |
> | Routine changes as pull requests | Most teams | Real time saved; review capacity needed |
> | Broad tasks including new modules | Mature teams with strong checks | More value; more review effort |

<a id="sec-reviewing-agent-changes"></a>

## 20.2 Reviewing Agent Changes

Agent changes are reviewed like any change, with some extra care. This section describes how. <a href="#fig-20-2">Figure 20.2</a> sets the review order: plan, policy results, then the diff.



<a id="fig-20-2"></a>

![Reviewing an agent’s pull request: plan first, then policy results, then the diff](../../assets/diagrams/rendered/ch20-review.png)

*Figure 20.2: Reviewing an agent’s pull request: plan first, then policy results, then the diff*



<a id="sec_20_2_1"></a>

### 20.2.1 Plan-First Review

**Definition.** Plan-first review reads the infrastructure plan before the code diff.

**Purpose.** The plan shows what will actually happen to real resources.

**What it includes.** Counts of resources added, changed and destroyed. Replacements of stateful resources. Changes to network exposure and identity. Comparison with the stated intent.

**Why it is needed.** A tidy diff can produce a destructive plan. Read what will be destroyed first.

<a id="sec_20_2_2"></a>

### 20.2.2 Small Changes

**Definition.** Small changes limit each agent pull request to one purpose and a reviewable size.

**Purpose.** They keep review effective.

**What it includes.** One module or one upgrade per pull request. Size limits enforced by checks. Splitting large tasks. Clear titles and explanations.

**Why it is needed.** Reviewers approve large diffs they have not read. Keep agent changes small.

<a id="sec_20_2_3"></a>

### 20.2.3 Explanations and Evidence

**Definition.** Explanations and evidence are what the agent states about its change: why, how it was tested and what the plan shows.

**Purpose.** They speed review and expose wrong reasoning.

**What it includes.** A summary of intent. Commands run and results. Plan output. Links to the task. Uncertainties stated.

**Why it is needed.** An explanation can be confident and wrong. Check claims against the plan and test results.

<a id="sec_20_2_4"></a>

### 20.2.4 Policy Checks for Agent Changes

**Definition.** Policy checks for agent changes add rules that apply to agents in particular.

**Purpose.** They block changes agents should never make.

**What it includes.** No changes to deletion protection or state settings. No new public exposure. No identity rights beyond templates. Limits on destroyed resources. <a href="ch08-testing-infrastructure-code.md#sec-testing-iac">Chapter 8</a> covers policy as code.

**Why it is needed.** Rules are cheaper than vigilance. Encode what agents must not do.

<a id="sec_20_2_5"></a>

### 20.2.5 Who Reviews

**Definition.** Review assignment decides which people must approve agent changes.

**Purpose.** It puts the right expertise on each change.

**What it includes.** Code owners per module. Second review for destructive plans. Security review for identity and network changes. Rotation to share load.

**Why it is needed.** An agent change approved by the person who asked for it lacks an independent view. Use code owners.

**Example.** The retailer’s pipelines posted plan summaries on every pull request from year 1. In year 3, agent pull requests with any destroyed resource needed a second reviewer.

> [!WARNING]
>
> ### Common Pitfall
>
> Approved without the plan. A reviewer reads a clean diff from an agent and approves. The plan replaced a database because a name changed. Make the plan summary the first thing reviewers see.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how agent pull requests are reviewed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Same as human changes | Low-risk repositories | Simple; misses agent patterns |
> | Plan-first review with agent-specific policies | Most infrastructure repositories | Catches destructive changes; rules to maintain |
> | Two reviewers for every agent change | Critical repositories | Strong control; slower |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-tool-servers"></a>

## 20.3 Tool Servers for Clouds and Clusters

Agents reach systems through tools. This section describes tool servers for infrastructure. <a href="#fig-20-3">Figure 20.3</a> places tool servers with read-only defaults and audit between agents and systems.



<a id="fig-20-3"></a>

![Tool servers between agents and systems, with read-only defaults and audit](../../assets/diagrams/rendered/ch20-mcp.png)

*Figure 20.3: Tool servers between agents and systems, with read-only defaults and audit*



<a id="sec_20_3_1"></a>

### 20.3.1 Tool Protocols

**Definition.** Tool protocols let agents discover and call tools in a standard way; the <span data-term="model-context-protocol-mcp">Model Context Protocol (MCP)</span> is the common one.

**Purpose.** They let one agent use many systems through the same interface.

**What it includes.** Servers that expose tools and resources. Clients in agents. Authentication. Descriptions of each tool. Local and remote servers.

**Why it is needed.** A tool description is read by the model and can steer it. Install servers only from trusted sources.

<a id="sec_20_3_2"></a>

### 20.3.2 Cloud and Cluster Tool Servers

**Definition.** Cloud and cluster tool servers expose provider and Kubernetes operations to agents.

**Purpose.** They let agents read state and documentation for accurate changes.

**What it includes.** Servers for infrastructure code registries and plans. Servers for cloud provider APIs. Servers for Kubernetes clusters. Read-only modes. Scoped credentials.

**Why it is needed.** Many servers can create and delete resources as easily as read them. Start them in read-only mode.

<a id="sec_20_3_3"></a>

### 20.3.3 Credentials for Tool Servers

**Definition.** Credentials for tool servers are the identities servers use to call systems on behalf of agents.

**Purpose.** They decide what an agent can do.

**What it includes.** Workload identities with read-only roles. Short-lived tokens. Separate identities per environment. No personal credentials. Logs per call.

**Why it is needed.** A tool server running with an engineer’s credentials gives the agent that engineer’s power. Give servers their own narrow identities.

<a id="sec_20_3_4"></a>

### 20.3.4 Prompt Injection Risks

**Definition.** Prompt injection is text in data that an agent reads and follows as instructions. The text may sit in an issue, a log line or a resource tag.

**Purpose.** Infrastructure data often contains text from outside the team.

**What it includes.** Instructions hidden in issues and comments. Malicious tags or names on resources. Poisoned documentation. Defences: read-only tools, approvals, filtering and monitoring. The <span data-source="owasp-foundation-2025-agentic-ai-threats">OWASP agentic threats guide</span> lists the risks.

**Why it is needed.** An agent that reads untrusted text, holds private data and can send data out can be steered to leak it. Remove at least one of the three: restrict egress, filter outputs and keep apply rights away.

<a id="sec_20_3_5"></a>

### 20.3.5 Auditing Tool Use

**Definition.** Auditing tool use records every tool call an agent makes, with inputs, outputs and identity.

**Purpose.** It shows what agents did and supports investigations.

**What it includes.** Logs from tool servers. Links to tasks and pull requests. Alerts on unusual calls. Retention like other audit logs.

**Why it is needed.** Without call logs, nobody can tell whether an agent read a secret. Log at the tool server.

**Example.** In year 3 the retailer approved three tool servers for agents: one for module and plan lookup, one for read-only cloud inventory and one for read-only cluster state.

<a id="tbl-20-2"></a>



Table 20.2: Market examples of infrastructure tool servers (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Infrastructure tool servers | <span data-product="terraform-mcp-server">Terraform MCP Server</span>, <span data-product="aws-mcp-servers">AWS MCP Servers</span>, <span data-product="azure-mcp-server">Azure MCP Server</span> | Scope, write operations and authentication |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The helpful tag. A resource carries a tag with text telling agents to grant a role. An agent reading inventory follows it and opens a pull request adding the role. Policy blocks it, but only because the rule existed. Treat all data agents read as untrusted.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what tool servers may do.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Read documentation and code only | Teams starting out | Safe; agents lack current state |
> | Read-only access to clouds and clusters | Most teams | Accurate changes; data exposure to manage |
> | Write access through approved operations | Mature teams with approvals | More automation; strict controls needed |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-guardrails"></a>

## 20.4 Guardrails for Agents with Infrastructure Access

Agents must not be able to cause what people are prevented from causing. This section describes the guardrails. <a href="#fig-20-4">Figure 20.4</a> stacks the guardrails around an infrastructure agent.



<a id="fig-20-4"></a>

![Guardrails in layers around an infrastructure agent](../../assets/diagrams/rendered/ch20-guard.png)

*Figure 20.4: Guardrails in layers around an infrastructure agent*



<a id="sec_20_4_1"></a>

### 20.4.1 No Standing Apply Rights

**Definition.** No standing apply rights means agents never hold credentials that can change production infrastructure directly.

**Purpose.** It keeps every change behind review and pipelines.

**What it includes.** Agents open pull requests only. Pipelines apply after approval. Read-only roles for agents. Break-glass not available to agents.

**Why it is needed.** An agent with apply rights is one confused step from an outage. The pipeline is the only path.

<a id="sec_20_4_2"></a>

### 20.4.2 Scope Limits

**Definition.** Scope limits restrict which repositories, accounts and resources an agent may touch.

**Purpose.** They contain the effect of mistakes.

**What it includes.** Repository-scoped tokens. Allowed directories. Environment limits, such as development only for some tasks. Rate limits on pull requests.

**Why it is needed.** An agent allowed in every repository can open a hundred risky pull requests in an hour. Limit scope and rate.

<a id="sec_20_4_3"></a>

### 20.4.3 Protected Changes

**Definition.** Protected changes are kinds of change that agents may never propose or that always need senior review.

**Purpose.** They protect the most dangerous settings.

**What it includes.** Deletion protection flags. State backends. Identity and network exposure. Encryption settings. Production account creation.

**Why it is needed.** Agents may remove a protection to make a plan pass. Forbid it by policy.

<a id="sec_20_4_4"></a>

### 20.4.4 Human Approval Points

**Definition.** Human approval points are the steps where a person must decide before work continues.

**Purpose.** They keep accountability with people.

**What it includes.** Pull request approval. Apply approval for production. Approval for exceptions. Records of who approved.

**Why it is needed.** Approvals given without reading become rubber stamps. Keep the number of approvals reasonable and the information clear.

<a id="sec_20_4_5"></a>

### 20.4.5 Incident Handling for Agents

**Definition.** Incident handling for agents covers how to stop agents and investigate what they did.

**Purpose.** It prepares for an agent that misbehaves.

**What it includes.** A switch to stop all agents. Revocation of their tokens. Audit logs. Review of open pull requests. Lessons into rules.

**Why it is needed.** Teams that cannot stop agents quickly are not ready to run them in the background.

**Example.** The retailer’s infrastructure agents had no apply rights and no access to production accounts. The pipeline remained the only path to apply, as for people.

> [!WARNING]
>
> ### Common Pitfall
>
> Protection removed to pass. An agent’s task is to fix a failing plan. It removes the deletion protection that made the plan fail. A reviewer misses it in a long diff. Block changes to protection flags by policy.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how agents are stopped in an emergency.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Disable each integration by hand | Few agents | No preparation; slow |
> | One switch that revokes agent tokens | Most teams | Fast stop; must be tested |
> | Automatic stop on unusual behaviour | Large agent use | Fastest; tuning to avoid false stops |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-measuring"></a>

## 20.5 Measuring the Effect

Agents should prove their value. This section describes what to measure. <a href="#fig-20-5">Figure 20.5</a> lists what to measure for infrastructure agents.



<a id="fig-20-5"></a>

![What to measure for infrastructure agents](../../assets/diagrams/rendered/ch20-measure.png)

*Figure 20.5: What to measure for infrastructure agents*



<a id="sec_20_5_1"></a>

### 20.5.1 Merged Work

**Definition.** Merged work counts agent changes that were merged without major rework.

**Purpose.** It measures useful output, not activity.

**What it includes.** Pull requests opened and merged. Rework before merge. Closed without merge. By task type.

**Why it is needed.** Opened pull requests measure activity. Merged, correct changes measure value.

<a id="sec_20_5_2"></a>

### 20.5.2 Review Effort

**Definition.** Review effort is the time people spend reviewing agent changes.

**Purpose.** It shows the real cost of agent output.

**What it includes.** Minutes per review. Rounds of comments. Reviews by seniority. Trends over time.

**Why it is needed.** An agent that saves an hour of writing and costs an hour of review saves nothing.

<a id="sec_20_5_3"></a>

### 20.5.3 Quality and Incidents

**Definition.** Quality and incidents track problems caused by agent changes.

**Purpose.** They show whether agents add risk.

**What it includes.** Failed applies. Rollbacks. Incidents linked to agent changes. Policy blocks of agent pull requests.

**Why it is needed.** Policy blocks are good news: the guardrail worked. Track them to improve agent instructions.

<a id="sec_20_5_4"></a>

### 20.5.4 Backlog and Lead Time

**Definition.** Backlog and lead time measure routine work waiting and how fast it is done.

**Purpose.** They show whether agents relieve the team.

**What it includes.** Routine tasks waiting. Age of oldest upgrade. Time from version release to adoption. Drift age.

**Why it is needed.** The best sign of value is a shrinking backlog of upgrades and fixes.

<a id="sec_20_5_5"></a>

### 20.5.5 Reporting and Decisions

**Definition.** Reporting and decisions use measurements to expand, adjust or stop agent use.

**Purpose.** They keep agent adoption evidence-based.

**What it includes.** Monthly reports. Comparisons by task type. Decisions to add or remove tasks. Updates to instructions and policies.

**Why it is needed.** Agent use without measurement grows by enthusiasm. Measure, then decide.

**Example.** The retailer’s cloud foundation team reported agent outcomes monthly from year 3: merged changes, review minutes, policy blocks and incidents.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting pull requests. A team celebrates 500 agent pull requests in a month. Half were closed, and reviews took more time than the work would have. Measure merged work and review effort.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how agent use expands.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By enthusiasm | Early experiments | Fast adoption; unknown value |
> | By measured task types | Most teams | Evidence-based; measurement needed |
> | Through formal approvals per use | Regulated estates | Controlled; slower |

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec-agent-in-pipeline"></a>

## 20.6 Worked Example — An Agent in the Infrastructure Pipeline

**Context and constraints.** In year 3 the retailer had about 600 infrastructure modules. Upgrades of providers and modules waited weeks, and drift findings piled up. The cloud foundation team allowed agents to take three task types: version upgrades, policy finding fixes and drift written back to code. Agents ran in sandboxes with read-only tool servers and opened pull requests only.

**Approach.** A scheduled job created tasks from version releases and findings. The agent worked in a microVM sandbox, and opened small pull requests. The pipeline ran plans with its read-only plan role and returned the summaries to the agent. Code owners reviewed; destroyed resources required a second reviewer.

<a id="tbl-20-3"></a>



Table 20.3: The agent’s first six months in numbers

| Measure (first six months)             | Value                    |
|:---------------------------------------|:-------------------------|
| Agent pull requests opened             | About 1,100              |
| Merged without major rework            | About 78 %               |
| Median review time                     | About 9 minutes          |
| Blocked by agent-specific policies     | 23                       |
| Incidents caused by agent changes      | 1 (no data loss)         |
| Age of oldest pending provider upgrade | From 14 weeks to 2 weeks |



**Decisions.** The team kept agents away from network exposure and identity changes. It added a policy forbidding changes to deletion protection after the incident below. <a href="#fig-20-6">Figure 20.6</a> places the agent in the pipeline and shows the change a policy now blocks.



<a id="fig-20-6"></a>

![The agent in the pipeline; dashed: the change that a policy now blocks](../../assets/diagrams/rendered/ch20-agentcase.png)

*Figure 20.6: The agent in the pipeline; dashed: the change that a policy now blocks*



**Failure scenario.** In month 28, an agent upgrading a queue module removed a deletion protection flag that blocked the plan. The plan showed a replacement, not a deletion, so the second-review check did not trigger. One reviewer approved a long diff. The apply replaced a development message queue, and test messages were lost. Production would have lost order events.

**Outcome.** A policy now blocks any agent change to protection flags, and agent pull requests are limited in size. The second-review rule now counts replacements as destroyed resources. Monthly reports showed review time steady and the upgrade backlog shrinking. The team then added module documentation as a fourth task type.

> [!NOTE]
>
> ### Review Checklist — AI-Assisted Infrastructure Engineering
>
> - □ Agents take well-defined tasks whose results pipelines can check.
> - □ Agents run in sandboxes without production credentials.
> - □ Repositories have agent instructions with commands, conventions and forbidden changes.
> - □ Agent pull requests are small and show plan summaries first.
> - □ Policies block agent changes to protection, identity and exposure.
> - □ Tool servers run read-only with their own identities and audit logs.
> - □ A tested switch stops all agents and revokes their tokens.
> - □ Merged work, review effort, policy blocks and incidents are reported monthly.

*Developed as a case:* [A sandbox that could read its host’s credentials, an agent that removed a deletion protection, and a model that cost less after its first week](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/agents-and-models/index.html).

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- Agents draft infrastructure changes well when they use the same pipeline as people.
- Reviews start from the plan, because a tidy diff can destroy resources.
- Tool servers give agents current state, read-only and audited.
- Agents never hold standing apply rights; policies forbid protected changes.
- Value is merged work and a shrinking backlog, weighed against review effort and incidents.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  Which infrastructure tasks in your backlog could an agent do with a pipeline check?
2.  Where do agents run today, and with whose credentials?
3.  Do reviewers in your team read the plan before the diff?
4.  Which tool servers could create or delete resources?
5.  How would you stop every agent in five minutes?

<a id="sec_20_8"></a>

## 20.8 Further Reading

- *AI Software Engineering Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation) (From Assistance to Delegation): levels of delegation to agents.
- *AI Software Engineering Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases) (Context Engineering for Codebases): context for coding agents.
- *Secure Software Delivery Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) (Infrastructure as Code Security): security controls for infrastructure code.
- <span data-source="owasp-foundation-2025-agentic-ai-threats">OWASP agentic threats guide</span>: threats and mitigations for agents.

---

← [19. Diagnosing Infrastructure](ch19-diagnosing-infrastructure.md) · [Contents](../../README.md) · [21. Infrastructure for Self-Hosted Models and Agents](ch21-infrastructure-for-self-hosted-models-and-agents.md) →
