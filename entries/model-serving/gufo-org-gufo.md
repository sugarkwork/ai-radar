---
name: "Gufo"
genre: "model-serving"
url: "https://github.com/gufo-org/gufo"
repo: "gufo-org/gufo"
license: "MIT"
stars: 1780
language: "C++"
created: "2026-08-11"
updated: "2026-12-26"
forks: 326
open_issues: 64
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 98469
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2136449202104512600"]
fetched_at: "2026-12-26T03:38:14.795467+00:00"
---

# Gufo

## 出来ること

- 公式READMEは、AMD Ryzen AI搭載機向けの推論エンジンとして、言語・画像理解、埋め込み、再ランキング、音声認識・合成、画像・動画・音楽モデルをOpenAI互換API経由で提供すると説明しています。単一バイナリで動作し、LinuxとWindowsに対応すると記載されています。対応モデルや必要メモリはモデルごとに異なります。

## 目的・背景

- READMEによると、対象は統合メモリ32〜192 GiBのAMD Ryzen AI搭載機です。長い会話を再送するコーディングエージェント向けのキャッシュを備えると説明されています。これらはREADMEに記載された設計・機能の説明です。

## 依存関係

- READMEのQuickstart例はPodmanコンテナを使い、GPUデバイスをコンテナに渡してモデル用ディレクトリをマウントします。例ではQwen4 35B-A3Bを使用し、約40 GiBの空きメモリが必要とされています。

## 実行条件

- READMEはLinuxではリリースをビルド・テストし、Windowsではネイティブ実行できると記載しています。Quickstart例はGPUデバイスへのアクセスと書き込み可能なモデル用フォルダを設定します。モデルの必要メモリは選択したモデルに依存します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstart例では、まずモデル用フォルダを作り、GPUデバイスとそのフォルダを渡すPodmanラッパーを定義します。次に `gufo serve llm --model qwen4-35b-a3b-q4 --served-model-name qwen` を実行してモデルを配信します。初回起動時にモデル関連ファイルをダウンロードして検査すると説明されています。その後、別の端末からOpenAI互換APIへリクエストします。

## 変更履歴

- 2026-12-26: 初回登録
