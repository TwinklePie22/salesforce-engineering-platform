# Salesforce Engineering Platform (SEP)

## Tagline

**Build Once. Reuse Forever.**

Everything we build from today onwards follows this philosophy.

---

## Mission

To provide reusable engineering standards, architectural guidance, documentation templates, governance, DevOps practices, and automation for Salesforce applications.

---

## Vision

Every Salesforce project should start from a mature engineering foundation instead of reinventing processes, standards, and documentation.

---

## The SEP Pyramid

One conceptual model used across all repositories. Each layer builds on the one below it—from platform vision at the base to applications at the top.

```
                    Applications
                         ▲
                         │
                  Architecture
                         ▲
                         │
                  Engineering Standards
                         ▲
                         │
                    Governance
                         ▲
                         │
                       Vision
```

| Layer | Role |
| --- | --- |
| **Vision** | Why SEP exists and what every project should inherit |
| **Governance** | Policies, decision-making, and platform rules |
| **Engineering Standards** | Naming, coding, documentation, CI/CD, and GitHub standards |
| **Architecture** | Patterns, structure, and technical design guidance |
| **Applications** | Business logic, metadata, and app-specific documentation |

---

## Documentation Flow

Every SEP repository follows the same documentation hierarchy. Read top to bottom when onboarding to a project or the platform.

```
README
   ↓
Vision
   ↓
Engineering Principles
   ↓
Standards
   ↓
Workflows
   ↓
Templates
   ↓
Applications
```

Start with the README for context, then move through vision and principles before standards, workflows, and templates. Application-specific content lives at the bottom of the stack.

---

## Scope

### SEP contains

- Engineering Standards
- Documentation Standards
- Templates
- CI/CD Standards
- GitHub Standards
- Governance
- SDLC
- Best Practices
- Examples

### SEP does not contain

- Business logic
- Salesforce metadata
- Apex
- Flows
- Custom Objects
- Application-specific documentation

Those belong to individual application repositories.

---

## Core Values

| Value | Principle |
| --- | --- |
| **Reusability** | If something can be reused, it belongs in SEP. |
| **Consistency** | Every repository should feel familiar. |
| **Simplicity** | Avoid unnecessary complexity. Enterprise does not mean complicated. |
| **Documentation first** | Every engineering decision is documented. |
| **Automation** | Manual work should eventually become automated. |
| **Continuous improvement** | SEP is a living platform. It improves with every project. |

---

## The SEP Ecosystem

SEP sits at the center of shared engineering assets. Applications consume those assets and follow the same deployment pattern.

```mermaid
flowchart TB
    SEP[Salesforce Engineering Platform]

    subgraph platform["Platform assets"]
        Standards
        Templates
        Workflows
    end

    Practices[Engineering Practices]

    subgraph apps["Applications"]
        BM[Budget Manager]
        RM[Rent Manager]
        IM[Inventory Manager]
    end

    SEP --> platform
    platform --> Practices
    Practices --> BM
    Practices --> RM
    Practices --> IM

    BM --> GA1[GitHub Actions] --> SF1[Salesforce Org] --> FB1[Firebase Archive]
    RM --> GA2[GitHub Actions] --> SF2[Salesforce Org] --> FB2[Firebase Archive]
    IM --> GA3[GitHub Actions] --> SF3[Salesforce Org] --> FB3[Firebase Archive]
```

Each application follows the same path:

1. **GitHub Actions** — CI/CD and quality gates
2. **Salesforce Org** — runtime environment
3. **Firebase Archive** — long-term storage and backup

---

## Governance Model

**SEP governs. Applications implement.**

Standards flow from the platform down into each application:

```mermaid
flowchart TD
    SEP[SEP]
    NC[Naming Convention]
    App[Budget Manager]
    Obj[Objects]
    Apex[Apex]
    Deploy[Deployment]

    SEP --> NC --> App --> Obj --> Apex --> Deploy
```

When building or changing an application, start with SEP standards and apply them at each layer—naming, data model, code, and deployment.

---

## Repository Structure

```
salesforce-engineering-platform/
│
├── docs/
│   ├── governance/
│   ├── engineering/
│   ├── architecture/
│   └── releases/
│
├── standards/
├── templates/
├── workflows/
├── assets/
│   ├── diagrams/
│   ├── images/
│   ├── icons/
│   └── logos/
│
├── PROJECT_MANIFEST.yaml
├── CHANGELOG.md
└── README.md
```

| Folder | Purpose |
| --- | --- |
| `docs/governance` | Platform governance, policies, and decision records |
| `docs/engineering` | Engineering practices, SDLC, and DevOps guidance |
| `docs/architecture` | Architecture patterns and platform design |
| `standards` | Naming, documentation, CI/CD, and GitHub standards |
| `templates` | Reusable document and project templates |
| `workflows` | Process workflows and automation definitions |
| `docs/releases` | Release notes and version history |
| `assets/diagrams` | Architecture and process diagrams |
| `assets/images` | General documentation images |
| `assets/icons` | UI and documentation icons |
| `assets/logos` | Platform and application logos |

---

## Repository

| Item | Detail |
| --- | --- |
| **Platform code** | SEP |
| **Version** | 0.1.0 |
| **Status** | Active development |
| **Branching** | Git Flow |
| **Versioning** | Semantic |

See [PROJECT_MANIFEST.yaml](./PROJECT_MANIFEST.yaml) and [CHANGELOG.md](./CHANGELOG.md) for platform metadata and release history.
