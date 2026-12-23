# Inkspect for Claude Code

Find out which files a review would cover before sending code to Inkspect Cloud. Start a review when you are ready, revisit its findings by ID, or trace a question through an indexed repository with file and line references.

## Get started

In Claude Code 2.1.275 or later, install from the Inkspect repository.

```text
/plugin install inkspect --marketplace inkspect-code-review/inkspect-claude-plugin
```

Use Claude Code on a machine with the [Inkspect CLI](https://inkspect.si/cli) on your PATH. Run `inkspect login` in your terminal, compare the code in your browser and choose the workspace. Check the selection with `inkspect whoami`. The plugin does not install the CLI or manage credentials.

You can try the first example offline in a Git checkout with staged changes. A local review uses the signed-in workspace. PR reviews need a connected repository. Code search requires a Cloud index.

## Try it

| In Claude Code | What happens |
| --- | --- |
| `/inkspect:review preview staged` | List staged paths and skipped files locally. Nothing is uploaded. |
| `/inkspect:review local` | Preview tracked changes against HEAD, then ask for approval to upload and review them. |
| `/inkspect:review pr 42` | Identify PR 42 in the current repository and confirm the Cloud review. |
| `/inkspect:findings` | Read the most recent review ID returned in this session. You can also supply an ID. |
| `/inkspect:ask Where do we reject a duplicate webhook?` | Trace the answer to indexed source lines. Specify the repository as the first argument if it is unclear. |
| `/inkspect:cli Show the latest index status for owner/repo` | Use the full CLI reference to check indexing without starting a new job. |
| `/inkspect:cli Verify review <review-id> and fix confirmed issues` | Read the report, check which findings still apply and run relevant tests after requested edits. |

Use `/inkspect:review staged` to submit only staged changes after preview. To select a different repository for a PR, use `/inkspect:review pr 42 owner/repo`. Replace the number and repository with your own.

## Resume by ID

Replace `<review-id>` with the returned local `id` or PR `job.id`. Use the same workspace. For a PR, append `--repo owner/repo` to each CLI command.

```sh
inkspect review status <review-id> --format json
inkspect review show <review-id> --format json
```

In Claude Code, use `/inkspect:findings <review-id>` for a read-only summary. For follow-up work, give `/inkspect:cli` a task in your own words. It can verify a finding, make explicitly requested fixes and run relevant tests. It never submits another paid review as part of fixing findings.

## AI models that write the results

Another AI model, not Claude, writes the review findings. When you confirm a review, Inkspect Cloud sends the code and context to that model and returns its report. Claude then reads the report and presents it to you. Inkspect Cloud is run by FA Creative & Technologies Ltd, trading as Inkspect.

| Task | Who runs the model |
| --- | --- |
| Managed reviews (default) | Inkspect Cloud, using models hosted on Amazon Bedrock by Amazon Web Services. Inkspect also lists OpenAI as a review provider. |
| Checks on proposed findings | Inkspect Cloud may send code snippets and proposed findings through OpenRouter to the company that hosts the selected model. |
| Reviews with your own provider key | The AI provider that your workspace admin selected. |
| Code search with `/inkspect:ask` | Models from Cohere, reached directly or through Amazon Bedrock, search and rank the code. They do not write an answer. Claude writes the answer from the returned source lines. |

AI findings can be wrong, so check them against your code. See the [privacy policy](https://inkspect.si/privacy) for the current providers and how they handle data.

## Data and credits

These are instructions for Claude Code. They run through the installed CLI when you invoke a command. There are no background hooks, bundled executables or automatic retries.

- A local preview uses the CLI to compare files with Git. A confirmed local review sends the selected files' before and after contents, paths, baseline, task text and snapshot metadata to Inkspect Cloud. The review shortcut excludes untracked files. Use `/inkspect:cli Preview local changes including untracked files` to explicitly include them. Review the paths and your ignore rules before approving.
- Inkspect Cloud runs at `app.inkspect.si`. Links to `inkspect.si` open the Inkspect website, which may redirect to `inkspect.ai`. Inkspect operates both domains.
- The separately installed CLI signs in with its own saved login, or with an Inkspect CLI key if the user has configured one. The plugin's skills never read, store or pass credentials, and never change the CLI's server address.
- Before submission the CLI requests account and workspace details so you can confirm the destination. The skill asks for approval in the conversation. The CLI reads the files again at submission, so pause edits until the upload finishes.
- A PR request identifies the repository and pull request. Inkspect Cloud fetches the PR through the connected account. Reviews consume workspace credits. The review and findings shortcuts do not post comments, run tests or modify files.
- A question sends your query and repository selection to Cloud and uses retrieval credits. A source lookup sends the reference ID and surrounding line count. The CLI can check local revision and working tree state to flag stale results.
- Looking up a review sends its ID and repository context. Returned source excerpts, findings, file names and other command results can appear in the Claude session.
- The [CLI skill](skills/cli/SKILL.md) also covers setup, repository selection, indexing, skill management, client updates and MCP. Ask for the specific operation you want. The CLI's `skill` subcommands manage the Codex skill. Claude Code manages this plugin separately.

## Troubleshooting

If the CLI is unavailable, check your PATH in the terminal where you start Claude Code. If a request is denied, check the selected workspace and repository access. If a review times out, use `/inkspect:findings` with its ID to check progress before considering a new review. A partial index or a changed local checkout can leave gaps in an answer.

[CLI guide](https://inkspect.si/cli-docs) · [Privacy](https://inkspect.si/privacy) · [Support](mailto:support@inkspect.ai) · [Security](https://inkspect.si/security)
