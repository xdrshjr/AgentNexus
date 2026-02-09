<div align="center">
  <img src="assets/logo.svg" alt="AgentNexus Logo" width="150" height="150">

  # AgentNexus

  **The Central Hub for Multi-Agent Coordination**

  [![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
  [![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue.svg)](https://www.typescriptlang.org/)
  [![Node](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)
</div>

---

AgentNexus is a powerful multi-agent orchestration system that assembles virtual teams to tackle complex tasks. Each team consists of **3 specialized executor agents + 1 independent QA agent**, coordinated by a **Leadership Council** using separation-of-powers governance (三权分立).

## What You Get

- **Requirement Clarification** to ensure clear understanding before starting
- **Leadership Council (三权分立)** with three domain leaders who coordinate everything
  - Planning Authority Leader - approves plans and task design
  - Execution Authority Leader - monitors progress and handles coordination
  - Quality Authority Leader - oversees QA validation and final acceptance
- **3 Dynamic Team Members** assembled for your specific task
- **Independent QA Agent** who validates all deliverables
- **Two Modes**: Full Auto (hands-off) or Supervised (you control milestones)
- **Professional Deliverables** aggregated from team outputs

## How To Use

Simply describe what you need:

```
Build a Chrome extension that highlights text on webpages and saves to a notes panel
```

The Leadership Council will:
1. **Clarify requirements** through adaptive Q&A (2-3 rounds)
2. Analyze your task with enriched understanding
3. Propose a 3-person executor team + 1 QA agent configuration
4. Ask you to choose FULL_AUTO or SUPERVISED mode
5. Coordinate execution and deliver

## Examples

### Programming Tasks
- "Create a Python script to batch resize images"
- "Build a REST API for a todo app with user authentication"
- "Write a React component library for data tables"

### Writing Tasks
- "Write a technical blog post explaining Kubernetes to beginners"
- "Create product documentation for my SaaS API"
- "Draft a project proposal for stakeholder review"

### Research Tasks
- "Research competitor pricing strategies in the CRM market"
- "Analyze the pros/cons of microservices vs monoliths"
- "Survey current state of LLM deployment options"

### Design Tasks
- "Design a landing page for my mobile app"
- "Create a logo and brand guidelines for my startup"
- "Design a user flow for an e-commerce checkout"

## Mode Selection

### FULL_AUTO
- Team works autonomously
- You get the final result directly
- Best for: Well-defined tasks, when you trust the process

### SUPERVISED
- You confirm at key milestones:
  - Understanding of requirements
  - Team plan and approach
  - Draft/prototype review
  - Final delivery
- Best for: Complex tasks, when you want control

## Team Dynamics

- **Parallel Work**: Team members work on their subtasks simultaneously
- **Direct Collaboration**: They can communicate via WHITEBOARD when needed
- **Leadership Oversight**: Three domain leaders coordinate progress and resolve disputes
- **Safeguards**: Multi-domain approval, cross-check protocol, 3-time rework limit

## Project Tracking

Each project generates a Markdown log:
```
projects/
├── project-abc123.md      # Full project history
└── deliverables/          # All output files
```

## Tips for Best Results

1. **Answer clarification questions thoughtfully** - the Leadership Council will ask 5 questions per round to understand your needs
2. **Be specific** about requirements and constraints during clarification
3. **Choose mode based on complexity** - use SUPERVISED for critical tasks
4. **Review the proposed team** - you can suggest role adjustments
5. **Provide feedback** during milestones in SUPERVISED mode
6. **Trust the process** - the Leadership Council uses checks and balances for quality

## Configuration

### Project Directory

Set custom project directory using one of these methods:

**Environment Variable**:
```bash
export CLAWD_PROJECTS_DIR="/path/to/your/projects"
```

**Config File** (`~/.claude/config.json`):
```json
{
  "projectsDirectory": "/Users/username/Documents/multi-agent-projects"
}
```

**Note**: Use absolute paths. Relative paths are resolved from the current working directory.

## Troubleshooting

### Common Issues

1. **Project Directory Not Found**
   - Verify path in `~/.claude/config.json` or set `CLAWD_PROJECTS_DIR`

2. **Agent Timeout**
   - Execution Authority Leader automatically restarts agent (max 2 restarts)
   - After 3 failures, escalates to user

3. **QA Validation Failure**
   - Executor receives fix guidance and retries (max 3 attempts)

4. **State File Corruption**
   - Run `node scripts/migrate-state.js --project PROJECT_ID` to repair

5. **Skill Discovery Failure**
   - Ensure Claude Code has access to skill discovery tools

## Architecture

```
User Request
    ↓
[Leadership Council] Clarify → Analyze → Assemble Team → Choose Mode
    ↓
[Agent 1] ←→ [Agent 2] ←→ [Agent 3] → [QA Agent]
    ↓
[Leadership Council] Multi-Domain Review → Aggregate → Deliver
```

## Why AgentNexus?

- **🎯 Intelligent Coordination**: Leadership Council ensures quality through checks and balances
- **⚡ Parallel Execution**: Multiple agents work simultaneously for faster results
- **🔒 Quality Assured**: Independent QA validation on every deliverable
- **🌐 Task-Agnostic**: Works for code, documents, research, design, and more
- **🎛️ Flexible Control**: Choose between autonomous or supervised execution modes
- **📊 Full Transparency**: Complete audit trail and project tracking

## Built For

- **OpenClaw** users seeking powerful multi-agent orchestration
- **Claude Code** developers automating complex workflows
- Teams requiring enterprise-grade AI coordination
- Anyone building with multi-agent AI systems

---

**Ready to experience the power of AgentNexus?** Just describe your task!
