# Windsurf Workflows

A collection of shareable workflows for [Windsurf](https://codeium.com/windsurf) (Cascade AI).

## Available Workflows

| Workflow | Description |
|---|---|
| **[/SendtoDevin](workflows/SendtoDevin.md)** | Push your Windsurf prototype to a Devin session for continued development |

## Installation

Copy any workflow file into your project's `.windsurf/workflows/` directory:

```bash
# From your project root
mkdir -p .windsurf/workflows
curl -o .windsurf/workflows/SendtoDevin.md \
  https://raw.githubusercontent.com/alexhammett-collab/windsurf-workflows/main/workflows/SendtoDevin.md
```

Or clone the whole repo and copy what you need:

```bash
git clone https://github.com/alexhammett-collab/windsurf-workflows.git
cp windsurf-workflows/workflows/SendtoDevin.md /path/to/your-project/.windsurf/workflows/
```

## Usage

Once installed, type `/SendtoDevin` in Windsurf's Cascade chat followed by your instructions:

```
/SendtoDevin Deploy this to Vercel and set up a custom domain
```

### Prerequisites for /SendtoDevin

- **Devin API key** — Set `DEVIN_API_KEY` in `~/.zshrc` (get your key from https://app.devin.ai/settings/api-keys)
- **SendtoDevin CLI** — The `~/bin/SendtoDevin` script must be installed

## Contributing

1. Add your workflow as a `.md` file in the `workflows/` directory
2. Use the YAML frontmatter + markdown format:
   ```markdown
   ---
   description: Short description of what the workflow does
   ---
   
   # Workflow Name
   
   Detailed steps here...
   ```
3. Update the table in this README
4. Open a PR

## License

MIT
