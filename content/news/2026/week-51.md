---
title: "DevOps Weekly Digest - Week 51, 2026"
date: "2026-12-15"
summary: "⚡ Curated updates from Kubernetes, cloud native tooling, CI/CD, IaC, observability, and security - handpicked for DevOps professionals!"
---

> 📌 **Handpicked by DevOps Daily** - Your weekly dose of curated DevOps news and updates!

---

## ⚓ Kubernetes

### 📄 What carries over from NGINX to Gateway API, and what comes next

For many Kubernetes teams, NGINX has been the front door for years. Usually, it got there through an Ingress controller. Now Kubernetes teams are exploring transitioning from the Ingress API to Gatewa

**📅 Dec 14, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/14/what-carries-over-from-nginx-to-gateway-api-and-what-comes-next/)

### 📄 GKE granular NAT: Predictable egress IPs for every namespace, with no proxy fleets

When applications running in Google Kubernetes Engine (GKE) connect to external partner APIs, payment processors, or regulated on-premises databases, the receiving firewall almost always requires a pr

**📅 Dec 14, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/products/networking/gke-granular-nat/)

### 📄 Patching Kubernetes Without a Release: How DigitalOcean Closed CVE-2026-124275 Before Disclosure

Setting the stakes Every Kubernetes cluster has one front door: kube-apiserver. Every kubectl command and every controller in the cluster talks to it. In DigitalOcean Kubernetes (DOKS), we run that fr

**📅 Dec 11, 2026** • **📰 DigitalOcean Blog**

[**🔗 Read more**](https://www.digitalocean.com/blog/patching-kubernetes-without-release)

### 📄 Brewlet, with Bruno Borges

Bruno Borges is a Principal Product Manager at Microsoft, a Java Champion, and a longtime open-source contributor. For years, container images have bundled application code and language runtimes toget

**📅 Dec 11, 2026** • **📰 Kubernetes Podcast**

[**🔗 Read more**](https://e780d51f-f115-44a6-8252-aed9216bb521.libsyn.com/brewlet-with-bruno-borges)

### 📄 A journey to zero-trust security in Charmed Apache Spark with Istio

Zero-trust security is essential for big data environments to safeguard sensitive datasets from unauthorized access and prevent lateral movement across distributed nodes. Applying zero-trust security 

**📅 Dec 10, 2026** • **📰 Ubuntu Blog**

[**🔗 Read more**](https://ubuntu.com//blog/zero-trust-security-in-charmed-apache-spark-with-istio)

### 📄 Scaling LLM inference faster on Amazon EKS with NVIDIA ModelExpress and EFA

Scaling a large language model on Amazon EKS means each new replica must download weights, load them into GPU memory, and compile kernels before serving traffic. This post shows how NVIDIA ModelExpres

**📅 Dec 8, 2026** • **📰 AWS Containers Blog**

[**🔗 Read more**](https://aws.amazon.com/blogs/containers/scaling-llm-inference-faster-on-amazon-eks-with-nvidia-modelexpress-and-efa/)

### 📄 Kueue Now Works with Karpenter: Capacity-Aware Admission with CapacityBuffers

Many teams run batch and AI/ML workloads on clusters that grow and shrink with demand. Kueue decides when those workloads can start, and an autoscaler such as Karpenter adds the nodes they need. Until

**📅 Dec 8, 2026** • **📰 Kubernetes Blog**

[**🔗 Read more**](https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/)

---

## ☁️ Cloud Native

### 📄 Reducing Windows container launch times on Amazon EKS and Amazon ECS

If you've ever waited 10 or more minutes for a Windows container to start on Amazon EKS or Amazon ECS while your Linux containers start in seconds, this post is for you. Learn why the real bottleneck 

**📅 Dec 14, 2026** • **📰 AWS Containers Blog**

[**🔗 Read more**](https://aws.amazon.com/blogs/containers/reducing-windows-container-launch-times-on-amazon-eks-and-amazon-ecs/)

### 📄 Prompt injection evals: Six models, one boundary, nothing left the company

Six of twelve. Zero of twelve. Zero. Six small open-weights models from four makers read the same quarterly reports with the same instructions planted inside them. Two acted on the hidden instruction 

**📅 Dec 14, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/14/prompt-injection-evals-six-models-one-boundary-nothing-left-the-company/)

### 📄 How to trace multi-stage AI agent workflows with OpenTelemetry

A coding workflow can finish successfully after doing the same work twice. The first implementation reaches review, the reviewer asks for changes, and the agent edits the code and runs the tests again

**📅 Dec 11, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/11/how-to-trace-multi-stage-ai-agent-workflows-with-opentelemetry/)

### 📄 More than fake nodes: Who uses KWOK and how

It started with a poster At KubeCon + CloudNativeCon North America 2026 in Salt Lake City, Dibyo Mukherjee, Lead Software Engineer at Adobe, presented a poster on November 11: Snapshot, Replay, Verify

**📅 Dec 10, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/10/more-than-fake-nodes-who-uses-kwok-and-how/)

### 📄 Contained, and Visible: Bringing Agentic Development Security and Dependency Firewall Into Docker

Docker Sandboxes isolate coding agents, while Snyk Evo adds visibility and controls for agent tools, code, and package installs. Explore the kit’s security capabilities and how to get started.

**📅 Dec 10, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/contained-and-visible-bringing-agentic-development-security-and-dependency-firewall-into-docker/)

### 📄 Ito.ai is Joining Docker

Among the many reasons I was personally so excited to join Docker was it was clear to me that the company is determined to find and hire the best. Everywhere you look at Docker, you find innovative, f

**📅 Dec 9, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/ito-ai-is-joining-docker/)

### 📄 Istio PQC Update

The Istio Product Security Working Group (PSWG), Steering Committee and Technical Oversight Committee would like to acknowledge and discuss the recent NSA advisory recommending the immediate adoption 

**📅 Dec 9, 2026** • **📰 Istio Blog**

[**🔗 Read more**](https://istio.io/latest/blog/2026/pqc-update/)

### 📄 How to Use Docker Sandboxes with Aider

Run Aider in Docker Sandboxes with a credentials kit that keeps your API key on the host, and use clone mode so agent-written Git hooks never reach your repo.

**📅 Dec 8, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/docker-sandboxes-aider/)

---

## 🔄 CI/CD

### 📄 Kimchi, Goose and agentgateway: AI Agents in CI/CD

Run Kimchi and Goose through agentgateway in a CI/CD pipeline. Two agents review a change, and a gate script decides whether the release ships. | Blog

**📅 Dec 15, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/kimchi-goose-agentgateway-ai-agents-cicd)

### 📄 Automatically open feature flag cleanup PRs with Release Autopilot

Help keep your codebase free of stale flags, with each change landing in GitHub ready for review.

**📅 Dec 14, 2026** • **📰 LaunchDarkly Blog**

[**🔗 Read more**](https://launchdarkly.com/blog/automatically-open-feature-flag-cleanup-prs-with-release-autopilot/)

### 📄 I evaluated OpenCode AI tests for Hono with a mutation gate.

I let OpenCode write tests for Hono, measured them with Stryker inside a pipeline on the Harness Software Delivery Agent, and had a Worker Agent review the live survivors. | Blog

**📅 Dec 14, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/opencode-hono-tests-harness-mutation-gate)

### 📄 How much release autonomy should an agent have?

How to decide what an agent can release on its own, and where it still needs approval.

**📅 Dec 10, 2026** • **📰 LaunchDarkly Blog**

[**🔗 Read more**](https://launchdarkly.com/blog/how-much-release-autonomy-should-an-agent-have/)

### 📄 GitHub availability report: November 2026

In November, we experienced five incidents that resulted in degraded performance across GitHub services. The post GitHub availability report: November 2026 appeared first on The GitHub Blog.

**📅 Dec 10, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/news-insights/company-news/github-availability-report-november-2026/)

### 📄 sorona.xyz is not an authorized channel for Gitea vulnerabilities

We have learned that [sorona.xyz](https://sorona.xyz) lists Gitea as one of the open source projects it runs a paid bug bounty for. The site is not affiliated with, endorsed by or authorized by the Gi

**📅 Dec 9, 2026** • **📰 Gitea Blog**

[**🔗 Read more**](https://blog.gitea.com/sorona-xyz-is-not-an-authorized-channel/)

### 📄 Guardrails for AI agents: AWS managed proactive controls in CloudFormation and CDK

AWS CloudFormation and AWS CDK now support 88 AWS managed proactive controls for data protection and business continuity. The controls run before any resource changes to help developers and AI agents 

**📅 Dec 9, 2026** • **📰 AWS DevOps Blog**

[**🔗 Read more**](https://aws.amazon.com/blogs/devops/guardrails-for-ai-agents-aws-managed-proactive-controls-in-cloudformation-and-cdk/)

### 📄 Creative coding from algoraves to quantum computing

We sat down with computational artist and developer Char Stiles to discuss what it means to keep learning without limiting yourself. The post Creative coding from algoraves to quantum computing appear

**📅 Dec 9, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/ai-and-ml/generative-ai/podcast-from-algoraves-to-quantum-computing/)

---

## 🏗️ IaC

### 📄 Amazon Managed Service for Apache Flink reduces downtime during application updates, maintenance, and scaling by 70%

Applications running Apache Flink 2.2 and later on Amazon Managed Service for Apache Flink now have at least 70% less downtime during updates, maintenance, and scaling, compared with open-source Apach

**📅 Dec 14, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/managed-flink-reduces-downtime/)

### 📄 Deploy AWS Lambda Web Functions with Pulumi AWSx

Pulumi AWSx v3.15.0 adds awsx.lambda.WebFunction and awsx.lambda.WebFunctionEndpoint, two components that deploy AWS Lambda Web Functions from any Pulumi language. AWS launched Lambda Web Functions in

**📅 Dec 11, 2026** • **📰 Pulumi Blog**

[**🔗 Read more**](https://www.pulumi.com/blog/deploy-aws-lambda-web-functions-with-pulumi-awsx/)

### 📄 Answering existential questions with `exists`

Within the world of a Pulumi program, the only state that matters is the eventual, desired state: what’s expected to be live once pulumi up exits successfully. This framing allows Pulumi programs to r

**📅 Dec 11, 2026** • **📰 Pulumi Blog**

[**🔗 Read more**](https://www.pulumi.com/blog/answering-existential-questions/)

### 📄 Multi-tier remediation orchestration for moving trusted fixes to production

A vulnerability ticket or pull request is not a finished remediation. Risk falls only when a verified fix runs in production and the organization can show what changed, who approved it, and the final 

**📅 Dec 11, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/multi-tier-remediation-orchestration-moving-trusted-fixes-production)

### 📄 Pulumi statement on post-quantum cryptography guidance

On December 2, 2026, the NSA advised owners, operators, and vendors of national security systems to immediately accelerate their move to post-quantum cryptography (PQC), in response to recent advances

**📅 Dec 10, 2026** • **📰 Pulumi Blog**

[**🔗 Read more**](https://www.pulumi.com/blog/pulumi-statement-on-post-quantum-cryptography-guidance/)

---

## 📊 Observability

### 📄 Google Antigravity Bug Reportedly Burns Through SSD Endurance

A developer has linked Google Antigravity to 210TB of disk writes on a months-old Mac. A suspected logging flaw highlights an overlooked risk of autonomous AI coding agents running unattended.

**📅 Dec 15, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/google-antigravity-bug-reportedly-burns-through-ssd-endurance)

### 📄 Set Up Governance Before You Spend

Know which team drives your Compute spend. Set Up maps accounts, owners, and access so cost traces back to the team behind it.

**📅 Dec 14, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/observability/govern-observability-spend-set-up)

### 📄 Using Application Metrics to understand product adoption

Find where people drop out of a signup, checkout, or form with one Sentry gauge, then watch the replays of the people who stopped to see why.

**📅 Dec 14, 2026** • **📰 Sentry Blog**

[**🔗 Read more**](https://blog.sentry.io/using-application-metrics-to-understand-product-adoption/)

### 📄 check_pgbackrest 2.5 has been released

Mons, Belgium, December 14, 2026 check_pgbackrest is a monitoring plugin for pgBackRest backups. It follows the conventions of the Nagios plugins, so that it can be used with Nagios and the systems ab

**📅 Dec 14, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/check_pgbackrest-25-has-been-released-3489/)

### 📄 パナソニック コネクト、SaaS共通プラットフォームの統合可観測性基盤に「Grafana Cloud」を採用

英語版はこちら — AIを活用したフルスタック運用の更なる高度化と、AIエージェント監視を同時に推進 — オープンな可観測性（オブザーバビリティ）クラウドを提供するGrafana Labs（日本法人：グラファナラボ日本合同会社）は本日、パナソニックコネクトが、同社のクラウドエンジニアリングセンター（CEC）が管理する共通SaaS基盤の統合オブザーバビリティプラットフォームとして、Grafana C

**📅 Dec 11, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/jp-panasonic-connect-selects-grafana-cloud-as-the-unified-observability-platform/)

### 📄 Railway Websites: host static sites for free

Railway Websites is a new service type for hosting static and dynamic frontends on Railway. Learn how we make static sites free, how releases work under the hood, and what security and tracing come bu

**📅 Dec 10, 2026** • **📰 Railway Blog**

[**🔗 Read more**](https://blog.railway.com/p/railway-websites)

### 📄 Introducing Grafana O11y-1 Flash: an open weight model for OSS observability

LGTM, meet your model. Whether you're building a dashboard or investigating an incident, sometimes the hard part is knowing where to begin. But in today's AI era, you shouldn't have to dig around to u

**📅 Dec 10, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/introducing-grafana-o11y-1-flash/)

### 📄 Introducing Grafana Gavel-1: a decision model for observing your AI agents in Grafana Cloud and beyond

Traditional system failures are often hard to miss, with floods of alerts and a cascade of user complaints. But that's not always the case with AI agents, which can confidently churn out bad responses

**📅 Dec 10, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/introducing-gavel-1/)

### 📄 Does your Next.js app really 'use cache'?

The same 'use cache' function reused its result on a local Next.js server and ran on every request on Vercel. See the cause and how to check your own app.

**📅 Dec 10, 2026** • **📰 Sentry Blog**

[**🔗 Read more**](https://blog.sentry.io/nextjs-use-cache/)

### 📄 Human review in Agent Observability: new functionality for when a judge isn't enough

Agent Observability in Grafana Cloud shows what your AI agents do in production: their conversations, their costs, and the quality of their answers. To measure quality, you can evaluate live traffic w

**📅 Dec 9, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/human-review-in-agent-observability-new-functionality-for-when-a-judge-isn-t-enough/)

### 📄 Sentry Metrics and Xo for debugging performance issues in Godot

Sentry's Godot SDK 2.4.0 adds automatic performance metrics. Trace a frame spike to its root cause yourself, or with an AI agent using Sentry MCP and Xo.

**📅 Dec 9, 2026** • **📰 Sentry Blog**

[**🔗 Read more**](https://blog.sentry.io/godot-performance-metrics-xo/)

### 📄 Signed OpenTelemetry packages for Linux, now at packages.opentelemetry.io

In July, we announced the first OpenTelemetry system packages for Linux hosts: install one package, restart your Java, .NET, Node.js, or Python applications, and they are automatically instrumented. T

**📅 Dec 8, 2026** • **📰 OpenTelemetry Blog**

[**🔗 Read more**](https://opentelemetry.io/blog/2026/packages-opentelemetry-io/)

---

## 🔐 Security

### 📄 Who decides whether AI-generated code is safe to ship?

As agents write more of your code, the bottleneck moves from writing changes to trusting them in production. An AI security review by your coding tools might look like the answer: the agent checks its

**📅 Dec 14, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/ai-generated-code-safe-to-ship/)

### 📄 Automating Vulnerability Remediation with Cosmos | Harness

See how automating vulnerability remediation with Cosmos creates validated, reviewable pull requests while engineers stay in control. Learn how. | Blog

**📅 Dec 14, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/automating-vulnerability-remediation-cosmos)

### 📄 Ahead of the deadline: How Cloudflare is upgrading your domain's cryptography

Newly disclosed cryptographic weaknesses are driving an urgent migration to post-quantum cryptography, and browsers will start rejecting P-256 CA keys starting in March 2027. Here is how Cloudflare is

**📅 Dec 11, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/pq-your-domain/)

### 📄 AI Vulnerability Remediation: Fixing Lags Finding | Harness

AI made finding vulnerabilities cheap, but fixing them is still slow. See where AI vulnerability remediation stalls: triage, verification and rollout. | Blog

**📅 Dec 11, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/ai-vulnerability-remediation-bottleneck)

### 📄 Update on the May 2026 GitHub security incident

We have completed our review of this incident. In this post, we’re sharing the root cause, impact, and what we’re changing. The post Update on the May 2026 GitHub security incident appeared first on T

**📅 Dec 10, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)

### 📄 Blue Collar Security in the Quantum Age

After the year we’ve all had, post-quantum fear is a fairly fitting theme for December 2026. It’s a hot enough topic that people are turning up in our community forum to tell us they’re going to have 

**📅 Dec 10, 2026** • **📰 Fly.io Blog**

[**🔗 Read more**](https://fly.io/blog/post-quantum-blue-collar-security/)

### 📄 12 years of the GitHub Security Bug Bounty program

2026 was a year of change for our bug bounty program. From our highest bounty ever to a restructured program built around the researchers we work with most, here's a look back at what we accomplished 

**📅 Dec 9, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/security/2026-12-10-12-years-of-the-github-security-bug-bounty-program/)

### 📄 Canonical launches the Ubuntu Certified Security Scanner Program

Organizations running Ubuntu can now rely on the accuracy of security scanners that get certified through the program, as AI speeds up vulnerability discovery and patching. London, December 9, 2026 Ca

**📅 Dec 9, 2026** • **📰 Canonical Blog**

[**🔗 Read more**](https://canonical.com//blog/canonical-launches-the-ubuntu-certified-security-scanner-program)

### 📄 Snyk builds a 180-run security benchmark with Cursor

Snyk used Cursor to build VulnBench 2.0, a public security benchmark covering 108 attacker-reachable vulnerabilities across 20 applications. The team completed 180 runs across nine configurations.

**📅 Dec 9, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/180-run-security-benchmark-cursor/)

### 📄 December patches for Azure DevOps Server

We are releasing new patches for our self‑hosted product, Azure DevOps Server. For the best and most secure product experience, customers should run the latest supported release of Azure DevOps Server

**📅 Dec 9, 2026** • **📰 Azure DevOps Blog**

[**🔗 Read more**](https://devblogs.microsoft.com/devops/december-patches-for-azure-devops-server-4/)

### 📄 Accelerating Ubuntu’s post-quantum cryptography transition

Recent advisories from the US National Security Agency called for an immediate adoption of post-quantum cryptography (PQC) in national security systems. At the same time, independent cryptanalytic eva

**📅 Dec 8, 2026** • **📰 Canonical Blog**

[**🔗 Read more**](https://canonical.com//blog/ubuntu-post-quantum-cryptography)

---

## 💾 Databases

### 📄 PLEASE_READ_ME: The Opportunistic Ransomware Devastating MySQL Servers

Guardicore Labs uncovers a Ransomware detection campaign targeting MySQL servers. Attackers use Double Extortion and publish data to pressure victims.

**📅 Dec 15, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/please-read-me-opportunistic-ransomware-devastating-mysql-servers)

### 📄 How to test that a dozen MongoDB drivers, in a dozen languages, conform to a dozen specs

At MongoDB, we develop a dozen client libraries ("drivers") in a dozen programming languages. A few drivers are wrappers around shared cores written in C or Java, but mostly they're rewrites in their 

**📅 Dec 14, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/research/how-to-test-mongodb-drivers-conform-to-a-dozen-specs)

### 📄 Introducing AptMQL-Bench: A Text-to-MQL Benchmark

Large language models increasingly sit between people and their data, whether answering questions in a chat interface or acting as agents that query databases directly. Either way, the model must reli

**📅 Dec 14, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/research/introducing-aptmql-bench-text-to-mql-benchmark)

### 📄 Beyond Text Editing: Source Code Algebra for Coding Agents

At MongoDB, we've always understood the importance of supporting developers as they evolve their code and data. Now our researchers are rethinking one of the most basic assumptions in software develop

**📅 Dec 14, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/research/beyond-text-editing-source-code-algebra-for-coding-agents)

### 📄 Auditing AI-Assisted EV Lease Decisions with MongoDB

In the past few years, leasing has become the main way dealers sell electric vehicles. Cox Automotive data show the EV lease share rising from about 15% in 2022 to 67% by March 2025, well above the ro

**📅 Dec 14, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/blog/innovation/auditing-ai-assisted-ev-lease-decisions)

### 📄 YugabyteDB Voyager: Catch Schema Drift Before It Breaks Your Migration

The AI-powered assessment tool for schema modernization and live data migration, YugabyteDB Voyager, now has a command specifically built to resolve this problem: yb-voyager schema detect-drift. It tr

**📅 Dec 14, 2026** • **📰 Yugabyte Blog**

[**🔗 Read more**](https://www.yugabyte.com/blog/yugabytedb-voyager-catch-schema-drift-before-it-breaks-your-migration/)

### 📄 pgbreaker 0.1.0 released

pgbreaker 0.1.0, a lock-free C99 SQL circuit breaker and concurrency/QPS limiter for PostgreSQL 14-18, is now available under the PostgreSQL License. pgbreaker is a pure C99 + PGXS extension with zero

**📅 Dec 14, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pgbreaker-010-released-3488/)

### 📄 pg_rowbranch 0.1.2: git-style branches for table rows in PostgreSQL 18

pg_rowbranch 0.1.2, a PostgreSQL 18 extension that keeps git-style branches of table rows inside the database, is now available on PGXN. An enabled table keeps its name and its existing rows, and the 

**📅 Dec 14, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pg_rowbranch-012-git-style-branches-for-table-rows-in-postgresql-18-3487/)

### 📄 PGDay Boston 2027 Call for Papers is open

We're looking for talks on any PostgreSQL topic: real-world deployments, performance and tuning, operations, development, extensions, tooling, and what's new in PostgreSQL 19. First-time speakers are 

**📅 Dec 14, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pgday-boston-2027-call-for-papers-is-open-3484/)

### 📄 How to decide if your AI agent needs a memory service

If you ask a coding assistant to add long-term memory to your agent, there's a good chance it writes that memory to a file. We tried it with Claude Code on a demo support agent for a bank. Almost ever

**📅 Dec 11, 2026** • **📰 Redis Blog**

[**🔗 Read more**](https://redis.io/blog/how-to-decide-if-your-ai-agent-needs-a-memory-service/)

### 📄 Redis on Arm: Graviton5 serves 16–27% more agent context fetches per dollar

Every agent cycle starts by fetching the right context. On Redis 8.10.1, Arm-based AWS Graviton5 served 16–27% more of those context fetches per dollar than the best x86 instance we tested. When conte

**📅 Dec 11, 2026** • **📰 Redis Blog**

[**🔗 Read more**](https://redis.io/blog/redis-on-arm-graviton5-serves-16-27percent-more-agent-context-fetches-per-dollar/)

### 📄 Redis JSON is now supported by Spring Data Redis

Spring Data Redis now officially supports Redis JSON. Starting with Spring Data Redis 4.2, the RedisJsonTemplate gives you a dedicated, type-safe entry point for storing JSON documents in Redis and wo

**📅 Dec 11, 2026** • **📰 Redis Blog**

[**🔗 Read more**](https://redis.io/blog/redis-json-is-now-supported-by-spring-data-redis/)

---

## 🌐 Platforms

### 📄 The Oracle of Delphi Will Steal Your Credentials

Our deception technology is able to reroute attackers into honeypots, where they believe that they found their real target. The attacks brute forced passwords for RDP credentials to connect to the vic

**📅 Dec 15, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/the-oracle-of-delphi-steal-your-credentials)

### 📄 The Nansh0u Campaign – Hackers Arsenal Grows Stronger

In the beginning of April, three attacks detected in the Guardicore Global Sensor Network (GGSN) caught our attention. All three had source IP addresses originating in South-Africa and hosted by Volum

**📅 Dec 15, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/the-nansh0u-campaign-hackers-arsenal-grows-stronger)

### 📄 Attackers Use a Critical Vite Flaw to Steal Claude Code and Codex Logins

A newly discovered backdoor targeting exposed Vite development servers puts AI coding credentials first on its shopping list, highlighting how developer workstations are becoming gateways to enterpris

**📅 Dec 15, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/attackers-use-a-critical-vite-flaw-to-steal-claude-code-and-codex-logins)

### 📄 What Candidate Data Shows About Software Engineer Interviews at AI Companies

Software engineers who want to work on AI are walking into some of the hardest interview loops in tech. Our candidate data offers insight into where candidate interest is concentrated and what it take

**📅 Dec 14, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/what-candidate-data-shows-about-software-engineer-interviews-at-ai-companies)

### 📄 Amazon Cognito launches version 10 of the Identity SDK for JavaScript

Amazon Cognito now provides version 10 of the Amazon Cognito Identity SDK for JavaScript. With it, you can add sign-up, sign-in, and session management to browser, server, and edge applications with a

**📅 Dec 14, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/cognito-js-sdk-v10/)

### 📄 AWS announces general availability of Policy-Based Routing on AWS Transit Gateway

AWS Transit Gateway now supports Policy-Based Routing (PBR), giving network administrators granular control over how traffic is forwarded across their AWS network. With PBR, forwarding decisions can b

**📅 Dec 14, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-transit-gateway-policy-based-routing/)

### 📄 AWS Network Firewall now detects Agentic Offensive Frameworks

AWS Network Firewall active threat defense managed rule groups now include indicators of compromise (IoCs) for numerous Agentic Offensive Frameworks (AOFs), including ARTEX, Cairn, CyberStrike, CyberS

**📅 Dec 14, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks)

### 📄 Building for the next era: Updates to Cloudflare’s Privacy Policy and Subscription Agreements

AI-driven attacks now move in minutes. We’ve updated our agreements, including to clarify how we power real-time defenses while keeping our customer privacy commitments intact.

**📅 Dec 14, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/terms-and-privacy-policy-update/)

### 📄 Under the hood of Dataflow Streaming: Rebuilding shuffle delivery and state commits

Over the past year, we rebuilt two core pieces of the Dataflow streaming shuffle: how Streaming Engine backend workers deliver messages to each other over remote procedure calls (RPCs), and how they c

**📅 Dec 14, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/products/data-analytics/how-dataflow-streaming-engine-rebuilt-shuffle-and-state-commits/)

### 📄 How Pyl.Tech automated its project delivery governance with the Gemini agent

At a glance Pyl.Tech saw an estimated 6% of project margin protected in the first three weeks, by catching budget drift and scope creep early. The director of engineering saved about 8 hours a week on

**📅 Dec 14, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/products/ai-machine-learning/how-pyltech-automated-its-project-delivery-governance-with-the-gemini-agent/)

### 📄 Programmable Flow Protection is now generally available

Programmable Flow Protection is now GA for Magic Transit, letting you filter custom UDP traffic with C programs verified via pfp-verifier. Test logic locally, replay PCAPs, and roll out rules safely f

**📅 Dec 14, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/programmable-flow-protection-ga/)

### 📄 Why “fast wrong answers” break autonomous AI — and the right approach to fix it

When a human analyst opens a dashboard that’s running with a 30-second cache and spots a stale number, it can be a minor annoyance. But experience or intuition usually clocks the mismatch, and they ju

**📅 Dec 14, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/products/media-entertainment/why-fast-wrong-answers-break-autonomous-ai-and-the-right-approach-to-fix-it/)

---

## 📰 Misc

### 📄 Visual Studio Code 1.151 (Insiders)

Learn what's new in Visual Studio Code 1.151 (Insiders) Read the full article

**📅 Dec 15, 2026** • **📰 VS Code Blog**

[**🔗 Read more**](https://code.visualstudio.com/updates/v1_151)

### 📄 OpenCode wants to stop AI coding agents from rewriting the same code over and over

An AI coding agent working through a stubborn bug can end up writing the same JavaScript helper several times during The post OpenCode wants to stop AI coding agents from rewriting the same code over 

**📅 Dec 14, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/opencode-persistent-javascript-repl/)

### 📄 Muse Ember 1.1 vs. Claude Haiku 5.5: More accurate at a fifth of the cost

Meta’s Muse Ember 1.1 isn’t smarter than Claude Haiku 5.5, but it’s more patient. Since Meta doesn’t charge extra for The post Muse Ember 1.1 vs. Claude Haiku 5.5: More accurate at a fifth of the cost

**📅 Dec 14, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/muse-ember-claude-haiku/)

### 📄 Why Won’t This HoverBot Follow the Player? Let Rider Set up an AI Agent to Find out

A Unity bug can live in a script, a prefab, or a scene override. To investigate it, an AI agent may need to inspect the scene in the running Unity Editor instance, understand the project’s code, and c

**📅 Dec 14, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/dotnet/2026/12/14/why-won-t-this-hoverbot-follow-the-player-let-rider-set-up-an-ai-agent-to-find-out/)

### 📄 DeepSeek’s cheapest AI model just beat GPT-6.2 Sol and Claude Opus 5.5 on a coding benchmark

Developers running coding agents through DeepSeek’s API are getting a substantial performance upgrade today without having to change a line The post DeepSeek’s cheapest AI model just beat GPT-6.2 Sol 

**📅 Dec 14, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/deepseek-flash-parallel-calls/)

### 📄 Kotlin Toolchain 0.15: Kotlin 2.5 and KAR Format Support

Kotlin Toolchain 0.15 is a small but important update, allowing you to consume dependencies in the KAR format. Install Kotlin Toolchain Or try this prompt in your favorite agent: Create a new Kotlin M

**📅 Dec 14, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/kotlin/2026/12/kotlin-toolchain-0-15-kotlin-2-5-and-kar-format-support/)

### 📄 “Mainstream harnesses have grown heavy”: Microsoft open-sourced a Bash-only agent that outscores Claude Code and Codex

Who should decide how an AI agent tackles a task: the people who built the harness, or the model itself? The post “Mainstream harnesses have grown heavy”: Microsoft open-sourced a Bash-only agent that

**📅 Dec 14, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/microsoft-freehand-agent-harness/)

### 📄 Ten Great DevOps Job Opportunities

DevOps.com is now providing a weekly DevOps jobs report through which opportunities for DevOps professionals will be highlighted as part of an effort to better serve our audience. Our goal in these ch

**📅 Dec 14, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/ten-great-devops-job-opportunities-36)

### 📄 The State of PHP 2026: Key Insights

Between June and October 2026, around 6,500 respondents took part in the State of PHP survey by The PHP Foundation and JetBrains, telling us how they work with PHP. We’ve analyzed the responses and pu

**📅 Dec 14, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/phpstorm/2026/12/the-state-of-php-2026-key-insights/)

### 📄 Compose Multiplatform Turns 5: Stories From the Team and the Community

Compose Multiplatform turns five this year! One of the earliest signs that developers wanted to bring Compose Multiplatform to iOS came before the team had even announced it was working on a prototype

**📅 Dec 14, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/kotlin/2026/12/compose-multiplatform-turns-5-stories-from-the-team-and-the-community/)

### 📄 Innovating at the speed of relevance: REPMUS 2026

(https://www.act.nato.int/article/tfx-arctic-repmus/)In September 2026, on the coast of Portugal, Red Hat, IBM, and more than 5,000 people from multiple NATO entities, defense companies, and education

**📅 Dec 14, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/innovating-speed-relevance)

### 📄 Automated red teaming for LLMs

In the previous part of this blog post series, we introduced the automated red teaming (ART) pipeline to highlight specific vulnerabilities of large language models (LLMs) and showed even a relatively

**📅 Dec 14, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/automated-red-teaming-llms)
