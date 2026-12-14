# Ice God AI — Production Command Center v1.0

Local dashboard with four editable agent profiles, project context, task queue, manual handoffs, copyable prompts, output tracking and JSON backup/import. The initial profiles are also provided in agents.json; the dashboard uses embedded defaults.

## Launch
Enable GitHub Pages from main / root or serve index.html locally over localhost.

## Workflow
Create a project, save context, assign a task, copy the generated prompt into your AI service, paste the output, update status and create a handoff to another agent. Handoffs copy previous instructions and output; they do not execute AI automatically.

## Limitations and security
Browser localStorage only; no server, API, autonomous execution, shared multi-user memory or connected Notion/GitHub actions. Export backups. This repository is public; never commit API keys or private project information.

## Next
Authenticated backend, AI execution, persistent database, orchestrated delegation, approval gates and tool integrations.
