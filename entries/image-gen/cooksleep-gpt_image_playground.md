---
name: "GPT Image Playground"
genre: "image-gen"
url: "https://github.com/CookSleep/gpt_image_playground"
flags: ["unverified"]
risk_notes: "READMEによるとWindows配布インストーラーはコード署名なし。画像形式などの一部機能はモデルの対応能力に依存する。APIの料金・利用条件は添付READMEでは確定できない。"
repo: "CookSleep/gpt_image_playground"
stars: 4285
forks: 1037
open_issues: 3
size_kb: 53438
language: "TypeScript"
created: "2026-04-23"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123408455671423148"]
fetched_at: "2026-12-25T02:58:00.295212+00:00"
---

# GPT Image Playground

## 出来ること

- GPT Image、Gemini、Grok、Seedreamなどを設定して画像を生成・編集できるとREADMEは説明している。複数の参照画像、局所マスク、画板での注釈を利用できる。Agentは生成結果を参照した多輪編集と会話分岐の切り替えに対応する。複数プロンプトのキュー実行・並列実行、進捗表示、失敗時の再試行、履歴のローカル保存とバックアップも記載されている。

## 目的・背景

- 複数の画像生成APIをWeb UIまたはWindowsクライアントから利用し、生成、注釈、修正履歴の管理をまとめるためのツール。非標準API向けのカスタムプロバイダー設定も用意されている。

## 依存関係

- Windows版の自己ビルドにはRustとTauriのWindows向けビルド環境が必要。READMEの構築手順はnpmを使用する。画像生成には利用するプロバイダーのAPI設定が必要で、デプロイ時のプリセットについては通常API Keyの追加が必要と説明されている。

## 実行条件

- Web版は静的ホスティング等に配置でき、Windows版にはx64インストーラーがある。Windows版のデータ保存先は既定でインストール先のdataディレクトリとなるため、書き込み可能な通常のフォルダーを使用する。Vercel体験版は通常HTTPS APIに限られ、ローカルHTTP APIにはGitHub Pages版または自己デプロイが案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは公式Releasesの_x64-setup.exeを選び、書き込み可能なフォルダーにインストールする。Web版を使う場合はREADME記載のオンライン体験版を開く。利用するAPIプロバイダーの接続先と必要なAPI Keyを設定し、モデルを選択する。参照画像を貼り付けるかドラッグし、注釈やプロンプトを指定して編集する。自己ビルドの場合はRust・Tauriの前提環境を用意し、リポジトリで npm install、npm run tauri:dev を実行する。

## 変更履歴

- 2026-12-25: 初回登録
