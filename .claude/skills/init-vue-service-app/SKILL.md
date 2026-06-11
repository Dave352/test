---
name: init-vue-service-app
description: Orchestrate full Vue service app initialization. Use when Claude Code needs to create a new Vue service project and then set up shadcn-vue, by running create-vue-service first and setup-shadcn-vue second, with verification after each stage.
---

# Init Vue Service App

## Overview

Create a new Vue service application and then install shadcn-vue. This skill coordinates two focused skills while keeping their responsibilities separate.

## Orchestration

Run in this order:

1. `create-vue-service`
2. `setup-shadcn-vue`

Use the bundled script:

```bash
node .claude/skills/init-vue-service-app/scripts/init-vue-service-app.mjs <project-name>
```

If installed outside the working repository:

```bash
node /path/to/init-vue-service-app/scripts/init-vue-service-app.mjs <project-name> --skills-root /path/to/.claude/skills
```

## Workflow

1. Confirm the target project name or directory.
2. Run the orchestrator script.
3. Verify in the generated project:

```bash
pnpm lint
pnpm build
```

4. Report both stages separately: base Vue service creation and shadcn-vue setup.

## Output

The final project includes the base Vue service stack plus:

```text
components.json
shared/components/ui/button/
shared/components/ui/input/
shared/helpers/utils.ts
```
