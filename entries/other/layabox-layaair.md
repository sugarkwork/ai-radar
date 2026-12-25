---
name: "LayaAir Engine"
genre: "other"
url: "https://github.com/layabox/LayaAir"
flags: ["unverified"]
risk_notes: "READMEのProject Showcase Policyでは、エンジン利用に伴いLayaboxにプロジェクト情報の非独占・無償の紹介利用を認める。対象は非営利のショーケースおよびエコシステムの宣伝目的。Master3.0は本番環境での使用を推奨していない。"
repo: "layabox/LayaAir"
stars: 2283
forks: 558
open_issues: 9
size_kb: 556381
language: "TypeScript"
created: "2019-09-02"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 64
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2123423551386689762"]
fetched_at: "2026-12-25T03:17:15.771398+00:00"
---

# LayaAir Engine

## 出来ること

- 3Dシーン、マテリアル、パーティクル、ブループリント、アニメーション、物理、UIの編集。WebGL・WebGPU・OpenGL・Vulkanに対応し、PBRやForward+などの描画機能を提供するとREADMEに記載されている。HTML5、Android、iOS、Mac、Windows、Linux、WeChat等のミニゲーム向けに公開できる。

## 目的・背景

- 複数プラットフォーム向けのゲームやインタラクティブな3Dコンテンツを開発するエンジン。READMEでは教育、デジタルツイン、AR・VR、建築設計などの用途も挙げている。

## 依存関係

- ソースからの構築にはnpmを使用する。テスト表示にはlive serverでbin/index.htmlを開く手順が示されている。依存パッケージの具体的な版は添付READMEでは不明。

## 実行条件

- 安定版はLayaAir_3.xまたはLayaAir_2.xの該当ブランチを選ぶ。Master3.0は開発版。公式サイトのLayaAir IDEには対応版のエンジンが同梱される。必要なNode.jsの版は添付READMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式サイトからIDEを取得する。ソースから構築する場合は対象ブランチを選び、リポジトリのルートで `npm install`、`npm run build` を実行する。独自ビルドをIDEで使う場合は `build/libs` の必要なJavaScriptファイルをプロジェクトの `engine/libs` にコピーする。テスト表示は `npm run start` 後にlive serverで `bin/index.html` を開く。

## 変更履歴

- 2026-12-25: 初回登録
