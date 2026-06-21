# Azure Access Control: Authentication & Authorization

Azure secures resources through two complementary mechanisms: **authentication** (verifying *who* you are) and **authorization** (deciding *what* you are allowed to do). Understanding the difference is key to designing secure cloud solutions.

## Authentication — "Who are you?"

Authentication confirms the identity of a user, service, or application before access is granted. Azure supports three broad categories:

- **Identity-Based (no secrets)** — The most secure approach, eliminating stored credentials. *(Service: Microsoft Entra ID — Managed Identities)*
  - **System-Assigned Managed Identity** — Tied to a single Azure resource; created and deleted with it. *(Azure Managed Identity)*
  - **User-Assigned Managed Identity** — A standalone identity that can be shared across multiple resources. *(Azure Managed Identity)*
  - **Federated Credentials** — Workload identity federation lets external systems (e.g., GitHub Actions, Kubernetes) authenticate without secrets via trusted tokens. *(Microsoft Entra Workload Identity Federation)*

- **Secret-Based (credentials stored)** — Requires safeguarding sensitive material. *(Service: Microsoft Entra ID — App Registrations / Service Principals)*
  - **Service Principal + Secret** — App identity authenticated with a client secret. *(Microsoft Entra Service Principal)*
  - **Service Principal + Certificate** — App identity authenticated with a certificate (stronger than a secret). *(Microsoft Entra Service Principal)*
  - **Access Keys / SAS** — Shared keys or Shared Access Signatures for services like Storage. *(Azure Storage / Service-level keys)*
  - **Connection Strings** — Embedded credentials used to connect to services. *(Service-level, e.g., Storage, SQL, Service Bus)*

- **Interactive / Human** — Sign-in flows for people. *(Service: Microsoft Entra ID)*
  - **User + Password** — Basic credential sign-in. *(Microsoft Entra ID)*
  - **MFA (Multi-Factor Authentication)** — Adds a second verification factor. *(Microsoft Entra Multi-Factor Authentication)*
  - **CLI / PowerShell login** — Interactive sign-in for developer tooling. *(Azure CLI / Azure PowerShell)*
  - **Device Code Flow** — Sign-in on input-constrained devices using a code on a second device. *(Microsoft Entra ID)*

## App Registrations — "Giving your app an identity"

An **App Registration** is how you register an application with **Microsoft Entra ID** so it can authenticate and be authorized to call Azure or Microsoft APIs. It defines the app's identity and the rules for how it signs in and what it's allowed to request.

- **Application object** — The global definition/template of your app (its identity, redirect URIs, exposed APIs).
- **Service Principal** — The local instance of that app in a tenant; this is what actually gets assigned roles/permissions and authenticates. Creating an App Registration automatically creates a service principal.
- **Credentials** — A **client secret** or **certificate** the app uses to prove its identity (certificates are preferred).
- **API permissions** — What the app can access, via **delegated** (acting on behalf of a signed-in user) or **application** (acting as itself, no user) permissions.
- **Redirect URIs** — Where Entra ID sends tokens after sign-in (for interactive/user-facing apps).

> **In short:** Use an App Registration when a custom or external application needs its own identity to authenticate (e.g., a script, web app, or CI/CD pipeline). For Azure-hosted workloads, prefer a **Managed Identity** instead — it removes the need to store and rotate secrets.

## Authorization — "What can you do?"

Once authenticated, authorization determines the permitted actions on resources.

- **Azure RBAC (Role-Based Access Control)** — Grants permissions by assigning roles (e.g., Reader, Contributor, Owner) at a defined scope (management group, subscription, resource group, or resource). *(Service: Azure RBAC)*
- **Access Policies** — Resource-specific permission models (e.g., legacy Key Vault access policies) that grant fine-grained operations. *(Service: Azure Key Vault Access Policies)*

> **Best practice:** Prefer identity-based authentication (managed identities) over stored secrets, and apply least-privilege authorization with Azure RBAC.

## Diagram

```mermaid
graph TD
    A[Azure Access Control] --> AUTH[AUTHENTICATION<br/>Who are you?]
    A --> AUTHZ[AUTHORIZATION<br/>What can you do?]

    AUTH --> B[Identity-Based<br/>No secrets<br/><i>Managed Identities</i>]
    AUTH --> C[Secret-Based<br/>Credentials stored<br/><i>Service Principals</i>]
    AUTH --> D[Interactive / Human<br/><i>Microsoft Entra ID</i>]

    B --> B1a[System-Assigned MI<br/><i>Azure Managed Identity</i>]
    B --> B1b[User-Assigned MI<br/><i>Azure Managed Identity</i>]
    B --> B2[Federated Credentials<br/><i>Workload Identity Federation</i>]

    C --> C1[Service Principal + Secret<br/><i>Microsoft Entra App</i>]
    C --> C2[Service Principal + Certificate<br/><i>Microsoft Entra App</i>]
    C --> C3[Access Keys / SAS<br/><i>Azure Storage</i>]
    C --> C4[Connection Strings<br/><i>Storage / SQL / Service Bus</i>]

    D --> D1[User + Password<br/><i>Microsoft Entra ID</i>]
    D --> D2[MFA<br/><i>Entra Multi-Factor Auth</i>]
    D --> D3[CLI / PowerShell login<br/><i>Azure CLI / PowerShell</i>]
    D --> D4[Device Code Flow<br/><i>Microsoft Entra ID</i>]

    AUTHZ --> E1[Azure RBAC<br/><i>Role-Based Access Control</i>]
    AUTHZ --> E2[Access Policies<br/><i>Key Vault Access Policies</i>]

    style AUTH fill:#bbdefb,color:#0d47a1
    style AUTHZ fill:#e1bee7,color:#4a148c
    style B fill:#c8e6c9,color:#1b5e20
    style C fill:#ffcdd2,color:#b71c1c
    style D fill:#bbdefb,color:#0d47a1
    style E1 fill:#c8e6c9,color:#1b5e20
    style E2 fill:#ffe0b2,color:#e65100
```
