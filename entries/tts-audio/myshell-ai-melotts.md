---
name: "MeloTTS"
genre: "tts-audio"
url: "https://github.com/myshell-ai/MeloTTS"
repo: "myshell-ai/MeloTTS"
flags: ["unverified"]
risk_notes: "READMEの抜粋では依存パッケージ、必要なPythonのバージョン、モデル取得条件の詳細は確認できない。CPUでリアルタイム推論できるという記載は作者の説明で、独立した実測ではない。"
stars: 7736
forks: 1081
open_issues: 233
size_kb: 5251
language: "Python"
created: "2024-02-19"
updated: "2024-12-24"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/flxrnc/status/2120237588594217105"]
fetched_at: "2026-11-30T07:44:22.959533+00:00"
---

# MeloTTS

## 出来ること

- テキストから音声を合成する多言語・複数アクセント対応のライブラリ。READMEにはアメリカ英語、イギリス英語、インド英語、オーストラリア英語、スペイン語、フランス語、中国語（英語との混在）、日本語、韓国語が掲載されている。中国語話者は中国語と英語の混在をサポートすると説明されている。

## 目的・背景

- MITとMyShell.aiによるテキスト音声合成ライブラリ。READMEではCPUでリアルタイム推論できると説明しているが、実行環境や条件、独立した性能測定はこの資料から確認できない。

## 依存関係

- READMEの抜粋には依存パッケージの一覧がない。実装はTTS、VITS、VITS2、Bert-VITS2を基にしたと記載されている。

## 実行条件

- Python APIがあることはREADMEから確認できる。OS、必要なPythonバージョン、モデルの取得方法や実行時の詳細条件は、この抜粋では確認できない。

対応言語: TTS出力: アメリカ英語、イギリス英語、インド英語、オーストラリア英語、英語（デフォルト）、スペイン語、フランス語、中国語（英語との混在）、日本語、韓国語。中国語話者は中国語と英語の混在に対応すると説明。（出典: https://github.com/myshell-ai/MeloTTS）
日本語対応: 日本語のTTS出力に対応するとREADMEに記載されている。（出典: https://github.com/myshell-ai/MeloTTS）

## 最短手順

- READMEから「Use without Installation」または「Install and Use Locally」の手順に進む。ローカル利用の詳細は公式のdocs/install.md、インストールせずに使う手順はdocs/quick_use.mdを参照。

## 変更履歴

- 2026-12-04: 初回登録
