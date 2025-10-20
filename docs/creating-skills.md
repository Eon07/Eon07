# Creating Claude Skills

## What is a Skill?

A Claude skill is a specialized prompt or capability that extends Claude's functionality for specific tasks. Skills provide:
- Domain-specific knowledge
- Specialized workflows
- Structured approaches to common tasks
- Reusable patterns and templates

## Skill Structure

A typical skill directory contains:

```
skill-name/
├── skill.md          # Main skill prompt and instructions
├── README.md         # Documentation about the skill
├── examples/         # Example usage and outputs
└── resources/        # Supporting files, templates, etc.
```

## Writing a Skill Prompt

A good skill prompt should:

1. **Define the Purpose**: Clearly state what the skill does
2. **Provide Instructions**: Step-by-step guidance for the task
3. **Include Examples**: Show expected inputs and outputs
4. **Set Guidelines**: Establish best practices and constraints
5. **Define Output Format**: Specify how results should be structured

### Template

```markdown
# Skill Name

## Purpose
[Brief description of what this skill does]

## When to Use
[Situations where this skill is helpful]

## Instructions
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Guidelines
- [Guideline 1]
- [Guideline 2]

## Output Format
[Describe expected output structure]

## Examples
[Include examples of usage]
```

## Best Practices

- **Be Specific**: Clear, unambiguous instructions work best
- **Use Examples**: Show don't just tell
- **Keep it Focused**: Each skill should do one thing well
- **Make it Reusable**: Design for multiple use cases
- **Document Well**: Help users understand when and how to use the skill

## Testing Your Skill

1. Create the skill in your skills directory
2. Invoke it with Claude Code
3. Test with various inputs
4. Refine based on results
5. Document any limitations

## Sharing Skills

When sharing skills:
1. Include clear documentation
2. Provide usage examples
3. List any dependencies
4. Specify the license
