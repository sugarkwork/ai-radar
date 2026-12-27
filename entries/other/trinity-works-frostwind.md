---
name: "Frostwind"
genre: "other"
url: "https://github.com/trinity-works/frostwind"
repo: "trinity-works/frostwind"
license: "MIT"
stars: 96
language: "JavaScript"
created: "2026-11-19"
updated: "2026-11-19"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 2370
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2125076944438100466"]
fetched_at: "2026-12-27T20:47:30.192533+00:00"
---

# Frostwind

## 出来ること

- READMEでは、自然・生命・文化・制作・アートディレクションの明示的なモデルから、決定的で検査可能なピクセルアートのゲーム世界を生成すると説明している。地形は解析的フィールドから問い合わせ、スプライトは色ではなく材質・法線・オクルージョン・厚みを保持する。ワールドモデル、スプライト合成、配置、GPU合成、量子化の5段階でシーンを構成する。ブラウザーでデモを試せるほか、ビルドして単体HTMLページを作成できる。

## 目的・背景

- READMEによると、LLMが個別にもっともらしい要素を推測すると、スケールや動き、色などが世界全体で一貫しなくなる問題に対し、物理・ピクセル表現の制約と明示した作風上の判断を導出レイヤーで一貫させる設計。LLMはスキーマ検証済みの表を提案・記述できるが、最終ピクセルは決定的なコンパイラを通る。READMEは一般的なゲームエンジンや実行時のプロンプト画像生成システムではないと明記している。

## 依存関係

- READMEのビルド手順は `npm install` の後に `npm run build`。PlaywrightとChromiumの導入はブラウザーキャプチャとフレームテスト用として記載されている。

## 実行条件

- READMEでは、現行のNode.js LTS、npm、WebGL対応ブラウザーを使用条件としている。ビルド後は `dist/frostwood.html` を直接開け、`file://` から動作する単体ページになると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/trinity-works/frostwind.git`、`cd frostwind`、`npm install`、`npm run build`。ブラウザーキャプチャやフレームテストを使う場合は `npx playwright install chromium` も実行する。ビルド後に `dist/frostwood.html` を開く。新しい世界の追加は、まず `src/biome.js` の `BIOMES` に計画行を追加し、必要に応じて `src/surface.js` の面と `src/sunlight.js` または `src/palette.js` の色ランプを定義する手順がREADMEに示されている。

## 変更履歴

- 2026-12-27: 初回登録
