# Skill Developer Guide

Guide for AI code generators to build and extend the skill/capability system.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    SKILL REGISTRY                           │
│                   skill-registry.yaml                       │
│    [Lists all skills with paths, versions, categories]     │
└─────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
       ┌──────────┐    ┌──────────┐    ┌──────────┐
       │  SKILL   │    │  SKILL   │    │  SKILL   │
       │ Folder   │    │ Folder   │    │ Folder   │
       └──────────┘    └──────────┘    └──────────┘
              │
    ┌─────────┴─────────┬─────────────┐
    ▼                   ▼             ▼
┌────────────┐  ┌──────────────┐  ┌──────────┐
│ MANIFEST   │  │ INSTRUCTIONS │  │CAPABILITY│
│ .yaml      │  │ .md          │  │ docs     │
└────────────┘  └──────────────┘  └──────────┘
```

## Information Hierarchy

| Level | File | Purpose | Token Budget |
|-------|------|---------|--------------|
| 1 | `skill-registry.yaml` | Skill exists, category, path | 50-100 |
| 2 | `skill-manifest.yaml` | Capabilities, params, validation rules | 500-800 |
| 3 | `instructions.md` | Skill overview, workflows, relationships | 600-900 |
| 4 | `capabilities/*.md` | Execution instructions for one capability | 600-1000 |
| 5 | `resources/*.md` | Detailed examples, edge cases | No limit |

## Skill Folder Structure

```
_meta/skills/
├── skill-registry.yaml           # Master registry
└── [skill-name]/
    ├── skill-manifest.yaml       # Capabilities, params, rules
    ├── instructions.md           # Skill overview
    ├── capabilities/             # One file per capability
    │   └── [capability-name].md
    ├── resources/                # Optional reference docs
    └── templates/                # Optional content templates
```

## Development Guides

| What you want to do | Guide |
|---------------------|-------|
| Build new skillset from scratch | [creating-skillset.md](creating-skillset.md) |
| Add skill to existing registry | [adding-skill.md](adding-skill.md) |
| Add capability to existing skill | [adding-capability.md](adding-capability.md) |

## Decision Tree

```
Need new functionality?
│
├─ Does a relevant skill exist?
│  ├─ YES → Does it have a related capability?
│  │        ├─ YES → Extend/modify existing capability
│  │        └─ NO  → adding-capability.md
│  │
│  └─ NO  → Does a relevant category exist in registry?
│           ├─ YES → adding-skill.md
│           └─ NO  → creating-skillset.md
```

## Core Principles

See [ref/skill-dev-principles.md](ref/skill-dev-principles.md) for:
- Progressive disclosure (overview → details in references)
- Token budget targets
- Writing rules (WHAT not HOW)
- Red flags to avoid

## Templates

Starter templates in [ref/templates/](ref/templates/):
- `skill-manifest.yaml` - Manifest skeleton
- `instructions.md` - Overview template
- `capability.md` - Capability doc template

## Examples

| Skill | Good example of |
|-------|-----------------|
| `social-authoring` | Complete skill with multiple capabilities, resources |
| `brand-onboarding` | Multi-step workflow with cost warnings |
| `content-scheduling` | State machine (status transitions) |
| `image-generation` | Sub-agent delegation pattern |
