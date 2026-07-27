# LinkedIn AI Agent Workspace

Welcome to your LinkedIn AI Agent workspace. This repository is structured to support an autonomous or semi-autonomous LinkedIn content creation, scheduling, and analysis pipeline powered by **n8n** and LLM-based agents.

## Directory Structure

Here is an overview of the workspace directory layout and its purpose:

```text
linkedin-agent/
│
├── docker-compose.yml   # Multi-container Docker configuration for n8n and services
├── .env                 # Environment variables and API keys (ignored in production/git)
├── README.md            # Workspace documentation and guide
│
├── n8n/                 # Persistent storage directory for n8n (database, configuration, nodes)
│
├── knowledge/           # Input knowledge base for generating posts and analyzing data
│   ├── certificates/    # Certificates, credentials, or achievements to post about
│   ├── projects/        # Project summaries, documentation, and repositories to highlight
│   ├── blogs/           # Long-form blog posts or articles to repurpose into social posts
│   ├── notes/           # Quick ideas, thoughts, and drafts
│   ├── github/          # GitHub-related data, repositories info, or API dumps
│   ├── dashboards/      # Analytics dashboards or data outputs
│   └── screenshots/     # Images, media assets, or screenshots for visual posts
│
├── prompts/             # System prompts for different agent roles in the pipeline
│   ├── planner.md       # Selects topics and creates content calendars
│   ├── writer.md        # Crafts initial post drafts using source material
│   ├── editor.md        # Refines drafts for tone, formatting, and engagement
│   └── reviewer.md      # Final quality checks (formatting, policy compliance, links)
│
├── workflows/           # Exported n8n workflow JSON files
│
├── scripts/             # Python or Node.js helper scripts (API integrations, scrapers, data processing)
│
└── data/                # Temporary or persistent database files, CSV exports, or logs
```

## Getting Started

### Prerequisites

- [Docker](https://www.docker.com/) and Docker Compose installed on your system.

### Starting the Agent

1. Copy `.env` file and fill in your API credentials (e.g., OpenAI, Anthropic, LinkedIn APIs, etc.):
   ```bash
   cp .env.example .env # or edit the existing .env file directly
   ```

2. Start the n8n container:
   ```bash
   docker compose up -d
   ```

3. Access the n8n dashboard in your browser:
   * **URL:** [http://localhost:5678](http://localhost:5678)

## Prompt Roles

This system operates on a multi-agent prompt workflow under the `prompts/` directory:
- **Planner (`planner.md`)**: Analyzes your `knowledge/` folder (projects, certificates, blogs) to plan content topics, schedule times, and select formats (text, image, carousel).
- **Writer (`writer.md`)**: Converts knowledge inputs into raw post drafts, tailoring the content to LinkedIn's audience.
- **Editor (`editor.md`)**: Adjusts tone, adds line breaks, applies hooks, formatting, hashtags, and optimizes for readability.
- **Reviewer (`reviewer.md`)**: Checks the final draft against platform guidelines, checks for typos, ensures links are valid, and approves/rejects the post for publishing.
