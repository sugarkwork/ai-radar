---
name: "SmolChat"
genre: "model-serving"
url: "https://github.com/shubham0204/SmolChat-Android"
flags: ["unverified"]
risk_notes: "v18の変更点13項目と配布アプリ一覧は添付READMEでは確認できない。対応自然言語と日本語対応は不明。"
repo: "shubham0204/SmolChat-Android"
stars: 946
forks: 159
open_issues: 31
size_kb: 32370
language: "Kotlin"
created: "2024-11-10"
updated: "2026-12-23"
archived: false
license: "Apache-2.0"
commits_30d: 27
commits_90d: 47
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136248562262425822"]
fetched_at: "2026-12-25T02:47:13.702254+00:00"
---

# SmolChat

## 出来ること

- READMEによると、Android上でGGUFモデルとオフラインチャットができる。Markdown表示、コードの構文強調、端末内音声認識、プロンプト処理・生成速度の測定に対応する。Hugging FaceのGGUF検索、RAM適合性の推定、選択テキストへの要約・書き換え等の操作も提供する。OpenAI互換ローカルサーバーとWebクライアントを備える。

## 目的・背景

- 小規模言語モデルをAndroid端末内で推論し、端末のモデルをローカルネットワーク上のブラウザーから利用するためのアプリ。

## 依存関係

- 推論エンジンはllama.cpp。音声入力には端末内の音声認識モデルを管理・切り替えて使用する。モデル探索にはHugging Faceを利用する。

## 実行条件

- Android 8.0以上（API 26）。READMEではCPUとVulkan GPUによる推論を案内している。モデルの量子化ごとにRAM適合性の推定とメモリ不足の警告を確認できる。Webクライアント利用時はローカルネットワーク経由で端末のサーバーに接続する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Google PlayまたはGitHub Releasesからアプリを入手してAndroidにインストールする。アプリ内のHugging Face Model ExplorerでGGUFを検索し、量子化とRAM適合性の推定を確認してモデルをダウンロードする。モデルを使ってチャットする。ローカルAPIを利用する場合はLocal Serverを起動し、表示された接続先を確認する。

## 変更履歴

- 2026-12-25: 初回登録
