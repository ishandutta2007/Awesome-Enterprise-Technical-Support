# Awesome-Enterprise-Technical-Support

## Top Enterprise Technical Support Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Omnichannel Customer & Technical Support Desks, IT Service Management (ITSM), Incident Escalation & On-Call Paging, Self-Service Knowledge Bases, Live Chat & AI Support Agents*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Technical Support**. These support desks, ITSM suites, incident response engines, and self-service knowledge portals enable engineering and customer support teams to triage tickets across email, live chat, Slack/Teams, and APIs—enforcing SLA timers, correlating customer bugs with engineering issues, automating on-call escalations, and deflecting repetitive queries with AI-assisted knowledge bases.



**Examples** include Oracle My Oracle Support & Service, Zendesk, ServiceNow Customer Service & ITSM, Freshdesk (Freshworks), Atlassian Jira Service Management, Intercom, Salesforce Service Cloud, PagerDuty, DevRev, and Plain (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship omnichannel support & ticketing platforms (Chatwoot, Zammad, Frappe Helpdesk, Freescout, osTicket, UVdesk), enterprise ITSM & CMDB systems (GLPI, iTop), on-call incident response & status pages (Grafana OnCall, GoAlert, Keep, Uptime Kuma), and self-service knowledge bases & AI support agents (Outline, BookStack, Dify, Onyx) — ideal for support engineering leaders, SREs, IT service managers, and SaaS founders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Oracle My Oracle Support & Oracle Service](https://oracle.com)** | Enterprise technical support and customer service platform uniting omnichannel case management, knowledge bases, field service dispatch, and automated diagnostics. | Quote-based (no public list price; custom enterprise licensing) | No dedicated Service Cloud SaaS trial; OCI Free Tier offers $300 in credits for 30 days + Always Free small compute/20 GB DB limits | $67.4B annual revenue (FY2026) |
| **[Salesforce Service Cloud](https://salesforce.com)** | Enterprise customer service CRM uniting omnichannel case routing, Agentforce autonomous AI agents, knowledge management, field service, and Customer 360 context. | $25/user/month (Starter Suite) | 30-day free trial (sandbox with limited user seats & capped AI/data usage; no forever-free plan) | $41.53B annual revenue (FY2026; $45.31B TTM) |
| **[ServiceNow Customer Service Management & ITSM](https://servicenow.com)** | Enterprise service management platform connecting customer support cases directly to IT Operations, engineering problem management, CMDB assets, and automated workflows. | ~$70–$100+/fulfiller/month (Foundation estimate; custom multi-year quote) | No production free trial; free Personal Developer Instance (PDI) for learning/testing only (hibernates after 10 days inactivity, no business use) | $13.28B annual revenue (FY2025; $15.43B TTM) |
| **[Atlassian Jira Service Management (JSM)](https://atlassian.com)** | Collaborative IT and technical support desk bridging customer support queues directly with Jira Software engineering issues, Confluence knowledge bases, and incident management. | $21.50/agent/month (Standard) | Forever-free plan: up to 3 agents, unlimited portal customers, 2 GB storage, ~1,250 monthly automation steps | $6.57B annual revenue |
| **[Zendesk](https://zendesk.com)** | Industry-benchmark omnichannel customer and technical support SaaS uniting AI-powered ticketing, live chat, voice, SLA escalations, and Help Center knowledge bases. | $19/agent/month billed annually ($25 monthly) for Support Team; $55/agent/month for Suite Team | 14-day free trial (defaults to Suite Professional features; no forever-free plan) | ~$2B ARR ($10.2B acquisition valuation) |
| **[Freshdesk (by Freshworks)](https://freshworks.com)** | Cloud customer support and ticketing platform featuring Freddy AI triage, team collision detection, SLA management, community forums, and omnichannel messaging. | $19/agent/month billed annually (Growth); $29/agent/month for Freshdesk Omni | Free program capped at 1–2 agents (time-limited/restricted; lacks multi-product, custom roles, and advanced automation) | $838.8M annual revenue (FY2025; $1B+ ARR in 2026) |
| **[PagerDuty](https://pagerduty.com)** | Real-time digital operations and incident management platform automating on-call schedules, multi-channel escalation policies, AIOps alert grouping, and incident response. | $21/user/month billed annually ($25 monthly) for Professional | 14-day free trial; legacy free plan (up to 5 users, 1 schedule, 1 escalation policy, 100 SMS/phone alerts/mo) phased out for new signups | $492.5M annual revenue (FY2026) |
| **[Intercom](https://intercom.com)** | AI-first customer service and conversational support platform featuring the Fin AI Agent, embeddable product messengers, proactive product tours, and real-time inbox triage. | $29/seat/month billed annually ($39 monthly) for Essential + $0.99 per Fin AI resolution | 14-day free trial (no credit card required; no forever-free plan; 0 Lite seats on Essential) | ~$400M ARR ($3.6B Salesforce acquisition) |
| **[DevRev](https://devrev.ai)** | AI-native support and product engineering platform linking customer support tickets, product usage telemetry, and developer issues in a unified knowledge graph. | Free entry tier (Mini); Pro/Max/Enterprise via custom consumption-based quote | Forever-free Mini tier (basic conversational workflows, team search, mobile/desktop apps; metered AI agent & ticket volume limits) | ~$100M est. revenue ($1.15B valuation) |
| **[Plain](https://plain.com)** | Modern, API-first B2B technical support platform engineered for developer-focused companies with keyboard workflows, Slack/Discord/Teams threads, and custom customer cards. | $45/user/month billed annually ($55 monthly) for Foundation (up to 5 seats, 1,000 AI credits/mo) | 7-day free trial on all plans (no credit card required; unlimited free viewer seats; no forever-free plan) | $21M total funding (Series A; valuation undisclosed) |



## Open-Source GitHub Projects



- **[Chatwoot (`chatwoot/chatwoot`)](https://github.com)**  

  Flagship open-source omnichannel customer engagement and technical support platform (Zendesk/Intercom alternative) uniting live chat widgets, email, WhatsApp, Slack, API channels, macros, and Help Center portals.



- **[Zammad (`zammad/zammad`)](https://github.com)**  

  Enterprise-grade open-source helpdesk and technical support ticketing system written in Ruby and TypeScript featuring full-text search, granular SLA escalation rules, customer organization profiles, and telephony integration.



- **[Frappe Helpdesk (`frappe/helpdesk`)](https://github.com)**  

  Modern, fast open-source customer service ticketing system built with Vue and Frappe Framework offering SLA policies, automated ticket assignment, knowledge base articles, and ERPNext/Frappe CRM integration.



- **[FreeScout (`freescout-help-desk/freescout`)](https://github.com)**  

  Ultra-lightweight, self-hosted open-source PHP/Laravel shared inbox and helpdesk (Help Scout alternative) featuring seamless email threading, collision detection, saved replies, and mobile apps.



- **[GLPI (`glpi-project/glpi`) & iTop (`Combodo/iTop`)](https://github.com)**  

  Industry-standard open-source IT Service Management (ITSM) and CMDB suites serving as comprehensive ServiceNow and Jira Service Management alternatives for incident, problem, change, and asset management.



- **[osTicket (`osTicket/osTicket`)](https://github.com)**  

  Battle-tested, widely deployed open-source support ticketing system routing email, web forms, and API inquiries into structured queues with custom forms, SLAs, and agent collision avoidance.



- **[UVdesk (`uvdesk/community-skeleton`)](https://github.com)**  

  Open-source e-commerce and enterprise helpdesk ticketing system built on Symfony PHP offering automated mailbox workflows, knowledge bases, and multi-channel customer support.



- **[Grafana OnCall (`grafana/oncall`)](https://github.com)**  

  Developer-first open-source incident response and on-call management engine (PagerDuty/Opsgenie alternative) supporting multi-step escalation chains, Slack/Telegram/SMS/phone alerts, and alert grouping.



- **[GoAlert (`target/goalert`)](https://github.com)**  

  Enterprise open-source on-call scheduling, automated escalation, and incident notification platform created at Target delivering voice, SMS, email, and webhook paging.



- **[Keep (`keephq/keep`)](https://github.com)**  

  Modern open-source AIOps and alert correlation hub deduplicating, enriching, and routing alerts from Prometheus, Datadog, Sentry, and Grafana into support and SRE incident channels.



- **[Uptime Kuma (`louislam/uptime-kuma`) & Gatus (`TwiN/gatus`)](https://github.com)**  

  Popular open-source synthetic monitoring and public/private customer status-page platforms keeping users informed during technical incidents and scheduled maintenance.



- **[Cachet (`cachethq/cachet`) & Statping-ng (`statping-ng/statping-ng`)](https://github.com)**  

  Self-hosted open-source status page systems providing component health tracking, incident timeline updates, and subscriber webhook/email notifications.



- **[Outline (`outline/outline`) & BookStack (`BookStackApp/BookStack`)](https://github.com)**  

  Modern open-source knowledge bases and documentation portals ideal for hosting public/internal technical troubleshooting guides, runbooks, and self-service FAQs.



- **[Dify (`langgenius/dify`) & Onyx (`onyx-dot-app/onyx`)](https://github.com)**  

  Leading open-source AI agent and RAG platforms enabling technical support teams to deploy Intercom-Fin-style AI support bots grounded in product docs, GitHub issues, and past ticket resolutions.



- **[Plane (`makeplane/plane`) & Redmine (`redmine/redmine`)](https://github.com)**  

  Open-source engineering issue trackers integrated with support desks (DevRev/JSM style) to escalate verified customer bug reports directly into engineering sprints.



- **[Papercups (`papercups-io/papercups`) & Chaskiq (`chaskiq/chaskiq`)](https://github.com)**  

  Open-source conversational live-chat and customer messaging widgets built with Elixir/React and Ruby/React for real-time in-app technical support.



- **[RustDesk (`rustdesk/rustdesk`) & Apache Guacamole (`apache/guacamole`)](https://github.com)**  

  Open-source remote desktop and clientless browser gateway tools enabling technical support engineers to run secure remote screen-sharing and troubleshooting sessions.



- **[Fider (`getfider/fider`) & Astuto (`astuto/astuto`)](https://github.com)**  

  Clean, self-hosted open-source customer feedback and feature-request voting portals closing the loop between technical support teams and product roadmaps.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation engine connecting support ticket webhooks to CRM customer context, log lookups, AI auto-tagging, Slack escalations, and SLA breach alerts.



- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**
