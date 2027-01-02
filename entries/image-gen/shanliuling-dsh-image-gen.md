---
name: "dsh-image-gen"
genre: "image-gen"
url: "https://github.com/shanliuling/dsh-image-gen"
flags: ["unverified"]
risk_notes: "サブスクリプション認証、各モデル連携、生成・編集機能、性能に関する記述はREADME上の作者説明で、独立した動作確認はしていない。各サービスの料金・利用条件はREADMEでは確定できない。"
repo: "shanliuling/dsh-image-gen"
stars: 2262
forks: 216
open_issues: 13
size_kb: 58909
language: "TypeScript"
created: "2026-08-17"
updated: "2027-01-01"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/goan999999/status/2126557502796177740"]
fetched_at: "2027-01-02T06:23:54.936168+00:00"
---

# dsh-image-gen

## 出来ること

- 公式READMEは、対話からの複数画像生成、無限キャンバス上での画像編集、複数モデルの比較、ComfyUIワークフロー接続、GIF生成、画像から動画への作業フローを機能として挙げている。ChatGPT・Grok・GoogleのサブスクリプションでAPI Keyなしに利用できるとも説明しているが、認証や利用条件を独立確認したものではない。

## 目的・背景

- DeepSeek Harness内で画像・動画モデルやComfyUIを使うビジュアル制作ワークスペースを提供するプラグインとして説明されている。

## 依存関係

- READMEはNode.js `^22.19.0` または `>= 24.0.0` をインストール条件として記載している。画像・動画生成には接続先のモデル、サービス、またはComfyUIを利用する構成が説明されている。

## 実行条件

- README記載のNode.js条件を満たし、DeepSeek Harnessのルートディレクトリからプラグインを追加する。利用する生成機能によっては、READMEが列挙するサブスクリプション認証、API Key、またはローカルComfyUIの設定が必要になる。個別サービスの料金やアカウント要件はここでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DeepSeek Harnessのルートディレクトリで `pnpm dsh plugin --profile web add dsh-image-gen@latest` を実行する。インストール後、プラグイン設定から利用するサブスクリプションにログインするか、API Keyを設定する。READMEは新しい中継先の設定について、公開API文書をAgentに読ませて適応させる手順も案内している。

## 変更履歴

- 2027-01-02: 初回登録
