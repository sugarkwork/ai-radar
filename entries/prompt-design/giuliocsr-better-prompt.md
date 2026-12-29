---
name: "better-prompt"
genre: "prompt-design"
url: "https://github.com/giuliocsr/better-prompt"
repo: "giuliocsr/better-prompt"
license: "MIT"
stars: 15
language: "Shell"
created: "2026-12-04"
updated: "2026-12-22"
forks: 0
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 66
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・ベンチマーク結果は作者の説明で、独立検証は未確認です。README自身も、報告された集計差はセッション間のばらつきの範囲内と説明しています。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/CY160909/status/2130332704604405894"]
fetched_at: "2026-12-29T01:41:48.378133+00:00"
---

# better-prompt

## 出来ること

- READMEによると、短い依頼を制約・成功条件・対象外範囲・検証方法を含むタスク仕様に整え、その仕様に沿って実行し、各条件の根拠と未達項目を報告します。ユーザーの元の要件を制約台帳に残す設計も説明されています。

## 目的・背景

- 依頼の要件抜けや曖昧さによる手戻りを減らすことを目的とする、単一ファイルのClaude Code向けスキルです。READMEは小規模タスクで約2.3倍の実行時間がかかること、実行に危険な権限スキップ指定が必要なことも制約として挙げています。

## 依存関係

- READMEには「no dependencies」とあります。外部APIや追加依存の詳細は、提示されたREADMEの範囲では確認できません。

## 実行条件

- READMEではClaude Code向けとして説明されています。別のエージェントではスキルファイルを対応する配置先へコピーする方法、または `--no-run` で改善したプロンプトを出力する方法が案内されています。ヘッドレス実行では質問に回答できないため、runnerには `--dangerously-skip-permissions` が必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`git clone https://github.com/giuliocsr/better-prompt`、`cd better-prompt`、`./install.sh` の順です。Claude Codeのセッションで `/better-prompt <依頼>` を実行します。Codexでの利用はREADME上で標準対応とされておらず、別エージェント向けにスキルを適応する案内の範囲です。

## 変更履歴

- 2026-12-29: 初回登録
