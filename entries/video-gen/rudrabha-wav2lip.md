---
name: "Wav2Lip"
genre: "video-gen"
url: "https://github.com/Rudrabha/Wav2Lip"
repo: "Rudrabha/Wav2Lip"
license: "unknown"
stars: 13319
language: "Python"
created: "2020-08-07"
updated: "2025-06-22"
forks: 2841
open_issues: 372
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 550
archived: false
flags: ["unverified"]
risk_notes: "READMEはオープンソース版の結果を研究・学術・個人利用に限定している。READMEにライセンス名の明記はなく、権利条件の詳細は不明。商用API利用にはAPIキーが必要。人物の声や肖像を使う際は同意を得ること。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138326757661114656"]
fetched_at: "2026-12-31T18:48:02.490164+00:00"
---

# Wav2Lip

## 出来ること

- 音声に合わせた動画のリップシンク生成を行う。READMEはオープンソース版について「Works for any identity, voice, and language. Also works for CGI faces and synthetic voices.」と説明している。これはREADME上の主張で、独立に確認した結果ではない。商用版はSync APIを使う別経路として記載されている。

## 目的・背景

- READMEによると、オープンソース版は「A Lip Sync Expert Is All You Need for Speech to Lip Generation In the Wild」の研究コードで、ACM Multimedia 2020掲載論文に関連する。READMEはオープンソースコードまたはデモの結果を研究・学術・個人利用に限るとしている。

## 依存関係

- 商用APIのPython手順では `syncsdk`、TypeScript手順では `@sync.so/sdk` をインストールする。オープンソース版の依存関係は、提供されたREADME部分から確認できない。

## 実行条件

- 商用API利用にはSync APIキーが必要。READMEはPythonとTypeScriptの例を載せている。オープンソース版のOS、ハードウェア、依存パッケージ条件は、提供されたREADME部分では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 商用APIの場合、Pythonでは `pip install syncsdk`、TypeScriptでは `npm i @sync.so/sdk` を実行し、Sync APIキーと入力動画・音声のURLを設定して生成ジョブを作成し、状態をポーリングする。READMEには `lipsync-2` と `sync_mode="cut_off"` の例がある。オープンソース版の最短手順は提供されたREADME部分から確認できない。

## 変更履歴

- 2026-12-31: 初回登録
