---
title: "DevOps Weekly Digest - Week 1, 2026"
date: "2026-12-28"
summary: "⚡ Curated updates from Kubernetes, cloud native tooling, CI/CD, IaC, observability, and security - handpicked for DevOps professionals!"
---

> 📌 **Handpicked by DevOps Daily** - Your weekly dose of curated DevOps news and updates!

---

## ⚓ Kubernetes

### 📄 Policy as code for multi-tenant AI inference with Kyverno and the Gateway API

Platform teams run AI models on shared Kubernetes clusters. With the Gateway API Inference Extension, a team routes traffic to a model the same way it routes traffic to any other backend: an HTTPRoute

**📅 Dec 28, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/28/policy-as-code-for-multi-tenant-ai-inference-with-kyverno-and-the-gateway-api/)

### 📄 Kubernetes v1.38: Per-Pod PID Limits in Alpha

Kubernetes v1.38 introduces an Alpha feature that lets individual Pods set their own process ID (PID) limits. This builds on the node-level PID limiting that has been available since Kubernetes 1.14, 

**📅 Dec 23, 2026** • **📰 Kubernetes Blog**

[**🔗 Read more**](https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/)

### 📄 Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)

A seccomp profile restricts which system calls a container can make. Kubernetes v1.38 lets a Pod pull its seccomp profile from an OCI registry, the same way it pulls its container images. With the alp

**📅 Dec 22, 2026** • **📰 Kubernetes Blog**

[**🔗 Read more**](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/)

---

## ☁️ Cloud Native

### 📄 When OpenTelemetry context survives a message broker, and when it doesn’t

A request comes in over HTTP, a service publishes a message to Kafka, and another service picks it up. Both services create spans and nothing logs an error. But the consumer’s spans are in a different

**📅 Dec 25, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/25/when-opentelemetry-context-survives-a-message-broker-and-when-it-doesnt/)

### 📄 How to build your own DBaaS

First of all, we need to understand why users decide to use fully managed databases delivered by hyperscalers or managed service providers. There are a lot of perks, including reduced operational over

**📅 Dec 24, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/24/how-to-build-your-own-dbaas/)

### 📄 Amazon ECS Service Connect now supports FIPS mode for service-to-service communication

Amazon Elastic Container Service (Amazon ECS) Service Connect now supports Federal Information Processing Standard (FIPS) mode on AWS Fargate, Amazon EC2, and Amazon ECS Managed Instances. If you have

**📅 Dec 23, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/ecs-service-connect-fipsmode/)

### 📄 My 2026 in Agents

In March, I told a colleague: "We won't give AI write access to our GitHub repos. Full stop." Now, in December, my team of agents pushes signed commits to my repos every day, and my part is mostly dec

**📅 Dec 22, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/my-2026-in-agents/)

### 📄 How to Sandbox Claude Code: Run It Unattended, Safely

A Claude Code sandbox lets you turn off permission prompts and step away. Learn what it has to contain and how to set one up in four commands.

**📅 Dec 21, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/how-to-sandbox-claude-code/)

### 📄 Docker Sandboxes, Local vs. Cloud: Where Each Agent Task Should Run

Docker Sandboxes runs the same microVM on your laptop and in the cloud. Learn which agent tasks belong where, and how to move a sandbox in one command.

**📅 Dec 21, 2026** • **📰 Docker Blog**

[**🔗 Read more**](https://www.docker.com/blog/docker-sandboxes-local-vs-cloud/)

---

## 🔄 CI/CD

### 📄 Re-architecting GitHub’s DNS: Building a simpler, more resilient stack

When an internal DNS lookup failed at GitHub, identifying the root cause wasn't always straightforward. A problem in the resolver, authoritative DNS server, or record synchronization system could pro…

**📅 Dec 28, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)

### 📄 Gitea 29.0.0 is released

We are thrilled to announce the latest release of Gitea **v29.0.0**. Highlights include merge queues, code suggestions in reviews, runner groups, OpenID Connect tokens for Actions, automated project b

**📅 Dec 28, 2026** • **📰 Gitea Blog**

[**🔗 Read more**](https://blog.gitea.com/release-of-29.0.0/)

### 📄 CI Runner Image Software Factory on Harness Cosmos: A Guide

See how Harness engineers built a CI image software factory that locks tool versions, builds and tests reproducible images, repairs routine failures, and rolls out releases with quality gates and auto

**📅 Dec 24, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/autonomous-but-reproducible-building-a-ci-runner-image-software-factory-on-harness-cosmos)

### 📄 CI/CD security: The end of open CI/CD

Learn why CI/CD production security breaks down when repository access also grants release authority. Review 2026 GitHub Actions incidents and five controls for a governed path to production with sepa

**📅 Dec 22, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/the-end-of-open-ci-cd-why-code-access-shouldnt-equal-production-authority)

### 📄 What if your data analytics agent can learn in between requests?

This is a first step toward a self-improving analytics agent. The post What if your data analytics agent can learn in between requests? appeared first on The GitHub Blog.

**📅 Dec 22, 2026** • **📰 GitHub Blog**

[**🔗 Read more**](https://blog.github.com/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)

### 📄 GitOps Maturity Model for the Autonomous SDLC

A GitOps maturity model for the Autonomous SDLC. Five stages, six dimensions, and a way to find the next constraint in your deployment practice. | Blog

**📅 Dec 22, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/gitops-maturity-model-autonomous-sdlc)

### 📄 Claude Sonnet 5.6 and Opus 5.6 are now on GitLab Duo Agent Platform

Some issues are a one-line fix you finish before your coffee cools. Others touch 11 files, three services, and a test suite nobody has run since spring. They share a backlog, but an agent has to appro

**📅 Dec 22, 2026** • **📰 GitLab Blog**

[**🔗 Read more**](https://about.gitlab.com/blog/claude-opus-and-sonnet-5-6-on-gitlab/)

---

## 📊 Observability

### 📄 Grafana Labs: Top 10 moments of 2026

What didn't change in 2026? "The pace of change both internally within the company and externally around the world has just been staggering, breathtaking even," Raj Dutt, Grafana Labs co-founder and C

**📅 Dec 28, 2026** • **📰 Grafana Blog**

[**🔗 Read more**](https://grafana.com/blog/grafana-labs-top-10-moments-of-2026/)

### 📄 From "SAP unavailable" to root cause with RISE visibility

New Relic Observability for SAP LogServ integration for AWS

**📅 Dec 24, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/observability/new-relic-sap-logserv-integration-for-aws)

### 📄 Cause or Symptom?

Understand why a lot of time waiting for a particular application or service doesn’t mean that it’s the root cause and the problem may lie elsewhere.

**📅 Dec 23, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/observability/cause-or-symptom)

### 📄 Building and Shipping at New Relic: The 2026 Edition

Explore New Relic’s 2026 year-in-review covering agentic AI launches, OpenTelemetry innovations, key event recaps, customer success stories, and deep dives.

**📅 Dec 23, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/news/building-shipping-nr-2026)

### 📄 10 Best API Monitoring Tools for Engineering Teams

Compare the best API monitoring tools for engineering teams, from synthetic API checks to tracing and analytics, and find the right fit for your stack.

**📅 Dec 23, 2026** • **📰 New Relic Blog**

[**🔗 Read more**](https://newrelic.com/blog/observability/api-monitoring-tools)

### 📄 Secure Atlas Metrics with AWS PrivateLink for Prometheus

MongoDB Atlas now supports AWS PrivateLink as a private network path for Prometheus to scrape the Atlas Prometheus integration on dedicated clusters. PrivateLink changes how Prometheus reaches the int

**📅 Dec 22, 2026** • **📰 MongoDB Blog**

[**🔗 Read more**](https://www.mongodb.com/company/blog/innovation/secure-atlas-metrics-aws-privatelink-for-prometheus)

---

## 🔐 Security

### 📄 The biggest barrier to agentic AI will be security data, not intelligence

For cybersecurity teams building an agentic SOC, Hydrolix Field CISO Matteo Rebeschini says success in 2027 depends on what AI agents can access, not how sophisticated their models are. The post The b

**📅 Dec 28, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/agentic-ai-security-data/)

### 📄 Celebrating our Google Intelligent Endpoints Champions and Partners

Organizations around the world are redefining modern work, security, and productivity with Google Intelligent Endpoints. From safeguarding sensitive data in heavily regulated industries to mobilizing 

**📅 Dec 28, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/products/chrome-enterprise/celebrating-our-google-intelligent-endpoints-champions-and-partners/)

### 📄 When can you retire a signing algorithm?

A path to cryptoagility with SPIRE If you maintain a software library, you probably know when you last shipped a security fix. It’s usually harder to say when the last application that depends on your

**📅 Dec 25, 2026** • **📰 CNCF Blog**

[**🔗 Read more**](https://www.cncf.io/blog/2026/12/25/when-can-you-retire-a-signing-algorithm/)

### 📄 Friday Five — December 25, 2026 | Red Hat

CNBC - Matt Hicks, Red Hat CEO, provides open source security updateRed Hat CEO Matt Hicks tells CNBC how Lightwell, a joint Red Hat and IBM initiative, uses AI to address open source vulnerabilities.

**📅 Dec 25, 2026** • **📰 Red Hat Blog**

[**🔗 Read more**](https://www.redhat.com/en/blog/friday-five-december-25-2026-red-hat)

### 📄 Machine-Speed Attacks Need Machine-Speed Defense: Snyk Partners with CMU CyLab

Snyk is a founding sponsor of CMU CyLab’s Cyber Autonomy Initiative, helping researchers develop and evaluate defenses against autonomous attacks on software and AI applications.

**📅 Dec 23, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/snyk-partners-with-cmu-cylab/)

### 📄 NemesIIS Changed the Patch-to-Worm Clock - Snyk API & Web Detects It Today

NemesIIS moved from disclosure to worm in just seven days. Learn how Snyk API & Web verifies whether live ASP.NET targets are exposed—and confirms remediation after patching and rebooting.

**📅 Dec 22, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/nemesiis-changed-patch-to-worm-clock-snyk-api-web/)

### 📄 pymilvus 3.0.6: How a Hijacked sre-ci-robot Account Shipped a Credential Stealer Through Trusted Publishing

A hijacked GitHub account pushed a credential stealer into pymilvus 3.0.6 through the project’s trusted publishing workflow. Here’s how the attack worked, what it targeted, and why bugs in the payload

**📅 Dec 22, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/pymilvus-pypi-compromise-credential-stealer/)

### 📄 LeaderboardCoup on skills.sh: what Snyk's scans of the malicious skills show

JFrog reports about 10,000 malicious skills on skills.sh; Snyk’s scans flag every recovered sample as critical. Learn how to check for affected skills and respond.

**📅 Dec 22, 2026** • **📰 Snyk Blog**

[**🔗 Read more**](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/)

---

## 💾 Databases

### 📄 PLEASE_READ_ME: The Opportunistic Ransomware Devastating MySQL Servers

Guardicore Labs uncovers a Ransomware detection campaign targeting MySQL servers. Attackers use Double Extortion and publish data to pressure victims.

**📅 Dec 28, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/please-read-me-opportunistic-ransomware-devastating-mysql-servers)

### 📄 Amazon RDS now supports the latest Cumulative Update and GDR updates for Microsoft SQL Server

Amazon Relational Database Service (Amazon RDS) for SQL Server now supports the latest Cumulative Updates (CU) and General Distribution Release (GDR) updates for Microsoft SQL Server. This release inc

**📅 Dec 24, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-supports-latest-cumulative-update-gdr-microsoft-sql-server/)

### 📄 Enabling OIDC SSO for YugabyteDB Anywhere and JWT Authentication for YugabyteDB

Many companies already handle logins via an identity provider. People sign in there once, often with multi-factor authentication (MFA), and every application then trusts that sign-in. In this blog, we

**📅 Dec 23, 2026** • **📰 Yugabyte Blog**

[**🔗 Read more**](https://www.yugabyte.com/blog/oidc-sso-for-yugabytedb-anywhere-jwt-authentication-for-yugabytedb/)

### 📄 Pgpool-II 4.8.0 released.

Pgpool Global Development Group is pleased to announce the availability of Pgpool-II 4.8.0. This is the first stable release of Pgpool-II 4.8.x. Pgpool-II is a tool to add useful features to PostgreSQ

**📅 Dec 23, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pgpool-ii-480-released-3503/)

### 📄 pg_parallel_bulkload: parallel bulk loader for PostgreSQL 18

pg_parallel_bulkload is a bulk loader for PostgreSQL 18, designed to be compatible with pg_bulkload. It uses parallel workers that share the work of reading the input, converting tuples, writing heap 

**📅 Dec 23, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pg_parallel_bulkload-parallel-bulk-loader-for-postgresql-18-3500/)

### 📄 Welcoming new members to the PostgreSQL Code of Conduct Committee

Last month, the PostgreSQL Code of Conduct Committee put out a call for new volunteers to serve in the 2027 term. We received 15 excellent applications from across the globe, which made the selection 

**📅 Dec 23, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/welcoming-new-members-to-the-postgresql-code-of-conduct-committee-3502/)

### 📄 pg_statviz 1.3: lock wait analysis for PostgreSQL 19, in time for the holidays

The holidays are almost here, and I'm excited to announce release 1.3 of pg_statviz as a small gift for everyone who looks after PostgreSQL servers. pg_statviz is a lightweight extension that keeps sn

**📅 Dec 23, 2026** • **📰 PostgreSQL News**

[**🔗 Read more**](https://www.postgresql.org/about/news/pg_statviz-13-lock-wait-analysis-for-postgresql-19-in-time-for-the-holidays-3497/)

---

## 🌐 Platforms

### 📄 Build in the cloud, ship behind the air gap: Cloud-speed DevX with GDC Sandbox



**📅 Dec 28, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/topics/hybrid-cloud/develop-for-behind-the-air-gap-with-gdc-sandbox/)

### 📄 Code behind the air gap, ship at cloud speed: High-side DevX with Google Antigravity on Google Distributed Cloud



**📅 Dec 28, 2026** • **📰 Google Cloud Blog**

[**🔗 Read more**](https://cloud.google.com/blog/topics/hybrid-cloud/high-side-devx-with-antigravity-on-google-distributed-cloud/)

### 📄 The Oracle of Delphi Will Steal Your Credentials

Our deception technology is able to reroute attackers into honeypots, where they believe that they found their real target. The attacks brute forced passwords for RDP credentials to connect to the vic

**📅 Dec 28, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/the-oracle-of-delphi-steal-your-credentials)

### 📄 The Nansh0u Campaign – Hackers Arsenal Grows Stronger

In the beginning of April, three attacks detected in the Guardicore Global Sensor Network (GGSN) caught our attention. All three had source IP addresses originating in South-Africa and hosted by Volum

**📅 Dec 28, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/the-nansh0u-campaign-hackers-arsenal-grows-stronger)

### 📄 Web Skimming Is an Old Threat with New Economics



**📅 Dec 28, 2026** • **📰 Linode Blog**

[**🔗 Read more**](https://www.akamai.com/blog/security/2026/dec/web-skimming-old-threat-new-economics)

### 📄 AWS Quick brings Flows automation, research, upgraded agents, and a new web experience to AWS GovCloud (US-West)

AWS Quick Flows, research, and upgraded chat agents are now available in the AWS GovCloud (US-West) Region. This launch builds on the dashboards, chat agents, and data Q&A that Quick customers in AWS 

**📅 Dec 28, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-flows-govcloud-west/)

### 📄 Amazon EC2 M8a instances now available in the Europe (London) Region

Starting today, general-purpose Amazon EC2 M8a instances are available in the AWS Europe (London) Region. M8a instances are powered by 5th Gen AMD EPYC processors (formerly code named Turin) with a ma

**📅 Dec 24, 2026** • **📰 CloudFormation Updates**

[**🔗 Read more**](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ec2-m8a-europe-london/)

### 📄 Platform Engineering Explained: Tools, DevOps & IDPs

Learn what platform engineering is, how it differs from DevOps, which tools support an internal developer platform, and how to measure adoption. | Blog

**📅 Dec 24, 2026** • **📰 Harness Blog**

[**🔗 Read more**](https://www.harness.io/blog/platform-engineering-explained)

### 📄 Beyond prefill-decode: scaling open-weight multimodal LLMs with TEPD disaggregation

Standard prefill-decode disaggregation falls short for serving multimodal LLMs at scale. Here’s how we disaggregated the tokenizer and vision encoder to enable more efficient routing and greater throu

**📅 Dec 23, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/tepd-disaggregation/)

### 📄 A Penny for Your Bots

If you’re reading this, chances are great that you’re building something that we think you should build on a Sprite. Fly.io people are now running our company and personal projects on Sprites 2 and—ye

**📅 Dec 23, 2026** • **📰 Fly.io Blog**

[**🔗 Read more**](https://fly.io/blog/a-penny-for-your-bots/)

### 📄 Introducing Autonomous WAF: The attack is in the pattern

AI agents probe applications with requests that look harmless one at a time. Autonomous WAF watches how a zone's traffic behaves over minutes, spots attack campaigns and anomalies, and recommends a ru

**📅 Dec 22, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/autonomous-waf/)

### 📄 How we built UDP flood protection for Cloudflare Realtime

Cloudflare Realtime powers global, high-performance real-time products. After a traffic burst caused an incident in 2025, we built our own anti-DoS protection using eBPF socket filters at the edge.

**📅 Dec 22, 2026** • **📰 Cloudflare Blog**

[**🔗 Read more**](https://blog.cloudflare.com/dos-protection-stun-turn/)

---

## 📰 Misc

### 📄 Visual Studio Code 1.152 (Insiders)

Learn what's new in Visual Studio Code 1.152 (Insiders) Read the full article

**📅 Jan 6, 2027** • **📰 VS Code Blog**

[**🔗 Read more**](https://code.visualstudio.com/updates/v1_152)

### 📄 OpenSSH packed more than a year’s worth of changes into 10 weeks — with help from AI

In the nearly three months since OpenSSH 10.6 came out, the project’s maintainers say they’ve committed more changes to the The post OpenSSH packed more than a year’s worth of changes into 10 weeks — 

**📅 Dec 28, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/openssh-ai-vulnerability-scanner/)

### 📄 Best of 2026: Developers Using Anthropic Claude Code Hit by Token Drain Crisis

Anthropic’s Claude Code users report Max tier quotas exhausting in under 20 minutes. Explore the "Cache-22" of prompt caching, session limits, and why AI coding "opacity" is stalling developer workflo

**📅 Dec 28, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/best-of-2026-claude-code-quota-limits-usage-problems)

### 📄 Human code review may not survive 2027

AI agents now write code faster than people can read it. Engineering leaders expect automated checks to take over, leaving humans to decide what's worth building. The post Human code review may not su

**📅 Dec 28, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/human-code-review-2027/)

### 📄 Best of 2026: DevOps: The Never-Ending Story

A reflective take from Alan on why DevOps endures, adapts, and remains a human-centered practice in an era of platforms and AI.

**📅 Dec 28, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/best-of-2026-devops-the-never-ending-story)

### 📄 ReSharper 2026.3.2.1 Is Here!

Is it just us, or does the version number look like a New Year’s countdown? 2026 → 3…2…1 → 2027! 🎉 With the holiday break just around the corner, here’s a closer look at how our last update of 2026 i

**📅 Dec 28, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/dotnet/2026/12/28/resharper-2026-3-2-1/)

### 📄 Best of 2026: SpaceXAI’s Grok 4.5 Undercuts Anthropic and OpenAI on Coding Agent Pricing

SpaceXAI's Grok 4.5 undercuts Opus 4.8 on price, matching it on key coding benchmarks, and adds new safeguards against cybersecurity risks.

**📅 Dec 27, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/best-of-2026-spacexais-grok-4-5-undercuts-anthropic-and-openai-on-coding-agent-pricing)

### 📄 Best of 2026: Google CEO Says 75% of New Code is AI-Generated

Editor’s note: Originally published April 29, 2026, this was one of DevOps.com’s most-read stories of the year. The era of the “human-only” software engineer is rapidly receding into the rearview mirr

**📅 Dec 27, 2026** • **📰 DevOps.com**

[**🔗 Read more**](https://devops.com/best-of-2026-google-ceo-says-75-of-new-code-is-ai-generated)

### 📄 Perplexity’s AI agents audit its code every morning — session switching is now 37% faster

While investigating the reason why Perplexity’s web app was running slower in Safari, one of the company’s coding agents exposed The post Perplexity’s AI agents audit its code every morning — session 

**📅 Dec 26, 2026** • **📰 The New Stack**

[**🔗 Read more**](https://thenewstack.io/perplexity-agents-faster-sessions/)

### 📄 Small Talk With Andrew Tolesnikov, Founder of Soul Studios

What is Small Talk? Small Talk is our short Q&A with founders from the JetBrains Startup Program. They answer a handful of questions in their own words about what they’re building, why they started, a

**📅 Dec 23, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/startups/2026/12/small-talk-soul-studios/)

### 📄 What’s Fixed and Improved in PyCharm 2026.3.1

PyCharm 2026.3.1 is here! The first bug-fix release for PyCharm 2026.3 includes hundreds of fixes and improvements, with a particular focus on performance, Django support, type inference, and more rel

**📅 Dec 22, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/pycharm/2026/12/what-s-fixed-and-improved-in-pycharm-2026-3-1/)

### 📄 Datalore 2026.5: Agentic AI Chats, Data Apps, SharePoint and OneDrive Integration, and More

Datalore 2026.5 introduces agentic AI chats and Data Apps. AI chats let you explore data and build notebooks, reports, and apps outside of a single notebook. Data Apps let you host web applications in

**📅 Dec 22, 2026** • **📰 JetBrains Blog**

[**🔗 Read more**](https://blog.jetbrains.com/datalore/2026/12/22/datalore-2026-5/)
