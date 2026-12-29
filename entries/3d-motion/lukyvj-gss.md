---
name: "GSS (GPU Style Sheets)"
genre: "3d-motion"
url: "https://github.com/LukyVj/GSS"
repo: "LukyVj/GSS"
license: "Apache-2.0"
stars: 144
language: "TypeScript"
created: "2026-09-29"
updated: "2026-11-16"
forks: 6
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 10907
archived: false
flags: ["unverified"]
risk_notes: "READMEはバージョン0.0.8のearly stageと説明し、構文が変更される可能性を記載。投稿者が述べる機能も含め、実用性・再現性は独立確認していない。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2130346669665304777"]
fetched_at: "2026-12-29T01:34:10.855098+00:00"
---

# GSS (GPU Style Sheets)

## 出来ること

- `@scene`内に形状を宣言し、CSS風のセレクターでスタイルを指定して、単一のレイマーチングシェーダーへコンパイルする。READMEにはcube、sphere、torus、pathなどの形状、matte・metal・glass等のマテリアル、テクスチャ、キーフレーム、transition、スクロール駆動アニメーション、ライトやカメラ等が列挙されている。Playgroundではライブ編集、行下のエラー表示、生成GLSL/WGSLの表示、Shadertoyへのエクスポートが案内されている。

## 目的・背景

- CSSを知る人向けの3D記述言語として紹介されている。シーンをCSSに似た記法で記述し、Three.jsやメッシュを使わず単一シェーダーへコンパイルする設計。

## 依存関係

- README記載の利用方法はscriptタグ、npm、Vite。Vite利用例は`gss-lang/vite`プラグインと`gss-lang/runtime`を読み込む。詳細な依存関係はREADMEの記載範囲では不明。

## 実行条件

- READMEはWebGL2およびWebGPU向けと説明。scriptタグ利用例では`gss-lang@0.0.8`のembed.jsを読み込み、`<gss-scene src="logo.gss">`でシーンを指定する。npm利用例は`npm install gss-lang@0.0.8`。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのscriptタグ例に従い、HTMLへ`<script type="module" src="https://cdn.jsdelivr.net/npm/gss-lang@0.0.8/lib/embed.js"></script>`を追加し、`<gss-scene src="logo.gss"></gss-scene>`でシーンファイルを読み込む。npmでは`npm install gss-lang@0.0.8`後、`mount(canvas, "@scene { sphere; }")`を呼び出す例が掲載されている。

## 変更履歴

- 2026-12-29: 初回登録
