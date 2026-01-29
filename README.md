## Agent Skills for Dwizi

This directory contains **Agent Skills** tailored for the Dwizi and dzx.

Each subdirectory here is a self-contained skill, following the Agent Skills standard described in the Gemini CLI docs (`https://geminicli.com/docs/cli/skills/`).

### Layout

- `SKILL.md` in each subdirectory defines:
  - **name**: Unique, lowercase, dash-separated identifier.
  - **description**: When this skill should be used and what expertise it provides.
  - **Body**: Procedural guidance the agent follows when the skill is activated.

Additional optional folders per skill:

- `references/`: Docs, examples, specs relevant to the workflow.
- `scripts/`: Helper scripts or commands the agent might run.
- `assets/`: Templates or other reusable artifacts.

### Available Skills (initial set)

- `create-tool`: Guided workflow for designing and implementing a new Dwizi tool.
- `create-project`: Workflow for scoping and scaffolding a new project.
- `create-prompt`: Best practices–driven flow for crafting prompts and system instructions.
- `create-resource`: Guidance for writing structured docs, resources, and knowledge artifacts.

You can manage these skills using:

- `npx skill add dwizi/skills`

