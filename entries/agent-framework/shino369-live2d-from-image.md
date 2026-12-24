---
name: "Live2D From Image"
genre: "agent-framework"
url: "https://github.com/shino369/live2d-from-image"
repo: "shino369/live2d-from-image"
flags: ["unverified"]
risk_notes: "単一イラストからの制作にはローカルのSee-through環境などが必要。READMEはレイアウトや表情、物理設定の確認・修正を促しており、側面表現には反復作業が必要としている。Cubism Editorの.cmo3編集は対象外。"
stars: 260
forks: 20
open_issues: 3
size_kb: 73989
language: "Python"
created: "2026-12-13"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 32
commits_90d: 32
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/GitTrend0x/status/2133887702944670149"]
fetched_at: "2026-12-24T05:19:37.283614+00:00"
---

# Live2D From Image

## 出来ること

- キャラクターイラスト、分割済みPNG、レイヤーPSDから、リグ付きLive2Dアバターを作成するAgent Skill。公式READMEではCubism 5モデル（.moc3）、VTube Studio用フォルダー、WebGLプレビューの出力を案内している。

## 目的・背景

- イラストからレイヤー分離、位置合わせ、修復、リギング、書き出し、動作確認へ進む制作手順をまとめている。READMEは正面図だけでは見えない面や関節形状が決まらず、側面表現には反復が必要としている。

## 依存関係

- READMEの手順ではNode.js 24以上、pnpm 12、uvを使用する。単一画像からの制作経路にはローカルのSee-through環境が必要で、PSD2Liveは別途インストールする。

## 実行条件

- ローカル環境で実行する。READMEは、初回に固定されたPythonパッケージをダウンロードすると説明している。Nano Bananaへ画像を送る経路では、画像を送信する前に許可を得るよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのSkillをエージェントのskillsディレクトリへ配置するか、README記載のpnpmコマンドで追加する。単一画像の場合はSee-through環境とPSD2Liveを指定して`pnpm studio build`を実行し、生成されたレイアウト、顔のポーズ、警告、物理設定を確認する。既存PSDから始める場合や分割PNGから始める場合は、READMEが案内する各経路を選ぶ。

## 変更履歴

- 2026-12-24: 初回登録
