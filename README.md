# Rezi MCP

Rezi MCP lets supported AI clients connect to your Rezi account so they can read and update your resumes and cover letters, and look up jobs while helping you tailor an application.

## Server URL

```text
https://api.rezi.ai/mcp
```

## Connect

### Claude Code

Install the Rezi plugin to get the MCP connection plus resume-tailoring and job-search workflows. Run inside Claude Code:

```text
/plugin marketplace add rezi-io/rezi-mcp
/plugin install rezi@rezi-plugins
```

Follow the installation prompts, reload plugins if requested, and open `/mcp` to sign in to Rezi. Then try `/rezi:tailor-resume` or `/rezi:find-jobs`. See the [plugin guide](plugins/rezi/README.md) for examples and setup details.

To connect just the MCP server without installing the plugin, run in your terminal:

```bash
claude mcp add rezi --transport http https://api.rezi.ai/mcp
```

Open `/mcp` inside Claude Code to complete authentication. Choose either the plugin or the direct connection to avoid duplicate Rezi tools.

### Claude web, Desktop, and Cowork

Open Claude's connector settings and add a custom connector with URL `https://api.rezi.ai/mcp`. Sign in to Rezi and approve the consent screen. Available connector settings depend on your Claude plan and organization permissions.

The custom connector provides the Rezi tools. The plugin additionally bundles workflow skills for supported Claude surfaces. See [publishing on Claude](docs/claude-publishing.md) for the separate directory-submission steps; this repository's marketplace does not imply Anthropic listing or verification.

### Cursor

Add this to your `mcp.json`:

```json
{
  "mcpServers": {
    "rezi": {
      "url": "https://api.rezi.ai/mcp",
      "transport": "streamable-http"
    }
  }
}
```

### Any compatible MCP client

If your client supports remote streamable HTTP MCP servers, point it to:

```text
https://api.rezi.ai/mcp
```

## First-time sign in

The first time your MCP client tries to use a Rezi tool, it opens the Rezi login flow in your browser. After you sign in, the client stores the access token and keeps using it until it expires. In normal use, you only need to sign in again when that token expires or if you reconnect the server.

## Available tools

### Resumes

| Tool | What it does |
|------|--------------|
| `list_resumes` | Shows your resumes, ordered by most recently updated. Returns 10 by default, up to 200. |
| `read_resume` | Returns a resume's editable content, including hidden entries and sections, its matching keywords when it has them, and a link that opens it in Rezi. |
| `get_resume_format` | Describes supported resume sections and content fields. Use it before preparing writes. |
| `write_resume` | Creates a new resume or updates an existing one, including hiding or showing entries and some sections. It does not change the template or design. |
| `duplicate_resume` | Copies a resume, including its template and design. Can set a job description, company, and job title on the copy. The cover letter is not copied. |
| `delete_resume` | Permanently deletes a resume, along with its share links and any unfinished AI interviews made from it. This cannot be undone. The resume's cover letter is kept. |

### Keywords

| Tool | What it does |
|------|--------------|
| `generate_keywords` | Generates matching keywords from a resume's job description and saves them on the resume, replacing any it already has. The resume needs a job description first. `read_resume` shows which keywords the resume already contains. |

### Cover letters

| Tool | What it does |
|------|--------------|
| `list_cover_letters` | Shows your cover letters, ordered by most recently updated. |
| `read_cover_letter` | Returns a cover letter's content, contact details, and current revision. |
| `write_cover_letter` | Creates a cover letter, optionally attached to a resume, or updates an existing one. |

### Jobs

| Tool | What it does |
|------|--------------|
| `search_jobs` | Searches job listings by role and location, 10 results per page. Can filter to remote jobs only. |
| `get_job_details` | Fetches the full details for a job found through `search_jobs`. |
| `auto_apply_job` | Coming soon: will apply to a job from `search_jobs` with one of your resumes. For now it submits nothing; apply through the job's apply link from `get_job_details`. |

## Typical workflows

### Update an existing resume

1. Use `list_resumes` to find the right resume.
2. Use `read_resume` to load it.
3. Use `get_resume_format` to check the current content format.
4. Ask your AI client to make changes.
5. Use `write_resume` with the existing `resume_id` and only the updated fields, then read the resume back to verify.

When updating, only the fields you send are changed. Sections you do not include are preserved. Changing the text of a description, skill, or the summary replaces that field's formatting (bold, links) with plain text.

### Create a new resume

Call `get_resume_format` to check the current content format, then call `write_resume` without `resume_id`. Rezi creates a new resume and fills in the standard defaults needed for it to work correctly in the product. Reuse the returned ID for subsequent updates.

### Tailor a resume to a job

1. Use `search_jobs` to find a role.
2. Use `get_job_details` to read the full posting.
3. Use `list_resumes` to find the resume to start from.
4. Use `duplicate_resume` with the job description, company, and job title to make a copy for that job. Your original resume stays unchanged.
5. Use `read_resume` to load the copy and see its matching keywords. If it has none, use `generate_keywords` first.
6. Use `get_resume_format` and ask your AI client to tailor the copy for that job.
7. Use `write_resume` with the copy's ID to save the changes, then read the resume back to verify.

### Write a cover letter

1. Use `read_resume` to check whether the resume already has a cover letter (`coverLetterId`).
2. If it has none, use `write_cover_letter` with the resume's ID to create one attached to it.
3. To update a cover letter, use `read_cover_letter` first, then `write_cover_letter` with the revision it returned. If the letter changed in Rezi in between, read it again and redo the edit.

### Hide or show content

Use `write_resume` to hide or show an entry (its `hide` field) or a whole section. The contact, summary, experience, education, and skills sections are always shown; hide their entries instead. Hidden content stays saved in Rezi but does not appear on the resume.

## Authentication and data access

- Rezi uses OAuth with a browser consent flow, dynamic client registration, and S256 PKCE.
- The MCP client manages its stored access token. Rezi stores a hashed, revocable credential using its MCP key store.
- The current server issues 30-day access tokens and does not issue refresh tokens. Reconnect when a token expires or is revoked.
- Resume reads and writes are authorized against the signed-in account's ownership. The server uses stateless Streamable HTTP; authorization is not tied to one server process or an in-memory MCP session.
- Resume content and tool inputs and outputs pass between the AI client and Rezi to perform requested tasks. Never put account passwords or access tokens in public issues or plugin configuration committed to GitHub.

See [Rezi's privacy policy and terms](https://www.rezi.ai/legal), the [MCP setup guide](https://www.rezi.ai/rezi-docs/resume-mcp-server), or contact [support@rezi.io](mailto:support@rezi.io).

## Plugin development

The marketplace catalog is `.claude-plugin/marketplace.json`. The self-contained Claude plugin lives in `plugins/rezi`; it includes the remote MCP connection and two workflow skills, with no local server or install scripts.

```bash
claude plugin validate --strict ./plugins/rezi
claude plugin validate --strict ./.claude-plugin/marketplace.json
claude --plugin-dir ./plugins/rezi
```

See [publishing on Claude](docs/claude-publishing.md) for testing and directory submission. Manifest validation alone does not verify login or tool execution.
