---
name: "dsh-interview-coach"
genre: "coding-agent"
url: "https://github.com/wquguru/dsh-interview-coach"
repo: "wquguru/dsh-interview-coach"
license: "MIT"
stars: 15
language: "JavaScript"
created: "2026-12-09"
updated: "2026-12-09"
forks: 3
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 11458
archived: false
flags: ["unverified"]
risk_notes: "README記載の実測値・効果は作者による報告で、独立検証ではない。Windows実機での動作は未確認とREADMEに記載。Lingクラウド音声認識の料金・利用条件は公式資料で確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/wquguru/status/2130873891103142213"]
fetched_at: "2026-12-28T05:45:19.131164+00:00"
---

# dsh-interview-coach

## 出来ること

- LobsterAI向けプラグインとして、英語の技術面接を練習する。READMEでは、3問構成の模擬面接、音声またはテキストでの回答、追問、流暢さ・表現・技術点・STARの採点、文法修正、回答の言い換えと再回答、過去の弱点に基づく出題、定時の出題連携を説明している。ブラウザー版も含む。

## 目的・背景

- 英語の技術面接練習を支援し、回答の文法や表現を見直しながら、技術用語の聞き取り誤りや過去の弱点を確認できるようにすることを目的としている。これらの機能・効果の説明はREADMEに基づく。

## 依存関係

- プラグイン版はLobsterAIと、その宿主の既定モデルを利用するとREADMEに記載。任意のクラウド音声認識にはLingのAPIトークンが必要。macOS 26では本機のSpeechTranscriberを利用する構成で、音声認識器のビルドにはXcode Command Line Toolsが必要とされる。ブラウザー版で実モデルを使う場合はDeepSeekまたはOpenAI互換APIのキーが必要。

## 実行条件

- READMEの案内では、プラグインの導入先はLobsterAI。macOS 26では本機音声認識を利用でき、未対応環境ではクラウド認識またはテキスト入力を選べる。Windowsの案内はあるが、Windows実機でのプラグイン動作は未確認とREADMEに記載。ブラウザー版は静的ファイルとして開けるデモモードがあり、ローカルHTTPサーバーで起動する手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LobsterAIの「設定 → プラグイン → 添加插件」から `https://github.com/wquguru/dsh-interview-coach` を指定してインストールする。READMEは、`.../tree/main/plugin` のサブディレクトリURLではなくリポジトリのルートURLを使うよう案内している。

## 変更履歴

- 2026-12-28: 初回登録
