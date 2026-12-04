---
title: チーム導入に向けた spec 書式と実装コマンドの整備
status: ready
created: 2026-12-04
updated: 2026-12-04
---

# Goal

Just Spec を、回答した本人以外のメンバーが spec をレビューし、その spec から実装とコードレビューまで進められるツールにする。

## Sources

2本の spec が共通で参照する元の要件。各 Requirement の `(S#)` はここを指す。

- **S1:** 最初の依頼（2026-12-04）。「人間が決定した事項に👦マークをつける（要件に書いてあることと、曖昧さから人間が判断したことを見分けられるようにする）」「ACがどの要件に対応しているのかを記載して、漏れがないことを確認する」「選択肢に保留を設けて、エスカレーションできるようにする」
- **S2:** 2回目の依頼（2026-12-04）。「1250語の上限は上げる」「impl系のコマンドを用意しても良さそう」「要件との対応も書きたい」「あげてくれたことは全部取り入れたい」
- **S3:** S2 で全採用された提案一覧。👦 を `D#` に紐づけ決定者を記録する / 元要件→R と R→AC の2段の対応 / 保留質問を選択肢ごと spec に残し再開できるようにする / spec を実装前にレビューする流れ / Evidence をコードレビューで見えるように残す / レビュアー向けの読み方 / レビュー指摘は spec に戻して直す / チーム共通の判断を1か所に置く。

## Shared Decisions

- **D1:** 🤖 2本の spec に分ける — 書式（レビューできる spec）と実行（impl と Evidence）は、目的も検証面も別で、単独でリリースできる。
  - Rejected: 1本にまとめる案。Requirement が50近くになり、1回の実装に収まらない。
- **D2:** 🤖 実装順は `review-format` → `impl-and-evidence` とする — impl が `blocked` の spec を拒否する規則は、`blocked` を導入する側が先に必要。
- **D3:** 🤖 どちらの spec の AC も、対象ファイルの該当箇所の引用と `node scripts/validate.mjs` の実行結果で確認する。質問の挙動を実際に対話で確かめる検証は、実装後に人間が別セッションで行う — このリポジトリの実体はスキル文書とテンプレートであり、過去2本の spec と同じ方針を引き継ぐ。

## Shared Vocabulary

- **出所の印:** 無印 = 元の要件に書いてある。`👦` = インタビューで人間が判断した。`🤖` = AI がコードベースや既存 spec から推論した。
- **status:** `ready`（実装できる）/ `blocked`（保留中の質問がある）/ `verified`（全 AC が PASS）/ `partial`（PASS でない AC がある）。
- **保留:** 質問に答えず、判断を他の人へ回すこと。

## Shared Contracts and Invariants

- **C1:** 🤖 spec の保存先は `.just-spec/specs/<slug>.md`、Evidence の保存先は `.just-spec/evidence/<slug>.md`、チーム共通の判断は `.just-spec/conventions.md`。
- **I1:** 🤖 標語 "Persistent What. Ephemeral How." は変えない。設計書・計画・タスク分解・テスト計画は作らない。
- **I2:** 🤖 `README.md` と `README.ja.md` は同等の内容を保つ。
- **I3:** 🤖 既存の `.just-spec/specs/spec-review-focus.md` と `.just-spec/specs/goal-handoff.md` は書き換えない。

## Specs

- `review-format.md` — 回答者以外が spec をレビューできる書式（出所の印、要件との対応、保留、チーム共通の判断、読み方）。リリース 0.8.0。
- `impl-and-evidence.md` — `/just-spec:impl` による実装と、コードレビューで読める Evidence ファイル。リリース 0.9.0。

## Open Questions

None.
