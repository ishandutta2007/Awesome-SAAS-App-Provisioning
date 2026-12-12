# Awesome-SAAS-App-Provisioning

## Top SaaS App Provisioning Ecosystem 🚀

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-SAAS-App-Provisioning/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-SAAS-App-Provisioning?style=flat-square&logo=github&label=Stars" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-SAAS-App-Provisioning/forks"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-SAAS-App-Provisioning?style=flat-square&logo=github&label=Forks" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-SAAS-App-Provisioning/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-SAAS-App-Provisioning?style=flat-square&logo=github&label=Issues" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-SAAS-App-Provisioning/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-SAAS-App-Provisioning?style=flat-square&label=License" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  📋

*Focused on Automated User Onboarding/Offboarding, SCIM 2.0 Provisioning, Identity Governance & Administration (IGA), Self-Service App Catalogs, Role-Based Access & License Reclamation*  🔐

**Last updated: December 2026** 📅

---

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SaaS App Provisioning**. These systems automate the end-to-end user identity lifecycle across cloud and SaaS applications—synchronizing HRIS joiner/mover/leaver events with SCIM 2.0/API provisioning, enforcing role-based group assignments, powering self-service employee app request portals, and reclaiming unused licenses upon offboarding.

---

**Examples** include Deel Software Provisioning, Rippling App Management, Okta Lifecycle Management, BetterCloud, Torii, Zluri, Josys, Lumos, Productiv, and JumpCloud (the category leaders).

---

**Open-source emphasis**: Dedicated commercial SaaS Management Platforms rely on proprietary vendor connectors, so this section is heavily expanded with every major active open-source project for Identity Governance & Administration (IGA), SCIM-capable Identity Providers (IdPs), open-source SCIM server/gateway libraries, self-service app request & approval portals, and zero-touch HR-to-SaaS workflow engines — ideal for IT administrators, IAM architects, People Ops engineers, and DevSecOps teams.

---

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)
- [Support](#support)

---

## Sector Overview & Market Dynamics 📊

The **SaaS Management & Identity Provisioning** market is estimated at **$12.4B (2024)** growing to **$34.8B by 2030** (CAGR ~18.7%). The sector is **moderately concentrated** — the top 5 vendors (Okta, Rippling, Deel, BetterCloud, JumpCloud) control ~55% of enterprise revenue, but a long tail of 50+ specialized players (Zluri, Torii, Lumos, Josys, Productiv) and vibrant open-source alternatives prevent winner-take-all dynamics. Buyers benefit from healthy competition across HRIS-integrated provisioning, SaaSOps automation, and identity governance.

---

## SaaS/Hosted Platforms 🏢

| Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|--------------------------|-----------------------------------|-------------|
| **[Okta Lifecycle Management](https://okta.com)** | $4/user/mo (Lifecycle Management add-on) + Okta Workforce Identity base | 30-day free trial, up to 100 users | **$2.4B ARR (FY24)**, $13.5B market cap | Enterprise identity provisioning engine automating joiner-mover-leaver (JML) workflows via SCIM 2.0, HR-as-a-Master integrations, and dynamic group rules. |
| **[Rippling App Management](https://rippling.com)** | $8/user/mo (Rippling IT + App Management) | 30-day free trial, full platform access | **$500M+ ARR (2024 est.)**, $13.4B valuation (2023) | Unified workforce and IT platform automating zero-touch SaaS account creation, permission groups, and immediate offboarding triggered directly from Rippling's Employee Graph. |
| **[Deel (Deel IT & Software Provisioning)](https://deel.com)** | $12/user/mo (Deel IT) + $299/mo base | 30-day free trial, up to 50 users | **$500M+ ARR (2024 est.)**, $12B valuation (2023) | Global HRIS-connected IT and SaaS provisioning platform automating app access, role-based license assignment, and instant offboarding for employees and international contractors. |
| **[JumpCloud](https://jumpcloud.com)** | $9/user/mo (Core) + $3/user/mo (Provisioning add-on) | **Free forever**: up to 10 users, 10 devices, 5 apps | **$150M+ ARR (2024 est.)**, $2.56B valuation (2022) | Open directory platform offering automated SCIM/LDAP/SAML user provisioning, attribute-based group synchronization, and cross-platform device onboarding from one console. |
| **[BetterCloud](https://bettercloud.com)** | $15/user/mo (Platform) | 14-day free trial, up to 100 users | **$100M+ ARR (2024 est.)**, $1.1B valuation (2021) | Leading SaaS Operations (SaaSOps) platform providing granular no-code onboarding/offboarding workflows, file ownership transfers, and group management across Google Workspace, Microsoft 365, and Slack. |
| **[Zluri](https://zluri.com)** | $12/user/mo (SMP Platform) | 14-day free trial, up to 50 apps discovered | **$50M+ ARR (2024 est.)**, $300M valuation (2022) | SaaS Management Platform (SMP) and Identity Governance suite featuring automated onboarding playbooks, self-service app catalogs, and instant offboarding revocations. |
| **[Torii](https://toriihq.com)** | $10/user/mo (Platform) | 14-day free trial, up to 100 users | **$40M+ ARR (2024 est.)**, $200M valuation (2022) | Distributed SaaS management platform discovering sanctioned and Shadow IT apps while automating multi-step user provisioning, license reclamation, and renewal workflows. |
| **[Lumos](https://lumos.com)** | $8/user/mo (Platform) | 30-day free trial, up to 50 users | **$25M+ ARR (2024 est.)**, $150M valuation (2023) | Autonomous Identity and AppStore platform enabling employees to request SaaS apps via Slack/Teams with automated manager approvals, time-bound access, and SCIM provisioning. |
| **[Josys](https://josys.com)** | $7/user/mo (Platform) | 30-day free trial, up to 100 users | **$20M+ ARR (2024 est.)**, $120M valuation (2023) | Unified IT device and SaaS lifecycle management platform streamlining account provisioning, Shadow IT detection, and employee offboarding across global teams. |
| **[Productiv](https://productiv.com)** | $5/user/mo (Intelligence) + $3/user/mo (Provisioning) | 30-day free trial, up to 200 users | **$30M+ ARR (2024 est.)**, $400M valuation (2021) | SaaS Intelligence platform uniting feature-level license utilization telemetry with automated deprovisioning workflows to reclaim underused SaaS seats. |

> **Sorting**: By company size (Revenue/Valuation) descending — largest enterprises first.

---

## Open-Source GitHub Projects 🌟

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Keycloak (`keycloak/keycloak`)](https://github.com/keycloak/keycloak)** | [![GitHub Repo stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social)](https://github.com/keycloak/keycloak/stargazers) | CNCF incubating open-source Identity and Access Management server supporting federated HR/LDAP user sync, group-based role mapping, SSO, and event listeners for provisioning. |
| **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** | [![GitHub Repo stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social)](https://github.com/n8n-io/n8n/stargazers) | Fair-code/open-source workflow automation platform (BetterCloud/Torii automation alternative) with 400+ SaaS integrations for zero-touch onboarding/offboarding playbooks triggered by HRIS webhooks. |
| **[authentik (`goauthentik/authentik`)](https://github.com/goauthentik/authentik)** | [![GitHub Repo stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social)](https://github.com/goauthentik/authentik/stargazers) | Modern, flexible open-source Identity Provider featuring an employee application portal, outbound SCIM 2.0 provisioning, LDAP/SAML/OIDC, and visual policy flows. |
| **[Snipe-IT (`grokability/snipe-it`)](https://github.com/grokability/snipe-it)** | [![GitHub Repo stars](https://img.shields.io/github/stars/grokability/snipe-it?style=social)](https://github.com/grokability/snipe-it/stargazers) | Leading open-source IT Asset Management (ITAM) system tracking software license seats, SaaS seat assignments, renewal dates, and employee hardware onboarding/offboarding. |
| **[ZITADEL (`zitadel/zitadel`)](https://github.com/zitadel/zitadel)** | [![GitHub Repo stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social)](https://github.com/zitadel/zitadel/stargazers) | Cloud-native open-source identity infrastructure written in Go with event-sourced lifecycle actions, webhooks, delegated org administration, and OIDC/SAML app management. |
| **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** | [![GitHub Repo stars](https://img.shields.io/github/stars/temporalio/temporal?style=social)](https://github.com/temporalio/temporal/stargazers) | Durable execution platform ideal for orchestrating reliable, fault-tolerant multi-step employee onboarding and offboarding sagas across dozens of external SaaS APIs. |
| **[Appsmith (`appsmithorg/appsmith`)](https://github.com/appsmithorg/appsmith)** | [![GitHub Repo stars](https://img.shields.io/github/stars/appsmithorg/appsmith?style=social)](https://github.com/appsmithorg/appsmith/stargazers) | Open-source low-code internal tool builder used to assemble Lumos-style self-service employee AppStores, software request portals, and manager approval dashboards. |
| **[MidPoint (`Evolveum/midpoint`)](https://github.com/Evolveum/midpoint)** | [![GitHub Repo stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social)](https://github.com/Evolveum/midpoint/stargazers) | Flagship enterprise-grade open-source Identity Governance and Administration (IGA) platform automating HR-driven joiner/mover/leaver provisioning, role mining, and SCIM/LDAP/REST connectors. |
| **[Nango (`NangoHQ/nango`)](https://github.com/NangoHQ/nango)** | [![GitHub Repo stars](https://img.shields.io/github/stars/NangoHQ/nango?style=social)](https://github.com/NangoHQ/nango/stargazers) | Open-source unified OAuth and API integration infrastructure supporting 250+ SaaS providers—simplifying custom user provisioning, directory sync, and license auditing. |
| **[Teleport Community Edition (`gravitational/teleport`)](https://github.com/gravitational/teleport)** | [![GitHub Repo stars](https://img.shields.io/github/stars/gravitational/teleport?style=social)](https://github.com/gravitational/teleport/stargazers) | Open-source zero-trust infrastructure access platform automating just-in-time, time-bound access requests and SSO-synced provisioning for SSH, Kubernetes, and databases. |
| **[Apache Syncope (`apache/syncope`)](https://github.com/apache/syncope)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/syncope?style=social)](https://github.com/apache/syncope/stargazers) | Mature Apache top-level open-source digital identity management and provisioning engine orchestrating user lifecycles, approval workflows, and synchronization across SaaS and on-prem targets. |
| **[Vaultwarden (`dani-garcia/vaultwarden`)](https://github.com/dani-garcia/vaultwarden)** | [![GitHub Repo stars](https://img.shields.io/github/stars/dani-garcia/vaultwarden?style=social)](https://github.com/dani-garcia/vaultwarden/stargazers) | Self-hosted open-source enterprise password vault supporting SCIM/LDAP group sync and shared team collections for SaaS apps that lack native SSO/SCIM. |
| **[Budibase (`Budibase/budibase`)](https://github.com/Budibase/budibase)** | [![GitHub Repo stars](https://img.shields.io/github/stars/Budibase/budibase?style=social)](https://github.com/Budibase/budibase/stargazers) | Open-source low-code internal tool builder for assembling self-service employee AppStores, software request portals, and approval dashboards. |
| **[Steampipe (`turbot/steampipe`)](https://github.com/turbot/steampipe)** | [![GitHub Repo stars](https://img.shields.io/github/stars/turbot/steampipe?style=social)](https://github.com/turbot/steampipe/stargazers) | Open-source zero-ETL SQL query engine enabling IT teams to audit active SaaS user seats, inactive accounts, and permissions across Google Workspace, GitHub, Slack, and AWS. |
| **[Gluu / Janssen Project (`JanssenProject/jans`)](https://github.com/JanssenProject/jans)** | [![GitHub Repo stars](https://img.shields.io/github/stars/JanssenProject/jans?style=social)](https://github.com/JanssenProject/jans/stargazers) | Linux Foundation cloud-native open-source IAM platform implementing native SCIM 2.0 user/group provisioning APIs alongside OAuth 2.0, OIDC, and FAPI. |
| **[Camunda Platform / Zeebe (`camunda/camunda`)](https://github.com/camunda/camunda)** | [![GitHub Repo stars](https://img.shields.io/github/stars/camunda/camunda?style=social)](https://github.com/camunda/camunda/stargazers) | Open-source BPMN workflow orchestration engine suited for building auditable multi-stage app access approval chains and timed temporary access revocation. |
| **[SCIM2-Server / Apache SCIMple (`apache/directory-scimple`)](https://github.com/apache/directory-scimple)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/directory-scimple?style=social)](https://github.com/apache/directory-scimple/stargazers) | Official Apache open-source Java/Jakarta EE implementation of the RFC 7643/7644 SCIM 2.0 protocol for building standardized SaaS user provisioning endpoints. |
| **[SailPoint / ConnId Framework (`Evolveum/ConnId`)](https://github.com/Evolveum/ConnId)** | [![GitHub Repo stars](https://img.shields.io/github/stars/Evolveum/ConnId?style=social)](https://github.com/Evolveum/ConnId/stargazers) | Open-source identity connector framework providing dozens of pre-built provisioning adapters for Active Directory, LDAP, Google Workspace, Microsoft 365, databases, and CSV/HR feeds. |
| **[GLPI (`glpi-project/glpi`)](https://github.com/glpi-project/glpi)** | [![GitHub Repo stars](https://img.shields.io/github/stars/glpi-project/glpi?style=social)](https://github.com/glpi-project/glpi/stargazers) | Enterprise-grade open-source ITSM and IT Asset Management platform featuring a self-service employee request catalog, approval workflows, and software license tracking. |
| **[Frappe HR (`frappe/hrms`)](https://github.com/frappe/hrms)** | [![GitHub Repo stars](https://img.shields.io/github/stars/frappe/hrms?style=social)](https://github.com/frappe/hrms/stargazers) | Open-source HRIS platform serving as the authoritative employee source of truth emitting joiner/mover/leaver webhooks to trigger downstream SaaS app provisioning. |
| **[Odoo HR (`odoo/odoo`)](https://github.com/odoo/odoo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/odoo/odoo?style=social)](https://github.com/odoo/odoo/stargazers) | Open-source ERP/HRIS platform serving as the authoritative employee source of truth emitting joiner/mover/leaver webhooks to trigger downstream SaaS app provisioning. |
| **[scim2-models & scim2-client (`python-scim/scim2-client`)](https://github.com/python-scim/scim2-client)** | [![GitHub Repo stars](https://img.shields.io/github/stars/python-scim/scim2-client?style=social)](https://github.com/python-scim/scim2-client/stargazers) | Modern open-source Python SCIM 2.0 client and Pydantic schema library enabling IT teams to automate user/group provisioning against any SCIM-compliant SaaS API. |
| **[LLDAP (`lldap/lldap`)](https://github.com/lldap/lldap)** | [![GitHub Repo stars](https://img.shields.io/github/stars/lldap/lldap?style=social)](https://github.com/lldap/lldap/stargazers) | Lightweight open-source LDAP directory centralizing user groups across internal and SaaS tools — perfect for small-to-mid teams. |
| **[FreeIPA (`freeipa/freeipa`)](https://github.com/freeipa/freeipa)** | [![GitHub Repo stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social)](https://github.com/freeipa/freeipa/stargazers) | Enterprise open-source LDAP/Kerberos directory with identity management, trust relationships, and certificate authority. |
| **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com/intuitem/ciso-assistant-community)** | [![GitHub Repo stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social)](https://github.com/intuitem/ciso-assistant-community/stargazers) | Open-source GRC platform for tracking SOC 2 and ISO 27001 onboarding/offboarding audit evidence and periodic user access certifications. |
| **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** | [![GitHub Repo stars](https://img.shields.io/github/stars/osquery/osquery?style=social)](https://github.com/osquery/osquery/stargazers) | Open-source endpoint visibility platform for discovering unsanctioned desktop apps and browser extensions so IT can bring Shadow IT into managed provisioning. |
| **[Fleet (`fleetdm/fleet`)](https://github.com/fleetdm/fleet)** | [![GitHub Repo stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social)](https://github.com/fleetdm/fleet/stargazers) | Open-source osquery fleet manager for discovering and managing unsanctioned software across endpoints. |

> **Sorting**: By GitHub_Stars (descending) — most popular projects first. Each Stars_Badge links directly to the project's stargazers page.

---

## How to Contribute 🤝

1. Fork this repository
2. Add your entry in the appropriate section (SaaS or Open-Source)
3. Keep descriptions factual, concise, and link to official sites
4. For SaaS: include pricing, free tier/trial details, and company size
5. For Open-Source: include the Stars_Badge (auto-updated via shields.io)
6. Submit a Pull Request

---

## Disclaimer ⚠️

This list is curated for informational purposes only. Pricing, features, and company metrics change frequently. Always verify details on vendor websites before making purchasing decisions. Inclusion does not imply endorsement.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-SAAS-App-Provisioning&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-SAAS-App-Provisioning&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-SAAS-App-Provisioning&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-SAAS-App-Provisioning&type=date&legend=top-left)

---

## Support ❤️

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite tools
- 📢 **Sharing** with your team and network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and growing! Thank you! 🙏

---

> *Generated with ❤️ for the DevOps, IAM, and IT communities*
