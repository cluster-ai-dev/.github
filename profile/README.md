<div align="center">

# SSPVC.AI

### Applied AI Infrastructure for Education

**Student-led engineering initiative · Dobruška, Czech Republic**

Building practical experience in artificial intelligence, distributed systems and responsible infrastructure operations.

</div>

---

## Mission

SSPVC.AI develops a self-hosted AI environment for educational experimentation, technical skills development and applied research. Our work connects software engineering, Linux administration, hardware integration and AI inference.

## Infrastructure at a glance

| Compute nodes | Logical CPU threads | Visible memory | Shared filesystem |
| :---: | :---: | :---: | :---: |
| 4 | 144 | 859 GiB | 3.3 TiB |

*Last recorded configuration before infrastructure relocation; current operational readiness is pending verification.*

## Platform portfolio

| Workstream | Scope |
| --- | --- |
| Ultra | Distributed Qwen3.5-397B inference |
| Education | Qwen3-32B educational assistant |
| Image generation | SDXL-Turbo |
| Web platform | AI interaction and educational tools |
| Observability | Prometheus-based monitoring under development |

## Architecture

```mermaid
flowchart TD
 U[Educational users] --> W[Web platform]
 W --> A[Language inference]
 W --> I[Image generation]
 A --> C[Distributed compute]
 I --> C
 C --> S[Shared model storage]
 M[Monitoring planned] -.-> C
```

Conceptual architecture, not live service status.

## Engineering assurance

We maintain controlled source repositories, automated configuration checks, peer-review guidelines and documented change management. Deployment, security and performance validation remain separate from repository CI.

[Contribution guidelines](https://github.com/cluster-ai-dev/.github/blob/main/CONTRIBUTING.md) · [Security policy](https://github.com/cluster-ai-dev/.github/blob/main/SECURITY.md)

## Development priorities

1. Revalidate infrastructure following relocation.
2. Integrate and validate the web platform.
3. Establish measured performance and energy baselines.
4. Connect authenticated operational monitoring.
5. Evaluate hardware acceleration and educational pilot opportunities.

## Industry engagement

We welcome exploratory discussions with technology organizations interested in educational AI, hardware evaluation, technical mentoring and practical student engineering projects. Potential cooperation is subject to mutual agreement and appropriate school approval.

## Česká verze

SSPVC.AI je studentská technická iniciativa zaměřená na vlastní infrastrukturu umělé inteligence pro vzdělávání, praktickou výuku a rozvoj odborných dovedností. Propojujeme správu serverů, distribuované výpočty a vývoj softwaru. Jsme otevřeni jednání o odborných konzultacích, testování technologií a vzdělávacích projektech.

---

**SSPVC.AI · Engineering with purpose**
