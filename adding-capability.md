# Adding a Capability to Existing Skill

Guide for extending an existing skill with a new capability.

## When to Add Capability

Add capability when:
- Functionality fits within existing skill scope
- Shares validation rules with skill
- Uses same workspace paths
- Related trigger patterns

Create new skill instead when:
- Distinct domain area
- Needs different validation rules
- Unrelated to existing capabilities

---

## Steps

### 1. Define Capability in Manifest

Add to `skill-manifest.yaml` under `capabilities:`:

```yaml
capabilities:
  # ... existing capabilities ...

  new_capability_name:
    description: One-line description of what it does
    instruction_file: capabilities/new-capability-name.md
    required_params:
      - param1
      - param2
    optional_params:
      - param3
    trigger_patterns:
      - "pattern.*to.*match"
      - "alternate.*pattern"
    # Optional hooks
    post_creation_hooks:
      - validate_something
```

### 2. Add Validation Rules (if needed)

If capability introduces new formats/types, add to `validation_rules:`:

```yaml
validation_rules:
  # ... existing rules ...
  supported_new_formats:
    - format-a
    - format-b
```

### 3. Create Capability Doc

Create `capabilities/new-capability-name.md`.

Use template: [ref/templates/capability.md](ref/templates/capability.md)

Keep under 150 lines. Structure:
- When to use / when NOT to use
- Required/optional parameters (reference manifest)
- High-level process (3-5 steps)
- Key behaviors
- One brief example
- Error scenarios
- Integration points
- File references

### 4. Add Resources (if needed)

If capability needs detailed reference docs, add to `resources/`:
- Platform-specific guides
- Detailed examples
- Workflow patterns

### 5. Update Related Files

If capability affects other skill components:
- Update `instructions.md` capabilities table
- Update `resources/quick-reference.md` if exists
- Add to related skill manifests (e.g., scheduling)

### 6. Verify

- [ ] Manifest entry is valid YAML
- [ ] `instruction_file` path is correct
- [ ] Capability doc under 150 lines
- [ ] No duplication with manifest
- [ ] Cross-references resolve

---

## Example: Adding Twitter to Social Authoring

### 1. Manifest Update

```yaml
supported_platforms:
  - facebook
  - instagram
  - google
  - linkedin
  - twitter  # Added

supported_formats:
  # ... existing ...
  twitter:
    - tw-post
    - tw-thread
    - tw-reply
```

### 2. Resource File Added

Created `resources/platform-content-structures-twitter.md`

### 3. References Updated

- Updated `capabilities/create-social-post.md` File References
- Updated `resources/quick-reference.md` tables
- Updated `content-scheduling/skill-manifest.yaml`

See [../social-authoring/](../social-authoring/) for full implementation.
