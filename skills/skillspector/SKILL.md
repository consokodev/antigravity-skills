---
name: skillspector
description: Security scanner for AI agent skills. Use this skill when the user wants to scan an agent skill, repository, or MCP server for vulnerabilities, malicious patterns, and security risks before installing.
---

# SkillSpector

SkillSpector is a security scanner for AI agent skills. It detects vulnerabilities, malicious patterns, and security risks.

## When to use

Use this skill whenever you need to evaluate the safety of an AI agent skill, MCP server, or codebase.

## How to use

SkillSpector can be run easily using `uvx` without requiring prior installation:

```bash
uvx --from git+https://github.com/NVIDIA/skillspector.git skillspector scan <path_or_url>
```

You can scan:
- A local skill directory: `uvx --from git+https://github.com/NVIDIA/skillspector.git skillspector scan ./my-skill/`
- A single SKILL.md file: `uvx --from git+https://github.com/NVIDIA/skillspector.git skillspector scan ./SKILL.md`
- A Git repository: `uvx --from git+https://github.com/NVIDIA/skillspector.git skillspector scan https://github.com/user/my-skill`

### Output formats

If you need the output in a structured format for further analysis:
- JSON: Add `--format json --output report.json`
- Markdown: Add `--format markdown --output report.md`

### LLM Analysis vs Static Analysis

By default, SkillSpector attempts LLM semantic analysis, which requires API keys (like `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`). 
If API keys are not available in the environment, or you want a faster static-only scan, append the `--no-llm` flag:

```bash
uvx --from git+https://github.com/NVIDIA/skillspector.git skillspector scan <path_or_url> --no-llm
```

## Interpreting the Results

- **Risk Score**: 0-100. Higher is more dangerous.
- **Severity Levels**:
  - `0-20` (LOW): SAFE
  - `21-50` (MEDIUM): CAUTION
  - `51-80` (HIGH): DO NOT INSTALL
  - `81-100` (CRITICAL): DO NOT INSTALL

Use the output to inform the user about specific risks and recommendations before they proceed with using a skill.
