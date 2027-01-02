← [7. Configuration Management and Image Pipelines](ch07-configuration-management-and-image-pipelines.md) · [Contents](../../README.md) · [9. GitOps for Infrastructure](ch09-gitops-for-infrastructure.md) →

<a id="sec-testing-iac"></a>

# 8. Testing Infrastructure Code

Infrastructure code can delete a database or open a network to the internet in one apply. Testing it is not optional, but it is different from testing applications. Real resources are slow to create, cost money and depend on providers. This chapter covers the layers of infrastructure testing: static analysis, policy as code, plan and unit tests, integration tests in ephemeral environments, and tests that keep running after deployment. It closes with a policy that stopped a public storage bucket at the retailer.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Reviewers approve infrastructure changes by reading code, without seeing what will change.
> - A misconfiguration reaches production that a simple rule would have caught.
> - Module releases break users because nobody tested them with real resources.
> - Security findings about cloud settings arrive weeks after deployment.
> - Teams avoid testing because integration environments are slow and expensive.

> [!TIP]
>
> ### Key Takeaway
>
> Infrastructure tests form layers. Static checks run on every commit and policies on every plan. Modules get plan tests, integration tests run in short-lived environments, and checks continue after deployment. Each layer catches what the one before cannot. Policies written as code stop risky changes before they reach the estate. Tests that keep running after deployment catch drift and new risks.

<a id="sec-static-analysis"></a>

## 8.1 Static Analysis and Linting

The cheapest tests read code without running it. This section describes static analysis for infrastructure code. <a href="#fig-8-1">Figure 8.1</a> orders the test layers from fast and cheap to slow and realistic.



<a id="fig-8-1"></a>

![Layers of infrastructure testing, from fast and cheap to slow and realistic](../../assets/diagrams/rendered/ch08-layers.png)

*Figure 8.1: Layers of infrastructure testing, from fast and cheap to slow and realistic*



<a id="sec_8_1_1"></a>

### 8.1.1 Formatting and Validation

**Definition.** Formatting and validation check that infrastructure code is well formed and consistently styled.

**Purpose.** They remove trivial problems from reviews.

**What it includes.** Automatic formatters. Syntax and type validation. Checks for unused variables and missing descriptions. Runs on workstations and in pull requests.

**Why it is needed.** Reviews spent on spacing and typos miss real risks. Automatic formatting lets reviewers focus on behaviour.

<a id="sec_8_1_2"></a>

### 8.1.2 Linters

**Definition.** Infrastructure linters are tools that flag likely mistakes and poor practices in code.

**Purpose.** They catch errors that validation accepts.

**What it includes.** Rules for deprecated syntax and invalid values. Provider-specific rules, such as invalid instance types. Naming and tagging rules. Custom rules for the enterprise. Severity levels.

**Why it is needed.** A linter with every rule enabled produces noise that teams learn to ignore. Start with a small set and add rules that caught real problems.

<a id="sec_8_1_3"></a>

### 8.1.3 Security Scanners

**Definition.** Infrastructure security scanners check code for insecure configurations against rule sets.

**Purpose.** They find risky settings before deployment.

**What it includes.** Rules for public access, missing encryption, broad permissions and open ports. Mappings to benchmarks. Suppressions with reasons in code. Reports in pull requests.

**Why it is needed.** Scanners report what code says, not what the estate does. Combine them with plan checks and runtime checks.

<a id="sec_8_1_4"></a>

### 8.1.4 Pre-Commit Checks

**Definition.** Pre-commit checks run fast tests on an engineer’s workstation before a commit is created.

**Purpose.** They catch problems before they reach the shared repository.

**What it includes.** Formatting, validation and secret scanning. The same tool versions as pipelines. Fast enough to run on every commit. Pipelines repeat them anyway.

**Why it is needed.** Pre-commit checks can be skipped. They help engineers, but pipelines must enforce the same checks.

<a id="sec_8_1_5"></a>

### 8.1.5 Measuring Static Checks

**Definition.** Measuring static checks tracks findings, suppressions and false positives over time.

**Purpose.** It keeps rule sets useful.

**What it includes.** Findings per rule and team. Suppressions and their reasons. Rules never triggered. Rules often suppressed. Reviews of the rule set each quarter.

**Why it is needed.** Suppressions without reasons accumulate until the scanner checks nothing. Require a reason and an expiry for each.

**Example.** In year 1 the retailer added formatting, validation, a linter and a security scanner to every infrastructure pull request. The scanner’s first run on existing code reported about 2,400 findings.

<a id="tbl-8-1"></a>



Table 8.1: Market examples of infrastructure linters and security scanners (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Infrastructure linters | <span data-product="tflint">TFLint</span> | Providers covered and rule sets |
| Infrastructure security scanners | <span data-product="checkov">Checkov</span>, <span data-product="kics">KICS</span>, <span data-product="trivy">Trivy</span> | Languages covered, rule sets and custom rules |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> The legacy wall. A scanner added to old code reports 2,000 findings and blocks every merge. Teams disable it. Block only new findings at first and reduce the backlog by plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a new scanner is introduced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Block all findings at once | New repositories only | Clean from the start; impossible on old code |
> | Block new findings, report old ones | Existing estates | Stops growth; backlog needs a plan |
> | Report only | First weeks of evaluation | No disruption; no protection |

<a id="sec-policy-as-code"></a>

## 8.2 Policy as Code

Policies turn rules into checks that run automatically. This section describes how to write and run them for infrastructure. <a href="#fig-8-2">Figure 8.2</a> applies policy in pipelines, at the provider and in clusters.



<a id="fig-8-2"></a>

![Policy as code at three points: on plans in pipelines, at the provider and in clusters](../../assets/diagrams/rendered/ch08-policy.png)

*Figure 8.2: Policy as code at three points: on plans in pipelines, at the provider and in clusters*



<a id="sec_8_2_1"></a>

### 8.2.1 Policy as Code

**Definition.** <span data-term="policy-as-code">Policy as code</span> is the practice of writing rules for infrastructure in a machine-readable language and evaluating them automatically.

**Purpose.** It enforces rules consistently, quickly and with a record.

**What it includes.** Rules in a policy language or general-purpose code. Inputs such as plans, resource definitions or admission requests. Decisions to allow, warn or deny. Tests for the policies themselves. Versions and owners. The *Secure Software Delivery Handbook*, [Chapter 17](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code) (Policy as Code and Guardrails), covers policy design.

**Why it is needed.** Rules in documents are read once and forgotten. Rules as code are applied to every change.

<a id="sec_8_2_2"></a>

### 8.2.2 Policies on Plans

**Definition.** Plan policies evaluate the planned changes of an infrastructure tool before apply.

**Purpose.** They check what will actually happen, including values computed by modules.

**What it includes.** Plans exported in machine-readable form. Rules on resources, properties and deletions. Rules on cost, such as instance sizes. Warnings and blocks. Results in the pull request.

**Why it is needed.** Code checks miss values set by variables and modules. Plan checks see the final values.

<a id="sec_8_2_3"></a>

### 8.2.3 Provider and Organization Policies

**Definition.** Provider policies are rules enforced by the cloud provider at the API, for every caller.

**Purpose.** They stop risky actions even when they bypass pipelines.

**What it includes.** Organization policies that deny actions or regions. Service control rules. Required tags or encryption. Detective rules that report non-compliance. Exceptions by unit.

**Why it is needed.** Pipeline checks only see pipeline changes. Provider policies also stop console clicks and rogue scripts.

<a id="sec_8_2_4"></a>

### 8.2.4 Admission Policies in Clusters

**Definition.** Admission policies are rules that Kubernetes evaluates when objects are created or changed.

**Purpose.** They enforce rules on everything deployed to clusters.

**What it includes.** Rules on images, privileges, labels and resources. Mutation of defaults, such as adding labels. Audit mode before enforcement. Exceptions per namespace. Policy reports. Chapter 13 covers cluster add-ons.

**Why it is needed.** A cluster without admission policies accepts privileged pods from any manifest. Admission is the last check before code runs.

<a id="sec_8_2_5"></a>

### 8.2.5 Testing Policies

**Definition.** Testing policies checks that each rule allows what it should and denies what it should.

**Purpose.** It prevents policies that block everything or nothing.

**What it includes.** Unit tests with sample inputs. Test cases for every exception. Runs in the policy repository’s pipeline. Shadow mode on real changes before enforcement.

**Why it is needed.** An untested deny rule can stop every pipeline in the company. Test it, then shadow it, then enforce it.

**Example.** By year 2 the retailer ran about 90 plan policies in its pipelines. It also had 21 organization policies and about 30 cluster admission policies.

<a id="tbl-8-2"></a>



Table 8.2: Market examples of policy engines and governance rules (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| General policy engines | <span data-product="conftest">Conftest</span>, <span data-product="open-policy-agent">Open Policy Agent</span> | Language, inputs supported and integrations |
| Kubernetes admission policies | <span data-product="kyverno">Kyverno</span>, <span data-product="opa-gatekeeper">OPA Gatekeeper</span> | Policy language, mutation and reports |
| Cloud governance rules | <span data-product="aws-config">AWS Config</span>, <span data-product="azure-policy">Azure Policy</span>, <span data-product="cloud-custodian">Cloud Custodian</span> | Providers covered and remediation |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Policies only in the pipeline. All rules run on plans, none at the provider. An engineer with a break-glass role creates a public bucket from the console, and no check sees it. Enforce the most important rules at the provider too.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a rule is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pipeline plan checks | Rules about how code should be written | Fast feedback; bypassed by other paths |
> | Provider organization policies | Rules that must never be broken | Applies to all callers; blunt and slower to change |
> | Both, plus detective rules | Critical rules such as public exposure | Defence in depth; more to maintain |

<a id="sec-plan-unit-tests"></a>

## 8.3 Plan and Unit Tests

Modules need tests before release. This section describes tests that run without creating real resources. <a href="#fig-8-3">Figure 8.3</a> checks plans from example inputs without creating resources.



<a id="fig-8-3"></a>

![Plan and unit tests: example inputs produce plans that tests check, without creating resources](../../assets/diagrams/rendered/ch08-plantest.png)

*Figure 8.3: Plan and unit tests: example inputs produce plans that tests check, without creating resources*



<a id="sec_8_3_1"></a>

### 8.3.1 Plan Tests

**Definition.** A plan test runs a module with example inputs, produces a plan and checks its contents.

**Purpose.** It verifies module logic quickly and without cost.

**What it includes.** Example inputs for common and edge cases. Assertions on resources, counts and properties. Checks for unexpected deletions. Mocked providers where possible. Runs in seconds to minutes.

**Why it is needed.** Plan tests cannot see what the provider does with values. They check logic, not behaviour.

<a id="sec_8_3_2"></a>

### 8.3.2 Unit Tests for Infrastructure Programs

**Definition.** Unit tests for infrastructure programs test resource definitions written in general-purpose languages.

**Purpose.** They use familiar test frameworks for infrastructure logic.

**What it includes.** Test frameworks of the language. Mocked resource calls. Assertions on generated properties. Tests for helper functions. Coverage reports.

**Why it is needed.** Unit tests prove the program generates what it intends. Integration tests prove the provider accepts it.

<a id="sec_8_3_3"></a>

### 8.3.3 Contract Tests between Stacks

**Definition.** Contract tests check that a stack’s outputs keep the names and types that other stacks depend on.

**Purpose.** They prevent one team’s change from breaking another’s stack.

**What it includes.** Lists of published outputs. Tests that fail if an output is removed or renamed. Version notes for changes. Notices to consumers.

**Why it is needed.** Removing an output looks harmless in the producer’s plan. It breaks every consumer at their next apply.

<a id="sec_8_3_4"></a>

### 8.3.4 Tests for Destructive Changes

**Definition.** Tests for destructive changes detect plans that delete or replace resources holding data.

**Purpose.** They stop accidental data loss.

**What it includes.** Rules that flag deletion or replacement of databases, volumes and buckets. Required approvals for such plans. Deletion protection on data resources. Lifecycle settings that prevent destruction.

**Why it is needed.** A renamed resource can mean destroy and recreate. A test that flags replacements catches it.

<a id="sec_8_3_5"></a>

### 8.3.5 Upgrade Tests

**Definition.** Upgrade tests check that moving from one module or provider version to the next does not change existing resources unexpectedly.

**Purpose.** They make upgrades safe for module users.

**What it includes.** A plan from the previous version’s state with the new version’s code. Assertions of no changes or only expected ones. Runs for each release. Notes for required migrations.

**Why it is needed.** A module that works for new users can still break existing ones. Upgrade tests protect the people already using it.

**Example.** In year 2 a plan test in the retailer’s network module caught a dangerous change. It would have replaced all route tables in the shared hub. The cause was a renamed resource.

> [!WARNING]
>
> ### Common Pitfall
>
> Rename, destroy, recreate. A module author renames a resource for clarity. Every user’s next apply destroys and recreates it, including databases. Use move statements and test for replacements.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much testing a module release needs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Static checks only | Small modules used by one team | Fast; logic errors reach users |
> | Static checks and plan tests | Shared modules | Catches logic and destructive changes; misses provider behaviour |
> | Plan, integration and upgrade tests | Widely used and foundation modules | Highest confidence; slower and costs money |

<a id="sec-integration-tests"></a>

## 8.4 Integration Tests in Ephemeral Environments

Some problems appear only with real resources. This section describes integration tests that create, check and destroy them. <a href="#fig-8-4">Figure 8.4</a> creates real resources in a test account, checks them and destroys them.



<a id="fig-8-4"></a>

![An integration test run: create real resources in a test account, check them, destroy them](../../assets/diagrams/rendered/ch08-ephemeral.png)

*Figure 8.4: An integration test run: create real resources in a test account, check them, destroy them*



<a id="sec_8_4_1"></a>

### 8.4.1 Integration Tests

**Definition.** Integration tests create real resources from infrastructure code, check their behaviour and destroy them.

**Purpose.** They prove that the provider accepts and behaves as the code intends.

**What it includes.** A dedicated test account. Creation through the same pipeline steps. Checks of reachability, permissions and outputs. Destruction at the end, even on failure. Time and cost limits.

**Why it is needed.** Plans can pass while the provider rejects a combination of settings. Only real resources reveal it.

<a id="sec_8_4_2"></a>

### 8.4.2 Ephemeral Environments

**Definition.** An <span data-term="ephemeral-environment">ephemeral environment</span> is a short-lived environment created for one test or change and destroyed afterwards.

**Purpose.** It isolates tests from each other and from shared environments.

**What it includes.** Unique names per run. Creation from modules. Automatic destruction on completion or after a time limit. Budgets and quotas. Clean-up jobs for leftovers.

**Why it is needed.** Failed tests leave resources behind. A nightly clean-up of anything older than its limit prevents slow cost growth.

<a id="sec_8_4_3"></a>

### 8.4.3 Behaviour Checks

**Definition.** Behaviour checks are the assertions made against real resources in integration tests.

**Purpose.** They test what matters to users, not just that resources exist.

**What it includes.** Network reachability between components. Denied access from outside. Encryption and logging enabled. Endpoints responding. Failover where cheap to test.

**Why it is needed.** Tests that only check that resources exist prove little. Test what the resource is supposed to do and not do.

<a id="sec_8_4_4"></a>

### 8.4.4 Speed and Cost

**Definition.** Speed and cost of integration tests are the time and money each run takes.

**Purpose.** They decide how often tests can run.

**What it includes.** Parallel runs. Smaller sizes. Reuse of slow, shared dependencies such as hubs. Nightly runs for slow suites. Reports of cost per run.

**Why it is needed.** Integration tests that take an hour run rarely. Split them into fast suites on every change and full suites nightly.

<a id="sec_8_4_5"></a>

### 8.4.5 Test Frameworks

**Definition.** Infrastructure test frameworks run integration tests and handle creation, checks and destruction.

**Purpose.** They give a structure to tests and their clean-up.

**What it includes.** Frameworks in general-purpose languages. Native test commands of infrastructure tools. Helpers for cloud checks. Retries for eventually consistent APIs.

**Why it is needed.** Cloud APIs are eventually consistent. Tests without retries fail randomly and teach teams to ignore failures.

**Example.** The retailer’s foundation modules ran integration tests in a test account on every pull request. Full suites ran nightly and cost about EUR 900 a month.

<a id="tbl-8-3"></a>



Table 8.3: Market examples of infrastructure test frameworks (December 2026)

| Category | Examples | What differs |
|:---|:---|:---|
| Infrastructure test frameworks | <span data-product="terratest">Terratest</span>; test commands of <span data-product="opentofu">OpenTofu</span> and <span data-product="terraform">Terraform</span> | Language, real or mocked resources, and licence |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> Tests that leak. Integration tests fail halfway and leave databases running in the test account. A month later the account costs more than production. Destroy on failure, tag everything with an expiry and clean up nightly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when integration tests run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | On every pull request | Foundation and widely used modules | Highest confidence; time and cost |
> | Nightly | Slow suites and most modules | Cheaper; problems found a day later |
> | Before releases only | Rarely changed modules | Cheapest; problems found late |

<a id="sec-drift-compliance"></a>

## 8.5 Tests for Drift and Compliance

Testing continues after deployment. This section describes checks that keep running against the live estate. <a href="#fig-8-5">Figure 8.5</a> feeds live-estate checks to owners and the backlog.



<a id="fig-8-5"></a>

![Continuous checks on the live estate feeding owners and the backlog](../../assets/diagrams/rendered/ch08-continuous.png)

*Figure 8.5: Continuous checks on the live estate feeding owners and the backlog*



<a id="sec_8_5_1"></a>

### 8.5.1 Drift Detection

**Definition.** Drift detection compares the live estate with its code on a schedule.

**Purpose.** It finds changes made outside the code.

**What it includes.** Nightly plans for each stack. Reports of differences to owners. Classification: revert, adopt or ignore. Trends per team. <a href="ch05-infrastructure-as-code-foundations.md#sec-iac-foundations">Chapter 5</a> describes handling drift.

**Why it is needed.** Drift found only at the next change surprises the person applying. Nightly detection spreads the work evenly.

<a id="sec_8_5_2"></a>

### 8.5.2 Compliance Rules

**Definition.** Compliance rules evaluate the live configuration of resources against required settings.

**Purpose.** They show whether the estate meets its rules today, not only at deployment.

**What it includes.** Detective rules at the provider. Benchmarks and mappings to standards. Scores per account and team. Exceptions with end dates. Evidence exports for audits.

**Why it is needed.** A resource compliant at deployment can be changed later. Continuous rules catch it.

<a id="sec_8_5_3"></a>

### 8.5.3 Synthetic Infrastructure Checks

**Definition.** Synthetic infrastructure checks are scheduled probes that test the behaviour of live infrastructure.

**Purpose.** They find problems before users do.

**What it includes.** Reachability tests between zones and regions. DNS resolution checks. Certificate expiry checks. Denied-access probes from outside. Alerts on failure.

**Why it is needed.** Configuration can be correct while behaviour is broken. Probes test what users actually depend on.

<a id="sec_8_5_4"></a>

### 8.5.4 Evidence for Audits

**Definition.** Evidence for audits is the record of tests and checks that shows controls work.

**Purpose.** It reduces the cost of audits and proves controls continuously.

**What it includes.** Policy results stored with timestamps. Pipeline logs. Compliance reports per period. Links to code and approvals. Retention by policy.

**Why it is needed.** Evidence gathered by hand before each audit is costly and partial. Evidence from automated checks is complete and cheap.

<a id="sec_8_5_5"></a>

### 8.5.5 Feeding Results Back

**Definition.** Feeding results back turns findings from live checks into code changes and new tests.

**Purpose.** It closes the loop so the same problem does not return.

**What it includes.** Findings routed to owning teams. New plan policies for repeated findings. Module changes for common misconfigurations. Measures of repeat findings.

**Why it is needed.** Fixing each finding by hand keeps the backlog full. Turning repeats into policies or module defaults removes them for good.

**Example.** In year 2 the retailer’s compliance rules reported about 1,100 findings across accounts. By year 3, after module and policy changes, they reported about 150.

> [!WARNING]
>
> ### Common Pitfall
>
> Findings without owners. Compliance reports go to a central security inbox. Nobody in the owning teams sees them, and the same findings appear every month. Route findings to owners and turn repeats into policies.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how compliance findings are handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central team fixes them | Small estates | Quick; owners never learn |
> | Owners fix them with deadlines | Most estates | Ownership and learning; needs routing and follow-up |
> | Automatic remediation for known cases | Clear, low-risk rules | Fast; risk of fighting legitimate changes |

<a id="sec-public-bucket"></a>

## 8.6 Worked Example — A Policy That Stopped a Public Bucket

**Context and constraints.** In year 1 the retailer’s security scanner found that several storage buckets allowed public read. One held product images, which was intended. Two held exports with customer order data, which was not. The landing zone had no rule against public storage yet.

**Approach.** The cloud foundation team wrote one rule in three places. A plan policy denied public access settings on storage unless the bucket carried an approved exception tag. An organization policy blocked public access in all units except one for public content. A detective rule reported any public bucket every hour.

<a id="tbl-8-4"></a>



Table 8.4: The retailer’s guardrail layers against public buckets

| Layer | Rule | Mode first month | Mode after |
|:---|:---|:---|:---|
| Plan policy | Deny public access without exception | Warn | Deny |
| Organization policy | Block public access outside the public content unit | Audit | Deny |
| Detective rule | Report public buckets hourly | Report | Report and page |
| Exception | Public content unit with reviewed buckets | Listed | Listed, reviewed quarterly |



**Decisions.** Product images moved to a bucket in the public content unit behind the content delivery network. The two export buckets were made private and their contents reviewed by the privacy team. Each layer had tests with allowed and denied examples. <a href="#fig-8-6">Figure 8.6</a> shows the rule in three layers and where the month-10 attempt was stopped.



<a id="fig-8-6"></a>

![The rule in three layers at the retailer. Dashed: the attempt in month 10 and where it was stopped](../../assets/diagrams/rendered/ch08-bucket.png)

*Figure 8.6: The rule in three layers at the retailer. Dashed: the attempt in month 10 and where it was stopped*



**Failure scenario.** In month 10 a module author changed a storage module so that a new “website” option defaulted to public access. The option was meant only for the public content unit. Twelve solution stacks picked up the new module version through automated update requests.

**Outcome.** The plan policy denied all twelve plans before apply, with a message naming the rule. The module author fixed the default the same day. The organization policy would have stopped the change anyway, and the detective rule never fired. Public storage outside the public content unit stayed at zero from month 8 onwards.

> [!NOTE]
>
> ### Review Checklist — Testing Infrastructure Code
>
> - □ Every infrastructure pull request runs formatting, validation, linting and security scanning.
> - □ New scanner findings block merges; old findings have a reduction plan.
> - □ Critical rules are enforced on plans and at the provider, with detective rules behind them.
> - □ Policies have their own tests and run in shadow mode before enforcement.
> - □ Shared modules have plan tests, including tests for destructive changes and upgrades.
> - □ Foundation modules run integration tests in ephemeral environments that clean up after themselves.
> - □ Nightly plans, compliance rules and synthetic checks run against the live estate.
> - □ Findings go to owning teams, and repeated findings become policies or module defaults.

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- Infrastructure testing has layers, each catching what the one before cannot.
- Static checks are fast and cheap; plan policies see final values; integration tests see the provider’s behaviour.
- Critical rules belong in pipelines and at the provider, with detective rules as a backstop.
- Tests for destructive changes and upgrades protect existing users of shared modules.
- Testing continues after deployment through drift detection, compliance rules and probes.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Which rule would have stopped your last infrastructure incident?
2.  Where are your most important rules enforced: pipeline, provider or both?
3.  How many scanner suppressions have no reason or expiry?
4.  Which shared modules have never been tested with real resources?
5.  How many of last month’s compliance findings were repeats?

<a id="sec_8_8"></a>

## 8.8 Further Reading

- *Secure Software Delivery Handbook*, [Chapter 17](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-as-code) (Policy as Code and Guardrails): policy design and guardrails.
- *Software Architecture Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-testable-architecture) (Testable Architecture): designing systems that can be tested.
- *Secure Software Delivery Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security) (Infrastructure as Code Security): security tests for infrastructure code.

---

← [7. Configuration Management and Image Pipelines](ch07-configuration-management-and-image-pipelines.md) · [Contents](../../README.md) · [9. GitOps for Infrastructure](ch09-gitops-for-infrastructure.md) →
