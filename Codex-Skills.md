# AI コーディングツール向けルール設定

外注先が Codex、Claude Code などの AI コーディングツールを使って作業する場合は、**このページのルールを使ってから着手**してください。

このページでは Codex の `skills` 形式で最小セットを配布しています。Claude Code など別ツールを使う場合は、**同じ内容をそのツールのルールファイル、メモリ、プロジェクト指示、カスタムプロンプトに貼り付けて**使ってください。

## 対象範囲

| skill | 対象 | 使う場面 |
| --- | --- | --- |
| `github-via-gh` | 全 PJ | GitHub issue / PR / label / Project を読む・更新する |
| `grill-me` | 全 PJ | 初期開発前の設計、要件、実装方針を質問で詰める |
| `code-review-japanese` | 全 PJ | PR レビュー、差分レビューを日本語で出す |
| `pr-intent-documentation` | 全 PJ | PR 本文を書く・更新する |
| `spec-comment-guardrails` | 全 PJ | 仕様上壊されやすい分岐や制約をコードコメントに残す |
| `svelte5-runes` | Svelte / SvelteKit | Svelte 5 runes 前提で `.svelte` を編集する |
| `sveltekit-layered-architecture` | SvelteKit | route / server / service の責務分離を守る |
| `drizzle-db-generate-stability` | Drizzle 採用 PJ | DB schema / migration を変更する |

## PJ 別の目安

- **全 PJ 共通**: `github-via-gh`, `grill-me`, `code-review-japanese`, `pr-intent-documentation`, `spec-comment-guardrails`
- **SvelteKit PJ**: 上記に加えて `svelte5-runes`, `sveltekit-layered-architecture`
- **Drizzle を使う PJ**: `drizzle-db-generate-stability`
- **初期開発 / 設計相談**: `grill-me` を先に使い、要件、設計分岐、未決事項を詰めてから実装に入る。
- **`akademy_fes`**: 上記 8 つをすべて入れる。DB 変更がない issue でも、Drizzle skill は入れておいてよい。

## Codex でのセットアップ

Codex の skills は、通常 `~/.codex/skills/<skill-name>/SKILL.md` に置きます。次のコマンドをローカル端末で実行すると、このページで使う最小版の skills を作成できます。

**既に同名 skill を持っている場合は上書きされます。** 必要なら先に `~/.codex/skills` をバックアップしてください。

```bash
mkdir -p ~/.codex/skills

mkdir -p ~/.codex/skills/svelte5-runes
cat > ~/.codex/skills/svelte5-runes/SKILL.md <<'SKILL'
---
name: svelte5-runes
description: Use this skill whenever editing first-party Svelte or SvelteKit components that should follow Svelte 5 runes. Prefer rune-first syntax and avoid legacy Svelte patterns unless the repository clearly requires them.
---

# Svelte 5 Runes

Use this for first-party `.svelte` files in Svelte 5 / SvelteKit projects.

- Prefer `$props()`, `$bindable()`, `$state()`, `$derived()`, and `$effect()`.
- In route components, prefer generated `PageProps` / `LayoutProps` from `./$types`.
- Prefer `$app/state` over `$app/stores`.
- Use DOM event properties such as `onclick`, `oninput`, `onsubmit` instead of legacy `on:` syntax in rune-based files.
- Use snippets and `{@render ...}` instead of legacy slots when editing rune-first components.
- Do not force repo-wide migration. Migrate file by file.
- Keep externally visible behavior stable.
- Run lint and typecheck after edits.
SKILL

mkdir -p ~/.codex/skills/sveltekit-layered-architecture
cat > ~/.codex/skills/sveltekit-layered-architecture/SKILL.md <<'SKILL'
---
name: sveltekit-layered-architecture
description: Use this skill for SvelteKit implementation, refactor, design, split, or review work that needs clear server-side boundaries, thin routes, services, repositories, and server/client separation.
---

# SvelteKit Layered Architecture

Use this for SvelteKit work, especially server-heavy changes.

- Keep `+page.server.ts`, `+layout.server.ts`, `+server.ts`, actions, and load functions thin.
- Route files should parse request data, check auth, call services, and map results to `fail`, `redirect`, or responses.
- Put server-side business logic under `src/lib/server/**`.
- Use services for use-case orchestration and repositories only for persistence.
- Do not import `$lib/server/**` from components or universal load code.
- Validate inputs before business logic depends on them.
- Avoid `any`; keep exported/public function return types clear.
- Split files when a route/service has multiple responsibilities or becomes hard to review.
- Run lint and typecheck after edits.
SKILL

mkdir -p ~/.codex/skills/drizzle-db-generate-stability
cat > ~/.codex/skills/drizzle-db-generate-stability/SKILL.md <<'SKILL'
---
name: drizzle-db-generate-stability
description: Use this skill when changing Drizzle schema or migrations. Standardize schema -> generate -> review snapshot -> migrate -> generate again so unintended migrations do not ship.
---

# Drizzle DB Generate Stability

Use this for every Drizzle DB schema change.

- Treat `src/lib/server/db/schema.ts` as the source of truth.
- Edit schema first; do not hand-write numbered SQL first.
- Run `pnpm db:generate`.
- Review generated SQL, `drizzle/meta/_journal.json`, and latest snapshot.
- If rename prompts or unexpected diffs appear, stop and inspect snapshot/schema mismatch.
- Run `pnpm db:migrate` only after generated SQL is intentional.
- Run `pnpm db:generate` again and confirm there are no schema changes.
- Include app types, services, seeds, and tests in the same PR when the DB contract changes.
- Final check should be the project standard command, typically `pnpm ai:final` or at least `pnpm ai:quick`.
SKILL

mkdir -p ~/.codex/skills/spec-comment-guardrails
cat > ~/.codex/skills/spec-comment-guardrails/SKILL.md <<'SKILL'
---
name: spec-comment-guardrails
description: Use this skill when implementing or reviewing non-obvious product rules, operational constraints, permission boundaries, fallback behavior, or hidden invariants that future editors could easily break.
---

# Spec Comment Guardrails

Leave comments only where a future editor could misunderstand the intent and simplify the code into wrong behavior.

- Comment on the rule or risk, not the mechanics.
- Good targets: permission boundaries, special fallbacks, cross-system contracts, stale-data safeguards, intentional product exceptions.
- Keep comments short and close to the branch/default/helper that enforces the rule.
- Prefer stable rationale over ticket numbers or temporary meeting context.
- Skip comments when names, types, and tests already make the behavior obvious.
- Match the project language. For Japanese projects, write comments in Japanese.
SKILL

mkdir -p ~/.codex/skills/code-review-japanese
cat > ~/.codex/skills/code-review-japanese/SKILL.md <<'SKILL'
---
name: code-review-japanese
description: Use this skill whenever doing code review, patch review, PR review, or rerun of review findings where user-visible output should be Japanese.
---

# Code Review Japanese Output

- Use this for code reviews, diff reviews, PR reviews, and reruns.
- Write user-visible findings, summaries, and follow-up explanations in Japanese.
- Keep required machine-readable schema, JSON keys, enum values, directives, and fixed prefixes unchanged.
- Preserve priority prefixes such as `[P1]`, but write the explanation in Japanese.
- Prioritize bugs, regressions, missing tests, security/permission risks, and behavioral issues over style.
SKILL

mkdir -p ~/.codex/skills/pr-intent-documentation
cat > ~/.codex/skills/pr-intent-documentation/SKILL.md <<'SKILL'
---
name: pr-intent-documentation
description: Use this skill when creating, reviewing, or updating GitHub PR descriptions. The PR body should explain not only what changed, but why existing code was adjusted.
---

# PR Intent Documentation

Use this when writing or updating PR bodies.

- Explain what changed and why existing implementation was adjusted.
- Call out what regression, mismatch, or operational risk the change prevents.
- If responding to review feedback, summarize the reviewer concern and the fix intent.
- For generated or formatting changes, say whether they are the result of a generation rule.
- Include verification commands that match the change.

Recommended shape:

## 概要
- ...

## 既存実装の調整意図
- ...

## 検証
- ...
SKILL

mkdir -p ~/.codex/skills/github-via-gh
cat > ~/.codex/skills/github-via-gh/SKILL.md <<'SKILL'
---
name: github-via-gh
description: Use this skill whenever accessing GitHub information such as issues, PRs, comments, labels, assignees, milestones, repo metadata, Projects, or updates. Prefer GitHub CLI `gh`.
---

# GitHub Via Gh

Use GitHub CLI as the default mechanism for GitHub reads and writes.

- Identify the target repo from the user request or current git remote.
- Use `gh issue view/list/create/edit` for issues.
- Use `gh pr view/list/create/edit/review` for pull requests.
- Use `gh repo view/list` for repository metadata.
- Use `gh api` or GraphQL only when no dedicated `gh` subcommand exists.
- If `gh` fails due to auth or network permissions, ask for the needed authentication or permission.
- Prefer concise outputs and cite issue/PR number, title, state, and URL.
SKILL

mkdir -p ~/.codex/skills/grill-me
cat > ~/.codex/skills/grill-me/SKILL.md <<'SKILL'
---
name: grill-me
description: Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree. Use when user wants to stress-test a plan, get grilled on their design, or mentions "grill me".
---

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one. For each question, provide your recommended answer.

Ask the questions one at a time.

If a question can be answered by exploring the codebase, explore the codebase instead.
SKILL
```

## 確認方法

セットアップ後、次で作成状況を確認できます。

```bash
find ~/.codex/skills -maxdepth 2 -name SKILL.md | sort
```

Codex に依頼するときは、必要な skill 名を明示しても構いません。

例:

```text
svelte5-runes と sveltekit-layered-architecture に沿って実装してください。
```

## Claude Code など別ツールでの使い方

Claude Code など Codex skills を直接読まないツールでは、**このページの各 `SKILL.md` の内容**を次のいずれかに転記してください。

- repository のルールファイル
- ツール側の project instructions
- セッション開始時のプロンプト
- チームで共有している開発ルール文書

転記するときは、**skill 名、使う場面、箇条書きのルール**が残っていれば十分です。コマンド例は Codex 用なので、別ツールでは「このルールを読み込ませる」手段に置き換えてください。

## 外注 issue での使い分け

- UI / Svelte component 変更: `svelte5-runes`
- SvelteKit の server action / load / API 変更: `sveltekit-layered-architecture`
- DB schema / migration 変更: `drizzle-db-generate-stability`
- 認可、例外仕様、fallback、外部連携制約を実装: `spec-comment-guardrails`
- PR 本文作成: `pr-intent-documentation`
- PR レビュー: `code-review-japanese`
- GitHub issue / PR / Project 操作: `github-via-gh`
- 初期開発前の設計相談、要件整理、方針の抜け漏れ確認: `grill-me`

## 注意

このページの skill は最小版です。**各 PJ の `AGENTS.md` や README により厳しいルールがある場合は、そちらを優先**してください。
