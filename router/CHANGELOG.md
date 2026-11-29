# Changelog

## Unreleased

- Retry temporary Windows file locks while retaining verified setup files.

- Backfill retained Codex usage for active and archived chats. Recover exact
  OpenRouter amounts by generation ID and keep possible duplicate charges
  separate from the reported total.

- Calculate an API equivalent for observed ChatGPT subscription token usage
  using known base rates. Keep it out of provider-reported spend.

- Open **Chat spend** from a local Codex chat's right pane. It adds up the
  OpenRouter charges that SCG Router observes and shows each model's share.
- Show the requested-effort spend and direct subagent totals alongside a split
  of OpenRouter, ChatGPT plan and unknown-cost request attempts. Keep human
  prompt counts unavailable until Codex supplies a reliable input event.

## 1.5.5

- Ship scg-codebase-readiness 0.1.5, which checks that a repository has the core guides it needs.

## 1.5.4

- Ship scg-review 0.7.7 with reusable review receipts for clean prepared merges.

## 1.5.3

- Refresh enabled Claude Code plugins when Router applies a release.

## 1.5.2

- Include the Codebase Readiness measurement and report scripts in Router updates.

## 1.5.1

- Link the changelog archive from the documentation index, so the shipped page is reachable.

## 1.5.0

- Add a Windows ARM64 installer with native Python and a native SCG Router menu. The Windows setup script also selects the ARM64 runtime on those PCs.

