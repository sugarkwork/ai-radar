---
name: "Jev-Interaction"
genre: "agent-framework"
url: "https://github.com/native-bond-lab/Jev-Interaction"
repo: "native-bond-lab/Jev-Interaction"
flags: ["unverified"]
risk_notes: "READMEでは利用者が選べる音声認識・合成プロバイダーや言語モデルに触れているが、対応する自然言語の範囲は明記されていない。"
stars: 238
forks: 14
open_issues: 2
size_kb: 6339
language: "Python"
created: "2026-11-10"
updated: "2026-12-15"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/GitTrend0x/status/2121596592134160816"]
fetched_at: "2026-12-15T15:35:28.316596+00:00"
---

# Jev-Interaction

## 出来ること

- READMEは、Claude CodeとDeepSeek Harness向けに、作業中に音声で話しかけられる全二重音声機能を説明している。Jevが発話の順番や割り込みを判断し、音声認識・言語モデル・音声合成を組み合わせる構成。これらはREADMEの説明であり、独立した動作確認ではない。

## 目的・背景

- READMEによれば、会話中の待機・相槌・割り込みなどの判断を明示的な質問、確率、ポリシーとして扱い、質問やポリシーを読んで変更できるようにすることを狙っている。

## 依存関係

- README掲載のコーディングエージェント向け導入では、共通エンジンを `pipx install "jev-interaction[server,local]"` で導入する。音声認識・合成は利用者が選ぶプロバイダーまたはローカルモデルを使う構成として説明されている。

## 実行条件

- READMEの記載では、Claude CodeまたはDeepSeek Harnessを利用する。Claude Codeは `/plugin marketplace add native-bond-lab/Jev-Interaction`、続けて `/plugin install interaction@jev-interaction` を実行し、`/interaction:start` で開始する。DeepSeek Harnessは `dsh plugin --profile tui add dsh-jev-interaction`、続けて `/interaction` で開始する。READMEにはPython 3.10以上の表示がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのコーディングエージェント向け手順：`pipx install "jev-interaction[server,local]"`。Claude Codeではプラグインマーケットプレイスを追加してプラグインを導入後、`/interaction:start`。DeepSeek Harnessでは `dsh plugin --profile tui add dsh-jev-interaction` の後に `/interaction`。

## 変更履歴

- 2026-12-15: 初回登録
