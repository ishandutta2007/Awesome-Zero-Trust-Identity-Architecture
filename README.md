# Awesome-Zero-Trust-Identity-Architecture

## Top Zero Trust Identity Architecture Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Identity Providers, Policy Engines & Self-Hosted Zero Trust Access Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Identity Architecture**. These tools form the identity control plane of a Zero Trust model—verifying users, devices, and workloads explicitly, enforcing least-privilege access, and continuously evaluating risk signals before granting access to any resource [citation:7][citation:14].

**Examples** include Okta, Microsoft Entra ID, Cloudflare Access, Zscaler Private Access, Palo Alto Prisma Access, CrowdStrike Falcon Identity, Tailscale, Twingate, Beyond Identity, Silverfort, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the identity provider and policy engine layers**, though **commercial ITDR (Identity Threat Detection and Response) and adaptive risk engines remain proprietary**. **Keycloak** is the most widely deployed open-source IAM platform—SAML 2.0, OIDC, LDAP/AD federation, fine-grained authorization, and conditional authentication flows for adaptive MFA [citation:1][citation:5][citation:15]. **authentik** provides a modern IdP with visual access-control policies and Python expression policies for risk evaluation [citation:5][citation:15]. **Casdoor** offers a UI-first IAM platform supporting OAuth 2.0, OIDC, SAML, CAS, LDAP, SCIM, WebAuthn, and MFA—with Casbin-based policy authorization built in [citation:2]. **Octelium** is a self-hosted unified zero-trust access platform combining VPN-like client access over WireGuard/QUIC with clientless BeyondCorp access and per-request ABAC using CEL and OPA [citation:3][citation:10]. The gap versus SaaS is **managed ITDR, adaptive risk scoring, and enterprise-scale policy orchestration**—Okta ThreatInsight and Microsoft Entra ID Protection provide continuous identity risk evaluation that open-source tools approximate but do not fully replicate [citation:5][citation:8].

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Microsoft Entra ID](https://www.microsoft.com/en-us/security/business/identity-access/microsoft-entra-id)**  
  **Cloud identity control plane with Conditional Access as the policy engine**—evaluates user identity, device health, location, and risk signals at the time of access [citation:14]. **Strong authentication**: MFA rollout is foundational; Conditional Access gates access and provides remediation activities [citation:14]. **Single control plane**: put Entra ID in the path of every access request—SSO and consistent policy guardrails [citation:14]. **Critical guidance**: do not run multiple IAM solutions—duplication diminishes signals, allows bad actors to live in the shadows, and hurts user experience [citation:14]. **Best for**: Microsoft-centric enterprises wanting identity as the primary Zero Trust control plane—accepting that Conditional Access policies require careful design to avoid MFA fatigue [citation:14].

- **[Okta](https://www.okta.com/)**  
  **Identity and access management platform with adaptive MFA and risk signals**—**Okta ThreatInsight** provides identity threat detection; **Okta Identity Governance** adds access certification and lifecycle management [citation:8]. **Best for**: enterprises wanting a mature IAM platform with ITDR capabilities—accepting that full ITDR requires the Okta ThreatInsight add-on.

- **[Cloudflare Access](https://www.cloudflare.com/zero-trust/products/access/)**  
  **Identity-aware proxy for Zero Trust access**—evaluates identity, device posture, and context per request before granting access to internal applications. **Best for**: teams already on Cloudflare wanting clientless Zero Trust access to web applications—accepting that it is an access proxy, not a full IAM platform.

- **[Zscaler Private Access (ZPA)](https://www.zscaler.com/)**  
  **Zero Trust Network Access platform**—connects users to private applications without exposing them to the internet, enforcing identity and context-based policies. **Best for**: enterprises wanting ZTNA integrated with Zscaler's broader Zero Trust Exchange—accepting that it is a network access layer, not an identity provider.

- **[Palo Alto Prisma Access](https://www.paloaltonetworks.com/prisma/access)**  
  **SASE platform with ZTNA and identity-aware access**—enforces policy based on User-ID, App-ID, and Device-ID constructs. **Best for**: enterprises wanting ZTNA integrated with Prisma SASE—accepting that identity is one signal among many.

- **[CrowdStrike Falcon Identity Protection](https://www.crowdstrike.com/)**  
  **Identity threat detection and response**—detects credential theft, lateral movement, and privilege escalation using endpoint telemetry and behavioral analytics. **Best for**: organizations wanting ITDR integrated with endpoint protection—accepting that it is a detection platform, not an IdP.

- **[Tailscale](https://tailscale.com/)**  
  **WireGuard-based mesh networking with identity-provider authentication**—default-deny ACLs and device posture checks. **Best for**: teams wanting secure connectivity without a full IAM platform—accepting that it is an overlay network, not an identity provider.

- **[Twingate](https://www.twingate.com/)**  
  **Zero Trust access platform with Connectors and Clients**—no inbound ports, device posture, and JIT access policies. **Best for**: teams wanting client-based Zero Trust access—accepting that it is a network access layer, not an IdP.

- **[Beyond Identity](https://www.beyondidentity.com/)**  
  **Passwordless identity platform**—replaces passwords with cryptographic device-bound credentials. **Best for**: organizations wanting phishing-resistant passwordless authentication—accepting that it is an authentication factor, not a full IAM suite.

- **[Silverfort](https://www.silverfort.com/)**  
  **Unified identity protection platform**—extends MFA and Zero Trust policies to legacy and service accounts without agents. **Best for**: organizations needing to protect legacy systems and service accounts—accepting that it is an ITDR platform, not an IdP.

## Open-Source GitHub Projects

- **[Keycloak](https://github.com/keycloak/keycloak)**  
  **Industry-standard open-source IAM server**—**SAML 2.0, OIDC, LDAP/AD federation, fine-grained authorization, and admin audit logs** [citation:15]. **Conditional authentication flows**: supports adaptive MFA and WebAuthn [citation:5]. **CNCF incubating**: mature, widely deployed, with broad protocol support [citation:15]. **Best for**: teams wanting a proven, full-featured IdP with SAML/OIDC/LDAP—accepting that adaptive risk flows require custom configuration [citation:5].

- **[authentik](https://github.com/goauthentik/authentik)**  
  **Modern, flexible open-source IdP**—**visual access-control policies, Python expression policies, MFA enforcement, user flows, and modern directory integrations** [citation:5]. **SAML/OIDC/LDAP/RADIUS, SCIM provisioning, and forward-auth proxy governance** [citation:15]. **Best for**: teams wanting flexible, expression-based policy evaluation for risk-aware access decisions—accepting that it is a younger project than Keycloak [citation:5][citation:15].

- **[Casdoor](https://github.com/casdoor/casdoor)**  
  **UI-first IAM/SSO platform**—**OAuth 2.0, OIDC, SAML 2.0, CAS, LDAP, SCIM 2.0, WebAuthn, TOTP/MFA, and MCP** [citation:2]. **Casbin-based policy authorization**: ACL, RBAC, ABAC, and custom models built in [citation:2]. **Single Go binary plus a database**: no JVM, no operator, no cluster required [citation:2]. **Best for**: teams wanting an all-in-one IdP with a web console and policy-based authorization—accepting that it is not a headless library [citation:2].

- **[Octelium](https://github.com/octelium/octelium)**  
  **Self-hosted unified zero-trust secure access platform**—combines **VPN-like client access over WireGuard/QUIC with clientless BeyondCorp access** [citation:3][citation:10]. **Per-request ABAC** using **CEL and OPA**—policy-as-code, no "admin" user, zero standing privileges by default [citation:10]. **Fully open source**: no proprietary cloud control plane, no crippled demo version [citation:3][citation:10]. **Best for**: teams wanting a unified ZTNA/BeyondCorp platform that self-hosts on Kubernetes—accepting that it is a newer project [citation:3][citation:10].

- **[ZITADEL](https://github.com/zitadel/zitadel)**  
  **Cloud-native, multi-tenant open-source identity infrastructure**—written in Go with **immutable event-sourced audit trails, Passkeys/WebAuthn, and delegated B2B org administration** [citation:15]. **Combines AuthN, AuthZ, RBAC, multi-tenancy, and audit trails in a single binary** [citation:1]. **Best for**: teams wanting a modern, event-sourced IdP with strong auditability—accepting that it is a newer entrant [citation:1][citation:15].

- **[Ory Kratos](https://github.com/ory/kratos)**  
  **Cloud-native, headless open-source identity and user management**—handles authentication, MFA, WebAuthn, and customizable identity schemas [citation:15]. **Best for**: teams wanting a headless identity layer they can embed in custom applications—accepting that it is a library/stack, not a full UI [citation:8][citation:15].

- **[Authelia](https://github.com/authelia/authelia)**  
  **Open-source authentication and authorization server**—provides **2FA/WebAuthn and fine-grained access rules to reverse proxies** (Traefik, NGINX, Caddy) [citation:1][citation:15]. **Best for**: teams wanting forward-auth SSO for self-hosted services—accepting that it is an access proxy, not a full IdP [citation:1][citation:8].

- **[Casbin](https://github.com/casbin/casbin)**  
  **Powerful authorization library**—supports **ACL, RBAC, ABAC, and domain-tenant access models** with persistent policy adapters [citation:5][citation:15]. **Best for**: developers wanting to embed fine-grained authorization in applications—accepting that it is a library, not an IdP [citation:5][citation:15].

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)**  
  **General-purpose policy engine**—enables **context-aware risk evaluations, attribute-based access decisions, and decoupled auth rules** [citation:5]. **Best for**: teams wanting policy-as-code for access decisions—accepting that it is a decision engine, not an identity store [citation:5].

- **[Headscale](https://github.com/juanfont/headscale)**  
  **Self-hosted implementation of the Tailscale control server**—manages **peer-to-peer ACLs and device permissions** [citation:1]. **Best for**: teams wanting Tailscale-compatible mesh networking on their own infrastructure—accepting that it is a network control plane, not an IdP [citation:1][citation:5].

- **[HashiCorp Vault](https://github.com/hashicorp/vault)**  
  **Secrets management and privileged access platform**—dynamic credentials, encryption as a service, and fine-grained ACL policies [citation:1][citation:15]. **Best for**: teams wanting identity-based secrets management—accepting that it is a secrets engine, not an IdP [citation:1][citation:15].

- **[Teleport](https://github.com/gravitational/teleport)**  
  **Identity-native infrastructure access platform**—certificate-based **SSH, Kubernetes, database, and web access with RBAC** [citation:1][citation:8]. **Best for**: teams wanting certificate-based access to infrastructure—accepting that it is an access plane, not an IdP [citation:1][citation:8].

- **[NetBird](https://github.com/netbirdio/netbird)**  
  **Zero Trust networking platform**—combines **WireGuard-based mesh VPN with centralized access control policies and SSO integration** [citation:1][citation:15]. **Best for**: teams wanting self-hosted Zero Trust networking with SSO—accepting that it is a network overlay, not an IdP [citation:1][citation:15].

- **[HashiCorp Boundary](https://github.com/hashicorp/boundary)**  
  **Identity-based access management**—dynamic infrastructure access without managing SSH keys or VPN credentials [citation:1]. **Best for**: teams wanting just-in-time access to infrastructure—accepting that it is an access broker, not an IdP [citation:1].

### Additional Strong Open-Source Options

- **Pomerium** — Identity-aware proxy providing clientless access to internal web apps—per-request authorization against OIDC/SAML [citation:8]. **Best for**: teams wanting Zero Trust access to HTTP applications without a full IAM platform.
- **oauth2-proxy** — Reverse-proxy OIDC gate—lightweight forward-auth for self-hosted services [citation:8]. **Best for**: teams wanting simple OIDC authentication in front of existing reverse proxies.
- **Dex** — OIDC broker/federating IdP—connects multiple identity providers to applications expecting a single OIDC endpoint [citation:8]. **Best for**: teams needing to federate multiple IdPs behind one OIDC interface.
- **Kanidm** — Rust identity for Linux/infra—OIDC, LDAP, RADIUS, SSH keys [citation:8]. **Best for**: Linux-centric teams wanting a modern identity server with infrastructure protocols.
- **SPIRE** — Workload identity (SPIFFE)—issues cryptographic identities to workloads for mTLS [citation:8]. **Best for**: platform teams wanting workload identity without human SSO.
- **OpenBao** — Linux Foundation secrets and identity-based access engine—HashiCorp Vault fork with dynamic short-lived credentials [citation:15]. **Best for**: teams wanting a fully open-source Vault alternative.
- **SpiceDB / OpenFGA** — Zanzibar-inspired permissions databases—horizontally scalable fine-grained authorization [citation:15]. **Best for**: teams wanting relationship-based access control (ReBAC) at scale.

**Frameworks for building custom systems**: For **a full-featured IdP with SAML/OIDC/LDAP**, **Keycloak** is the industry standard with conditional authentication flows [citation:5][citation:15]. For **flexible expression-based policy evaluation**, **authentik** provides Python expression policies for risk-aware decisions [citation:5]. For **an all-in-one UI-first IdP with Casbin authorization**, **Casdoor** combines OAuth/OIDC/SAML/CAS/LDAP/SCIM with policy-based access control [citation:2]. For **unified ZTNA/BeyondCorp with per-request ABAC using CEL/OPA**, **Octelium** self-hosts on Kubernetes with no proprietary control plane [citation:3][citation:10]. For **forward-auth SSO for self-hosted services**, **Authelia** or **oauth2-proxy** provide lightweight OIDC gates [citation:1][citation:8]. For **policy-as-code authorization decisions**, **OPA** or **Casbin** provide the decision engines [citation:5][citation:15]. **No open-source project matches Okta ThreatInsight's or Microsoft Entra ID Protection's managed ITDR**—those are commercial risk engines that combine identity signals with threat intelligence and behavioral analytics [citation:5][citation:8].

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **No single open-source drop-in replacement exists for commercial RBA/ITDR platforms**: There is **no single universally adopted open-source replacement for Duo RBA, Silverfort, Okta Adaptive MFA, or Microsoft Entra ID Protection** [citation:5]. The open-source ecosystem is composed of **identity providers, MFA engines, policy engines, risk engines, device intelligence, and SIEM/logging**—combining these components can produce a capable self-hosted RBA platform [citation:5].
- **Identity is the first pillar of Zero Trust**: In the Zero Trust model, identities represent people, services, or devices and function as a powerful, flexible, and granular means to control access [citation:14]. Before an identity accesses a resource, organizations must **verify explicitly with strong authentication, ensure access is compliant and typical, and follow least privilege** [citation:14].
- **Keycloak is the most widely deployed open-source IAM**: It provides SAML 2.0, OIDC, LDAP/AD federation, fine-grained authorization, and admin audit logs [citation:15]. **Conditional authentication flows** support adaptive MFA [citation:5].
- **Casdoor is an all-in-one IdP, not a library**: It stores users, issues tokens, and provides an admin console—so applications delegate login entirely and never handle passwords themselves [citation:2]. **Casbin policy authorization** (ACL, RBAC, ABAC) is built in [citation:2].
- **Octelium has no "admin" user**: It enforces **zero standing privileges by default** and uses **CEL and OPA** for per-request ABAC [citation:10]. It is **fully open source** with no proprietary cloud control plane [citation:3][citation:10].
- **Do not run multiple IAM solutions**: Microsoft's guidance explicitly warns that duplication diminishes signals, allows bad actors to live in the shadows between the two IAM engines, and leads to poor user experience [citation:14]. Put one identity control plane in the path of every access request [citation:14].

---

**Made for security architects, identity engineers, and platform teams evaluating Zero Trust identity and access management infrastructure.**  
Let's make identity architecture choices more open, protocol-aware, and honestly scoped.
