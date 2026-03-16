# agent-templates

**Brief templates for OpenClaw multi-agent tasks**

Library of structured brief templates for common task types.

## Templates

1. **[Feature Brief](feature-brief-template.md)** - New features
2. **[Bugfix Brief](bugfix-brief-template.md)** - Bug fixes
3. **[Refactor Brief](refactor-brief-template.md)** - Code refactoring
4. **[Research Brief](research-brief-template.md)** - Research tasks
5. **[Multi-Agent Brief](multi-agent-brief-template.md)** - Parallel/sequential tasks
6. **[API Integration Brief](api-integration-brief-template.md)** - API integrations
7. **[Testing Brief](testing-brief-template.md)** - Test implementation
8. **[Documentation Brief](documentation-brief-template.md)** - Documentation

## Quick Start

```javascript
const { orchestratoredSpawn } = require('orchestrator-spawn-skill');

// Use feature template
await orchestratoredSpawn('Add user authentication', {
  template: 'feature',
  projectPath: '/my/project'
});

// Use bugfix template
await orchestratoredSpawn('Fix login bug', {
  template: 'bugfix',
  severity: 'critical'
});
```

## Template Structure

Each template includes:
- **Task Description:** Objective, problem, solution
- **Context Requirements:** Project, constraints, dependencies
- **Success Criteria:** Functional and non-functional requirements
- **Output Format:** Expected deliverable and format
- **Example Usage:** Code examples

## Integration

Works with:
- **orchestrator-lite:** Automatic task classification
- **orchestrator-spawn-skill:** Structured briefs
- **Any OpenClaw agent:** Standardized briefs

## Contributing

Add new templates by:
1. Copy existing template
2. Customize for task type
3. Add to README
4. Submit PR

## License

MIT
