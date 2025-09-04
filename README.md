# ACS Voice Expert

Specialized in voice systems, telephony, and call center operations

## Overview

This repository contains the configuration for the ACS Voice Expert agent, part of the ACS multi-agent system.

## Structure

```
/
├── agent-config/       # Agent configuration files
│   ├── agent.yaml     # Main configuration
│   ├── prompts/       # Versioned prompts
│   └── tools/         # Tool definitions
├── knowledge/         # Knowledge base documents
├── docs/             # Documentation
└── .github/          # GitHub Actions workflows
```

## Configuration

The main configuration is in `agent-config/agent.yaml`. This file defines:
- Agent identity and metadata
- Personality and communication style
- System prompts
- Model preferences
- Tool integrations
- Knowledge sources

## Deployment

This agent is automatically deployed when changes are pushed to the main branch.
The GitHub Action in `.github/workflows/sync-agent.yml` handles the synchronization.

## Version History

- **v1.0.0** - Initial release

## Development

To modify this agent:
1. Edit the configuration in `agent-config/agent.yaml`
2. Update version number
3. Add changelog entry
4. Push to main branch
5. Agent will auto-sync to production

## License

Proprietary - AustenTel Communications
