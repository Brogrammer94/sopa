# Claude Code Configuration for SOPA

This directory contains Claude Code agent configurations, skills, and commands to help with SOPA (Spatial Omics Pipeline and Analysis) development and usage.

## Skills

Skills provide specialized domain knowledge that Claude can use when helping with specific tasks.

### `sopa-agent`

**Location**: `.claude/skills/sopa-agent.md`

A comprehensive SOPA expert that provides:
- Deep knowledge of SOPA API and CLI
- Spatial omics analysis best practices
- Troubleshooting guidance
- Code examples and workflows
- Support for all SOPA-supported technologies (Xenium, Visium HD, MERSCOPE, CosMx, etc.)

**When to use**: Invoke this skill whenever you need help with SOPA-specific tasks, whether you're writing code, debugging issues, or learning about spatial omics analysis.

## Commands

Slash commands provide quick access to common workflows and tasks.

### `/sopa-pipeline`

**Location**: `.claude/commands/sopa-pipeline.md`

Generates a complete SOPA analysis pipeline tailored to your needs.

**Usage**: `/sopa-pipeline`

This command will:
1. Ask about your spatial omics technology and data
2. Generate a complete pipeline (API, CLI, or Snakemake)
3. Include all standard steps: reading, patching, segmentation, aggregation
4. Add optional steps like preprocessing, annotation, and export

**Example**:
```
User: /sopa-pipeline
Claude: I'll help you set up a SOPA pipeline. Which technology are you using?
...
```

### `/sopa-debug`

**Location**: `.claude/commands/sopa-debug.md`

Helps troubleshoot common SOPA issues.

**Usage**: `/sopa-debug`

Assists with:
- Segmentation problems (poor quality, no cells detected)
- Aggregation issues (low counts, missing genes)
- Memory and performance problems
- Data loading errors

**Example**:
```
User: /sopa-debug
User: I'm getting very few cells after segmentation
Claude: Let's debug your segmentation. Can you share your segmentation code?
...
```

### `/sopa-optimize`

**Location**: `.claude/commands/sopa-optimize.md`

Optimizes SOPA workflows for performance and quality.

**Usage**: `/sopa-optimize`

Helps with:
- Performance optimization (speed, memory)
- Quality improvements (better segmentation, transcript assignment)
- Workflow automation (Snakemake, Nextflow)
- Parameter tuning

**Example**:
```
User: /sopa-optimize
User: My pipeline is running out of memory on large images
Claude: Let's optimize your memory usage. What's your current patch_width setting?
...
```

## Directory Structure

```
.claude/
├── README.md           # This file
├── skills/
│   └── sopa-agent.md   # SOPA expert skill
└── commands/
    ├── sopa-pipeline.md  # Pipeline generation command
    ├── sopa-debug.md     # Debugging helper command
    └── sopa-optimize.md  # Optimization helper command
```

## Usage Examples

### Example 1: Creating a new analysis pipeline

```bash
# In Claude Code chat
/sopa-pipeline
```

Claude will guide you through creating a complete pipeline for your specific technology and needs.

### Example 2: Getting help with SOPA

Just mention SOPA in your question and Claude will automatically use the sopa-agent skill:

```
User: How do I segment cells using Cellpose in SOPA?
Claude: [Uses sopa-agent skill automatically]
I'll help you with Cellpose segmentation in SOPA...
```

### Example 3: Debugging issues

```bash
# In Claude Code chat
/sopa-debug

# Then describe your issue
I'm running SOPA segmentation but getting zero cells detected
```

### Example 4: Optimizing performance

```bash
# In Claude Code chat
/sopa-optimize

# Then explain what you want to optimize
My pipeline takes too long to process a 50GB image
```

## Contributing

When adding new skills or commands:

1. **Skills** (`.claude/skills/*.md`): Provide domain knowledge and expertise
   - Include comprehensive information about the topic
   - Provide code examples and best practices
   - Explain when the skill should be used

2. **Commands** (`.claude/commands/*.md`): Provide task-specific workflows
   - Start with a YAML frontmatter with `description`
   - Include clear task description and approach
   - List questions to ask the user
   - Provide structured guidance

## Learn More

- **SOPA Documentation**: https://github.com/gustaveroussy/sopa
- **SOPA Paper**: Nature Communications (2024)
- **SpatialData**: https://github.com/scverse/spatialdata
- **Claude Code Docs**: https://docs.claude.com/claude-code

## Version

Last updated: 2025-11-16
SOPA version: 2.1.4
