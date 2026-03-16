# Feature Brief Template

## Task Description
**Objective:** [Clear statement of what needs to be built]

**Problem:** [Why this feature is needed]

**Solution:** [High-level approach]

## Context Requirements

### Project Context
- **Project:** [Project name]
- **Stack:** [Technologies]
- **Files:** [Relevant files]

### Constraints
- [Must have constraints]
- [Must NOT do]

### Dependencies
- [External dependencies]
- [Internal dependencies]

## Success Criteria

### Functional Requirements
- [ ] [Requirement 1]
- [ ] [Requirement 2]
- [ ] [Requirement 3]

### Non-Functional Requirements
- **Performance:** [Expected performance]
- **Security:** [Security requirements]
- **Testing:** [Test coverage]

## Output Format

**Expected deliverable:** [Description]

**Format:** [Code, documentation, tests]

**Location:** [Where to put files]

## Example Usage

```javascript
const brief = {
  objective: "Add user authentication",
  problem: "Users cannot log in",
  solution: "Implement JWT-based auth",
  constraints: ["No breaking changes", "Backward compatible"],
  success: ["Users can log in", "Tokens refresh automatically"]
};
```

## Integration with orchestrator-lite

```javascript
const { orchestratoredSpawn } = require('orchestrator-spawn-skill');

await orchestratoredSpawn('Add user authentication', {
  template: 'feature',
  projectPath: '/path/to/project',
  stack: ['node', 'typescript', 'jwt']
});
```
