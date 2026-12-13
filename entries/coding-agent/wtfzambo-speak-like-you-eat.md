---
name: "SLYE (Speak like you eat)"
genre: "coding-agent"
url: "https://github.com/wtfzambo/speak-like-you-eat"
repo: "wtfzambo/speak-like-you-eat"
license: "MIT"
stars: 153
language: "TypeScript"
created: "2026-08-15"
updated: "2026-11-09"
forks: 9
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 64
size_kb: 2057
archived: false
flags: []
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2121498390328398194"]
fetched_at: "2026-12-13T23:25:55.735299+00:00"
---

# SLYE (Speak like you eat)

## 出来ること

- PiとOh My Piで、完了したアシスタント回答の下に平易な書き換えカードを表示する拡張です。元の回答は変更されず、カードはLLMのコンテキストに入りません。PiではELI5とLightの2種類を表示し、Oh My PiではLightのみ表示します。各回答の書き換えは最大1枚のカードとして保存されます。

## 目的・背景

- イタリア語の「parla come mangi（食べるように話せ）」の考え方に基づき、AI出力を率直で分かりやすい表現にすることを目的としています。READMEによれば、手動書き換えは `/slye`、自動書き換えは `/slye on` で有効化できます。

## 依存関係

- 実行にはPiまたはOh My Piが必要です。書き換えにはホストのモデルレジストリを通じて選択モデルを使います。Node 24以上はREADME記載の開発要件です。

## 実行条件

- 自動書き換えは、通常完了した最終回答のコードフェンス外に空白以外の文章が200文字以上ある場合に対象になります。手動実行にも通常完了・文章・ツール呼び出しなしの条件があり、200文字以上という条件はありません。書き換え要求は選択モデルに送られます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piでは `pi install npm:speak-like-you-eat`（全プロジェクト向け）または `pi install -l npm:speak-like-you-eat`（現プロジェクト向け）で導入します。Oh My Piでは `omp plugin install speak-like-you-eat` を実行します。回答後に `/slye` で手動書き換え、または `/slye on` で自動書き換えを有効にします。Piは現行リリースが必要で、古いPiのバージョンはサポート対象外です。

## 変更履歴

- 2026-12-13: 初回登録
