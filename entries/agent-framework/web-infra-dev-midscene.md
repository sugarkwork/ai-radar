---
name: "Midscene.js"
genre: "agent-framework"
url: "https://github.com/web-infra-dev/midscene"
repo: "web-infra-dev/midscene"
license: "MIT"
stars: 16030
language: "TypeScript"
created: "2024-07-23"
updated: "2026-12-21"
forks: 1259
open_issues: 64
commits_30d: 58
commit_cadence: "daily"
commits_90d: 100
size_kb: 940072
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134287893732462638"]
fetched_at: "2026-12-21T19:26:35.766635+00:00"
---

# Midscene.js

## 出来ること

- 公式READMEでは、画面上の要素を視覚モデルで認識し、操作して、描画結果を検証するE2Eテスト framework と説明している。Web、Android、iOS、HarmonyOS、デスクトップ、およびスクリーンショットと操作機能を渡すカスタムUI向けの連携が記載されている。`act`による複数手順の操作、`tap`や`input`などの個別操作、`assert`・`query`・`waitFor`などの読み取り機能がある。

## 目的・背景

- 作者は、DOMセレクターを再生するテストでは画面上でユーザーが経験する実際の表示を直接確かめにくいと説明し、画面を見て操作・検証する方式を提示している。これはREADMEに記載された作者側の説明であり、独立した比較評価ではない。

## 依存関係

- READMEの例ではJavaScript SDKの`@midscene/web/playwright`から`PlaywrightAgent`を読み込み、Playwrightの`page`を渡している。利用可能なモデルとしてDoubao Seed、Qwen、DeepSeek、Gemini、GPT、Kimi、MiMo、およびOpenAI互換・セルフホストのエンドポイントを挙げている。個別の実行環境や依存バージョンはREADMEのこの説明だけでは特定できない。

## 実行条件

- READMEにはWebのPlaywright、Puppeteer、デスクトップChrome、AndroidのADB、iOSのWebDriverAgent、HarmonyOSのHDC、macOS・Windows・Linuxのデスクトップ連携が記載されている。モデルAPIの設定方法は別の公式ドキュメントを参照する構成。OSごとの追加設定や必要バージョンはここに添付されたREADME本文からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のJavaScript例では、Playwrightの`page`から`new PlaywrightAgent(page)`を作り、`agent.act(...)`で操作、`agent.waitFor(...)`で表示待ち、`agent.assert(...)`で画面状態を検証する。これはREADME上の利用例であり、実行確認済みではない。

## 変更履歴

- 2026-12-22: 初回登録
