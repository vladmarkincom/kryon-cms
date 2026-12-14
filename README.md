# Kryon CMS

**Open-source CMS built for the next generation of websites.**

Kryon CMS is a PHP-based, performance-first content management system designed for the modern web, where websites must serve human visitors, traditional search engines, AI-powered discovery systems, and autonomous agents.

The project combines fast server-side frontend rendering, structured content, native discoverability capabilities, an extensible theme and plugin ecosystem, and AI-agent interoperability — without making artificial intelligence a requirement for running a website.

> **Project status:** Early development. This README describes the intended architecture, capabilities, and direction of the project. Features described below are planned unless explicitly marked as implemented. No stable release or installation procedure is available yet.

## Table of contents

- [Vision](#vision)
- [Core principles](#core-principles)
- [Planned capabilities](#planned-capabilities)
- [Architecture](#architecture)
- [Theme development](#theme-development)
- [Plugin development](#plugin-development)
- [AI and agent interoperability](#ai-and-agent-interoperability)
- [Open-source and premium editions](#open-source-and-premium-editions)
- [Development roadmap](#development-roadmap)
- [Getting started](#getting-started)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

## Vision

Kryon aims to provide a fast, flexible foundation for building and managing websites without unnecessary architectural complexity or dependence on a particular frontend framework, AI provider, or managed hosting platform.

The CMS is designed for developers, digital agencies, content teams, businesses, and independent publishers who want control over their websites and infrastructure while benefiting from modern search and AI capabilities.

Kryon is not intended to be an AI website generator with a CMS attached. It is intended to be a capable CMS first, with AI integrated into its architecture as an optional productivity and interoperability layer.

## Core principles

| Principle | What it means for Kryon |
| --- | --- |
| Performance first | Minimize runtime overhead, database queries, and unnecessary frontend dependencies. |
| Server-rendered by design | Generate meaningful HTML on the server, without requiring client-side JavaScript to access primary content. |
| Discoverability by default | Treat SEO, AEO, GEO, metadata, and structured content as foundational capabilities. |
| Agent-ready | Provide documented interfaces for authorized AI agents to interact with the CMS. |
| Developer freedom | Enable developers to build, customize, and distribute themes and plugins. |
| Extensibility without core modifications | Provide stable contracts and extension points rather than requiring patches to core files. |
| Open by default | Maintain a useful, independently operable open-source core. |
| Ownership and portability | Allow self-hosting and prioritize access to content, configuration, and data. |
| Security by design | Enforce explicit permissions, validation, and safe extension boundaries. |

## Planned capabilities

### High-performance frontend rendering

- PHP-based server-side rendering with lightweight runtime templates.
- Theme and template updates without requiring a rebuild of the CMS core.
- Configurable caching and cache invalidation.
- Efficient content retrieval and database access.
- Minimal mandatory frontend JavaScript.
- Support for progressive enhancement and optional frontend asset pipelines.
- Performance benchmarking and regression testing as the rendering architecture matures.

### Content management

- Pages, articles, and configurable content types.
- Categories, taxonomies, authors, and relationships between content entities.
- Reusable page sections and structured content fields.
- Media and asset management.
- Drafts, publishing workflows, and revision history.
- Role-based access control.
- Extensible content schemas and editorial interfaces.

### SEO, AEO, and GEO

Kryon aims to make content accessible, understandable, and discoverable across traditional search and AI-powered information retrieval systems.

- **SEO (Search Engine Optimization):** semantic HTML, configurable metadata, canonical URLs, XML sitemaps, redirects, robots directives, and indexability controls.
- **AEO (Answer Engine Optimization):** structured answer-oriented content, clear document hierarchy, and machine-readable entities.
- **GEO (Generative Engine Optimization):** support for explicit entities, relationships, source attribution, and well-structured content that can be interpreted by generative systems.

Planned tooling includes configurable JSON-LD, Open Graph metadata, URL management, and discoverability diagnostics. These capabilities support good publishing practices; they do not guarantee rankings, indexing, citations, or inclusion in AI-generated answers.

## Architecture

The architecture is intended to keep content management, rendering, extensions, and AI integrations independently maintainable.

```mermaid
flowchart TD
    Editor[Admin and editorial interface] --> Core[Kryon Core]
    External[External AI agents] --> MCP[MCP interface]
    MCP --> Core
    Premium[Optional premium agent] --> Core
    Core --> Content[Content and data layer]
    Plugins[Plugins and integrations] --> Core
    Core --> Render[PHP rendering engine]
    Themes[Themes and templates] --> Render
    Content --> Render
    Render --> Web[Rendered website]
    Web --> Humans[Human visitors]
    Web --> Search[Search and AI discovery systems]
```

The diagram represents logical boundaries, not a finalized implementation or deployment topology. The PHP framework, supported PHP versions, database engines, template syntax, package format, and public API contracts will be documented as those decisions are finalized.

## Theme development

Themes are intended to be independently installable presentation packages rather than compiled components of the CMS itself.

A theme should define its templates, layouts, reusable sections, settings, assets, and development instructions. Content and presentation should remain decoupled so that compatible themes can be changed without unnecessarily rewriting stored content.

### Theme contracts

The planned theme system will provide:

- A standardized theme manifest and directory structure.
- Runtime template loading and rendering.
- Reusable sections that can be used across compatible page templates.
- Schema-driven configuration and editorial controls.
- Documented interfaces for retrieving content and theme settings.
- Optional theme-specific CSS and JavaScript build processes, independent of the CMS core.

### AI-assisted theme development

Kryon intends to make AI-assisted development (including vibe coding) a first-class developer workflow through explicit, machine-readable project conventions.

Theme packages should include agent-readable instructions covering their structure, template syntax, component contracts, coding standards, accessibility requirements, performance constraints, and testing expectations.

An `AGENTS.md` file, or an equivalent documented instruction mechanism, can provide this context to coding agents. Instructions should be versioned alongside the theme and must not contain secrets or override application security policies.

The exact theme contract, required filenames, and validation mechanisms are not yet finalized.

## Plugin development

Plugins are intended to extend the CMS without modifying core source files.

The planned plugin architecture will support documented hooks, events, services, extension APIs, administrative interfaces, configuration schemas, and integration adapters.

Plugins may introduce new content types, editorial tools, external integrations, automation workflows, or rendering capabilities through supported extension points.

Plugin authors should be able to distribute independently developed extensions under open-source or commercial terms, subject to applicable licensing obligations and third-party dependencies.

Plugin discovery, installation, compatibility checks, permissions, updates, and lifecycle management will be specified as the extension system develops.

## AI and agent interoperability

### Model Context Protocol (MCP)

Kryon plans to provide native support for [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) so authorized external agents can work with the CMS through documented capabilities.

Potential capabilities include:

- Reading and searching permitted content and metadata.
- Creating or updating draft content.
- Inspecting supported content schemas, theme settings, and plugin configuration.
- Running permitted discoverability and content diagnostics.
- Triggering approved editorial or automation actions.

Agent access must be authenticated, scoped to explicit permissions, and auditable. Sensitive operations — including publishing, destructive actions, or administrative changes — should have appropriate approval controls. Website content, plugin output, and agent instructions must be treated as untrusted inputs where applicable.

### Built-in AI agent

The built-in AI agent is planned as an optional premium feature that may assist with content operations, website management, diagnostics, and automation.

The core CMS must remain functional without a premium subscription, AI account, or external model provider. Exact agent capabilities, providers, execution architecture, and pricing are not yet defined.

## Open-source and premium editions

Kryon follows an **open-core** model. The core CMS is intended to be genuinely open source and independently usable, while selected first-party extensions and services may be commercially licensed.

| Capability | Planned licensing model |
| --- | --- |
| Core CMS and editorial functionality | Open source |
| PHP rendering engine and theme runtime | Open source |
| Theme and plugin extension interfaces | Open source |
| Baseline SEO, AEO, and GEO capabilities | Open source |
| Baseline MCP interoperability | Open source |
| Built-in AI agent | Premium / proprietary |
| Selected advanced automation and integrations | Potential premium extensions |
| Optional managed services | Potential commercial services |

The table represents the initial proposed product boundary. Specific edition entitlements and commercial terms will be published separately when available. Independent developers may build alternative extensions using the public interfaces and applicable licenses.

## Development roadmap

The following milestones describe the proposed development sequence rather than release commitments.

- [ ] **Foundation:** finalize the technical architecture, package boundaries, content model, persistence layer, configuration, and access control.
- [ ] **Core CMS:** implement content management, editorial interfaces, media, and publishing workflows.
- [ ] **Rendering and themes:** implement the PHP rendering pipeline, runtime templates, reusable sections, and caching.
- [ ] **Discoverability:** implement metadata, URL management, structured data, sitemaps, and baseline SEO/AEO/GEO capabilities.
- [ ] **Plugin ecosystem:** define extension contracts, lifecycle management, documentation, and development tooling.
- [ ] **Agent interoperability:** implement scoped MCP capabilities and agent-oriented developer documentation.
- [ ] **Premium agent:** develop and validate the optional proprietary AI agent as a separate extension or service.
- [ ] **Public release readiness:** complete testing, performance benchmarks, security review, installation documentation, and licensing review.

No release dates are currently committed.

## Getting started

Kryon is currently in early development. Installation instructions, supported system requirements, local development setup, configuration examples, and release packages will be added once the foundation is ready.

This README deliberately does not provide installation commands or claim compatibility with a specific PHP version, framework, database, or deployment environment before those requirements are confirmed.

## Contributing

Kryon aims to support community contributions through documented development standards and stable extension interfaces.

Contribution guidelines, issue templates, coding standards, testing instructions, governance, and any contributor agreement will be published before external contributions are formally accepted.

When contributing, prioritize correctness, maintainability, backward compatibility, security, accessibility, and measurable performance. AI-assisted contributions should meet the same review and testing requirements as manually written code.

## Security

Security is a core architectural requirement for Kryon, particularly because plugins and AI agents may interact with privileged CMS functionality.

A formal vulnerability disclosure policy and private security reporting channel will be published before the public release. Please do not disclose credentials, private data, or exploitable vulnerability details in public issue reports.

## License

The intended license for the Kryon CMS core is the [Mozilla Public License 2.0 (MPL-2.0)](https://www.mozilla.org/en-US/MPL/2.0/).

MPL-2.0 allows commercial use, modification, and redistribution subject to its terms, including file-level source disclosure obligations for distributed covered software. Independently developed extensions may use other licenses where permitted by the applicable licenses.

A full, unmodified `LICENSE` file must accompany the public core repository before distribution. Independently licensed packages, documentation, and proprietary premium components will carry their own applicable license notices and terms. No license to use official project branding or trademarks is implied.

---

**Kryon CMS** — Open-source CMS built for the next generation of websites.
