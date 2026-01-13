# Creating a Skillset from Scratch

Complete guide to building a new skillset from zero.

## When to Create New Skillset

Create new skillset when:
- Functionality doesn't fit existing skill categories
- New domain area (e.g., analytics, email, video)
- Would require 3+ capabilities with shared patterns

Use existing skill when:
- Functionality extends current category
- Shares validation rules with existing skill

## Development Workflow

```
1. Plan → 2. Registry → 3. Folder → 4. Manifest → 5. Instructions → 6. First Capability → 7. Resources → 8. Test
```

---

## Step 1: Planning

Define before coding:

| Question | Example Answer |
|----------|----------------|
| What problem does this solve? | Generate video content for social platforms |
| What capabilities are needed? | create_video, edit_video, generate_thumbnail |
| What category? | content / assets / campaigns / knowledge / workspace |
| What tools required? | video_generator, workspace_write_operations |
| What validation rules? | supported_formats, duration_limits |

---

## Step 2: Add Registry Entry

Add to `skill-registry.yaml`:

```yaml
- skill_id: video-generation
  skill_path: _meta/skills/video-generation
  manifest_file: _meta/skills/video-generation/skill-manifest.yaml
  version: "1.0"
  status: beta  # beta | active | deprecated
  category: assets
  description: |
    Generate video content for social media platforms.
    Supports short-form video, thumbnails, and captions.
```

**Categories**: workspace, content, assets, knowledge, campaigns

---

## Step 3: Create Folder Structure

```bash
_meta/skills/[skill-name]/
├── skill-manifest.yaml
├── instructions.md
├── capabilities/
│   └── [first-capability].md
└── resources/           # Optional, add when needed
```

---

## Step 4: Write Manifest

See [ref/templates/skill-manifest.yaml](ref/templates/skill-manifest.yaml) for starter.

Required sections:

```yaml
skill_id: video-generation
version: "1.0"
status: beta

description: |
  One paragraph describing the skill purpose.

capabilities:
  create_video:
    description: Generate video from content or script
    instruction_file: capabilities/create-video.md
    required_params: [workspace_id, campaign_name, format]
    optional_params: [duration, style, music]
    trigger_patterns:
      - "create.*video"
      - "generate.*video"

required_tools:
  - workspace_read_operations
  - workspace_write_operations
  - video_generator

workspace_paths:
  # Define standard paths this skill uses
  output_folder: "/campaigns/[campaign-name]/content-assets/video/"

validation_rules:
  # Define constraints here, NOT in capability docs
  supported_formats: [short-video, reel, story]
  max_duration_seconds: 60
```

---

## Step 5: Write Instructions

See [ref/templates/instructions.md](ref/templates/instructions.md) for starter.

Keep under 120 lines. Include:
- Purpose (1-2 sentences)
- Core concepts
- Capabilities quick reference table
- Workflow overview
- Integration points with other skills
- See also section

---

## Step 6: First Capability

See [ref/templates/capability.md](ref/templates/capability.md) for starter.

Keep under 150 lines. Include:
- When to use / when NOT to use
- High-level process (3-5 steps)
- Key behaviors
- One brief example
- Error scenarios (not full templates)
- File references

---

## Step 7: Add Resources (When Needed)

Add to `resources/` when:
- Detailed examples exceed 2-3 in capability doc
- Platform-specific guides needed
- Workflow patterns are complex

Examples: `quick-reference.md`, `platform-content-structures-*.md`

---

## Step 8: Validation Checklist

Before finalizing:

- [ ] Registry entry added with correct path
- [ ] Manifest has all required sections
- [ ] Instructions under 120 lines
- [ ] Capability docs under 150 lines each
- [ ] No duplication between manifest and docs
- [ ] Validation rules only in manifest
- [ ] Cross-references use correct paths
- [ ] Follows token budgets from principles

---

## Example Walkthrough

See `social-authoring/` as reference implementation:
- [skill-manifest.yaml](../social-authoring/skill-manifest.yaml)
- [instructions.md](../social-authoring/instructions.md)
- [capabilities/create-social-post.md](../social-authoring/capabilities/create-social-post.md)
