# README Guidelines for NYPL Engineering Projects

This document establishes standards for creating clear, effective README files for NYPL engineering projects. Good documentation helps new team members get started quickly and enables effective collaboration across teams.

## Table of Contents

| Section | Purpose |
|---------|---------|
| [Core Principles](#core-principles) | What makes good documentation |
| [README Structure](#readme-structure) | Required sections and order |
| [When to Use Diagrams](#when-to-use-diagrams) | Strategic diagram usage |
| [Diagram Types Guide](#diagram-types-guide) | Choosing the right diagram |
| [Writing Guidelines](#writing-guidelines) | Language and tone |
| [Examples](#examples) | Good and bad practices |

## Core Principles

### 1. Clarity Over Complexity
- Write for your audience: new team members, stakeholders, and future maintainers
- Use simple language; avoid jargon unless necessary
- Include only information that helps readers understand or use the system

### 2. Progressive Disclosure
- Start with essential information (what, why, how to get started)
- Provide deeper technical details in later sections
- Use clear section headings for easy navigation

### 3. Accuracy and Currency
- Only document tools, processes, and features that actually exist
- Keep documentation updated as the system evolves
- Remove outdated information promptly

## README Structure

Every README MUST include these sections in order:

### 1. Header Section
```markdown
# Project Name

![Build Status](badge-url) [![Version](badge-url)]

Brief description (1-2 sentences) of what this project does.
```

### 2. Table of Contents
Use a simple table format for easy scanning:

```markdown
| Section | Description |
|---------|-------------|
| [Overview](#overview) | What this project does |
| [Quick Start](#quick-start) | Get up and running |
| [Development](#development) | Working on the code |
| [Deployment](#deployment) | How to deploy |
| [Contributing](#contributing) | How to contribute |
```

### 3. Overview
- **Purpose:** What problem does this solve?
- **Key features:** 3-5 bullet points maximum
- **Architecture summary:** Brief description without diagrams

### 4. Quick Start
- Prerequisites (tools, accounts, permissions)
- Minimal setup steps to get running locally
- Expected outcome ("Go to `http://localhost:8000`")

### 5. Development
- Technology stack (frameworks, languages, tools)
- Common commands
- Development workflow
- Testing approach

### 6. Deployment
- How deployment works (automatic vs manual)
- Where the system runs (cloud platform, environment)
- Key configuration details

### 7. Contributing
- How to make changes
- Code standards
- Review process

## When to Use Diagrams

Diagrams should **enhance understanding**, not create visual noise. Include diagrams only when they:

✅ **DO use diagrams when:**
- The system has complex component relationships
- Data flows through multiple services
- Architecture decisions need justification
- Visual representation is clearer than text

❌ **DON'T use diagrams when:**
- The system is straightforward (single service, simple database)
- Text explanation is sufficient
- Diagrams would be too complex or cluttered
- Information changes frequently (maintenance burden)

### Diagram Decision Tree

```mermaid
flowchart TD
    A[Need to explain system?] -->|Yes| B[Is it complex?]
    A -->|No| F[Use text only]
    B -->|Yes| C[Multiple services?]
    B -->|No| F
    C -->|Yes| D[Use component diagram]
    C -->|No| E[Use simple flow diagram]
```

## Diagram Types Guide

### 1. Simple Flow Diagram
**Use for:** Basic request/response or data flow
**Best for:** Single-service applications, simple workflows

```mermaid
graph LR
    A[Users] --> B[App] --> C[Database]
```

### 2. Component Diagram
**Use for:** Multi-service architectures, microservices
**Best for:** Showing how services interact

```mermaid
graph TD
    A[Frontend] --> B[API Gateway]
    B --> C[Auth Service]
    B --> D[Business Logic]
    D --> E[Database]
```

### 3. Deployment Diagram
**Use for:** Infrastructure and hosting strategy
**Best for:** Cloud architectures, scaling concerns

```mermaid
graph TD
    subgraph "Google Cloud"
        A[App Engine] --> B[Cloud Datastore]
        A --> C[Secret Manager]
    end
```


## Writing Guidelines

### Language and Tone
- **Be concise:** Aim for clarity, not completeness
- **Use active voice:** "Deploy the app" vs "The app can be deployed"
- **Write for scanning:** Use bullet points, bold headers, code blocks
- **Avoid assumptions:** Don't assume readers know your internal processes

### Code Examples
```markdown
# Good: Shows complete context
npm install
npm run dev
# Go to http://localhost:3000

# Bad: Missing context
npm run dev
```

### Common Mistakes to Avoid
❌ **Don't:**
- List tools that aren't actually used
- Include complex diagrams for simple systems
- Write "Under Construction" (either document it or don't)
- Assume readers know internal NYPL processes

✅ **Do:**
- Test your setup instructions on a fresh machine
- Use consistent formatting and terminology
- Link to additional resources when helpful
- Update documentation when code changes

## Examples

These examples from NYPL projects demonstrate effective README patterns:

### Simple Single-Service Project
**NYPL Public Delivery Board** - Shows clean structure for straightforward Django apps:
- Clear purpose statement
- Simple architecture diagram showing Users → App Engine → Django App → Cloud Datastore
- Focused tech stack (only tools actually used: Django, Poetry, Black, autopep8)
- Quick start with `make run`

### Complex Multi-Environment System  
**Django Default 2021** - Demonstrates comprehensive documentation for complex systems:
- Multi-environment architecture explanation (dev/staging/prod)
- Service account management details
- Multi-service deployment (admin + public board)
- Comprehensive Makefile commands with clear explanations

### Design System Library
**Reservoir Design System** - Example of library documentation:
- Clear installation and usage instructions
- Component examples with code
- Integration guides for different frameworks
- Comprehensive contributor guidelines

### Engineering Standards Repository
**NYPL Engineering** - Shows policy and standards documentation:
- Clear table of contents with descriptions
- Well-organized sections by topic
- Links to detailed sub-documents
- Practical implementation guidance

## Template

Use this template for new projects:

```markdown
# [Project Name]

![Build Status](badge-url)
[![Version](badge-url)]

[One sentence description of what this project does.]

## Table of Contents

| Section | Description |
|---------|-------------|
| [Overview](#overview) | What this project does |
| [Quick Start](#quick-start) | Get up and running |
| [Development](#development) | Working on the code |
| [Deployment](#deployment) | How to deploy |
| [Contributing](#contributing) | How to contribute |

## Overview

[2-3 sentences about purpose and key features]

**Key features:**
- [Feature 1]
- [Feature 2] 
- [Feature 3]

[Optional: Simple diagram if system is complex]

## Quick Start

**What you need:**
- [Tool 1]
- [Tool 2]

**Get running:**
```sh
[Command 1]
[Command 2]
```

Go to `[URL]` ✨

## Development

**Tech we use:**
- [Framework/Language]
- [Database]
- [Key tools]

**Useful commands:**
```sh
[Development commands]
```

## Deployment

**How it works:**
- [Deployment trigger]
- [Where it runs]

**Manual deployment:**
```sh
[Deployment command]
```

## Contributing

1. Create a branch: `git checkout -b feature/my-feature`
2. Make changes
3. Test: `[test command]`
4. Create pull request

---

Built with ❤️ by NYPL
```

## Checklist for README Review

Before publishing a README, verify:

- [ ] Clear project description in header
- [ ] Table of contents with descriptive labels
- [ ] Quick start instructions that work on fresh setup
- [ ] Only mentions tools/features that actually exist
- [ ] Diagrams add value (or are omitted if not needed)
- [ ] Commands are tested and accurate
- [ ] Consistent formatting and terminology
- [ ] Links work and point to correct resources
- [ ] Grammar and spelling are correct

## Getting Help

- **Questions about guidelines:** Ask in #engineering-team
- **Examples of good READMEs:** See Reservoir Design System, NYPL Engineering repo
- **Diagram tools:** Mermaid (recommended), draw.io, Lucidchart
- **Writing resources:** [NYPL Writing Style Guide](link-when-available)

---
