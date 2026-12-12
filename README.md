# Awesome-SAAS-App-Provisioning

# Top SaaS App Provisioning Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Automated User Onboarding/Offboarding, SCIM 2.0 Provisioning, Identity Governance & Administration (IGA), Self-Service App Catalogs, Role-Based Access & License Reclamation*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SaaS App Provisioning**. These systems automate the end-to-end user identity lifecycle across cloud and SaaS applications—synchronizing HRIS joiner/mover/leaver events with SCIM 2.0/API provisioning, enforcing role-based group assignments, powering self-service employee app request portals, and reclaiming unused licenses upon offboarding.

**Examples** include Deel Software Provisioning, Rippling App Management, Okta Lifecycle Management, BetterCloud, Torii, Zluri, Josys, Lumos, Productiv, and JumpCloud (the category leaders).

**Open-source emphasis**: Dedicated commercial SaaS Management Platforms rely on proprietary vendor connectors, so this section is heavily expanded with every major active open-source project for Identity Governance & Administration (IGA), SCIM-capable Identity Providers (IdPs), open-source SCIM server/gateway libraries, self-service app request & approval portals, and zero-touch HR-to-SaaS workflow engines — ideal for IT administrators, IAM architects, People Ops engineers, and DevSecOps teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Deel (Deel IT & Software Provisioning)](https://deel.com)**  
  Global HRIS-connected IT and SaaS provisioning platform automating app access, role-based license assignment, and instant offboarding for employees and international contractors.

- **[Rippling App Management](https://rippling.com)**  
  Unified workforce and IT platform automating zero-touch SaaS account creation, permission groups, and immediate offboarding triggered directly from Rippling's Employee Graph.

- **[Okta Lifecycle Management](https://okta.com)**  
  Enterprise identity provisioning engine automating joiner-mover-leaver (JML) workflows via SCIM 2.0, HR-as-a-Master integrations, and dynamic group rules.

- **[BetterCloud](https://bettercloud.com)**  
  Leading SaaS Operations (SaaSOps) platform providing granular no-code onboarding/offboarding workflows, file ownership transfers, and group management across Google Workspace, Microsoft 365, and Slack.

- **[Torii](https://toriihq.com)**  
  Distributed SaaS management platform discovering sanctioned and Shadow IT apps while automating multi-step user provisioning, license reclamation, and renewal workflows.

- **[Zluri](https://zluri.com)**  
  SaaS Management Platform (SMP) and Identity Governance suite featuring automated onboarding playbooks, self-service app catalogs, and instant offboarding revocations.

- **[Josys](https://josys.com)**  
  Unified IT device and SaaS lifecycle management platform streamlining account provisioning, Shadow IT detection, and employee offboarding across global teams.

- **[Lumos](https://lumos.com)**  
  Autonomous Identity and AppStore platform enabling employees to request SaaS apps via Slack/Teams with automated manager approvals, time-bound access, and SCIM provisioning.

- **[Productiv](https://productiv.com)**  
  SaaS Intelligence platform uniting feature-level license utilization telemetry with automated deprovisioning workflows to reclaim underused SaaS seats.

- **[JumpCloud](https://jumpcloud.com)**  
  Open directory platform offering automated SCIM/LDAP/SAML user provisioning, attribute-based group synchronization, and cross-platform device onboarding from one console.

## Open-Source GitHub Projects

- **[MidPoint (`Evolveum/midpoint`)](https://github.com)**  
  Flagship enterprise-grade open-source Identity Governance and Administration (IGA) platform automating HR-driven joiner/mover/leaver provisioning, role mining, and SCIM/LDAP/REST connectors.

- **[Apache Syncope (`apache/syncope`)](https://github.com)**  
  Mature Apache top-level open-source digital identity management and provisioning engine orchestrating user lifecycles, approval workflows, and synchronization across SaaS and on-prem targets.

- **[authentik (`goauthentik/authentik`)](https://github.com)**  
  Modern, flexible open-source Identity Provider featuring an employee application portal, outbound SCIM 2.0 provisioning, LDAP/SAML/OIDC, and visual policy flows.

- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  
  CNCF incubating open-source Identity and Access Management server supporting federated HR/LDAP user sync, group-based role mapping, SSO, and event listeners for provisioning.

- **[ZITADEL (`zitadel/zitadel`)](https://github.com)**  
  Cloud-native open-source identity infrastructure written in Go with event-sourced lifecycle actions, webhooks, delegated org administration, and OIDC/SAML app management.

- **[Gluu / Janssen Project (`JanssenProject/jans`)](https://github.com)**  
  Linux Foundation cloud-native open-source IAM platform implementing native SCIM 2.0 user/group provisioning APIs alongside OAuth 2.0, OIDC, and FAPI.

- **[SCIM2-Server / PySCIM / Apache SCIMple (`apache/directory-scimple`)](https://github.com)**  
  Official Apache open-source Java/Jakarta EE implementation of the RFC 7643/7644 SCIM 2.0 protocol for building standardized SaaS user provisioning endpoints.

- **[scim2-models & scim2-client (`python-scim/scim2-client`)](https://github.com)**  
  Modern open-source Python SCIM 2.0 client and Pydantic schema library enabling IT teams to automate user/group provisioning against any SCIM-compliant SaaS API.

- **[SailPoint / ConnId Framework (`Evolveum/ConnId`)](https://github.com)**  
  Open-source identity connector framework providing dozens of pre-built provisioning adapters for Active Directory, LDAP, Google Workspace, Microsoft 365, databases, and CSV/HR feeds.

- **[Snipe-IT (`grokability/snipe-it`)](https://github.com)**  
  Leading open-source IT Asset Management (ITAM) system tracking software license seats, SaaS seat assignments, renewal dates, and employee hardware onboarding/offboarding.

- **[GLPI (`glpi-project/glpi`)](https://github.com)**  
  Enterprise-grade open-source ITSM and IT Asset Management platform featuring a self-service employee request catalog, approval workflows, and software license tracking.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Fair-code/open-source workflow automation platform (BetterCloud/Torii automation alternative) with 400+ SaaS integrations for zero-touch onboarding/offboarding playbooks triggered by HRIS webhooks.

- **[Camunda Platform / Zeebe (`camunda/camunda`)](https://github.com)**  
  Open-source BPMN workflow orchestration engine suited for building auditable multi-stage app access approval chains and timed temporary access revocation.

- **[Temporal (`temporalio/temporal`)](https://github.com)**  
  Durable execution platform ideal for orchestrating reliable, fault-tolerant multi-step employee onboarding and offboarding sagas across dozens of external SaaS APIs.

- **[Nango (`NangoHQ/nango`)](https://github.com)**  
  Open-source unified OAuth and API integration infrastructure supporting 250+ SaaS providers—simplifying custom user provisioning, directory sync, and license auditing.

- **[Appsmith (`appsmithorg/appsmith`) & Budibase (`Budibase/budibase`)](https://github.com)**  
  Open-source low-code internal tool builders used to assemble Lumos-style self-service employee AppStores, software request portals, and manager approval dashboards.

- **[Steampipe (`turbot/steampipe`)](https://github.com)**  
  Open-source zero-ETL SQL query engine enabling IT teams to audit active SaaS user seats, inactive accounts, and permissions across Google Workspace, GitHub, Slack, and AWS.

- **[Frappe HR (`frappe/hrms`) & Odoo HR (`odoo/odoo`)](https://github.com)**  
  Open-source HRIS platforms serving as the authoritative employee source of truth emitting joiner/mover/leaver webhooks to trigger downstream SaaS app provisioning.

- **[Teleport Community Edition (`gravitational/teleport`)](https://github.com)**  
  Open-source zero-trust infrastructure access platform automating just-in-time, time-bound access requests and SSO-synced provisioning for SSH, Kubernetes, and databases.

- **[Vaultwarden (`dani-garcia/vaultwarden`)](https://github.com)**  
  Self-hosted open-source enterprise password vault supporting SCIM/LDAP group sync and shared team collections for SaaS apps that lack native SSO/SCIM.

### Additional Strong Open-Source Options

- **[LLDAP (`lldap/lldap`) & FreeIPA (`freeipa/freeipa`)](https://github.com)** for lightweight and enterprise open-source LDAP/Kerberos directories centralizing user groups across internal and SaaS tools.
- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)** for tracking SOC 2 and ISO 27001 onboarding/offboarding audit evidence and periodic user access certifications.
- **[osquery (`osquery/osquery`) & Fleet (`fleetdm/fleet`)](https://github.com)** for discovering unsanctioned desktop apps and browser extensions so IT can bring Shadow IT into managed provisioning.
