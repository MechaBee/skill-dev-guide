# Skills Refactoring Principles

## Core Philosophy
- **Concise is key**: Every line must justify its token cost
- **Progressive disclosure**: Overview in main doc, details in reference files
- **Trust Claude**: Don't explain what Claude already knows

## Structure Rules

1. **Main instruction file < 150 lines**
   - If longer, split into reference files
   - Keep only essential execution guidance

2. **Information hierarchy**:
   - Level 1 (Registry): Skill exists, basic description
   - Level 2 (Manifest): Capability summaries, trigger patterns, validation rules
   - Level 3 (Introduction): Relationships, workflows, decision guides
   - Level 4 (Capability): Specific execution instructions
   - Level 5 (Reference): Detailed examples, edge cases

3. **Never duplicate**:
   - Validation rules → Manifest only
   - Platform lists → Manifest only
   - Detailed examples → Reference files only
   - Workflows → Introduction only

## Writing Rules

4. **High freedom by default**:
   - Describe WHAT to do, not HOW
   - No pseudocode unless task is fragile/critical
   - Trust Claude to handle: parsing, validation messages, error text, formatting

5. **Remove entirely**:
   - ❌ Step-by-step pseudocode (unless critical path)
   - ❌ Full error message templates
   - ❌ Obvious explanations
   - ❌ Multiple detailed examples in main doc
   - ❌ Parameter descriptions if in manifest
   - ❌ Validation rules if in manifest

6. **Keep concise**:
   - ✅ High-level process (3-5 steps)
   - ✅ Key behaviors and principles
   - ✅ When to use / when NOT to use
   - ✅ Integration points
   - ✅ One brief example (details → reference)
   - ✅ Pointers to reference docs

7. **Use efficient formats**:
   - Tables over prose for comparisons
   - Bullet lists over paragraphs
   - Code blocks for structure/paths
   - Workflow diagrams: `A → B → C`

## Content Rules

8. **Error handling**:
   - Describe scenarios, not exact messages
   - Principle: "Explain valid formats and ask for clarification"
   - Not: Full templated response text

9. **Examples**:
   - Main doc: 1-2 brief examples showing approach
   - Reference doc: 5-10 detailed examples with full output

10. **Cross-references**:
    - Point to manifest for validation rules
    - Point to introduction for workflows
    - Point to reference for detailed examples
    - Format: "See [file] for [specific info]"

## Testing Questions

Before finalizing, ask:

- ❓ "Does Claude really need this explanation?"
- ❓ "Can I assume Claude knows this?"
- ❓ "Is this in the manifest already?"
- ❓ "Would this be better in a reference file?"
- ❓ "Am I over-specifying the HOW instead of the WHAT?"

## Token Budget Targets

| Document Type | Target Lines | Target Tokens |
|---------------|--------------|---------------|
| Registry entry | 5-10 | 50-100 |
| Manifest | 50-100 | 500-800 |
| Introduction | 100-120 | 600-900 |
| Capability | 100-150 | 600-1000 |
| Reference file | No limit | As needed |

## Red Flags

🚩 Capability doc > 150 lines → Split to reference
🚩 Repeating manifest data → Remove, reference manifest
🚩 Pseudocode for non-critical task → Replace with principles
🚩 Multiple output examples → Move to reference
🚩 Explaining date parsing → Trust Claude
🚩 Full error templates → Keep scenario, remove template
🚩 "Step 1, Step 2..." for flexible task → Use high-level process

---

**One-sentence summary**: Write the minimum Claude needs to execute correctly, reference everything else.