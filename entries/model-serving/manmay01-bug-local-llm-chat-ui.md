---
name: "local-llm-chat-ui"
genre: "model-serving"
url: "https://github.com/MANMAY01-bug/local-llm-chat-ui"
repo: "MANMAY01-bug/local-llm-chat-ui"
license: "MIT"
stars: 224
language: "CMake"
created: "2026-12-11"
updated: "2026-12-12"
forks: 51
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 1396
archived: false
flags: ["unverified"]
risk_notes: "READMEの変更履歴にはv1.1.0の日付として2026-12-15が記載されており、確認日（2026-12-14）より後です。README記載のベンチマークは作者によるローカルテストの報告で、独立検証は確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/linfeng733/status/2132418481287258526"]
fetched_at: "2026-12-14T11:02:34.575121+00:00"
---

# local-llm-chat-ui

## 出来ること

- 公式READMEによると、Windows上でGGUFモデルを読み込み、ブラウザーから操作するローカルAIエージェントです。複数段階の指示やブラウザー内のツール実行、Temperature・Top-P・Top-K・Context・Seedの調整、システムプロンプト設定、生成速度とレイテンシの表示を説明しています。これらはREADMEの機能説明であり、独立した動作検証ではありません。

## 目的・背景

- READMEは、従来のチャット画面からエージェント機能を備えたワークスペースへの変更をv1.1.0の更新内容として説明しています。モデルは同梱されず、利用者がGGUFファイルを用意する方式です。

## 依存関係

- README記載の配布ファイルは`llm-win1.1.exe`、`gup.xml`、`libcurl.dll`です。3ファイルを同じフォルダーに置く必要があり、READMEによると`libcurl.dll`がない場合は起動せず、`gup.xml`は設定の読み込みに必要です。

## 実行条件

- README記載の対象環境はWindows 10 22H2以降またはWindows 11のx64です。ARM64は非対応と記載されています。GGUFモデルを別途用意し、READMEでは起動後にモデルを選択するとブラウザーが開く手順を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Startに沿って、`llm-win1.1.exe`、`gup.xml`、`libcurl.dll`を同じフォルダーに置き、`llm-win1.1.exe`を起動します。画面で`.gguf`モデルを選択するとブラウザーが開き、エージェントへの指示またはチャットを開始できます。README記載の手順であり、実用・再現性は未確認です。

## 変更履歴

- 2026-12-14: 初回登録
