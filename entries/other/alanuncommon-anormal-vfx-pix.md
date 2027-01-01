---
name: "Anormal VFX Pix"
genre: "other"
url: "https://github.com/AlanUncommon/anormal-vfx-pix"
repo: "AlanUncommon/anormal-vfx-pix"
license: "MIT"
stars: 263
language: "JavaScript"
created: "2026-12-02"
updated: "2026-12-28"
forks: 44
open_issues: 1
commits_30d: 29
commit_cadence: "daily"
commits_90d: 29
size_kb: 8544
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/dextune/status/2138621197134799160"]
fetched_at: "2027-01-01T13:24:20.816579+00:00"
---

# Anormal VFX Pix

## 出来ること

- 色板・元素粒子・動的修飾・形態オブジェクトを組み合わせたピクセルゲーム特効と、同期するプログラム音效を制作できます。READMEには、非正方形キャンバス、PNGスプライトシート、WAV、透明MP4の出力、曲線・楕円を使った分鏡画板、Minecraft向け2D/3D出力が記載されています。WebワークベンチとElectronデスクトップ版があります。

## 目的・背景

- ピクセル特効の構成・編集・書き出しを行う制作環境です。READMEでは、色板、粒子、修飾、形態オブジェクトを分ける四層構成と、AI生成機能を説明しています。

## 依存関係

- READMEによると、コアエンジンとCLIは実行時の外部依存がなく、ES Moduleで構成されています。Webワークベンチのビルドにはnpm依存パッケージをインストールします。ffmpegは透明MP4出力時のみ必要と記載されています。

## 実行条件

- README記載の環境要件はNode.js 20以上です。AI生成を使う場合は、ログイン済みのclaude、codex、gemini CLI、または設定したOpenAI互換・Anthropic互換APIが必要です。AI生成機能を使わない利用条件の詳細は、添付されたREADME範囲では確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneし、`npm install`、`npm run build`、`npm start`を実行してWebワークベンチを起動する流れです。起動後、内蔵テンプレートを開いて編集し、PNGスプライトシートやWAVなどをエクスポートできます。

## 変更履歴

- 2027-01-01: 初回登録
