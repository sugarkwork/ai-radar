---
name: "motion-kit (every-frame-is-code)"
genre: "coding-agent"
url: "https://github.com/kiselas/every-frame-is-code"
repo: "kiselas/every-frame-is-code"
stars: 67
forks: 8
open_issues: 1
size_kb: 20835
language: "JavaScript"
created: "2026-09-25"
updated: "2026-10-01"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 11
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/HeLi8866/status/2126553748701102353"]
fetched_at: "2026-11-28T21:32:37.650095+00:00"
---

# motion-kit (every-frame-is-code)

## 出来ること

- AIエージェントがコードで映像やグラフィックスを作り、MP4へレンダリングするためのルールとレシピを提供する。READMEではCanvas 2D、WebGL、Three.js、Web Audioを使う例を挙げ、キネティックタイポグラフィ、3Dシーン、ピクセル表現、ゲーム風演出、音声同期、長尺映像向けの構成を紹介している。

## 目的・背景

- READMEによると、モデルに描画コードを書かせるだけでは表現が似通いがちになるため、スタイル、動き、トランジションなどのルールと作例で補う。中心となる設計は、各フレームを時間 t から決まる draw(ctx, t) として扱うこと。

## 依存関係

- READMEは、レンダリング用にheadless Chromeを使うと説明している。また、動画解析例として `node render/analyze.mjs reference.mp4 out/` を示している。個別の依存バージョンや全依存一覧は、このREADME抜粋では確認できない。

## 実行条件

- READMEのデモはブラウザー上で再生でき、ローカルではChromeで `examples/demo/demo.html` を開く方法が案内されている。レンダリング時はheadless Chromeが各フレームの描画完了を待つと説明されている。詳細な環境要件はREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- まずREADME記載のライブデモをブラウザーで見るか、リポジトリの `examples/demo/demo.html` をChromeで開く。制作手順や描画レシピは各ガイドと作例を参照する。READMEではAgent Skills形式の `SKILL.md` として利用できることも案内している。

## 変更履歴

- 2026-12-04: 初回登録
