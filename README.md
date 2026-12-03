# Agent Customizations

A curated personal catalog of reusable skills, custom agents, and instruction rules. Originals are not moved or modified. Nothing is installed automatically.

## Choose bundles

| Plugin | Skills | Agents | Instruction rules |
| --- | --- | --- | --- |
| `focused-core` | `logical-flow-review`, `contract-change` | `flow-reviewer` | Focused changes and honest validation |
| `business-testing` | `test-writer` | `business-test-writer` | Business-logic-only testing |
| `pragmatic-dotnet` | `dotnet-change` | None | C# conventions |
| `deliberate-frontend` | `frontend-design`, `svelte-frontend` | `interface-reviewer` | Frontend defaults |
| `safe-operations` | `infrastructure-flow-review`, `hosting-handoff` | None | Infrastructure and hosting boundaries |

The .NET bundle requires strongly typed JSON deserialization with `System.Text.Json.JsonSerializer`, thin typed clients over `HttpClient` for documented APIs, and explicit model properties and database fields rather than property bags. Never create `partial` classes; surface conflicting generator requirements before proceeding. Do not default classes to `sealed`.

The reusable [.NET EditorConfig](plugins/dotnet/.editorconfig) specifies spaces rather than tabs,
four-space indentation, a 100-character line limit, and mandatory C# control-flow braces even for
single-statement bodies. Copy it to a target project's root as `.editorconfig`, or merge its settings
into an existing file; installing the plugin does not apply EditorConfig settings to target projects.
The brace rule uses the C# `IDE0011` analyzer at error severity; build enforcement requires code-style
analysis to be enabled in the target project. `max_line_length` is an editor/formatter hint where
supported, not a built-in C# compiler line-length check.

Suggested combinations:

- C# backend: core + testing + dotnet.
- Svelte app: core + testing + frontend.
- Full stack: core + testing + dotnet + frontend.
- Hosting/infrastructure: core + operations. No automated infrastructure tests.
- Everything: install all five plugins; there is no duplicate-content omnibus plugin.

## Install in VS Code

Use a current VS Code build and the Copilot harness with agent plugins enabled.

1. Run **Chat: Open Customizations** and open **Plugins**.
2. Add this repository as a marketplace using the available marketplace controls. The catalog is [marketplace.json](.github/plugin/marketplace.json).
3. Install only the desired bundles. Use workspace-specific enablement where supported for marketplace installs.
4. Start a fresh session and confirm the intended skills, agents, and instructions are listed. Try a small representative task to verify actual use.

You can alternatively use **Chat: Install Plugin from Source** and select an individual local folder under [plugins](plugins). Do not select the repository root as a plugin: it is a marketplace containing five plugins.

Marketplace installations and direct local-folder installations have different update/enablement behavior. In current Copilot CLI, path-sourced plugins in a local marketplace load from their source directory; direct local installations are cached and must be reinstalled after edits. Confirm behavior in your specific host.

## Install with current Copilot CLI

From this repository in PowerShell:

```powershell
copilot plugin marketplace add .
copilot plugin marketplace browse personal-agent-customizations
copilot plugin install focused-core@personal-agent-customizations
copilot plugin install business-testing@personal-agent-customizations
copilot plugin install pragmatic-dotnet@personal-agent-customizations
```

Install `deliberate-frontend` and `safe-operations` the same way when wanted. CLI installation affects that CLI user's configuration; it is not inherently project-local. Use supported workspace enablement controls rather than assuming a different working directory isolates installations.

For a Git-hosted marketplace, replace `.` with the repository URL or `owner/repo`. Publishing is a separate explicit action; this project does not configure a remote, push, or install anything.

Update a registered remote catalog with `copilot plugin marketplace update personal-agent-customizations`, then update selected plugins with `copilot plugin update NAME`. Do not assume personal remote plugins auto-update.

## Copy instead of installing

- Copy an individual skill directory into the target repository's `.github/skills/`.
- Copy an agent file from a plugin's `com.github.copilot/agents/` into `.github/agents/`.
- Copy a rule file from `com.github.copilot/rules/` into `.github/instructions/`.
- Preserve skill folder names and YAML frontmatter. Review local requirements before applying shared defaults.

Copied files become project-owned forks; they do not track central updates. Avoid installing and copying the same component together. Duplicate-name precedence differs across hosts.

## Scope and compatibility

Skills define procedures; agents define optional specialized workers; rules supply automatically applicable guidance where supported. Agents do not automatically run just because a plugin is installed.

The bundles use Agent Plugins 1.0. Skills are portable; agents and rules live under `com.github.copilot` and require a compatible Copilot client. Other clients can ignore those components. The locally detected CLI was 1.0.49-1, older than the documentation used to author this format; runtime discovery must be checked on the actual client before relying on it. Use the copy workflow if plugin support is unavailable.

No models, hooks, scheduled tasks, executable integrations, or MCP servers are bundled. Reviewers have read/search tools only. The test-writing agent can edit and execute existing targeted checks through host-provided tools.

New workflow ideas are defaults inferred from recurring work, not assertions that every project shares the same architecture. Project-specific frameworks, databases, file layout, commands, branding, and deployment ownership remain in their own repositories.

## Provenance and exclusions

The inventory covered customization filenames under the Windows home configuration/repository roots and Ubuntu WSL repositories and user customization locations. This was not an indiscriminate scan of personal documents or credential stores.

- Adapted the portable `frontend-design` and `svelte-frontend` skills from the personal RSS-reader repository.
- Consolidated the test-writing document created in this conversation and the explicit business-logic-only testing preference.
- Generalized reusable C# conventions from the personal RSS-reader and scheduling projects. Their conflicting endpoint/state architectures were deliberately not made universal.
- Used application/hosting separation in personal static-site and hosting instructions to inform the hosting handoff.
- Used recurring contract, configuration, logical review, and deployment questions to propose the new workflow skills.
- Windows user instruction files favored PowerShell. That preference is scoped to Windows, not imposed on WSL sessions.
- The WSL user instruction file inspected was empty; it supplied no conventions.
- Did not import work-repository content, internal tools/playbooks, vendor/system skills, project-specific domain-expert skills, private service inventories, or incident-reporting material.

These are curated adaptations, not a complete mirror of every discovered customization.

## Verification

Structural checks can establish valid manifests, frontmatter, component names, local links, and catalog paths. They cannot establish that a particular agent host discovers or follows the instructions. Verify that separately in a fresh session.

Representative acceptance checks:

- A template-only change should not produce automated tests.
- A changed pricing threshold should produce a focused business-rule case.
- A logical-flow-only request should create no files and execute no tests.
- A frontend review using the read-only agent should not claim browser verification.
- A project using an alternative UI or endpoint framework should not be migrated to another one.

## References

- [VS Code agent plugins](https://code.visualstudio.com/docs/agent-customization/agent-plugins)
- [Plugin authoring reference](https://code.visualstudio.com/docs/agents/reference/agent-plugin-reference)
- [Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)
