---
title: "DevOps Weekly Digest - Week 50, 2026"
date: "2026-12-07"
summary: "⚡ Curated updates from Kubernetes, cloud native tooling, CI/CD, IaC, observability, and security - handpicked for DevOps professionals!"
---

> 📌 **Handpicked by DevOps Daily** - Your weekly dose of curated DevOps news and updates!

---

## ⚓ Kubernetes

### 📄 OpenTelemetry-powered distributed tracing and Kubernetes events in OpenChoreo

Getting code from a developer’s editor into production means building it, testing it, deploying it, and then understanding how it behaves once it’s running. Internal Developer Platforms (IDPs) promise

**📅 Dec 4, 2026** • **📰 OpenTelemetry Blog**

[**🔗 Read more**](https://opentelemetry.io/blog/2026/openchoreo-tracing-and-k8s-events/)

### 📄 CRI-O ended support for container-level restore

TL;DR Background: Checkpoint and restore in CRI-O CRI-O is a container runtime that Kubernetes uses to run containers on each node. Normally, starting a container launches its application from the beg

**📅 Dec 4, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/04/cri-o-ended-support-for-container-level-restore/)

### 📄 Rebuilding a 2,500-VM test lab on KubeVirt: Keeping IPMI provisioning with KubeVirtBMC

One of KubeVirtBMC’s adopters rebuilt its 2,500-VM test lab on CNCF projects: Kubernetes as the platform, KubeVirt to run the VMs, and Metal3 to provision and manage them over IPMI, with cert-manager 

**📅 Dec 3, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/03/rebuilding-2500-vm-test-lab-on-kubevirt/)

### 📄 Beyond CPU Utilization: Using PSI to Diagnose Kubernetes Resource Contention

I work on latency-sensitive AI inference services, where understanding why requests slow down matters. CPU utilization is one of the first things I check when investigating performance issues. But it 

**📅 Dec 1, 2026** • **📰 Kubernetes Blog**

[**🔗 Read more**](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)

---

## ☁️ Cloud Native

### 📄 How to use Docker Sandboxes with Zed and Claude Code

Run Claude Code in Zed inside Docker Sandboxes. Connect the sandbox over ACP so the agent builds and runs containers in a microVM, away from your host Docker.

**📅 Dec 7, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/docker-sandboxes-claude-code-in-zed/)

### 📄 Choosing a vendor-neutral AI coding harness

AI coding agents are quickly becoming part of the maintainer toolchain. For many developers, the question is no longer whether to use an agent, but which coding harness to choose. A coding harness con

**📅 Dec 7, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/07/choosing-a-vendor-neutral-ai-coding-harness/)

### 📄 Docker and the move to post-quantum cryptography

On December 2, the NSA advised organizations to speed up their move to post-quantum cryptography. A joint statement from ONCD, NSA and CISA said recent advances do not present an immediate and widespr

**📅 Dec 4, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/docker-and-the-move-to-post-quantum-cryptography/)

### 📄 NSA Advises Inventorying Your Cryptography First: Here's How to Start Today

Find quantum-vulnerable algorithms in your code and map the cryptography inherited through libraries, runtimes, and container images. The Snyk Labs toolkit helps teams assess exposure and plan fixes.

**📅 Dec 4, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/nsa-post-quantum-cryptography-inventory-cbom/)

### 📄 Announcing Docker VMM GA

Docker VMM is now generally available in Docker Desktop 4.101 for macOS, Windows (x86), and Linux, with faster file access and memory returned after jobs.

**📅 Dec 1, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/announcing-docker-vmm-ga/)

---

## 🔄 CI/CD

### 📄 Automating CI/CD and AgentOps for BigQuery data agents

With Conversational Analytics in BigQuery generally available (GA), domain experts and analysts can build and publish no-code data agents in minutes. Putting those agents into production across an ent

**📅 Dec 7, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/products/data-analytics/how-to-build-cicd-pipelines-for-bigquery-data-agents/)

### 📄 Copilot Fusion: #1 among coding agents, at one-third the cost

Copilot Fusion chooses the models, workflow, and reasoning effort for every turn of an agentic coding task. Here's how we built it, and how it ranked first on the Artificial Analysis Coding Agent Inde

**📅 Dec 7, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)

### 📄 Post-Quantum Readiness: What Enterprises Should Do Now

A practical guide to post-quantum cryptography for enterprises: current standards, real limits, and how to migrate TLS, identity, signing, and data. | Blog

**📅 Dec 7, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/post-quantum-readiness)

### 📄 Gitea Wrapped: your year on Gitea, as a story you can share

It's December, time to look back. **Gitea Wrapped**, inspired by Spotify Wrapped, turns your year on Gitea into a short story: how much you contributed, when you work, which repositories took most of 

**📅 Dec 6, 2026** • **📰 Gitea Blog**

[**🔗 Read more**](https://blog.gitea.com/release-of-gitea-wrapped/)

### 📄 If AI writes the code, where do juniors learn?



**📅 Dec 4, 2026** • **📰 LaunchDarkly Blog**

[**🔗 Read more**](https://launchdarkly.com/blog/if-ai-writes-the-code-where-do-juniors-learn/)

### 📄 GitLab named a Leader in the 2026 Gartner Magic Quadrant for Application Security Testing

For the first time, Gartner has named GitLab a Leader in the 2026 Gartner® Magic Quadrant™ for Application Security Testing. GitLab was evaluated for Ability to Execute and Completeness of Vision. Dow

**📅 Dec 4, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/gitlab-gartner-mq-ast-2026/)

### 📄 How to deploy AI Gateway for Duo Agent Platform with Amazon Bedrock

Organizations choose to self-host GitLab Duo capabilities to give teams an AI adoption path without needing to send model requests or inference to infrastructure they do not control. Running models th

**📅 Dec 4, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/deploy-ai-gateway-duo-agent-platform/)

### 📄 How to give your agent negative feedback

Set up a reasoning loop that makes AI agents catch their own mistakes.

**📅 Dec 3, 2026** • **📰 LaunchDarkly Blog**

[**🔗 Read more**](https://launchdarkly.com/blog/how-to-give-your-agent-negative-feedback/)

### 📄 GitLab named a Leader in The Forrester Wave: DevOps Platforms, Q4 2026

GitLab has been named a Leader in The Forrester Wave™: DevOps Platforms, Q4 2026, receiving the highest possible scores in the criteria we believe critical to scaling AI-assisted software delivery, in

**📅 Dec 3, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/gitlab-forrester-devops-wave-2026/)

### 📄 Feature flag debt at agent speed: Why manual cleanup won't scale

How to make flag cleanup a repeatable process that keeps pace with your releases.

**📅 Dec 2, 2026** • **📰 LaunchDarkly Blog**

[**🔗 Read more**](https://launchdarkly.com/blog/feature-flag-debt-at-agent-speed/)

### 📄 Reining in free-range agents with Jev

How one LaunchDarkly engineer scores a deep agent's tool calls with Jev and acts on the results.

**📅 Dec 1, 2026** • **📰 LaunchDarkly Blog**

[**🔗 Read more**](https://launchdarkly.com/blog/reining-in-free-range-agents-with-jev/)

---

## 🏗️ IaC

### 📄 New Pulumi infrastructure posture report

Pulumi IaC lets you define your cloud resources in code, and Pulumi Policies checks those resources against policy as code, so you can see where your security and compliance stand. Today we’re adding 

**📅 Dec 4, 2026** • **📰 Pulumi Blog**

[**🔗 Read more**](https://www.pulumi.com/blog/infrastructure-posture-report/)

### 📄 Friday Five — December 4, 2026 | Red Hat

Industry Research Firm Names Red Hat a Leader in Infrastructure AutomationRed Hat has been named a Leader in The Forrester Wave™: Infrastructure Automation Platforms, Q4 2026 for Ansible Automation Pl

**📅 Dec 4, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/friday-five-december-4-2026-red-hat)

---

## 📊 Observability

### 📄 AWS Quick introduces usage datasets for organization-wide observability

AWS Quick now provides usage datasets that help administrators monitor adoption and resource consumption across their organization. With usage datasets, administrators can understand who uses Quick, h

**📅 Dec 7, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-introduces-usage-datasets-organization-wide-observability/)

### 📄 Why engineering fundamentals matter more than ever

Why Engineering Fundamentals Matter More Than Ever:Our Principles for Software Engineering in the AI Era

**📅 Dec 7, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/ai/why-engineering-fundamentals-matter-more-than-ever)

### 📄 New Relic observability for SAP cloud edition is generally available

New Relic observability for SAP cloud edition Is generally available

**📅 Dec 7, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/observability/new-relic-observability-for-sap-cloud-edition-is-generally-available)

### 📄 Worse than crashed? Frozen. Catching unresponsive games, with a stack trace

Frozen games don't crash, so crash reporters miss them. Sentry now catches app hangs in Unity, Unreal, and custom engines, with main thread stack traces.

**📅 Dec 7, 2026** • **📰 Sentry Blog**

[**🔗 Read more**](https://blog.sentry.io/app-hang-detection-games/)

### 📄 Save the date: GrafanaCON 2027 is coming to New York City in April!

New York is the city that never sleeps, which makes it a fitting home for a community that's always on call. GrafanaCON 2027 is coming to New York City, April 27-29, 2027. Join us at Convene Brookfiel

**📅 Dec 3, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/save-the-date-grafanacon-2027-is-coming-to-new-york-city-in-april-/)

### 📄 Prettier API, better PII controls: Python SDK 3.0 is available

Python SDK 3.0 replaces transactions with a span-only tracing API, streams spans by default, and swaps send_default_pii for per-category data controls.

**📅 Dec 3, 2026** • **📰 Sentry Blog**

[**🔗 Read more**](https://blog.sentry.io/python-sdk-3/)

### 📄 agento11y: open source safety and observability for local coding agents, by Grafana Labs

If there was an incident at your company where an agent leaked credentials or took down production, could you immediately confirm the agent wasn’t yours? Could you verify which projects your agent tou

**📅 Dec 2, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/agento11y-open-source-safety-and-observability-for-local-coding-agents-by-grafana-labs/)

### 📄 Lessons from production: Scaling OpenTelemetry and measuring eBPF overhead

Why the data had to get better In December 2025 we shared how we built an observability platform with OpenTelemetry (OTel) and a central LGTM backend (Loki, Grafana, Tempo, Mimir). In our second post,

**📅 Dec 2, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/)

### 📄 How we cut Claude Code costs by 71% with OpenTelemetry and New Relic

Learn how we used OpenTelemetry and New Relic to monitor Claude Code across our engineering org and cut cost per million tokens by 71% as usage grew.

**📅 Dec 1, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/observability/how-we-cut-claude-code-costs-by-71-with-opentelemetry-and-newrelic)

### 📄 re:Invent—Announcing the next frontier of New Relic + AWS AI and SAP innovations

Discover New Relic’s latest AWS integrations: Preflight for Kiro IDE, Autopilot for AWS DevOps Agent, and Observability for SAP Solutions—Cloud Edition.

**📅 Dec 1, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/news/reinvent-announcing-the-next-frontier-of-new-relic-aws-ai-and-sap-innovations)

### 📄 Digging better tunnels: keeping Sentry events from getting lost to ad blockers

Ad blockers drop Sentry requests. Here's how we rebuilt the JavaScript SDK tunnel with a DSN-derived path and runtime-level interception.

**📅 Dec 1, 2026** • **📰 Sentry Blog**

[**🔗 Read more**](https://blog.sentry.io/sentry-tunnel-ad-blockers/)

---

## 🔐 Security

### 📄 Secret Validation Can Leak the Secret It's Checking

Active secret validation can send live credentials to the wrong provider when key formats overlap. Learn why Snyk Secrets avoids this risk and how it prioritizes findings without transmitting keys.

**📅 Dec 7, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/secret-validation-credential-leak/)

### 📄 DigitalOcean Secrets Manager is now generally available: Manage credentials for your agents and applications in one place

An agent may need to call a tool thousands of times. Does it ever need to see the secret? If that secret lives in the agent’s environment, a compromised dependency, a prompt injection hidden in an ema

**📅 Dec 4, 2026** • **📰 DigitalOcean Blog**

[**🔗 Read more**](https://www.digitalocean.com/blog/secrets-manager-now-generally-available)

### 📄 How to recognize a prompt injection attack

Traditional security tools rarely catch prompt injections. This blog explains the process and techniques to recognize a prompt injection attack. | Blog

**📅 Dec 4, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/how-to-recognize-a-prompt-injection-attack)

### 📄 Evaluating JEV decision model as a security control

This blog shows the evaluation of the decision model JEV in across different security use cases | Blog

**📅 Dec 4, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/evaluating-jev-as-a-security-control)

### 📄 How Red Hat Lightspeed helps you achieve modern management readiness

Introducing AI into enterprise IT doesn’t automatically simplify operations. Linux estates keep growing. Packages and support windows keep moving. Vulnerability volume is rising. Meanwhile, teams are 

**📅 Dec 4, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/how-red-hat-lightspeed-helps-you-achieve-modern-management-readiness)

### 📄 How DigitalOcean is Preparing for Post-Quantum Cryptography

How long does the data you encrypt today need to remain private? For many businesses, the answer is years or even decades. That makes the future of cryptography a security concern today. As quantum co

**📅 Dec 3, 2026** • **📰 DigitalOcean Blog**

[**🔗 Read more**](https://www.digitalocean.com/blog/post-quantum-cryptography-at-digitalocean)

### 📄 333% 3-year ROI, payback in under 6 months: Forrester Total Economic Impact™ of Red Hat OpenShift

Applications don’t live in a single place anymore. They run on-premise and in the cloud, in virtual machines (VMs) and in containers, and each environment comes with its own set of tools and security 

**📅 Dec 3, 2026** • **📰 OpenShift Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/333-3-year-roi-payback-under-6-months-forrester-total-economic-impact-red-hat-openshift)

### 📄 Snap your robot’s ROS 2 Lyrical apps on core26

ROS 2 Lyrical Luth, Ubuntu 26.04 LTS and Ubuntu Core 26 establish a new foundation for long-term robotics deployments. Learn how to package Lyrical applications on core26, choose between bundled and c

**📅 Dec 2, 2026** • **📰 Ubuntu Blog**

[**🔗 Read more**](https://ubuntu.com//blog/snap-your-robots-ros-2-lyrical-apps-on-core26)

### 📄 How do you build securely when AI is writing more of the code?

AI writes more code, faster, but security still needs your judgment. See how GitHub combines static and AI-powered security analysis, right where you work. The post How do you build securely when AI i

**📅 Dec 2, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/)

### 📄 Varlock is joining Cloudflare

Varlock is joining Cloudflare to bring structured schema validation and security guardrails to environment variables. Together, we are building open standards to protect secrets across local developme

**📅 Dec 2, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/varlock-joins-cloudflare/)

### 📄 Django4shell (CVE 2026 124827) Why GeoDjango Apps Patched In August Still Need An Update

Django4shell lets authenticated users exploit GeoDjango RasterField forms to write files and potentially execute code. GeoDjango apps patched for earlier raster flaws still need the December update.

**📅 Dec 2, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/django4shell-cve-2026-124827-geodjango-rasterfield/)

### 📄 CISA Just Warned About Agentic Offensive Frameworks: Here's What It Takes To Run One Safely

CISA warns that attackers are using agentic offensive frameworks to move faster. Learn what it takes to run AI pentests safely, from enforcing scope to validating findings.

**📅 Dec 2, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/agentic-offensive-frameworks-ai-pentester-safety/)

---

## 💾 Databases

### 📄 More room for your data and simpler application workflows in Redis 8.12

Redis 8.12 lets you fit larger audiences, leaderboards, and vector indexes into the memory you already have. Redis 8.12 delivers the following improvements: Compressed bitmaps delivered 5.4× the BITCO

**📅 Dec 8, 2026** • **📰 Redis Blog**

[**🔗 Read more**](https://redis.io/blog/more-room-for-your-data-and-simpler-application-workflows-in-redis-812/)

### 📄 PLEASE_READ_ME: The Opportunistic Ransomware Devastating MySQL Servers

Guardicore Labs uncovers a Ransomware detection campaign targeting MySQL servers. Attackers use Double Extortion and publish data to pressure victims.

**📅 Dec 7, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/please-read-me-opportunistic-ransomware-devastating-mysql-servers)

### 📄 Stop Grepping SQL logs – Ask the Hibernate Debugger Instead

When an endpoint runs too many queries or returns unexpected data, SQL logs are often the first place you look. But this approach requires matching each statement to its parameter values, transaction,

**📅 Dec 7, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/idea/2026/12/stop-grepping-sql-logs-ask-the-hibernate-debugger-instead/)

### 📄 4 Reliability Patterns for Production AI Applications

Reliability is a core requirement of production-grade applications. In modern AI applications, this means planning for failures you don’t control: a provider rate-limits you at peak traffic, an endpoi

**📅 Dec 7, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/blog/technical/4-reliability-patterns-production-ai-applications)

### 📄 Pgpool-II 4.8 beta1 released

Pgpool Global Development Group is pleased to announce the availability of Pgpool-II 4.8 beta1. This is not intended to be used in production but it is close to the release version. So users are encou

**📅 Dec 7, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pgpool-ii-48-beta1-released-3462/)

### 📄 HypoPG 1.4.6 is out!

Tainan, Taiwan - Sun 6 Dec 2026 HypoPG 1.4.6 I'm pleased to announce the release of the version 1.4.6 of HypoPG, an extension adding support for Hypothetical Indexes, compatible with PostgreSQL 9.2 an

**📅 Dec 7, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/hypopg-146-is-out-3472/)

### 📄 pg_dbms_job v2.1 released

Jonkoping, Sweden - December 04, 2026 PostgreSQL DBMS_JOB compatibility extension pg_dbms_job is a new PostgreSQL extension to create, manage and use Oracle-style DBMS_JOB scheduled job. The use and b

**📅 Dec 5, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pg_dbms_job-v21-released-3466/)

### 📄 HOW 2027 Call for Proposals Is Open

HOW 2027 is accepting proposals for its PostgreSQL and IvorySQL conference through February 18, 2027. HOW 2027 is also listed in the PostgreSQL Events calendar. HOW is a community-driven technical con

**📅 Dec 5, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/how-2027-call-for-proposals-is-open-3465/)

### 📄 Connecting MongoDB Atlas Managed MCP to AWS Quick: A Step-by-Step Guide

Operational questions often start in the same place: an order changed status, an event arrived, or a customer record was updated in MongoDB Atlas. Bringing MongoDB Atlas Managed MCP Server into AWS Qu

**📅 Dec 2, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/blog/technical/connecting-atlas-managed-mcp-aws-quick-step-by-step-guide)

### 📄 How Unblocked Runs Search, Reranking, and Agent Queries on MongoDB

This guest blog post is from Brandon Waselnuk, Developer Advocate, Unblocked. Unblocked is a context layer for agentic software development. It connects to a team's code, pull requests, issue trackers

**📅 Dec 2, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/blog/innovation/how-unblocked-runs-search-reranking-agent-queries-on-mongodb)

### 📄 What to Do When Your AI Agents Have Amnesia, and Your Data Layer is a Group Chat

Your models are not the problem; your data layer is. This blog explains the layer that fixes your agent memory problem: YugabyteDB’s context engine for agentic AI applications, Meko, and its core tene

**📅 Dec 2, 2026** • **📰 Yugabyte Blog**

[**🔗 Read more**](https://www.yugabyte.com/blog/what-to-do-when-your-ai-agents-have-amnesia/)

### 📄 Redis vs Mem0 for production-grade agent memory

Agent memory is a critical AI primitive that you’ll quickly encounter if you’re building agentic systems. This article will help you compare two AI agent memory platforms: Redis Agent Memory, and Mem0

**📅 Dec 2, 2026** • **📰 Redis Blog**

[**🔗 Read more**](https://redis.io/blog/redis-vs-mem0-for-production-grade-agent-memory/)

---

## 🌐 Platforms

### 📄 The Oracle of Delphi Will Steal Your Credentials

Our deception technology is able to reroute attackers into honeypots, where they believe that they found their real target. The attacks brute forced passwords for RDP credentials to connect to the vic

**📅 Dec 7, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/the-oracle-of-delphi-steal-your-credentials)

### 📄 The Nansh0u Campaign – Hackers Arsenal Grows Stronger

In the beginning of April, three attacks detected in the Guardicore Global Sensor Network (GGSN) caught our attention. All three had source IP addresses originating in South-Africa and hosted by Volum

**📅 Dec 7, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/the-nansh0u-campaign-hackers-arsenal-grows-stronger)

### 📄 AWS Direct Connect announces new location near Columbus, Ohio

Today, AWS announced a new AWS Direct Connect location at the Edged data center near Columbus, Ohio. This is the second Direct Connect location in Ohio. From this location, you can establish private, 

**📅 Dec 7, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-direct-connect-edged-columbus/)

### 📄 AWS HealthOmics now supports up to 60K run parameters

AWS HealthOmics now supports specifying run parameters by reference using a JSON file stored in Amazon S3, enabling you to start runs with up to 60,000 Amazon S3 URIs and 100 MiB in total. This lets y

**📅 Dec 7, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-run-parameters-by-reference/)

### 📄 AWS HealthOmics now supports runtime Nextflow configuration

AWS HealthOmics now supports Nextflow configuration for private workflows at run time, enabling you to customize settings such as task retry strategies, resource allocations, and process directives at

**📅 Dec 7, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-healthomics-runtime-nextflow-configuration/)

### 📄 Seven Years Running: Akamai Named a 2026 Gartner Peer Insights™ Customers’ Choice for Cloud WAAP



**📅 Dec 7, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/2026/dec/akamai-named-2026-gartner-customers-choice-cloud-waap)

### 📄 Ubuntu for robotics demo part 1: installing and running a robot with ROS &#038; snaps

Ubuntu has long been the base operating system for robotics. It is the primary target platform for ROS, a widely used robotics framework with more than 1.3 million unique users, that synchronizes its 

**📅 Dec 7, 2026** • **📰 Ubuntu Blog**

[**🔗 Read more**](https://ubuntu.com//blog/ubuntu-for-robotics-demo-part-1-installing-and-running-a-robot-with-ros-snaps)

### 📄 Point Tools vs. a Unified DevSecOps Platform: Webinar Recap

Why point tools stall AI agents and how a unified DevSecOps platform closes SDLC context gaps. Get survey data and a practical path to an Autonomous SDLC. | Blog

**📅 Dec 7, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/autonomous-sdlc-unified-devsecops-platform-webinar)

### 📄 Why a single-node cluster is not an ideal hub

For telco and edge platform architects designing fleet management clusters, using single-node OpenShift as a hub to save hardware costs is a risky trade-off. A hub cluster exists to install, upgrade, 

**📅 Dec 7, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/why-single-node-cluster-not-ideal-hub)

### 📄 The migration pattern that turns rollback into a config change, not a fire drill

Every data platform migration has the same hidden variable: the cost of a bad rollback. That one number — how The post The migration pattern that turns rollback into a config change, not a fire drill 

**📅 Dec 6, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/compute-pointer-migration-rollback/)

### 📄 What’s new with Google Cloud

Want to know the latest from Google Cloud? Find it here in one handy location. Check back regularly for our newest updates, announcements, resources, events, learning opportunities, and more. Tip: Not

**📅 Dec 4, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/topics/inside-google-cloud/whats-new-google-cloud/)

### 📄 Add a knowledge and context layer to Gemini with the Neo4j Agent

With Gemini, you can bring third-party agents from leading enterprise applications into one place and use them together to answer complex questions. But those agents don't know how the entities in one

**📅 Dec 4, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/products/ai-machine-learning/add-knowledge-graphs-to-your-context-layer-in-gemini-with-the-neo4j-agent/)

---

## 📰 Misc

### 📄 Visual Studio Code 1.150 (Insiders)

Learn what is new in Visual Studio Code 1.150 (Insiders) Read the full article

**📅 Dec 9, 2026** • **📰 VS Code Blog**

[**🔗 Read more**](https://code.visualstudio.com/updates/v1_150)

### 📄 Devin is no longer just a coding agent — now it hacks software, too

Cognition on Monday launched Devin Red Teaming, a managed penetration testing service that uses swarms of autonomous coding agents to The post Devin is no longer just a coding agent — now it hacks sof

**📅 Dec 7, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/cognition-devin-red-teaming/)

### 📄 Your AI search pilot worked. Elastic asks what it will cost to keep it running.

For an enterprise moving AI search from pilot to production, retrieval quality is only part of the decision. While a The post Your AI search pilot worked. Elastic asks what it will cost to keep it run

**📅 Dec 7, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/ai-search-production-costs/)

### 📄 Anthropic’s CEO admits he never read leaked AI bill — and backs AI speed limits

Anthropic CEO Dario Amodei is taking responsibility for mistakes in his company’s leaked federal AI legislative proposal, conceding in a The post Anthropic’s CEO admits he never read leaked AI bill — 

**📅 Dec 7, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/amodei-frontier-ai-legislation/)

### 📄 Rider 2026.3.1 Is Here: Unity for AI Agents, Chrome DevTools for Agents, and Support for Unit Tests in Native Mode for WSL

Rider 2026.3.1 is out! This update adds one-click Unity setup for AI agents, bundles Chrome DevTools Connect, and lets you run unit tests in lightweight Native mode for WSL. If you missed what came wi

**📅 Dec 7, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/dotnet/2026/12/07/rider-263-1/)

### 📄 Test Automation Frameworks in 2026: What The Survey Data Shows

Playwright use more than doubled in a year. In the JetBrains Developer Ecosystem Survey 2026, 39.1% of respondents who work on testing use Playwright, up from 18.9% in 2025. That makes it the most-use

**📅 Dec 7, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/teamcity/2026/12/test-automation-frameworks/)

### 📄 You Can Now Update the MPS Projectional Agent Toolkit Between Official MPS Releases

For those using the MPS Projectional Agent Toolkit (PAT), you can now update the plugin to the latest version on JetBrains Marketplace, even between official MPS 2026.1.x and 2026.2.x bug-fix releases

**📅 Dec 7, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/mps/2026/12/mps-projectional-agent-plugin-marketplace/)

### 📄 Canonical releases Zephyr 26.10

Today Canonical announced Zephyr 26.10 – the first interim release of Canonical’s distribution of Zephyr, based on upstream Zephyr 4.5. Zephyr 26.10 combines the latest upstream features with an easy-

**📅 Dec 4, 2026** • **📰 Canonical Blog**

[**🔗 Read more**](https://canonical.com//blog/canonical-releases-zephyr-26-10)

### 📄 Visual Studio Code 1.149

Learn what's new in Visual Studio Code 1.149 Read the full article

**📅 Dec 2, 2026** • **📰 VS Code Blog**

[**🔗 Read more**](https://code.visualstudio.com/updates/v1_149)

### 📄 Install Ubuntu on NVIDIA RTX Spark

Canonical has released an Ubuntu concept image for developers to run Linux on NVIDIA RTX Spark – NVIDIA’s new Superchip designed for laptops and compact desktops. Last year, NVIDIA DGX Spark brought l

**📅 Dec 1, 2026** • **📰 Ubuntu Blog**

[**🔗 Read more**](https://ubuntu.com//blog/ubuntu-on-nvidia-rtx-spark)

### 📄 Technical report on the unified GitHub Copilot inline suggestions model

Explore the full technical report on training, evaluation, and editor design behind GitHub Copilot's new unified inline code editing model. Read the full article

**📅 Dec 1, 2026** • **📰 VS Code Blog**

[**🔗 Read more**](https://code.visualstudio.com/blogs/2026/12/01/technical-report-building-unified-inline-code-editing-model)
