---
name: "Papero Engine"
genre: "other"
url: "https://github.com/joshpuckett/papero-engine"
repo: "joshpuckett/papero-engine"
license: "MIT"
language: "TypeScript"
flags: ["unverified"]
risk_notes: "README記載の機能・効果と手順は独立実測していない。実用時の結果と再現性は未確認。「百行級」という投稿の規模表現もREADMEでは確認できない。"
stars: 78
forks: 3
open_issues: 1
size_kb: 718
created: "2026-12-21"
updated: "2026-12-21"
archived: false
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135160826122358996"]
fetched_at: "2026-12-22T04:10:30.552796+00:00"
---

# Papero Engine

## 出来ること

- READMEによると、スキャン画像やページ写真から、傾きを整え、余白を揃え、影を軽減した新しいCanvasを作る。ブラウザー上で動作し、ネットワーク通信や機械学習モデルを使わないと説明されている。 contrastと黄ばみ軽減は別々に調整できる。

## 目的・背景

- ページ単位の画像修復エンジンを提供する。README記載の対象はページ修復で、PDFのデコード、ワーカー処理、エディター、PDF出力は別のPapero側の機能。PDFを処理するには各ページを先にCanvasへ描画する。

## 依存関係

- READMEでは実行時依存なし。ソースをTypeScriptプロジェクトで使う場合はバンドラーを使う。ブラウザースクリプトの再ビルドにはesbuildが必要と記載されている。

## 実行条件

- 読み取り可能な不透明の2D Canvasを入力として使う。1枚ずつ平らなページを処理する用途に向き、切れたページ端、湾曲した見開き、全面イラストでは手掛かりが不足する場合がある。READMEはanalyzePageのreviewフラグを確認し、元画像を保管するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TypeScriptでは `import { restorePage } from './src/index'` とし、`const restored = restorePage(original)` で処理してCanvasを表示する。通常のHTMLでは `engine.js` をscriptタグで読み込み、`Papero.restorePage(original)` を呼ぶ。複数ページの余白合わせは、各Canvasを `analyzePage` で測定し、寸法とともに `register(measurements, sizes)` に渡してレイアウトを得た後、各ページを `restore(page, measurement, defaults, {}, layout)` で処理する。

## 変更履歴

- 2026-12-22: 初回登録
