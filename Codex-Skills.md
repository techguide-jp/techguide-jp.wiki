# AI コーディングツール向けルール設定

外注先が Codex、Claude Code などの AI コーディングツールを使って作業する場合は、**このページのルールを使ってから着手**してください。

このページでは Codex の `skills` 形式で最小セットを配布しています。Claude Code など別ツールを使う場合は、**同じ内容をそのツールのルールファイル、メモリ、プロジェクト指示、カスタムプロンプトに貼り付けて**使ってください。

## 対象範囲

| skill | 対象 | 使う場面 |
| --- | --- | --- |
| `github-via-gh` | 全 PJ | GitHub issue / PR / label / Project を読む・更新する |
| `grill-me` | 全 PJ | 初期開発前の設計、要件、実装方針を質問で詰める |
| `code-review-japanese` | 全 PJ | PR レビュー、差分レビューを日本語で出す |
| `pr-intent-documentation` | 全 PJ | PR 本文を書く・更新する。画面変更は修正後のキャプチャを添える |
| `spec-comment-guardrails` | 全 PJ | 仕様上壊されやすい分岐や制約をコードコメントに残す |
| `svelte5-runes` | Svelte 5 / SvelteKit 2・3 | 導入済みバージョンに合わせて rune-based component を実装・移行する |
| `sveltekit-layered-architecture` | SvelteKit 2・3 | route / server / service と、採用済み Remote functions の責務分離を守る |
| `drizzle-db-generate-stability` | Drizzle 採用 PJ | DB schema / migration を変更する |

## PJ 別の目安

- **全 PJ 共通**: `github-via-gh`, `grill-me`, `code-review-japanese`, `pr-intent-documentation`, `spec-comment-guardrails`
- **SvelteKit PJ**: 上記に加えて `svelte5-runes`, `sveltekit-layered-architecture`
- **Drizzle を使う PJ**: `drizzle-db-generate-stability`
- **初期開発 / 設計相談**: `grill-me` を先に使い、要件、設計分岐、未決事項を詰めてから実装に入る。
- **`akademy_fes`**: 上記 8 つをすべて入れる。DB 変更がない issue でも、Drizzle skill は入れておいてよい。

## PR 本文と画面キャプチャ

PR 本文は「概要 → 既存実装の調整意図（該当時）→ 画面キャプチャ → レビュー指摘対応（該当時）→ 検証」を基本構成とします。

画面を変更した場合は、実際の修正後画面のキャプチャを本文へ貼り、対象画面・表示状態・確認環境・画面幅を添えてください。比較が必要な場合は修正前も添え、PC・モバイル両方に影響する変更はそれぞれ示します。画像はGitHub上で見られる形で添付し、ローカルの保存先だけで済ませないでください。

画面変更がない場合は「該当なし」と理由を書きます。撮影・添付ができなかった場合や未確認の動作は、その理由を明記してください。

## Svelte / SvelteKit の適用バージョン

- 実装前に `package.json`、lockfile、Svelte / Vite 設定を確認し、導入済みバージョンに合わせて使ってください。このルールの適用だけを理由に、依存関係の更新や SvelteKit 3 への移行を行う必要はありません。
- **SvelteKit 2 の既存案件にも対応**します。`$lib` や既存設定を維持し、`$app/state` は Svelte 5 + SvelteKit 2.12 以降、`PageProps` / `LayoutProps` は 2.16 以降で使います。古い 2 系では対応する既存 API / 型を使ってください。
- SvelteKit 2 は Svelte 4 の案件もあるため、Svelte 5 に未移行の案件へ runes を導入しないでください。
- SvelteKit 3 では `#lib`、Vite プラグインへの設定、`$app/state` を前提とする差分があります。2 系へこれらを一律に適用しないでください。
- Remote functions は experimental です。採用済み、または明示的に採用を依頼された場合に扱い、既存の `load` / form actions を機械的に置き換えないでください。

## Codex でのセットアップ

Codex の skills は、通常 `~/.codex/skills/<skill-name>/SKILL.md` に置きます。次のコマンドをローカル端末で実行すると、このページで使う最小版の skills を作成できます。

**既に同名 skill を持っている場合は上書きされます。** 必要なら先に `~/.codex/skills` をバックアップしてください。

````bash
mkdir -p ~/.codex/skills

mkdir -p ~/.codex/skills/svelte5-runes
cat > ~/.codex/skills/svelte5-runes/SKILL.md <<'SKILL'
---
name: svelte5-runes
description: Implement, review, refactor, or migrate first-party Svelte 5 components with rune-first syntax while respecting the installed Svelte and SvelteKit versions and existing legacy compatibility.
---

# Svelte 5 Runes

Use for first-party `.svelte` files when the repository prefers Svelte 5 runes or the user explicitly requests rune migration. Preserve repository-local conventions and externally visible behavior.

## Version and Scope

- Check `package.json`, the lockfile, and Svelte/Vite configuration before choosing APIs. Use documentation matching the installed versions; current online examples may target SvelteKit 3.
- SvelteKit 2 can use Svelte 4 or Svelte 5. Do not introduce runes into a Svelte 4 project or upgrade dependencies as a side effect of an ordinary component change.
- Keep existing SvelteKit 2 configuration and aliases unless migration is requested. SvelteKit 2 normally uses `$lib`; SvelteKit 3 uses `#lib` through `package.json` subpath imports. Follow the actual repository configuration.
- Do not force migration in legacy-only repositories, vendored code, tutorial snippets, or third-party examples. In rune-first projects, migrate only the files needed for the requested change.

## Core Syntax

- Use `$props()` for props, `$state()` for mutable local state, and `$derived(...)` or `$derived.by(...)` for computed values. Use `$bindable()` only for props intentionally exposed through `bind:`.
- In SvelteKit 2.16+ and 3, prefer generated `PageProps` / `LayoutProps` from `./$types`. In earlier 2.x versions, type props individually with generated `PageData`, `LayoutData`, and action types as needed; do not import unavailable prop aliases.
- With Svelte 5 and SvelteKit 2.12+, prefer `$app/state` in rune-based components. In older 2.x or legacy-reactivity components, retain `$app/stores` where needed for compatibility. SvelteKit 3 removes `$app/stores`; use `$app/state` there.
- Derive values from reactive props and `page` with runes. Replacing `$page` with `page` inside legacy `$:` statements does not preserve reactive updates.
- Use DOM event properties such as `onclick`, `oninput`, and `onsubmit` instead of `on:` in rune-based files. Use callback props instead of introducing `createEventDispatcher`; preserve existing external event contracts when migrating.
- Use snippet props and `{@render ...}` instead of legacy slots when the component contract permits. Use direct component tags such as `<Icon />` or `<item.icon />` instead of `<svelte:component>` in rune-based files.

## Effects, Lifecycle, and SSR

- Reserve `$effect` for synchronization with external systems or imperative browser work. Do not use an effect to copy props into state or compute values that belong in `$derived`; avoid feedback loops from reading and writing the same state.
- `$effect` runs only in the browser. Keep SSR-visible derived data in render-safe computation or SvelteKit data loading; do not move SSR initialization into effects.
- `onMount` and `onDestroy` remain supported in Svelte 5. Use them for appropriate mount-only work and cleanup; do not mechanically replace them with effects. `beforeUpdate` / `afterUpdate` are legacy APIs and are unavailable in rune-based components.
- Do not store request-specific or user-specific SSR state in shared module variables, stores, or exported `$state` singletons. Use request-local data or a per-component-tree context where appropriate.

## Migration Guardrails

- Migrate file by file. Do not enable global `compilerOptions.runes = true` unless the repository explicitly requests that scope.
- Preserve prop names, callback/event behavior, form submissions, SSR output, and hydration expectations unless a behavioral change is requested.
- Do not introduce experimental async components or Remote functions merely to modernize syntax. If already adopted or explicitly requested, check the installed version and existing feature flags first.

## Verification

- Run the repository lint and typecheck / `svelte-check` commands when available.
- When markup or state flow changes, verify the affected interaction and an SSR/hydration-sensitive path when feasible. For route-derived state, also check client-side navigation updates.
- Report relevant compatibility exceptions and unverified paths without treating unrelated legacy files as mandatory migration work.

## Official References

- [Svelte 5 migration guide](https://svelte.dev/docs/svelte/v5-migration-guide)
- [Effects](https://svelte.dev/docs/svelte/$effect) and [lifecycle hooks](https://svelte.dev/docs/svelte/lifecycle-hooks)
- [SvelteKit loading data and generated prop types](https://svelte.dev/docs/kit/load)
- [SvelteKit 2 migration notes](https://svelte.dev/docs/kit/migrating-to-sveltekit-2) and [SvelteKit 3 migration guide](https://svelte.dev/docs/kit/migrating-to-sveltekit-3)
SKILL

mkdir -p ~/.codex/skills/sveltekit-layered-architecture
cat > ~/.codex/skills/sveltekit-layered-architecture/SKILL.md <<'SKILL'
---
name: sveltekit-layered-architecture
description: Implement, refactor, design, split, or review SvelteKit 2 and 3 server code with thin request boundaries, pragmatic service and repository separation, and correct server/client isolation, including adopted Remote functions.
---

# SvelteKit Layered Architecture

Use for server-heavy SvelteKit work, especially when request boundaries are unclear or route files are growing. Preserve repository-local conventions. Pair with `svelte5-runes` when editing rune-based components.

## Version and Scope

- Check `package.json`, the lockfile, adapter, and Svelte/Vite configuration before changing APIs or boundaries. Use documentation matching the installed version.
- Preserve SvelteKit 2 projects on their current major version unless migration is requested. Do not upgrade dependencies, move configuration, or enable experimental features merely to follow this skill.
- In 2.x, retain the repository's `$lib` alias and supported configuration layout. In 3.x, the default alias becomes `#lib` via `package.json` subpath imports and configuration is passed to the SvelteKit plugin in `vite.config.*`; `svelte.config.js` is no longer supported. Follow the actual configured aliases and module-resolution conventions.
- `src/lib/server/**` remains a useful shared server-code location in both majors. In 2.x, the special server-only directory is `src/lib/server`; in 3.x, other `server` directories are also protected, except inside `src/routes` or the static-assets directory. Do not rely on 3.x protection rules in 2.x projects.
- Layering is a project convention, not a SvelteKit requirement. A focused server module is enough for a simple feature; introduce services, repositories, and adapters only when they clarify real responsibilities.

## Request Boundaries

- Keep `+page.server.ts`, `+layout.server.ts`, `+server.ts`, actions, and `load` functions focused on request parsing, validation, authentication/authorization, calling server modules, and shaping responses.
- Use `+page.server.ts` for page-scoped server data and form actions for progressive-enhancement form workflows. Existing `load` and form actions remain valid in both majors; do not replace them just to modernize a project.
- Use `+server.ts` for explicit HTTP endpoints, webhooks, external clients, or contracts independent of page rendering.
- Keep `+page.ts` and `+layout.ts` client-safe. Do not import server-only modules into universal load functions, components, or shared browser code.
- Parse request data at the boundary. Pass validated inputs and the needed actor/context into services instead of passing the full request event deep into the stack.
- Centralize session lookup through hooks, `event.locals`, and server helpers. Enforce authorization for each protected operation; a parent layout check alone is not a substitute for action, endpoint, or remote-function authorization.
- Map domain results to `fail`, `error`, `redirect`, or HTTP responses at the transport boundary using the installed version's API. Keep domain services independent of SvelteKit response primitives unless the repository intentionally standardizes otherwise.

## Remote Functions, When Adopted

- Remote functions are experimental and available from SvelteKit 2.27. Use them only when already adopted or explicitly requested; check the installed version and required feature flags. Do not enable them or async compilation as an incidental refactor.
- Treat remote modules as request boundaries: validate inputs with a supported schema, check authentication/authorization, call server services, and return only client-safe data. Match `query`, `form`, `command`, or `prerender` to the operation and use that API's error/result contract.
- Keep client-imported remote modules outside server-only directories, for example `src/lib/<feature>.remote.ts` or a route-colocated `data.remote.ts`. They may import server services; their client imports become framework-generated request wrappers. This does not permit ordinary components to import server-only modules directly.
- Keep business rules and persistence in server modules rather than growing a second service layer inside remote callbacks. Pass explicit validated inputs instead of relying on page URLs or params through ambient request state; 3.x queries reject access to `event.url`, `event.params`, and `event.route`.

## Server Responsibilities and State

- Put shared server-side business logic under `src/lib/server/**` or the repository's version-compatible server-only locations. Keep database clients and privileged external SDKs out of browser code.
- Use services for use-case orchestration, business decisions, transactions, and coordination across repositories or external adapters.
- Use repositories for persistence concerns, hiding ORM, SQL, and schema details where that boundary helps. Use adapters or clients for mail, storage, queues, and third-party services.
- Keep side-effect-free domain rules and value transformations pure where possible.
- Do not store user-specific or request-specific data in server module globals, shared stores, or singleton rune state. Keep `load` functions free of state-changing side effects; perform mutations through actions, commands/forms, or appropriate HTTP handlers.
- A server-only module's return value is not automatically private: return only the fields the browser is allowed to receive from server loads and Remote functions.

## Types and File Splitting

- Avoid `any`; validate inputs before business logic depends on them. Use generated route types and preserve framework inference for actions and Remote functions.
- Keep public service contracts clear. Separate DTO, domain, and persistence types where mixing them would blur responsibilities.
- Prefer use-case names such as `createProject` and role-revealing files such as `projectRepository.ts`; avoid unrelated helpers collected in `utils.ts` or a giant `service.ts`.
- Split when a file mixes responsibilities or becomes hard to review/test. Roughly 250 lines is a review signal, not a requirement to add layers.
- Extract a focused server module or service first when a route grows. Add repositories, strategies, factories, or mappers only for real boundaries; avoid hypothetical reuse and interface proliferation.

## Verification and Reporting

- Run the repository lint and typecheck commands when available. Run a build when import isolation, configuration, or generated remote wrappers are affected; typechecks alone do not establish server/client isolation.
- Verify an affected server path or form flow when feasible, especially for validation, authorization, cookies, redirects, or endpoint contracts. Report the environment and unverified paths.
- Explain meaningful remaining boundary risks and intentional inline logic without proposing unrelated migrations or extra layers.

## Official References

- [Server-only modules](https://svelte.dev/docs/kit/server-only-modules)
- [Remote functions](https://svelte.dev/docs/kit/remote-functions) and [form actions](https://svelte.dev/docs/kit/form-actions)
- [State management](https://svelte.dev/docs/kit/state-management)
- [SvelteKit 2 migration notes](https://svelte.dev/docs/kit/migrating-to-sveltekit-2) and [SvelteKit 3 migration guide](https://svelte.dev/docs/kit/migrating-to-sveltekit-3)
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
description: Use when creating, reviewing, or updating GitHub PR descriptions. Explain the problem, why existing implementation was adjusted, and verification results; include screenshots of changed screens for UI changes.
---

# PR Intent Documentation

## Purpose

PR本文だけで、解決する問題、変更理由、検証結果をレビュー担当者が追える状態にする。画面を変更したPRでは、実際の修正後画面のキャプチャも本文へ貼る。

## Workflow

1. 差分を確認し、解決する問題と変更後の動作を概要に書く。
2. 既存実装の調整について、何を変えたか、なぜ変えたか、防ぐ不整合・回帰・運用リスクを短く書く。
   - 削除・統合、共通化、設定の移動、hook/middlewareの条件追加などは、差分だけでは分からない意図を残す。
   - 代替案を採らなかった理由がレビューに必要な場合は、その理由も書く。
3. 画面変更がある場合は、修正後の画面をブラウザで表示してキャプチャし、下記のルールでPR本文へ貼る。
4. レビュー指摘への対応がある場合は、指摘の要点と修正意図をまとめる。
5. 生成物や整形差分は、生成ルール変更の結果なのかを明記する。
6. 検証欄に、今回の変更に対応する確認と結果、未確認事項を書く。local・Preview・Productionの確認結果は区別する。

## 画面キャプチャ

- 画面変更があるPRでは、実際に動作する修正後画面のキャプチャを必ず本文へ貼る。比較が必要な場合は修正前も添える。
- 対象画面、表示状態、確認環境（local / Previewなど）、画面幅を画像の前後に記載する。PCとモバイルの両方に影響する変更は、それぞれの画面を示す。
- GitHubの画像添付URL、またはレビュー担当者がGitHub上で閲覧できるリポジトリ内画像のURLを使い、Markdownの画像として表示する。ローカルの絶対パスや一時ファイルのパスだけを貼らない。
- 検証用データを使い、個人情報や認証情報が写る場合は必要な箇所をマスクする。
- モックや生成画像を、実装後の画面キャプチャとして扱わない。
- 画面変更がない場合は「該当なし」と理由を書く。撮影やGitHubへの添付ができない場合は、未取得・未添付と理由を明記し、確認済みとして扱わない。

## PR Body Shape

以下を基本構成とする。`既存実装の調整意図` と `レビュー指摘対応` は、該当する場合だけ残す。

```markdown
## 概要
- 解決する問題と変更後の動作

## 既存実装の調整意図
- 対象の既存実装を変える理由と、防ぐ不具合・運用リスク

## 画面キャプチャ
- 対象画面・表示状態・確認環境・画面幅
<!-- 画面変更がある場合は、ここに修正後のキャプチャをGitHub上で表示できる画像として貼る。必要なら修正前も添える。 -->
<!-- 画面変更がなければ「該当なし：画面変更を含まない」など、理由を書く。 -->

## レビュー指摘対応
- 指摘の要点と修正意図（該当する場合）

## 検証
- 実行した確認と結果
- 未確認事項と理由（ある場合）
```

## Quality Bar

- 「リファクタしました」「既存に合わせました」だけで終わらせず、何の重複・ずれ・運用ミスを防ぐためかを書く。
- 特に削除差分、共通化、noindex/robots/canonical、認証・権限・決済・生成物の変更は意図を残す。
- キャプチャは見た目の確認を支える証拠として使い、操作や保存結果の検証は別に記録する。
- 本文は長くしすぎない。1調整につき1 bulletを基本にし、詳細はレビューに必要な箇所に絞る。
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
````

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
- PR 本文作成・修正画面キャプチャの添付: `pr-intent-documentation`
- PR レビュー: `code-review-japanese`
- GitHub issue / PR / Project 操作: `github-via-gh`
- 初期開発前の設計相談、要件整理、方針の抜け漏れ確認: `grill-me`

## 注意

このページの skill は最小版です。**各 PJ の `AGENTS.md` や README により厳しいルールがある場合は、そちらを優先**してください。
