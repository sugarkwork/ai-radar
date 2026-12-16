---
name: "Lenis"
genre: "3d-motion"
url: "https://github.com/darkroomengineering/lenis"
repo: "darkroomengineering/lenis"
license: "MIT"
stars: 17837
language: "TypeScript"
created: "2022-02-21"
updated: "2026-12-14"
forks: 845
open_issues: 15
commits_30d: 47
commit_cadence: "daily"
commits_90d: 81
size_kb: 10881
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/N01ennn/status/2121695892738629808"]
fetched_at: "2026-12-16T05:47:00.494738+00:00"
---

# Lenis

## 出来ること

- 公式READMEでは、ブラウザー標準のスクロールを使う軽量なスムーススクロールライブラリと説明されている。縦・横・入れ子のスクロールに対応し、WebGLスクロール連携、パララックス、GSAP ScrollTriggerとの同期などを機能として挙げている。これらはREADMEの説明であり、独立した実測結果ではない。

## 目的・背景

- 作者は、シンプルに導入でき、パフォーマンスを考慮したスムーススクロール体験のために設計したと説明している。

## 依存関係

- READMEではランタイム依存関係なしと説明されている。

## 実行条件

- READMEはモダンブラウザー向けとしている。特定のブラウザーやバージョン要件はREADMEに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `npm i lenis` でインストールし、JavaScriptで `import Lenis from 'lenis'` と読み込む。基本設定では `const lenis = new Lenis({ autoRaf: true })` で初期化できる。スタイルを使う場合は `import 'lenis/dist/lenis.css'` を追加する。

## 変更履歴

- 2026-12-16: 初回登録
