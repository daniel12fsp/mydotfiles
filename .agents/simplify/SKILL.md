---
name: simplify
description: Review your complete body of work to simplify implementations, reuse shared code, remove dead code and leftovers, and replace shortcuts with proper solutions. Use after finishing a task, feature, or refactor.
---

# /simplify

Review your complete body of work before concluding, and apply the following checks:

## Checklist

1. **Identify missed opportunities for simplicity**
   - Look for over-engineered abstractions, unnecessary indirection, or overly verbose logic.
   - Simplify and flatten where clarity and maintainability improve, and apply those changes directly.

2. **Reuse code that makes sense to be shared**
   - Spot duplicated logic introduced across your changes.
   - Extract or reuse existing helpers/utilities where sharing genuinely reduces complexity.

3. **Remove code that is now dead**
   - Delete unused functions, variables, imports, types, branches, and files made obsolete by your changes.

4. **Find leftovers from previous attempts**
   - Strip out debug logs, commented-out code, temporary files, unused mocks, or orphaned edits from earlier iterations.

5. **Find shortcuts you took, and do them properly**
   - Replace hacks, fragile workarounds, hardcoded values, broad error suppressions, or skipped edge-case/type handling with proper implementations.[cite: 1]
