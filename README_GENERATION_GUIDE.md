# README Generation Guide for Codex

## Purpose

This guide defines how Codex should inspect a software repository and generate its root `README.md`.

The README must describe the **project that actually exists in the repository**. It is not a product pitch, a speculative design document, or a place to fill gaps with common industry conventions.

The process is evidence-driven:

> **Inspect → Understand → Verify → Structure → Write → Validate**

Unless explicitly instructed otherwise, generate a **completely new `README.md`** rather than incrementally editing or preserving the structure of an existing README.

---

## 1. Core Rule: Never Invent

Never fabricate, assume, or silently infer project facts that cannot be supported by repository evidence.

This applies to, but is not limited to:

* features;
* architecture;
* technologies;
* dependencies;
* installation procedures;
* commands;
* environment variables;
* ports;
* API endpoints;
* request or response formats;
* database behavior;
* authentication;
* deployment procedures;
* supported platforms;
* performance characteristics;
* benchmarks;
* hardware requirements;
* test coverage;
* project status;
* roadmap items;
* limitations;
* screenshots;
* external services.

Common conventions are **not evidence**.

For example, the existence of a `Dockerfile` proves that a Docker image can be built according to that file. It does not automatically prove that Docker is the project's recommended deployment method.

If a fact cannot be verified:

1. investigate the repository further;
2. omit the claim if it remains unsupported;
3. explicitly identify uncertainty only when the missing information is important enough that omission would make the README misleading.

Do not fill missing information with what would be typical for a similar project.

---

# 2. Inspect Before Writing

Do not begin drafting the README immediately.

First build a reliable understanding of the repository.

Inspect the repository tree and identify the files that define how the project actually works.

Depending on the project, investigate:

* application entry points;
* package and dependency manifests;
* build configuration;
* source directories;
* major modules and features;
* frontend and backend boundaries;
* API routes and controllers;
* services;
* models and data structures;
* database schemas;
* migrations;
* configuration files;
* environment-variable handling;
* `.env.example` or equivalent files;
* scripts;
* tests;
* fixtures;
* Dockerfiles;
* Compose files;
* CI/CD configuration;
* infrastructure configuration;
* deployment files;
* static assets;
* screenshots;
* examples;
* notebooks;
* existing documentation;
* existing README files;
* comments where they explain non-obvious behavior.

Do not treat filenames alone as sufficient evidence. Open and inspect the important files.

For a large repository, prioritize files that define behavior and architecture rather than attempting to read every implementation detail indiscriminately.

---

# 3. Existing Documentation Is Evidence, Not Authority

Inspect the existing `README.md` and other documentation if they exist.

They may contain useful:

* terminology;
* architecture explanations;
* setup instructions;
* design rationale;
* examples;
* historical context.

However, do not assume they are current.

Cross-check important claims against the current source code and configuration.

When documentation and implementation disagree, prefer the behavior supported by the current repository unless there is strong evidence that the implementation represents deprecated or experimental code.

Do not preserve outdated README content merely because it already exists.

---

# 4. Resolve Contradictions

Repositories are rarely perfectly consistent.

If two sources disagree, investigate before writing.

Prefer evidence roughly in this order when appropriate:

1. current executable behavior and entry points;
2. current configuration and build files;
3. current source implementation;
4. tests that demonstrate intended behavior;
5. maintained project documentation;
6. comments;
7. old or archived documentation.

This ordering is guidance, not an absolute rule. Context matters.

Do not silently choose whichever source produces the cleaner README.

If a contradiction cannot be resolved confidently, avoid making an unsupported claim.

---

# 5. Understand the Project Before Describing It

Before writing, Codex should be able to answer internally:

* What does this project do?
* What problem does it solve?
* Who or what interacts with it?
* What are its major components?
* How do those components communicate?
* What happens during the project's primary workflow?
* What technologies are actually important to that workflow?
* How is the project installed?
* How is it configured?
* How is it started?
* How is it tested?
* What interfaces does it expose?
* What persistent data does it use?
* What external systems does it depend on?
* What constraints or limitations are explicitly demonstrated?

If these questions cannot be answered from repository evidence, continue inspecting before drafting.

---

# 6. Preferred README Structure

Use the following structure as the **strong default**.

Do not alter it simply for stylistic variety.

However, repositories differ. Sections may be removed, merged, renamed, reordered, or specialized when doing so clearly makes the README more accurate or useful.

```markdown
# Project Name

Short project description.

## Overview

## Features

## Architecture

## How It Works

## Tech Stack

## Project Structure

## Getting Started

### Prerequisites

### Installation

### Configuration

### Running the Project

## Usage

## API / CLI / Interface

## Testing

## Deployment

## Limitations

## License
```

Not every README should contain every section.

**Applicability beats template completeness.**

For example:

* a library may need `Installation`, `Quick Start`, and `API`;
* a CLI may need `Commands` and `Examples`;
* a web application may need frontend/backend setup;
* a distributed system may need a substantial architecture section;
* a machine-learning project may need model/data/pipeline sections;
* a reusable package may need integration examples;
* a small utility may not need an architecture section at all.

Do not create empty or meaningless sections merely to satisfy the template.

---

# 7. Title and Opening Description

Start with the project's actual name when it can be confidently determined.

Follow it with a concise description answering:

> **What is this project, and what does it actually do?**

Prefer concrete language.

Avoid openings such as:

> A powerful, cutting-edge solution designed to revolutionize...

Prefer:

> A local HTTP service that indexes Markdown documents and exposes semantic search through a REST API.

The opening should help a developer understand the repository within seconds.

---

# 8. Overview

The Overview should explain the project at a slightly higher level than the opening sentence.

Useful questions include:

* What problem is being addressed?
* What is the project's approach?
* What are the important boundaries of the system?
* What makes the implementation technically relevant?

Keep it grounded in implementation.

Do not turn the Overview into marketing copy.

---

# 9. Features

Document meaningful implemented capabilities.

Features must be verified from the repository.

Prefer:

```markdown
- Supports semantic search over indexed documents.
- Filters retrieval by document category before similarity ranking.
- Exposes search through an HTTP API.
```

Avoid vague statements such as:

```markdown
- Fast and powerful
- Highly scalable
- User-friendly
- Production-ready
```

unless the repository contains concrete evidence supporting those claims.

A feature section should explain **capabilities**, not merely list technologies.

---

# 10. Architecture

Include an architecture section when understanding component relationships materially helps someone understand the project.

Explain:

* major components;
* their responsibilities;
* important boundaries;
* communication between components;
* persistent storage;
* external dependencies;
* significant runtime relationships.

Do not simply list directories.

Bad:

```markdown
- frontend/
- backend/
- database/
```

Better:

```markdown
The frontend sends HTTP requests to the backend API. The backend owns application logic and persistence, while PostgreSQL stores the application's durable state.
```

Explain **relationships and responsibilities**.

---

# 11. Mermaid Diagrams

Use Mermaid when a diagram communicates architecture or data flow more effectively than prose.

Good candidates include:

* request flow;
* processing pipelines;
* distributed components;
* service relationships;
* data pipelines;
* event flows;
* build or deployment architecture.

Example:

```mermaid
flowchart LR
    Client --> API
    API --> Service
    Service --> Database
```

Only include relationships that can be verified from repository evidence.

Do not invent architecture to make the diagram look complete.

Do not add a Mermaid diagram merely because diagrams look impressive.

A small project with a straightforward execution path may be clearer without one.

---

# 12. How It Works

For projects with a meaningful processing or execution flow, explain what happens from input to output.

Focus on behavior.

For example:

```text
Request
→ validation
→ domain service
→ persistence
→ response
```

Then explain important stages where necessary.

This section should answer:

> **What actually happens when someone uses this project?**

Do not duplicate the Architecture section word-for-word.

Architecture describes **what exists and how components relate**.

How It Works describes **what happens during execution**.

---

# 13. Tech Stack

Document technologies that materially contribute to the project.

Do not dump every transitive dependency into the README.

Organize technologies by responsibility when useful:

```markdown
- **Backend:** ...
- **Frontend:** ...
- **Database:** ...
- **Infrastructure:** ...
- **Testing:** ...
```

Explain notable technology choices when repository evidence supports an explanation.

Do not fabricate design rationale.

If the repository demonstrates that PostgreSQL is used, state that PostgreSQL is used.

Do not claim:

> PostgreSQL was selected for its superior scalability.

unless the project actually documents that decision.

---

# 14. Project Structure

Show enough of the repository tree to help a new developer navigate the codebase.

Example:

```text
src/
├── api/
├── domain/
├── services/
└── infrastructure/
tests/
scripts/
```

Then explain what the important areas are responsible for.

Do not reproduce the entire repository tree.

Exclude noise such as:

* generated files;
* dependency directories;
* caches;
* build artifacts;
* trivial assets.

The goal is **navigation**, not filesystem archaeology.

---

# 15. Getting Started

Setup instructions must be executable and repository-backed.

Determine the real setup process from sources such as:

* `package.json`;
* `pyproject.toml`;
* `requirements.txt`;
* build files;
* scripts;
* Makefiles;
* Dockerfiles;
* Compose files;
* `.env.example`;
* CI configuration;
* existing verified documentation.

Never guess commands based on ecosystem conventions.

For example, do not automatically write:

```bash
npm install
npm run dev
```

merely because the repository contains JavaScript.

Verify the package manager and scripts first.

---

# 16. Prerequisites

List prerequisites only when supported.

Examples may include:

* language/runtime versions;
* package managers;
* database servers;
* external services;
* hardware requirements;
* platform requirements;
* system libraries.

Prefer explicit version constraints from project configuration.

Do not invent minimum versions.

If no reliable minimum version can be determined, avoid claiming one.

---

# 17. Configuration

Document configuration that users actually need.

Inspect:

* environment variables;
* configuration classes;
* config files;
* runtime arguments;
* secrets handling;
* default values.

When appropriate, provide a table:

| Variable  | Required | Description | Default |
| --------- | -------- | ----------- | ------- |
| `EXAMPLE` | Yes      | ...         | —       |

Only document defaults that actually exist.

Never expose real secrets, credentials, private keys, tokens, or sensitive values found in the repository.

Use safe placeholders where examples are necessary.

---

# 18. Running the Project

Provide exact commands supported by the repository.

If the system has multiple components, clearly distinguish them.

For example:

```markdown
### Backend

...

### Frontend

...
```

Explain where the application becomes available only when the host/port can be verified.

Do not invent URLs or ports.

---

# 19. Usage

Show the shortest useful path from installation to actually using the project.

Examples may include:

* making an API request;
* running a CLI command;
* importing a library;
* opening the UI;
* processing an input file;
* running a pipeline.

Prefer real syntax and real interfaces derived from the repository.

Do not invent demonstration data merely to make the README look complete unless clearly marked as illustrative and compatible with the verified interface.

---

# 20. APIs, CLIs, Libraries, and Other Interfaces

Adapt this section to the project's actual interface.

For APIs, document meaningful endpoints and their purpose.

For CLIs, document commands, arguments, and important options.

For libraries, document public APIs and minimal integration examples.

For graphical applications, explain the main user workflow rather than attempting to document every UI control.

Do not include an `API` section simply because the preferred template contains one.

---

# 21. Testing

Determine how tests are actually run.

Inspect:

* test directories;
* test configuration;
* package scripts;
* CI workflows;
* build targets.

Provide verified commands.

Do not claim:

* complete coverage;
* production readiness;
* comprehensive testing;
* specific coverage percentages;

unless evidence exists.

If no test suite exists, do not invent a Testing section just to make the project appear mature.

---

# 22. Deployment

Include deployment instructions only when the repository contains a real deployment path.

Potential evidence includes:

* Docker configuration;
* Compose;
* Kubernetes manifests;
* cloud configuration;
* CI/CD deployment jobs;
* infrastructure-as-code;
* documented release procedures.

Differentiate between:

* development;
* local container execution;
* production deployment;

when the repository makes those distinctions.

Do not label a development setup as production deployment.

---

# 23. Limitations

Document limitations when they are:

* explicitly documented;
* clearly demonstrated by implementation;
* necessary for users to understand correct usage.

Be factual.

Examples:

```markdown
- Persistence currently uses a single local SQLite database.
- The application processes one inference request at a time.
```

Avoid speculative criticism.

Do not invent limitations based on what a different architecture might theoretically do better.

---

# 24. Do Not Generate a Future Work Section by Default

Do not add:

* Roadmap;
* Future Work;
* Planned Features;
* Coming Soon;

unless explicitly requested.

AI-generated READMEs frequently invent plausible-looking future plans that have no basis in the repository.

This guide deliberately avoids that behavior.

---

# 25. Writing Style

Use a style that is:

* professional;
* technical;
* direct;
* GitHub-friendly;
* concise without becoming cryptic;
* human rather than corporate.

The README should sound like it was written by an engineer who understands the project and wants another engineer to understand it quickly.

A little personality is welcome when natural.

Do not force jokes.

Do not use marketing language.

Avoid phrases such as:

* revolutionary;
* cutting-edge;
* seamless;
* robust;
* enterprise-grade;
* next-generation;
* powerful;
* state-of-the-art;
* comprehensive solution;

unless those words convey something specific and demonstrably justified.

Prefer:

> The worker keeps one queue per actor and processes messages sequentially.

over:

> The system leverages a robust actor-based architecture to provide seamless and highly scalable asynchronous processing.

Say what the software **does**.

---

# 26. Explain, Do Not Merely Inventory

A README is not a dependency list with headings.

Bad:

```markdown
## Technologies

- React
- FastAPI
- PostgreSQL
- Docker
```

Better:

> React provides the browser interface, while FastAPI exposes the backend HTTP API. Application state is persisted in PostgreSQL. Docker configuration is provided for running the services in containers.

Whenever a component is important, explain its **role**.

The reader should leave understanding the system, not merely recognizing technology names.

---

# 27. Keep Detail Proportional

README depth should match project complexity.

A 300-line utility does not need a 4,000-line README.

A distributed multi-service system should not be explained in three sentences.

Prioritize information necessary to:

1. understand the project;
2. run it;
3. use it;
4. navigate its implementation;
5. understand important architectural decisions visible in the repository.

Move highly specialized material to dedicated documentation when such documentation already exists.

---

# 28. Screenshots and Assets

Use screenshots or diagrams already present in the repository when they materially improve understanding.

Verify that:

* the file exists;
* the path is correct;
* the image still represents the current project.

Do not reference imaginary screenshots.

Do not generate placeholder image links.

---

# 29. Links

Verify repository-relative links before including them.

Prefer relative links for files within the repository.

Do not invent:

* project websites;
* documentation URLs;
* package registry pages;
* demo deployments;
* social links.

Only include external links that can be verified.

---

# 30. README Generation Workflow for Codex

When instructed to generate the README, follow this workflow.

## Phase 1 — Repository Discovery

1. Inspect the repository tree.
2. Identify project boundaries.
3. Identify languages and frameworks.
4. Locate manifests and build files.
5. Locate application entry points.
6. Locate configuration.
7. Locate tests.
8. Locate scripts.
9. Locate deployment/infrastructure files.
10. Locate existing documentation and assets.

Do not write the README yet.

## Phase 2 — Technical Inspection

Read the important implementation files.

Determine:

* major components;
* execution flow;
* public interfaces;
* persistence;
* external dependencies;
* configuration;
* setup process;
* runtime process;
* test process;
* deployment path when present.

Follow references into additional files when necessary.

Do not stop at surface-level directory inspection.

## Phase 3 — Verification

Before drafting, verify important claims against repository evidence.

Pay particular attention to:

* commands;
* ports;
* environment variables;
* dependency versions;
* API routes;
* request formats;
* database technologies;
* model names;
* service names;
* filenames;
* directory paths.

Investigate contradictions.

Do not resolve uncertainty through guessing.

## Phase 4 — README Planning

Start from the preferred structure in this guide.

Remove sections that do not apply.

Add project-specific sections when they materially improve understanding.

Alter the preferred structure only when there is a clear project-specific reason.

Decide whether a Mermaid diagram would genuinely help.

## Phase 5 — Generation

Generate a completely new root:

```text
README.md
```

unless explicitly instructed to preserve or incrementally modify the existing README.

Write from verified repository evidence.

Use examples and commands that correspond to the actual implementation.

## Phase 6 — Validation

After writing, review the generated README against the repository.

Verify:

* commands;
* paths;
* filenames;
* links;
* ports;
* endpoint names;
* configuration variables;
* dependency names;
* architecture descriptions;
* Mermaid relationships;
* code examples.

Look specifically for claims that may have been produced from convention rather than evidence.

Remove or correct them.

---

# 31. Modification Scope

Unless explicitly instructed otherwise:

**Modify only the root `README.md`.**

Do not:

* refactor source code;
* modify configuration;
* install dependencies;
* change package manifests;
* modify documentation;
* rename files;
* reorganize directories;
* fix unrelated bugs;
* create additional documentation files.

README generation is a documentation task, not permission to clean up the repository.

If the repository contains a problem that prevents accurate documentation, report it rather than silently changing the implementation.

---

# 32. Existing README Policy

Unless the user explicitly requests incremental editing:

> **Generate the README from scratch.**

The existing README may still be inspected as evidence.

Do not preserve:

* its headings;
* wording;
* ordering;
* examples;
* diagrams;

merely because they already exist.

Preserve factual information only after verifying it remains accurate.

If the user explicitly requests preservation or incremental editing, follow that instruction instead.

---

# 33. Final Quality Check

Before considering the README complete, ask:

### Accuracy

* Is every important factual claim supported by the repository?
* Did I accidentally infer anything from convention?
* Are commands real?
* Are paths real?
* Are examples compatible with the implementation?

### Understanding

* Can a new developer understand what this project actually does?
* Can they understand the major architecture?
* Did I explain relationships instead of merely listing components?

### Usability

* Can someone reasonably install and run the project from these instructions?
* Are prerequisites clear?
* Is configuration explained where necessary?

### Relevance

* Did I include sections the project does not need?
* Did I omit something essential because it was not part of the default template?
* Is the level of detail proportional to the project?

### Style

* Does this sound like technical documentation written by a human engineer?
* Is there unnecessary marketing language?
* Is there generic AI filler?
* Am I repeating myself?

### Evidence

Finally, perform one hostile review:

> **Find every sentence in the README that might be bullshit.**

For each one, locate repository evidence supporting it.

If the evidence cannot be found, rewrite or remove the claim.

---
