---
name: "Liquid Glass React"
genre: "other"
url: "https://github.com/rdev/liquid-glass-react"
repo: "rdev/liquid-glass-react"
license: "MIT"
stars: 7306
language: "TypeScript"
created: "2025-06-10"
updated: "2025-06-13"
forks: 491
open_issues: 26
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 98899
archived: false
flags: ["unverified"]
risk_notes: "READMEによるとSafariとFirefoxではエフェクトが部分対応で、displacementは表示されない。README記載の機能は作者の説明であり、独立した動作検証はしていない。最終更新は2025-06-13で、直近30日・90日のコミットは0件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138423387794075890"]
fetched_at: "2026-12-31T21:00:44.912849+00:00"
---

# Liquid Glass React

## 出来ること

- Reactコンポーネントにガラス風の屈折・ぼかし表現を加える。READMEでは屈折モード、frosty level、chromatic aberration、elasticityなどを設定できると説明している。SafariとFirefoxでは部分対応で、displacementは表示されないと記載。

## 目的・背景

- ReactでAppleのLiquid Glass風エフェクトを使うためのコンポーネントとして公開されている。

## 依存関係

- READMEの導入手順はnpmパッケージ `liquid-glass-react` のインストールを示す。追加の依存関係についてREADME本文では確認できない。

## 実行条件

- Reactアプリで利用する。READMEはSafariとFirefoxでdisplacementが表示されない制限を記載している。その他のOS・ブラウザー要件はREADME本文では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install liquid-glass-react` を実行する。2. `import LiquidGlass from 'liquid-glass-react'` で読み込む。3. JSXで `<LiquidGlass>...</LiquidGlass>` を使い、必要に応じて `displacementScale`、`blurAmount`、`saturation`、`mode` などのpropsを設定する。

## 変更履歴

- 2026-12-31: 初回登録
