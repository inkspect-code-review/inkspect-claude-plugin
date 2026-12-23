# Inkspect for Claude Code

Review a change before opening a pull request, read the results of an existing review, or trace an answer to specific lines in an indexed repository.

## Install

Run this in Claude Code 2.1.275 or later with GitHub access to this repository.

```text
/plugin install inkspect --marketplace inkspect-code-review/inkspect-claude-plugin
```

Install the [Inkspect CLI](https://inkspect.si/cli) separately. To use Inkspect Cloud, run `inkspect login` in your terminal and approve the intended workspace. The plugin works in local Claude Code sessions with the CLI on PATH.

## Try a review

Start with `/inkspect:review preview staged` in a Git checkout. It lists the files in scope and any omissions without uploading code or using credits.

| Command | Result |
| --- | --- |
| `/inkspect:review staged` | Preview the staged snapshot, then request approval for one Cloud review. |
| `/inkspect:review local` | Preview tracked changes against HEAD, then request approval for one Cloud review. |
| `/inkspect:review pr 42` | Review a pull request in the current repository after approval. |
| `/inkspect:findings` | Check the last review in this session without resubmitting it. |
| `/inkspect:ask Where are duplicate webhooks rejected?` | Answer from the Cloud index with file and line references. |
| `/inkspect:cli Check review <review-id> and fix confirmed issues` | Read the saved report, verify its findings against current files and test requested fixes. |

Another AI model, not Claude, writes the review findings. Inkspect Cloud runs it through Amazon Bedrock (Amazon Web Services) by default, or through the provider your workspace selected. The [plugin guide](plugins/inkspect/README.md#ai-models-that-write-the-results) names the other providers.

Search and reviews consume workspace credits. A confirmed local review sends the selected files' before and after contents to Inkspect Cloud. Read the [plugin guide](plugins/inkspect/README.md) for scope, data handling and troubleshooting.

## Development

The [marketplace](.claude-plugin/marketplace.json) lists one [plugin](plugins/inkspect). The four skills use the existing CLI. The [CLI skill](plugins/inkspect/skills/cli/SKILL.md) covers the other review, search and indexing commands. This repository contains no background server or install hook.

From the repository root, validate both the catalog and the plugin with Claude Code 2.1.305 or later.

```sh
claude plugin validate . --strict
claude plugin validate ./plugins/inkspect --profile directory --strict
```

To load the plugin for a single session, run `claude --plugin-dir ./plugins/inkspect`. For a release, bump the version in the [plugin manifest](plugins/inkspect/.claude-plugin/plugin.json) and run both checks. The [directory submission](https://claude.com/docs/plugins/submit) uses the path `plugins/inkspect` within this repository.

## License

The plugin is [MIT licensed](LICENSE). Inkspect Cloud is a separate service.
