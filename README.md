# LLM Platform Evaluation Framework

Platforms: Langfuse, LangSmith, Databricks (MLflow GenAI)

## Prompt Engineering Workflow

Below is a basic prompt/agent engineering workflow to help identify dimensions for testing the different platforms.

<div align="center">

```mermaid
flowchart TB
    subgraph top[" "]
        direction LR
        A(("LLM / AI / Agent<br/>Application")) --> B["Pull<br/>Prompt Version"]
        B --> C["Collect<br/>Traces"]
        C --> D["Inspect<br/>Traces"]
    end

    subgraph bottom[" "]
        direction RL
        E["Construct<br/>Datasets"] --> F["Test Dataset Against<br/>Prompt Versions"]
        F --> G["Compare<br/>Results"]
        G --> H{"Promote?"}
    end

    subgraph outcomes[" "]
        direction LR
        I["Yes:<br/>Promote<br/>New Prompt"]
        J["No:<br/>Revise<br/>Prompt"]
    end

    D --> E
    H --> I
    H --> J
    I --> B

    classDef runtime fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#082f49;
    classDef traces fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#052e16;
    classDef eval fill:#ffedd5,stroke:#f97316,stroke-width:2px,color:#431407;
    classDef decision fill:#ffe4e6,stroke:#e11d48,stroke-width:2px,color:#881337;
    classDef release fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#2e1065;
    classDef frame fill:transparent,stroke:transparent,color:transparent;

    class A,B runtime;
    class C,D traces;
    class E,F,G eval;
    class H decision;
    class I,J release;
    class top,bottom,outcomes frame;
```

</div>

## 1. Functional Capabilities

Prompt Management

* Prompt versioning
* Environment promotion (dev → test → prod) + rollback
* Variables/templates
* Prompt configuration / metadata (model ID / model version / ...)
* Approval workflows
* SDK to fetch prompts at runtime

Observability

* End-to-end traces with intermediate steps
* Agent/tool visibility
* Retrieval visibility
* Cost tracking
* Latency tracking
* Error analysis
* SDK to view traces (e.g. custom visualization / inspection)

Feedback Loop

* Enable production traces to be converted into datasets
* User feedback collection (thumbs up / down / free-form text)
* Human-in-the-loop trace inspection
  * % of traces
  * flagged as good / bad
  * triggered an error

Datasets

* Construct datasets for testing prompts / agents
* Input / output / expected output
* Allow conversation-based datasets to be constructed
* Conversations with increasing chat history
* Dataset versioning

Models

* Connect models (mainly models available on Azure?)

Experimentation

* Prompt version + dataset + model comparison
* Use an SDK to trigger an experiment run from a laptop / CI/CD
* Provide a UI that lets non-technical users run experiments
* Compare experiment runs
* Experiment tracking based on KPIs
* Filter by KPIs / metadata

Evaluation

* Human evaluation
* LLM-as-a-Judge
* Custom evaluators (`assert output == expected_output`)

E2E testing

* Possibility to test a full application based on a dataset

## 2. Non-Technical User Experience

Product Managers

* Understand quality trends
* Compare versions
* View business metrics
* Dashboard usability

Subject Matter Experts

* Review outputs
* Annotate responses
* Create golden datasets
* No-code workflows

Leadership

* Executive dashboards
* ROI visibility
* Cost visibility

## 3. Non-Functional Requirements

Auth

* SSO / AD integration

Security

* RBAC
* SOC 2 / ISO 27001 / GDPR
* Data retention
* Data residency: EU-based
* Audit logs

Integration

* SDK / API quality
* Framework support (LangChain, OpenTelemetry, ...)
* Language support (JS / Python / ...)
* Documentation quality
* Maturity (GitHub stars / number of employees / funding)
* Self-hosting options vs. SaaS solutions

Development Workflow

* Setup time
* Learning curve
* Debugging experience
* Official / unofficial support

Reliability & Scalability

* Logging and failure handling
* Platform uptime (for SaaS)
* High trace volumes
* Long conversations
* Multi-tenant support

Cost & Vendor Fit (5%)

Cost

* Platform pricing
* Operational costs
* TCO
* Self-hosted versus SaaS solution

Vendor Lock-in

* Data export
* Open standards
* OpenTelemetry support
* Self-hosting availability
