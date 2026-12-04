---
name: "Marketing Videos"
genre: "video-gen"
url: "https://github.com/sub-level/marketing-videos"
repo: "sub-level/marketing-videos"
license: "MIT"
stars: 40
language: "TypeScript"
created: "2026-07-24"
updated: "2026-10-07"
forks: 5
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 146
archived: false
flags: ["unverified"]
risk_notes: "AI映像素材には外部プロバイダーのクレジットが必要とREADMEは述べているが、具体的な料金・必要量はプロバイダーや制作内容で変わる。Epidemic Soundの音楽はサブスクリプションが必要とされる。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/HeLi8866/status/2126553748701102353"]
fetched_at: "2026-11-28T21:33:08.075833+00:00"
---

# Marketing Videos

## 出来ること

- Claude CodeがRemotionの構成として動画を作成し、コードから描画する制作方法を案内する。リポジトリには、構成・タイミング・動き・版の作成・描画を扱うスキル、参照映像から動きの規則を測る手順、AI映像素材や音響の手順、制作ガイド、2本のサンプル動画を含む。サンプルはAIプロバイダーなしで描画できる。

## 目的・背景

- マーケティング動画制作の方法をオープンソース化し、タイムライン編集ではなくRemotionのコードで構成・描画することを目指す。READMEは、ストーリーとlook bibleを先に決め、参照映像がある場合はフレームごとに計測し、素材や動きを段階的に確認する方法を説明している。

## 依存関係

- 基本のサンプル描画にはNode.jsプロジェクトの依存関係をnpmでインストールする。AI映像素材を使う場合は画像生成・画像から動画への変換プロバイダーを接続し、例としてHiggsfieldのMCPサーバーを挙げる。音楽利用にはEpidemic Soundの接続とサブスクリプションが必要とREADMEは説明している。全マスター版の描画にはPATH上のffmpegが必要。

## 実行条件

- リポジトリを取得してnpm installを実行し、npm run devでRemotion Studioを起動する。READMEによると、ExampleとGrammarのサンプルはAIプロバイダー、MCPサーバー、クレジットなしで描画できる。npm run render:mastersを使う場合はffmpegが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、git clone https://github.com/sub-level/marketing-videos.git、cd marketing-videos、npm install、npm run dev。まずExampleまたはGrammarを描画し、その後Claude Codeでリポジトリを開いて、秒数・伝えたい内容・場面・画面比率などの指示を伝える。AI映像素材を追加する場合は、画像・画像から動画への変換プロバイダーを接続する。

## 変更履歴

- 2026-12-04: 初回登録
