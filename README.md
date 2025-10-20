# Claude Skills Repository

A collection of custom skills for Claude Code, designed to enhance Claude's capabilities for specific tasks and workflows.

## What are Claude Skills?

Claude skills are specialized capabilities that can be invoked to perform specific tasks. They provide domain knowledge and specialized workflows that help Claude complete complex tasks more effectively.

## Repository Structure

```
.
├── skills/              # Collection of Claude skills
│   └── [skill-name]/   # Individual skill directories
├── templates/          # Templates for creating new skills
└── docs/              # Documentation and guides
```

## Available Skills

- **short-business-requirements**: Skill for generating concise business requirements

## Creating a New Skill

Skills are organized as individual directories containing:
- Skill definition and prompts
- Supporting files and resources
- Documentation specific to that skill

See the `templates/` directory for starter templates.

## Usage

To use a skill with Claude Code:
1. Place the skill in your Claude Code skills directory
2. Invoke the skill by name when needed
3. Claude will use the skill's specialized knowledge to help with your task

## Contributing

Feel free to add your own skills to this repository! Follow the structure in the templates directory.

## License

MIT License - Feel free to use and modify these skills for your needs.
