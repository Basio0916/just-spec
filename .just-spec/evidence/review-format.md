# Evidence: 回答者以外がレビューできる spec 書式

- Spec: .just-spec/specs/team-adoption/review-format.md
- Run: 2026-12-04

この spec の AC は文書内容の確認なので、Test 列は確認したファイル、Command 列は実行した検査です。`grep` は該当文言の存在確認、`validate` は `node scripts/validate.mjs` を指します。

| AC | Result | Test | Command | Observed |
|---|---|---|---|---|
| AC1 | PASS | templates/spec.md | grep | 9行目「How to read the marks: an unmarked item is stated in the source request…」。回答者を前提にした表現は grep で0件 |
| AC2 | PASS | skills/spec/SKILL.md | grep | 「is exactly one of three kinds」「Acceptance criteria carry no mark」 |
| AC3 | PASS | templates/spec.md | grep | 「**R2:** 👦 (D1)」「- Decided by: <name from `git config user.name`>」 |
| AC4 | PASS | skills/spec/SKILL.md | grep | 「never ask for a name, and omit the line when the command returns nothing」「record that name instead」 |
| AC5 | PASS | templates/spec.md | grep | 「### Sources」「**S1:**」「**R1:** (S1)」、AC1 の行末が「(R1)」 |
| AC6 | PASS | skills/spec/SKILL.md | grep | 「An item whose source you cannot cite is never left unmarked」 |
| AC7 | PASS | skills/spec/SKILL.md | grep | 「every requirement is covered by one or more ACs, and every AC cites one or more requirements」「every behavioral statement in the sources maps to a Requirement or to an Out of Scope item」 |
| AC8 | PASS | skills/spec/SKILL.md | grep | 「carries a hold option, placed last」「offer at most three real ones beside it」 |
| AC9 | PASS | skills/spec/SKILL.md | grep | 「keep interviewing: go on with the remaining questions that do not depend on the held one」 |
| AC10 | PASS | skills/spec/SKILL.md, templates/spec.md | grep | 「its `status` is `blocked`」、Open Questions に書く項目の列挙、「accept an optional note naming who should answer, never require it」。テンプレートに Q1 の記入例 |
| AC11 | PASS | skills/spec/SKILL.md | grep | 「Never fill an item that depends on a held question with the recommended option」 |
| AC12 | PASS | skills/spec/SKILL.md | grep | 「While `status` is `blocked`, do not offer it: list the questions on hold instead」 |
| AC13 | PASS | skills/spec/SKILL.md | grep | 「Re-present only the questions recorded under Open Questions, each with its recorded options and comparison」「When nothing is on hold, set `status` to `ready`」 |
| AC14 | PASS | skills/spec/SKILL.md | grep | 「If `.just-spec/conventions.md` exists, read it」「a decision it settles is not asked again」「an item it settled is unmarked and cites it」「Never create or append to that file yourself」 |
| AC15 | PASS | docs/REVIEW.md, README.md, README.ja.md | grep | 「read for omissions before you read for mistakes」と読む順番1〜5。README 英日のチーム節にも同じ順番 |
| AC16 | PASS | README.md, README.ja.md | grep | 「## Using Just Spec in a Team」「## チームで使う」。spec だけの PR が主、同じ PR が副、spec を先に直す |
| AC17 | PASS | skills/spec/SKILL.md | grep | 「the `👦` and `🤖` items deserve attention first」「orientation, not an approval gate. Do not wait for sign-off」 |
| AC18 | PASS | docs/PHILOSOPHY.md, README.md, README.ja.md, docs/INTERVIEW.md | grep | 「A team adds a second reader」「The spec has two readers」「spec には2人の読み手がいる」。「not a document reviewer」は0件。INTERVIEW に「## Putting a question on hold」 |
| AC19 | PASS | scripts/validate.mjs | grep | 「maxWords: 2000」「ambiguity.md\", 1200」 |
| AC20 | PASS | scripts/validate.mjs | テンプレートから凡例の行を消して validate | 終了コード1「missing the three-mark legend (unmarked / 👦 / 🤖)」。戻すと0 |
| AC21 | PASS | examples/account-deletion.md | grep + validate | 凡例、「### Sources」、「**R1:** (S1)」、行末「(R1, R3)」。validate の書式検査も通過 |
| AC22 | PASS | scripts/validate.mjs | validate | 「Just Spec validation passed.」終了コード0 |
| AC23 | PASS | package.json ほか2マニフェスト, CHANGELOG.md | grep(0.8.0 のコミット e4bd894 時点) | 3ファイルとも 0.8.0、CHANGELOG に「## 0.8.0 — 2026-12-04」。現在は次のリリースで 0.9.0 |
| AC24 | PASS | references/ambiguity.md | grep | 「A choice the human made is a `👦` decision: write the chosen option, `Decided by:` with the name from `git config user.name` (never ask for it)」。質問例2つに「Hold — someone else should decide this」 |
| AC25 | PASS | README.md, README.ja.md | grep | 「Three kinds of content live in a spec」「spec には3種類の内容があり」。「came from your answers」「あなたの回答から確定」は0件 |
| AC26 | PASS | templates/overview.md | grep | 「## Sources」「**S1:**」 |
