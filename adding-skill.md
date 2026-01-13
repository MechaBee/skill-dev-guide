# Adding a Skill to Existing Skillset

Guide for adding a new skill to an existing skill registry.

## When to Add Skill vs Capability

**Add new skill when:**
- Functionality is distinct from existing skills
- Has own set of capabilities
- Needs separate manifest/validation rules

**Add capability instead when:**
- Extends existing skill functionality
- Shares validation rules with skill
- Same trigger domain

---

## Steps

### 1. Add Registry Entry

Add to `skill-registry.yaml` under appropriate category:

```yaml
- skill_id: [skill-name]
  skill_path: _meta/skills/[skill-name]
  manifest_file: _meta/skills/[skill-name]/skill-manifest.yaml
  version: "1.0"
  status: beta
  category: [workspace|content|assets|knowledge|campaigns]
  description: |
    Brief description of what this skill does.
```

### 2. Create Folder Structure

```
_meta/skills/[skill-name]/
├── skill-manifest.yaml
├── instructions.md
└── capabilities/
    └── [first-capability].md
```

### 3. Write Manifest

Use template: [ref/templates/skill-manifest.yaml](ref/templates/skill-manifest.yaml)

Required fields:
- `skill_id`, `version`, `status`
- `description`
- `capabilities` (at least one)
- `required_tools`
- `validation_rules`

### 4. Write Instructions

Use template: [ref/templates/instructions.md](ref/templates/instructions.md)

Keep under 120 lines. Include:
- Purpose
- Capabilities table
- Workflow overview
- Integration points

### 5. Write First Capability

Use template: [ref/templates/capability.md](ref/templates/capability.md)

Keep under 150 lines.

### 6. Verify

- [ ] Registry entry path is correct
- [ ] Manifest is valid YAML
- [ ] References resolve correctly
- [ ] Follows token budgets

---

## Example

How `image-generation` was added alongside `social-authoring`:

```yaml
# In skill-registry.yaml
- skill_id: image-generation
  skill_path: _meta/skills/image-generation
  manifest_file: _meta/skills/image-generation/skill-manifest.yaml
  version: "1.0"
  status: beta
  category: assets
  description: |
    Generate AI images with optimized prompts and documentation.
```

See [../image-generation/](../image-generation/) for full implementation.
