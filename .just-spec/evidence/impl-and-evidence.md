# Evidence: /just-spec:impl と、コードレビューで読める Evidence ファイル

- Spec: .just-spec/specs/team-adoption/impl-and-evidence.md
- Run: 2026-12-04

この spec の AC は文書内容の確認なので、Test 列は確認したファイル、Command 列は実行した検査です。`grep` は該当文言の存在確認、`validate` は `node scripts/validate.mjs` を指します。

| AC | Result | Test | Command | Observed |
|---|---|---|---|---|
| AC1 | PASS | plugins/just-spec/skills/ | ls | impl と spec の2つ |
| AC2 | PASS | skills/impl/SKILL.md | grep | 「name: impl」「disable-model-invocation: true」「Input: `$ARGUMENTS`」 |
| AC3 | PASS | skills/spec/SKILL.md | grep | 「/just-spec:impl <spec-path>」。「/goal Implement」は0件 |
| AC4 | PASS | README.md, README.ja.md | grep | 「#### Long or unattended runs」「#### 長い実行、無人の実行」の下に /goal の起動行 |
| AC5 | PASS | skills/impl/SKILL.md | grep | 「`ready` or `partial` — implement it」「`blocked`, or Open Questions is anything other than `None` — do not implement」「`verified` — do not implement」 |
| AC6 | PASS | skills/impl/SKILL.md | grep | 「Follow the spec's Completion section」「There is no iteration rule, attempt limit, or stop condition here」「Do not invoke subagents」。計画・タスク一覧をファイルにしない規則 |
| AC7 | PASS | skills/impl/SKILL.md | grep | 「never fill it with a guess」「framed as a question to take back to `/just-spec:spec`」 |
| AC8 | PASS | skills/spec/SKILL.md | grep | 「the bar does not drop: the contract must be complete enough that the run never needs to ask」 |
| AC9 | PASS | templates/spec.md | grep | 「Save the per-AC evidence table to `.just-spec/evidence/<slug>.md`, overwriting an earlier run」 |
| AC10 | PASS | templates/spec.md, skills/impl/SKILL.md | grep | Completion 節に「the spec path, the run date, and for each AC its result, the test that checked it (file and test name), the command, and what it printed」。impl に表の雛形 |
| AC11 | PASS | templates/spec.md | grep | 「a check that was not executed is never reported as `PASS`」 |
| AC12 | PASS | README.md, README.ja.md | grep | 「**Review the code against the evidence.**」「**Evidence に照らしてコードをレビューする。**」 |
| AC13 | PASS | README 英日, PHILOSOPHY, INTERVIEW, RELEASE, plugin README | grep | 「no build command」「exposes one command」「Execution is Claude Code's」「上流工程」などは0件 |
| AC14 | PASS | README.md, README.ja.md | grep | 「It is a record of a run, not a plan or a design」「Nothing checks whether the evidence table is honest」と日本語の対応箇所 |
| AC15 | PASS | scripts/validate.mjs | テンプレートの Completion 節から保存先の行を消して validate | 終了コード1「Completion section missing invariant: Save the per-AC evidence table…」。戻すと0 |
| AC16 | PASS | examples/account-deletion.md | validate | 「fixed Completion section in template and example: present, identical, and saves evidence」 |
| AC17 | PASS | scripts/validate.mjs | validate | 「Just Spec validation passed.」終了コード0。`claude plugin validate .` も「Validation passed」 |
| AC18 | PASS | package.json ほか2マニフェスト, CHANGELOG.md | grep | 3ファイルとも 0.9.0、CHANGELOG に「## 0.9.0 — 2026-12-04」 |
| AC19 | PASS | skills/spec/SKILL.md | grep | 「set its `status` back to `ready`, or to `blocked` while a question is on hold」 |
| AC20 | PASS | README.md, README.ja.md, docs/PHILOSOPHY.md | grep | 冒頭「implements that spec, and leaves evidence for every acceptance criterion」、流れ図に /just-spec:impl と「reviewed here, before anything is built」、「*just the spec*」、PHILOSOPHY「## From conversation to evidence」 |
