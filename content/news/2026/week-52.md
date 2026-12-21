---
title: "DevOps Weekly Digest - Week 52, 2026"
date: "2026-12-21"
summary: "⚡ Curated updates from Kubernetes, cloud native tooling, CI/CD, IaC, observability, and security - handpicked for DevOps professionals!"
---

> 📌 **Handpicked by DevOps Daily** - Your weekly dose of curated DevOps news and updates!

---

## ⚓ Kubernetes

### 📄 Beyond one Pod per Agent: Inside Agent Substrate on Kubernetes

Platform teams know how to run stateless microservices and long-lived stateful databases on Kubernetes. Autonomous AI agents behave like neither. An AI agent, whether a coding assistant, a research wo

**📅 Dec 21, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/21/beyond-one-pod-per-agent-inside-agent-substrate-on-kubernetes/)

### 📄 Fluid-Sinapis: Intelligent cloud native cache management

Fluid is a cloud-native, distributed elastic cache acceleration framework. It caches data from remote storage into the local Kubernetes cluster and provides unified orchestration and management of cac

**📅 Dec 21, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/21/fluid-sinapis-intelligent-cloud-native-cache-management/)

### 📄 Kubernetes v1.38: A Better Way to Configure File Owner of Volume Files

With the recent release Kubernetes v1.38, file user ownership (UID) fields for configMap, secret, downwardAPI and projected volumes were promoted to beta. This feature is enabled by default via the At

**📅 Dec 18, 2026** • **📰 Kubernetes Blog**

[**🔗 Read more**](https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/)

### 📄 Kubernetes v1.38: Workload-Aware Scheduling Core Is Now Beta

AI/ML training, batch processing and other distributed workloads need the scheduler to treat a group of Pods as one unit: place all of it or none of it, keep it close together on the network, and pree

**📅 Dec 17, 2026** • **📰 Kubernetes Blog**

[**🔗 Read more**](https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/)

### 📄 Inside k0s Autopilot: How a Cluster Upgrades Itself

You apply a Plan object naming a k0s version and the nodes it should cover, and some minutes later those nodes are running it. No SSH loop, no external orchestrator, no node silently left half-upgrade

**📅 Dec 17, 2026** • **📰 k0s Blog**

[**🔗 Read more**](https://blog.k0sproject.io/posts/inside-k0s-autopilot/)

### 📄 Kubernetes 1.38, with Sreeram Venkitesh

Sreeram Venkitesh is a Senior Software Engineer on the managed Kubernetes team at DigitalOcean, a longtime Kubernetes contributor who has served on the Kubernetes Release Team since v1.29, and the Rel

**📅 Dec 16, 2026** • **📰 Kubernetes Podcast**

[**🔗 Read more**](https://e780d51f-f115-44a6-8252-aed9216bb521.libsyn.com/kubernetes-138-with-sreeram-venkitesh)

### 📄 Kubernetes v1.38: The Lotus of the Heart

Editors: Aaron Braundmeier, Arsh Sharma, Kirti Goyal, Omar Nasser, Sayan Chowdhury, Urvashi Choubey Similar to previous releases, the release of Kubernetes v1.38 introduces new Stable, Beta, and Alpha

**📅 Dec 16, 2026** • **📰 Kubernetes Blog**

[**🔗 Read more**](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)

### 📄 Joint Statement on sorona.xyz and Vulnerability Disclosures

What Happened On December 10, we learned that a website called sorona.xyz was presenting itself as a channel for the disclosure of Kubernetes and etcd vulnerabilities and providing a bug bounty for th

**📅 Dec 15, 2026** • **📰 Kubernetes Blog**

[**🔗 Read more**](https://kubernetes.io/blog/2026/12/15/sorona-statement/)

### 📄 Patroni 4.1.6 and 4.0.12 released

Two new Patroni releases are available: 4.1.6 and 4.0.12. Both deliver maintenance updates for PostgreSQL high-availability clusters. Patroni 4.1.6 adds support for PostgreSQL 19, including management

**📅 Dec 15, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/patroni-416-and-4012-released-3492/)

---

## ☁️ Cloud Native

### 📄 What we shipped on Docker Hub in 2026

Docker Hub is the world's largest container registry, serving more than 20 billion pulls a month. It is the default upstream source for teams building with containers, including those running producti

**📅 Dec 18, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/what-we-shipped-on-docker-hub-in-2026/)

### 📄 Istio PQC Update

Discussion regarding the recent NSA advisory on post-quantum cryptography and its implications for Istio. The Istio Product Security Working Group (PSWG), Steering Committee and Technical Oversight Co

**📅 Dec 18, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/18/istio-pqc-update/)

### 📄 How to Use Docker Sandboxes with Cline

Run Cline in a sandbox with auto-approve on. Docker Sandboxes keeps its edits in a private Git clone so you can review each commit before it reaches your files.

**📅 Dec 17, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/docker-sandboxes-cline/)

### 📄 Docker Sandboxes Now Come with Built-in Inference

Developers can now directly access leading open-weight models with no API keys to configure and no external inference accounts to manage.

**📅 Dec 17, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/docker-sandboxes-built-in-inference/)

### 📄 From NSA Guidance to Action: Planning Your Post-Quantum Migration with Snyk

NSA guidance makes cryptographic inventory the first step toward post-quantum migration. Learn how Snyk helps find at-risk algorithms in code, endpoints, and container images.

**📅 Dec 15, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/planning-your-post-quantum-migration-snyk/)

### 📄 Upcoming changes to NATS Server release process

Beginning January 15th, 2027, patch releases will only be published for the current minor version of the NATS Server. Today, NATS publishes patches for the 2.15 (N) and 2.14 lines (N-1). Starting Janu

**📅 Dec 15, 2026** • **📰 NATS Blog**

[**🔗 Read more**](https://nats.io/blog/nats-server-release-process-changes/)

### 📄 etcd Patch Releases: v3.7.5, v3.6.18, v3.5.37

SIG-etcd has published patch releases for all three supported versions of etcd v3.7.5, v3.6.18 and v3.5.37. These updates include improvements to role-based access control, leases, connection deadline

**📅 Dec 15, 2026** • **📰 etcd Blog**

[**🔗 Read more**](https://etcd.io/blog/2026/dec-15-patch-release/)

---

## 🔄 CI/CD

### 📄 Highlights from Git 2.98

Git 2.98 speeds up pushes into large repositories and improves performance for repositories sharing objects through alternates, while the project prepares for Git 3.0. The post Highlights from Git 2.9

**📅 Dec 21, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/open-source/git/highlights-from-git-2-98/)

### 📄 These are the Copilot skills GitHub employees use every day

Five GitHub employees share how they work, what they automate, and how you can build a skill of your own. The post These are the Copilot skills GitHub employees use every day appeared first on The Git

**📅 Dec 21, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/)

### 📄 What's new in Git 2.98.0?

The Git project released Git 2.98.0 on December 21, 2026. Let's look at some of the highlights of the release, including contributions from the Git team at GitLab. Getting ready for Git 3.0 As we cove

**📅 Dec 21, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/whats-new-in-git-2-98-0/)

### 📄 Hardened Images Migration: 513 Images in 8 Weeks | Harness

How Harness moved 513 repo-image pairs to its own Hardened Images in 8 weeks, cut FedRAMP critical findings 92%, and patched Java4Shell in 56 minutes. | Blog

**📅 Dec 21, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/customer-zero-harness-hardened-images-migration)

### 📄 Adding custom CodeQL queries to Code Scanning

Learn how to configure options in the advanced setup and add custom CodeQL queries. The post Adding custom CodeQL queries to Code Scanning appeared first on The GitHub Blog.

**📅 Dec 18, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/)

### 📄 GitLab.com now supports post-quantum SSH keys

GitLab.com now supports post-quantum SSH keys. With OpenSSH 10.6 or later, every part of the SSH connection you use to push and pull code can now resist attacks from future quantum computers. This art

**📅 Dec 18, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/)

### 📄 What our EAB heard about scaling agents without losing trust

Your teams and their agents are producing more code than ever, and every change still has to be cloned, built, tested, and merged on the platform underneath. That load keeps climbing. Over the past ye

**📅 Dec 18, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/executive-advisory-board-scaling-agents-trust/)

### 📄 How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day

Get answers to your top questions from GitHub Copilot Day, from how Copilot Fusion picks models to fine-tuning code reviews, building automations, and keeping AI costs predictable. The post How GitHub

**📅 Dec 17, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)

### 📄 Agents are starting to look up their own tools

Here's how to help them pick the right ones and fix problems fast when they don't.

**📅 Dec 16, 2026** • **📰 LaunchDarkly Blog**

[**🔗 Read more**](https://launchdarkly.com/blog/agents-are-starting-to-look-up-their-own-tools/)

---

## 🏗️ IaC

### 📄 AWS Control Tower AFT 1.25.0 adds AWS European Sovereign Cloud and security controls

AWS Control Tower Account Factory for Terraform (AFT) is now available in the AWS European Sovereign Cloud. AFT is an AWS solution that automates account provisioning and customization in AWS Control 

**📅 Dec 18, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-control-tower-aft/)

### 📄 Energy company takes control of IT operations with Red Hat Ansible Automation Platform

Managing isolated team structures and ad hoc tools can slow down productivity, limit autonomy, and impact service reliability. That’s the challenge that engineering teams at Électricité de France (EDF

**📅 Dec 18, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/energy-company-takes-control-it-operations-ansible-automation-platform)

### 📄 Pulumi + Entire: Infrastructure workflows for humans and agents

Most of us aren’t typing much code anymore. Coding agents write it, often more of it than any of us could ever read line by line. Writing the code is no longer the bottleneck. Reviewing it and shippin

**📅 Dec 15, 2026** • **📰 Pulumi Blog**

[**🔗 Read more**](https://www.pulumi.com/blog/entire/)

---

## 📊 Observability

### 📄 What’s new in AI infrastructure and orchestration in December

In the final weeks of the year, the pace of Google Cloud’s AI infrastructure and orchestration news didn’t slow down one bit. Whether it was launching a million reinforcement learning sandboxes in und

**📅 Dec 21, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/topics/ai-infrastructure/whats-new-in-ai-infrastructure-this-month/)

### 📄 2027 observability trends and predictions from Grafana Labs: more data to observe, more AI in the loop

In 2026, engineers started shipping code written by agents. In 2027, we’ll see the real-world implications of agent-driven development: more code means more services, more telemetry, and more AI in th

**📅 Dec 18, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/2027-observability-trends-and-predictions-from-grafana-labs/)

### 📄 From Build Queue to Production: Monitoring TeamCity With SquaredUp

This is a guest post from Dave Clarke, Senior Product Manager at SquaredUp. TeamCity already tells you a lot about your builds: whether they passed, why they failed, who’s investigating, and how succe

**📅 Dec 18, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/teamcity/2026/12/teamcity-squaredup/)

### 📄 Instrumenting Spring Boot 4 with the OpenTelemetry starter and Micrometer

Key takeaways Spring Boot’s spring-boot-starter-opentelemetry and the OpenTelemetry community’s opentelemetry-spring-boot-starter configure different instrumentation paths, so choose one before copyin

**📅 Dec 17, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/17/instrumenting-spring-boot-4-with-the-opentelemetry-starter-and-micrometer/)

### 📄 Inside the session: AMC Theatres and Alight on the Journey to AI-Ready Operations

AMC Theatres and Alight joined New Relic CTO Michael Frendo at Gartner IOCS 2026 to share their path from dashboards to agents and AI-Ready Operations

**📅 Dec 17, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/observability/amc-theatres-alight-ai-ready-operations)

### 📄 Trusted autonomy starts with observability: Impressions from Gartner IOCS 2026

What I heard at Gartner IOCS 2026 about governing AI agents, AI SRE, AI cost and open telemetry, plus five questions to ask before agents act.

**📅 Dec 17, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/observability/trusted-autonomy-observability-gartner-iocs-2026)

### 📄 Grafana Assistant's new built-in skills: reduce the context switching to better fit how you work

Organizations use Grafana for a wide range of use cases today, which means the way you work in the platform depends on the questions you need to answer, the data sources you use, and the way your team

**📅 Dec 16, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/grafana-assistant-s-new-built-in-skills-reduce-the-context-switching-to-better-fit-how-you-work/)

### 📄 Transform processor reaches v1

The Transform Processor is now v1. Starting with opentelemetry-collector-contrib v1.6.0, the Transform Processor is stable for traces, metrics, and logs. The release of v1 means the Transform Processo

**📅 Dec 15, 2026** • **📰 OpenTelemetry Blog**

[**🔗 Read more**](https://opentelemetry.io/blog/2026/transform-processor-v1/)

### 📄 Federated Logs helps you meet data residency requirements without running a second logging stack

New Relic Federated Logs is now GA. Keep log data in your region to meet data residency requirements without running a second logging stack.

**📅 Dec 15, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/news/federated-logs-data-residency)

### 📄 Debugging our AI agents from the conversation to the stack trace

How the Seer team uses agent conversations in Sentry to test new tools, jump from a Slack alert to the exact run, and track agent cost and tool usage.

**📅 Dec 15, 2026** • **📰 Sentry Blog**

[**🔗 Read more**](https://blog.sentry.io/debugging-ai-agent-conversations/)

---

## 🔐 Security

### 📄 Cloud CISO Perspectives: 3 cloud security lessons from 2026

Welcome to the second Cloud CISO Perspectives for December 2026. Today, Chris Betz looks back at how 2026 changed cybersecurity, and what that means for the year ahead. As with all Cloud CISO Perspect

**📅 Dec 21, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/products/identity-security/cloud-ciso-perspectives-3-cloud-security-lessons-from-2026/)

### 📄 Every major cloud now has an MCP server, and each one logs agent actions differently

A six-month review of a read-only MCP server shows why security teams scrutinize an AI agent’s identity, reach, approvals and audit trail. The post Every major cloud now has an MCP server, and each on

**📅 Dec 21, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/mcp-server-security-checks/)

### 📄 Scanning more won’t save security teams from the AI vulnerability surge

Today the sheer number of vulnerabilities is exploding. Software is being developed and deployed much faster. An enormous share of The post Scanning more won’t save security teams from the AI vulnerab

**📅 Dec 21, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/beyond-scanning-ai-vulnerabilities/)

### 📄 CVE-2026-143945: Node.js JSON.parse() RCE Vulnerability

CVE-2026-143945 is a critical (CVSS 9.8) use-after-free in Node.js 26 JSON.parse() that enables RCE. See affected versions and upgrade to 26.15.1. | Blog

**📅 Dec 21, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/cve-2026-143945-nodejs-json-parse-rce)

### 📄 PHP Security Release: CVE-2026-151070 and CVE-2026-128988

PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14 and 8.6.1 fix 15 CVEs, including SQL and command injection bugs. See who is affected, how to detect attacks and patch. | Blog

**📅 Dec 21, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/php-security-release-cve-2026-151070-cve-2026-128988)

### 📄 A Letter from Dor Laor on the Scylla Cloud Security Incident

On December 16 and 17, 2026 (UTC), an unauthorized party gained access to part of the Scylla Cloud control plane. They read credentials we store to operate customer clusters and, for some clusters, op

**📅 Dec 20, 2026** • **📰 ScyllaDB Blog**

[**🔗 Read more**](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)

### 📄 CI Egress Control: Domain and Path Security | Harness

CI egress control limits where build machines can send data, reducing the risk that compromised dependencies expose tokens or source code. Learn why domain allowlists leave shared-host gaps, how Harne

**📅 Dec 19, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/your-ci-build-can-reach-the-entire-internet-it-shouldnt)

### 📄 2026 year in review: How customers modernized, strengthened, and scaled AI

In 2026, enterprise IT teams stopped treating virtualization, security, and AI as separate modernization projects. They needed one operational foundation that could help them move beyond aging infrast

**📅 Dec 18, 2026** • **📰 OpenShift Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/red-hat-openshift-year-review-how-customers-modernized-strengthened-and-scaled-ai)

### 📄 The NSPM-19 clock is running on your agency's code

On December 11, 2026, the White House signed National Security Presidential Memorandum 19 (NSPM-19). It gives federal civilian agencies 15 days to name an Action Officer, 30 days to inventory every in

**📅 Dec 18, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/nspm-19-clock-running-agency-code/)

### 📄 We Ran Evo on 1,000+ of Our Own Repos: Our Post-Quantum Answers Got Faster, Cheaper, and More Complete

Snyk tested Evo CBOM across more than 1,000 repositories. With a cryptography inventory, an AI agent found more, answered faster, and usually cost less.

**📅 Dec 18, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/evo-cbom-post-quantum-benchmark/)

### 📄 Why network automation is critical for mitigating service downtime

Traditional, standalone network devices lack centralized visibility and control: A single physical change or misconfiguration in a remote location can inadvertently reroute traffic and congest critica

**📅 Dec 18, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/why-network-automation-critical-mitigating-service-downtime)

### 📄 Q4 recap: Why network automation is a strategic priority for modern infrastructure

As 2026 draws to a close, network operations (NetOps) teams face mounting pressure to navigate increasingly complex and distributed environments. Driven by advancements in AI, hybrid cloud adoption, a

**📅 Dec 18, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/q4-recap-why-network-automation-strategic-priority-modern-infrastructure)

---

## 💾 Databases

### 📄 PLEASE_READ_ME: The Opportunistic Ransomware Devastating MySQL Servers

Guardicore Labs uncovers a Ransomware detection campaign targeting MySQL servers. Attackers use Double Extortion and publish data to pressure victims.

**📅 Dec 21, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/please-read-me-opportunistic-ransomware-devastating-mysql-servers)

### 📄 Agentic Smart Payment Routing With MongoDB / Part II: Card Routing and Cascading Failover

Sure, making an online payment tends to look like a very simple process to the customer. They click a checkout button in their cart and, assuming their method of payment has funds, everything goes thr

**📅 Dec 21, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/blog/innovation/agentic-smart-payment-routing-part-ii-card-routing-cascading-failover)

### 📄 Meko Demo: Experience 5 Kinds of Agent Memory in a Single Service Accessible by MCP

Most AI support bots forget you twice: once when the chat ends, and then when the next message lands on a different server. This blog discusses how Meko fixes both scenarios, using a small e-commerce 

**📅 Dec 21, 2026** • **📰 Yugabyte Blog**

[**🔗 Read more**](https://mekodata.ai/blog/5-kinds-of-agent-memory-in-a-single-service-accessible-by-mcp/)

### 📄 Amazon Aurora DSQL now supports three-active multi-Region cluster peering

Amazon Aurora DSQL now supports three-active multi-Region cluster peering. Each of the three peered Regions has its own endpoint and a full copy of your data, and applications in all three Regions rea

**📅 Dec 18, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-three-active-multi-region-cluster-peering/)

### 📄 Move Your Emergent App From Vibe-Coded Prototype to Your Own MongoDB Atlas Cluster

With Emergent, you can now move a published app to a dedicated MongoDB Atlas cluster in your own Atlas organization without rewriting its data layer, and Emergent copies the data, creates the database

**📅 Dec 18, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/blog/technical/move-your-emergent-app-from-vibe-coded-prototype-to-your-own-mongodb-atlas-cluster)

### 📄 pg_yaap v0.0.5 — independent vectorized OLAP engine as a PostgreSQL 18 extension

Hi, I would like to announce pg_yaap v0.0.5, an Apache-2.0 licensed PostgreSQL extension that adds an independent query optimizer and a multi-process vectorized execution engine for analytical SELECT 

**📅 Dec 18, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pg_yaap-v005-independent-vectorized-olap-engine-as-a-postgresql-18-extension-3495/)

### 📄 When Physical-AI Changes the Factory, the Audit Trail Must Keep Up

How MongoDB and Atlas Agent Engine can support GMP-compliant workflows by connecting production interventions to evidence, controlled review, and documented outcomes. Physical AI is no longer just obs

**📅 Dec 17, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/blog/innovation/when-physical-ai-changes-the-factory-audit-trail-must-keep-up)

### 📄 Temporal + Meko: Build Durable Agents That Remember

An AI agent in production needs two key things: it must finish what it starts, even if a machine crashes halfway through, and it must remember what it learned in previous sessions. Temporal gives your

**📅 Dec 17, 2026** • **📰 Yugabyte Blog**

[**🔗 Read more**](https://mekodata.ai/blog/temporal-meko-build-durable-agents-that-remember/)

### 📄 Top Blogs of 2026: I/O, Database Internals, and Massive-Scale Feature Stores

‘Tis the season…for blog recaps! See what our community was reading and sharing this year.

**📅 Dec 16, 2026** • **📰 ScyllaDB Blog**

[**🔗 Read more**](https://www.scylladb.com/2026/12/16/top-blogs-of-2026/)

### 📄 Patroni 5.0.0 released

The Patroni team is pleased to announce Patroni 5.0.0, a major release of the open-source high-availability solution for PostgreSQL. This release adds site-aware cluster management, expands configurat

**📅 Dec 16, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/patroni-500-released-3494/)

### 📄 Redis vs Zep for agent memory: dual tiers or a temporal knowledge graph

Agent memory is a critical AI primitive that you'll quickly encounter if you're building agentic systems. This article will help you compare two AI agent memory platforms: Redis Agent Memory and Zep. 

**📅 Dec 16, 2026** • **📰 Redis Blog**

[**🔗 Read more**](https://redis.io/blog/redis-agent-memory-vs-zep/)

### 📄 Raising Agents With Nous Research

Sprites 2.0 is the latest update to our computers-for-agents platform. That platform now gives every agent a Sprite, a fast, forkable computer of its own, alongside Fly Machines for services that need

**📅 Dec 16, 2026** • **📰 Fly.io Blog**

[**🔗 Read more**](https://fly.io/blog/raising-agents-with-nous-research/)

---

## 🌐 Platforms

### 📄 Build in the cloud, ship behind the air gap: Cloud-speed DevX with GDC Sandbox



**📅 Dec 21, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/topics/hybrid-cloud/develop-for-behind-the-air-gap-with-gdc-sandbox/)

### 📄 Code behind the air gap, ship at cloud speed: High-side DevX with Google Antigravity on Google Distributed Cloud



**📅 Dec 21, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/topics/hybrid-cloud/high-side-devx-with-antigravity-on-google-distributed-cloud/)

### 📄 The Oracle of Delphi Will Steal Your Credentials

Our deception technology is able to reroute attackers into honeypots, where they believe that they found their real target. The attacks brute forced passwords for RDP credentials to connect to the vic

**📅 Dec 21, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/the-oracle-of-delphi-steal-your-credentials)

### 📄 The Nansh0u Campaign – Hackers Arsenal Grows Stronger

In the beginning of April, three attacks detected in the Guardicore Global Sensor Network (GGSN) caught our attention. All three had source IP addresses originating in South-Africa and hosted by Volum

**📅 Dec 21, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/the-nansh0u-campaign-hackers-arsenal-grows-stronger)

### 📄 OpenAI Voyager program is now available to AWS customers in gated preview

Starting today, the Voyager program from OpenAI is available to AWS customers in gated preview. Voyager gives eligible organizations earlier access to the most advanced AI capabilities from OpenAI so 

**📅 Dec 21, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-voyager-program-gpt-ada-amazon-bedrock/)

### 📄 Introducing global rate limiting

Cloudflare's new global rate limiting protects origin servers from highly distributed attacks. Learn how we built a tiered, push-based replication system to synchronize counters across our edge networ

**📅 Dec 21, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/global-rate-limiting/)

### 📄 JetBrains Focus: What Changes for IntelliJ Platform Plugin Developers

In a recent general announcement, we introduced our plans for JetBrains Focus, a new desktop IDE built on the IntelliJ Platform. For years, users have asked us for a more responsive IDE and a way to w

**📅 Dec 21, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/platform/2026/12/jetbrains-focus-what-changes-for-intellij-platform-plugin-developers/)

### 📄 AWS Payment Cryptography now available in Asia Pacific (New Zealand)

AWS Payment Cryptography is now available in the Asia Pacific (New Zealand) Region, expanding the service's global footprint. Customers with latency-sensitive payment applications can now build, deplo

**📅 Dec 18, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-payment-cryptography-asia/)

### 📄 Top Sessions from the Developer Tools Track at AWS re:Invent 2026

AWS re:Invent 2026 is over, and the session recordings are now on YouTube. Before the event, I shared my guide to the Developer Tools track. Now that the attendee surveys are in, I want to follow up w

**📅 Dec 18, 2026** • **📰 AWS DevOps Blog**

[**🔗 Read more**](https://aws.amazon.com/blogs/devops/top-sessions-from-the-developer-tools-track-at-aws-reinvent-2026/)

### 📄 Post-quantum progress: SSH keys and post-quantum key exchange in the Droplet Console

You can now add post-quantum SSH keys to your DigitalOcean account. Generate a key with OpenSSH, and add it to your account in the control panel or through the DigitalOcean API. Adding it works the sa

**📅 Dec 18, 2026** • **📰 DigitalOcean Blog**

[**🔗 Read more**](https://www.digitalocean.com/blog/post-quantum-ssh-keys-droplet-console)

### 📄 Observing BGP during an RPKI outage

On November 18, 2026, the RIPE NCC published a renewed RPKI Trust Anchor certificate that caused an RPKI outage for some networks. Here we take a look at how this RPKI outage impacted BGP, and suggest

**📅 Dec 18, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/bgp-during-rpki-outage/)

### 📄 When the Perimeter Folds: Containing Living-off-the-Land Attacks



**📅 Dec 18, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security-research/2026/dec/when-perimeter-folds-containing-living-off-the-land-attacks)

---

## 📰 Misc

### 📄 Visual Studio Code 1.152 (Insiders)

Learn what's new in Visual Studio Code 1.152 (Insiders) Read the full article

**📅 Jan 6, 2027** • **📰 VS Code Blog**

[**🔗 Read more**](https://code.visualstudio.com/updates/v1_152)

### 📄 Your traces look fine. Your context propagation is broken.

Every request that crosses a service boundary must carry its context: the trace ID that ties its spans together and The post Your traces look fine. Your context propagation is broken. appeared first o

**📅 Dec 21, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/context-propagation-silent-failures/)

### 📄 JetBrains says the IDE is “going away.” Here’s what it’s building instead.

JetBrains says that the IDE “as most people think of it, is going away.” Here's what it's building to keep up. The post JetBrains says the IDE is “going away.” Here’s what it’s building instead. appea

**📅 Dec 21, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/jetbrains-agentic-sdlc-announcement/)

### 📄 DCEVM: Change the Class, Keep the Process

In a previous article about IntelliJ IDEA’s debug agent, we looked at how it bakes the logpoints into the executable code to make them fast and spare you and your agent long compilations and deploymen

**📅 Dec 21, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/idea/2026/12/dcevm-change-the-class-keep-the-process/)

### 📄 Bridging the Frontier With Efficiency: Self-Hosting Junie Lite

TL;DR: The story of how we bootstrapped the free Junie Lite tier using the open Qwen3.6-27B model on our own infrastructure. Read about optimized routing, caching, and especially speculative decoding,

**📅 Dec 21, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/ai/2026/12/bridging-the-frontier-with-efficiency-self-hosting-junie-lite/)

### 📄 Ten Great DevOps Job Opportunities

DevOps.com is now providing a weekly DevOps jobs report through which opportunities for DevOps professionals will be highlighted as part of an effort to better serve our audience. Our goal in these ch

**📅 Dec 21, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/ten-great-devops-job-opportunities-37)

### 📄 NVIDIA’s Nemotron Cascade 3 Puts Agentic Coding in a 3B-Active Open Model

NVIDIA's Nemotron-Labs Cascade-3 offers enterprises an alternative to API-dependent coding agents, combining efficient model architecture with self-hosting potential and competitive vendor-reported be

**📅 Dec 21, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/nvidias-nemotron-cascade-3-puts-agentic-coding-in-a-3b-active-open-model)

### 📄 Anthropic Releases Rattle, a Rust-Like Language That Proves Code Correct Down to the Machine

Anthropic's experimental Rattle programming language explores how mathematical proofs could help close the AI-generated code verification gap, shifting human oversight from reviewing implementations t

**📅 Dec 21, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/anthropic-releases-rattle-a-rust-like-language-that-proves-code-correct-down-to-the-machine)

### 📄 Gemini Helium Elevates Developer Coding Tasks & Cuts Reversals

Google's Gemini 4 Helium promises to accelerate agentic coding while reducing costs, unnecessary code changes and developer intervention. But can improved execution discipline translate into dependabl

**📅 Dec 21, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/gemini-helium-elevates-developer-coding-tasks-cuts-reversals)

### 📄 Friday Five — December 18, 2026 | Red Hat

Red Hat Launches No-Cost Post-Quantum Cryptography Readiness Review, Helping Organizations Assess Emerging Quantum ThreatsRed Hat launched a no-cost Post-Quantum Cryptography Readiness Review through 

**📅 Dec 18, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/friday-five-december-18-2026-red-hat)

### 📄 Ubuntu for robotics demo part 2: how to manage robot fleets and updates on Ubuntu

In Part 1, we went from a clean Ubuntu installation to a working leader-follower teleoperation setup using two SO-101 robotic arms, ROS 2, and two modular snaps (so101-bringup and so101-teleop). Witho

**📅 Dec 17, 2026** • **📰 Ubuntu Blog**

[**🔗 Read more**](https://ubuntu.com//blog/ubuntu-for-robotics-demo-part-2-how-to-manage-robot-fleets-and-updates-on-ubuntu)

### 📄 Ubuntu Summit 26.10 is a wrap. Here&#8217;s to 27.04!

Ubuntu Summit 26.10 is a wrap. Here’s to 27.04 in 2027! Automated exoplanet hunting with a dash of Python? Yes! Scaling a hobby notification project to 4 million pushes a day? Done! Talking to your co

**📅 Dec 16, 2026** • **📰 Ubuntu Blog**

[**🔗 Read more**](https://ubuntu.com//blog/ubuntu-summit-26-10-is-a-wrap-heres-to-27-04)
