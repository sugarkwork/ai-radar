---
name: "Worldsmith"
genre: "other"
url: "https://github.com/ovidiuvio/worldsmith"
repo: "ovidiuvio/worldsmith"
license: "MIT"
stars: 35
language: "JavaScript"
created: "2026-12-12"
updated: "2026-12-22"
forks: 6
open_issues: 1
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 57115
archived: false
flags: ["unverified"]
risk_notes: "機能・種類数・動画レンダリングの説明はREADME記載に基づき、独立した動作確認はしていない。デスクトップGPU上でWebGL2とEXT_color_buffer_floatが必要。READMEではWindows、Linux、Safari、スマートフォン、弱いGPU、およびChrome以外での動画記録は未テストとされている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/nagi_aiwatch/status/2132850742629474605"]
fetched_at: "2026-12-26T08:28:50.520627+00:00"
---

# Worldsmith

## 出来ること

- READMEによると、ブラウザー上でシード指定により惑星・ガス巨星・恒星系などを手続き生成して表示する。101種類のワールド、外観や色の変更、数百の調整項目、設定を含む共有リンクが説明されている。カメラ飛行、HUD、音楽付きのフレーム単位レンダリング機能もREADMEで紹介されている。

## 目的・背景

- 「Procedural planets, generated in your browser」として、テクスチャやサーバーに依存せず、タイプとシードから再現できるワールドを生成するプロジェクト。

## 依存関係

- READMEは依存関係なしと記載。WebGL2とEXT_color_buffer_floatが必要。

## 実行条件

- 公開アプリを開くか、コードを取得してindex.htmlをChromium系ブラウザーまたはFirefoxで開く。READMEではデスクトップGPUを要件としている。Node.jsでnode build.mjsを実行するとdist/worldsmith.htmlを生成できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startに従い、公開アプリを開くか、index.htmlをChromeなどのChromiumブラウザーまたはFirefoxで開く。例としてURLに?type=terran&seed=7&q=highを付けてタイプ・シード・品質を指定できる。

## 変更履歴

- 2026-12-26: 初回登録
