---
title: /just-spec:impl と、コードレビューで読める Evidence ファイル
slug: impl-and-evidence
status: verified
created: 2026-12-04
updated: 2026-12-04
---

> 印の読み方: 無印 = 元の要件に書いてある項（`(S#)` が出所）。`👦` = インタビューで人間が判断した項（`(D#)` が判断の記録）。`🤖` = AI が推論した項。レビューでは `👦` と `🤖` を先に確認する。

# Goal

spec から実装までを Just Spec のコマンドだけで進められるようにし、どの AC をどのテストで確認したかを、コードレビューをする人がリポジトリ上で読めるようにする。

## Context

出所は `overview.md` の Sources（S1〜S3）を参照する。

0.7.0 で build コマンドを廃止し、実行は Claude Code の `/goal` に委譲した。`/just-spec:spec` は最後に `/goal` の起動行を提示し、`SKILL.md`・README・`docs/PHILOSOPHY.md` は「実行コマンドを持たない」ことを前提に書かれている。`scripts/validate.mjs` はスキルが `spec` の1つであることと、`/goal` の起動行が `SKILL.md` にあることを検査している。

AC 別の Evidence 表は実行時の会話に報告されるだけで、リポジトリには spec の `status` しか残らない。

この spec は `review-format.md` の実装後に実装する。

## Requirements

### 実装コマンド

- **R1:** (S2) spec を実装するコマンド `/just-spec:impl <spec のパス>` を追加する。プラグインが公開するコマンドは `spec` と `impl` の2つになる。
- **R2:** 👦 (D1) `/just-spec:spec` が `ready` の spec に対して最後に提示するのは `/just-spec:impl` の行だけとする。`/goal` の起動行は README の補足へ移し、長い実装や無人実行の手段として残す。
- **R3:** 🤖 impl は、`status` が `blocked` の spec、または `Open Questions` が `None` でない spec を実装しない。理由と保留中の質問を報告して終わる。`ready` と `partial` の spec は実装する。`verified` の spec は実装せず、検証済みであることを報告して終わる。
- **R20:** 🤖 `/just-spec:spec` が既存の spec を更新したときは、`status` を `ready`（保留が残れば `blocked`）に戻す。これにより、更新した `verified` の spec を再び impl に渡せる。
- **R4:** 🤖 impl は対象 spec の Completion 節に従って実装と検証を行う。独自の反復規則・最大試行回数・タスク分解を持たず、計画やタスク一覧を永続化せず、サブエージェントを呼ばない。
- **R5:** 🤖 実装中に契約の欠落や矛盾を見つけたとき、impl は推定で埋めない。実装を止め、spec に戻して決めるべき質問として報告する。
- **R6:** 🤖 impl は `spec` スキルと同じく手動起動のみとし（`disable-model-invocation: true`）、引数で spec のパスを受け取る。
- **R7:** 🤖 spec に求める完結の水準は下げない。impl に人間が同席していても、spec は実行の途中で質問しなくて済むところまで決め切る。

### Evidence ファイル

- **R8:** 👦 (D2) AC 別の Evidence 表を `.just-spec/evidence/<slug>.md` に保存する。
- **R9:** 🤖 Evidence ファイルは、対象 spec のパスと実行日、および AC ごとの行（AC 番号 / 結果 / 確認に使ったテストのファイルとテスト名 / 実行したコマンド / 観測した出力の要点）を持つ。
- **R10:** 🤖 保存の規則は spec テンプレートの Completion 固定節に書く。これにより `/goal` で実行した場合も同じファイルが残る。
- **R11:** 🤖 同じ spec を再実行したときは Evidence ファイルを上書きする。履歴は git に任せる。
- **R12:** 🤖 実行していない検査を `PASS` と書かない規則は、Evidence ファイルにもそのまま適用する。

### ドキュメント

- **R13:** (S3) README（英日）の「チームで使う」節に、コードレビューで Evidence ファイルから AC とテストの対応を辿る読み方を追記する。
- **R14:** 🤖 README（英日）・`docs/PHILOSOPHY.md`・`docs/INTERVIEW.md`・`docs/RELEASE.md`・`plugins/just-spec/README.md` の「実行コマンドは無い」「実行は `/goal` が担う」という記述を、impl が標準で `/goal` は補足という実態に合わせる。
- **R21:** 🤖 README（英日）の冒頭説明と流れ図を次の位置づけに改める。Just Spec は、対話で spec を作り、その spec から実装し、AC 別の根拠を残すところまでを担う / 流れは「依頼 → `/just-spec:spec` → spec（ここでレビュー）→ `/just-spec:impl` → 実装と Evidence」/ ループが要る長い実装は同じ spec を `/goal` に渡せる。名前の読み（just the spec、人間がレビューする成果物は spec だけ）は維持する。`docs/PHILOSOPHY.md` の「Upstream of the loop」も同じ位置づけに書き換える。
- **R15:** 🤖 README（英日）の「何を残すのか」に、Evidence ファイルは実行の記録であり、計画や設計の成果物ではないことを書く。
- **R16:** 🤖 README（英日）の「検出できないもの」にある「Evidence 表が誠実かどうかは検証されない」という記述は、Evidence ファイルにも当てはまるものとして残す。

### 検査とリリース

- **R17:** 🤖 `scripts/validate.mjs` を新しい表面に合わせる。スキル構成を `impl` と `spec` の2つとし、impl の必須フレーズと語数上限（1000 語）を加え、`spec` の必須フレーズのうち `/goal` を前提にした2つ（「executed unattended by `/goal`, never by this skill」「/goal Implement the spec at <spec-path>」）を impl 前提の文言に差し替え、Completion 固定節の検査に Evidence の保存先を加える。
- **R18:** 🤖 `examples/account-deletion.md` の Completion 節をテンプレートと一致させる。
- **R19:** 🤖 バージョンを 0.9.0 に上げ、3つのマニフェストを揃えて `CHANGELOG.md` に追記する。

## Acceptance Criteria

どの AC も、対象ファイルの該当箇所の引用か、コマンドの実行結果で確認する。

- **AC1:** `plugins/just-spec/skills/` 配下のスキルディレクトリが `impl` と `spec` の2つである。(R1)
- **AC2:** `skills/impl/SKILL.md` の frontmatter が `name: impl` と `disable-model-invocation: true` を持ち、本文が `$ARGUMENTS` を spec のパスとして受け取る。(R1, R6)
- **AC3:** `skills/spec/SKILL.md` の完了報告の手順が、`ready` のとき `/just-spec:impl <spec-path>` の行を提示するよう求めており、`/goal` の起動行を提示する指示が残っていない。(R2)
- **AC4:** `README.md` と `README.ja.md` に `/goal` の起動行が、長い実装や無人実行のための補足として残っている。(R2)
- **AC5:** `skills/impl/SKILL.md` に、`blocked` または `Open Questions` が `None` でない spec を実装せず理由と保留中の質問を報告して終わる規則、`ready` と `partial` は実装する規則、`verified` は実装せずその旨を報告して終わる規則がある。(R3)
- **AC19:** `skills/spec/SKILL.md` に、既存の spec を更新したとき `status` を `ready`（保留が残れば `blocked`）に戻す規則がある。(R20)
- **AC20:** `README.md` と `README.ja.md` の冒頭説明と流れ図が R21 の位置づけ（spec 作成・実装・根拠の保存までを担う、流れに `/just-spec:impl` とレビューの位置がある、長い実装は `/goal` に渡せる）になっており、名前の読みの説明が残っている。`docs/PHILOSOPHY.md` の冒頭節が同じ位置づけになっている。(R21)
- **AC6:** `skills/impl/SKILL.md` に、対象 spec の Completion 節に従うことが書かれており、最大試行回数・反復規則・タスク分解の手順が本文に存在しない。計画やタスク一覧を永続化しないこと、サブエージェントを呼ばないことが書かれている。(R4)
- **AC7:** `skills/impl/SKILL.md` に、契約の欠落や矛盾を推定で埋めず、実装を止めて spec に戻す質問として報告する規則がある。(R5)
- **AC8:** `skills/spec/SKILL.md` に、実行の途中で質問しなくて済むところまで契約を決め切るという規則が残っている。(R7)
- **AC9:** `templates/spec.md` の Completion 節に、AC 別の Evidence 表を `.just-spec/evidence/<slug>.md` に保存すること、同じ spec の再実行では上書きすることが書かれている。(R8, R10, R11)
- **AC10:** `templates/spec.md` の Completion 節または `skills/impl/SKILL.md` に、Evidence ファイルの項目（spec のパス、実行日、AC 番号、結果、テストのファイルとテスト名、コマンド、観測した出力の要点）が示されている。(R9)
- **AC11:** `templates/spec.md` の Completion 節に、実行していない検査を `PASS` と報告しない規則が残っている。(R12)
- **AC12:** `README.md` と `README.ja.md` の「チームで使う」節に、Evidence ファイルから AC とテストの対応を辿るコードレビューの読み方がある。(R13)
- **AC13:** `README.md`・`README.ja.md`・`docs/PHILOSOPHY.md`・`docs/INTERVIEW.md`・`docs/RELEASE.md`・`plugins/just-spec/README.md` に、実行コマンドが存在しないと述べる記述や、`/goal` を唯一の実行手段とする記述が残っていない。(R14)
- **AC14:** `README.md` と `README.ja.md` の「何を残すのか」に Evidence ファイルが実行の記録として挙げられており、「検出できないもの」に Evidence の誠実さは検証されない旨の記述が残っている。(R15, R16)
- **AC15:** `scripts/validate.mjs` がスキル構成として `impl` と `spec` を要求し、impl の語数上限 1000 語と必須フレーズ、および Completion 節の Evidence 保存先を検査している。テンプレートの Completion 節から保存先を消した状態で実行すると失敗する。(R17)
- **AC16:** `examples/account-deletion.md` の Completion 節が `templates/spec.md` のものと一字一句一致する。(R18)
- **AC17:** `node scripts/validate.mjs` が終了コード0で成功する。(R17, R19)
- **AC18:** `package.json`・`.claude-plugin/marketplace.json`・`plugins/just-spec/.claude-plugin/plugin.json` のバージョンが 0.9.0 で一致し、`CHANGELOG.md` に 0.9.0 のエントリがある。(R19)

## Completion

この節は固定です。無人で実行されても契約が完結しているよう、各 spec に残します。

- 完了とは、全 AC が実行済みの根拠つきで `PASS` であり、AC 別の Evidence 表（AC / 結果 / 根拠）が報告されていることです。部分充足（「主要な AC は満たした」等）は完了ではありません。
- 期待結果は spec から導きます。現在の実装や観測された出力を根拠にしません。根拠には実行した検査の名前・コマンド・観測結果を示し、実行していない検査を `PASS` として報告しません。
- ある AC を満たすと別の AC または Constraint に必ず違反する場合、完了を宣言せず、矛盾の内容とそれまでの試行を報告して停止します。
- 同一 AC への修正が繰り返し失敗する場合、無際限に試行せず、試行の経緯・検出器の出力・原因の仮説を添えて停止します。報告は失敗の宣言ではなく、仕様を変えるか制約を緩めるかという人間が判断すべき点を明示した質問として構成します。
- 完了時に、この spec の `status` を全 AC PASS なら `verified`、そうでなければ `partial` に更新します。

## Decisions

- **D1:** 👦 実装の標準経路を `/just-spec:impl` とし、`/goal` は補足に下げる。
  - Decided by: Basio0916
  - Rejected: impl と `/goal` を併存させ、spec の出口で両方の行を提示する案（AI の推奨）。
  - Rationale（決定者の記述）: spec を分割した時点で1つの実装は細かくなっているはずで、単純な実装なら2回以上ループすることはない。細かくなっていなければ、そもそも分割が間違っている。
  - Revisit when: 1回の impl で終わらない spec が常態化したとき。
- **D2:** 👦 Evidence は spec とは別のファイル `.just-spec/evidence/<slug>.md` に保存する。
  - Decided by: Basio0916
  - Rejected: テスト名に AC 番号を入れ、Evidence 表は PR 本文に貼る案（AI の推奨）。spec ファイルの末尾に追記する案。
  - 推奨と異なる選択（理由未記載）。
- **D3:** 🤖 この spec は `goal-handoff.md` の Out of Scope「build の代替となる実行コマンドの新設」を覆す — D1 の決定による。当時の理由は「無人で回す場面では公式のループを直接使うほうが信頼できる」であり、同席して1回で終わる実装にはその前提が当たらない。
- **D4:** 🤖 Evidence の保存規則は impl スキルではなく Completion 固定節に置く（R10）。
  - Rejected: impl スキルだけに書く案。
  - Rationale: `/goal` で実行した場合にファイルが残らず、実行手段によってコードレビューで読めるものが変わってしまう。
- **D5:** 🤖 Evidence は上書きし、実行ごとの履歴ファイルは作らない（R11）— 成果物を増やさない。履歴が要るなら git で辿れる。
- **D6:** 🤖 impl の語数上限は 1000 語とする — impl は Completion 節に従うだけの薄いスキルであり、`spec` の半分で足りる見込み。

## Constraints

- 🤖 impl は実行ループを自前で持たない。停止と完了の規則は spec の Completion 節だけにある。
- 🤖 Completion 固定節は数行のままに保ち、spec の読みやすさを損なわない。
- 🤖 `review-format.md` が導入する書式（出所の印、`(S#)`、`(R#)`、`blocked`）を変えない。
- 🤖 Completion 節の既存の検査フレーズ（`Partial satisfaction` など6つ）を保つ。

## Out of Scope

- 🤖 テスト名やテストコードへ AC 番号を入れる規約。
- 🤖 Evidence ファイルを PR 本文へ自動で貼る、PR を自動で作るといった連携。
- 🤖 Evidence の真偽を別セッションや別モデルで検証する仕組み。
- 🤖 `/goal` の起動行の文面の変更。
- 🤖 既存の `.just-spec/specs/` 配下の spec に対する Evidence ファイルの遡及作成。
- 🤖 `docs/EXPERIMENT.md` の書き換え。

## Dependencies and Shared Contracts

- `review-format.md`（先に実装する）。`blocked` と `Open Questions` の書式に依存する。
- `overview.md` の C1（Evidence の保存先）。
- Claude Code の `/goal`（補足として案内する範囲でのみ前提とする）。

## Open Questions

None.
