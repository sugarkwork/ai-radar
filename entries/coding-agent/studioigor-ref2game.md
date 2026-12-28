---
name: "ref2game"
genre: "coding-agent"
url: "https://github.com/studioigor/ref2game"
repo: "studioigor/ref2game"
license: "MIT"
stars: 340
language: "Python"
created: "2026-10-06"
updated: "2026-10-15"
forks: 51
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 8105
archived: false
flags: ["unverified"]
risk_notes: "READMEの対応環境はmacOS/Linux、Python 3.9+（Pillow、NumPy、SciPy）、Node.js 18+。Playwright/Chromiumは初回実行時にスキルへ導入、ffmpegは動画参照・動画出力時のみ必要とされています。実用性や再現性は独立確認していません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2125208609889944055"]
fetched_at: "2026-12-28T02:53:45.160200+00:00"
---

# ref2game

## 出来ること

- 参照画像をもとに、ブラウザーで遊べる2Dゲームのプロトタイプを作るClaude Code/Codex向けスキルです。READMEによると、絵をパーツごとに生成し、WebGL2エンジンでリグ、歩行サイクル、風、光、粒子、カメラ、HUDなどを動かします。ゲームのジャンルや画風は幅広く指定できると作者は説明しています。

## 目的・背景

- ゲームのスクリーンショット、キーアート、コンセプト画像から、遊べるブラウザープロトタイプを作ることを目的としています。READMEには、Claude Code版とCodex版があり、画像生成の選択肢が異なると記載されています。

## 依存関係

- Python 3.9+とPillow、NumPy、SciPy、Node.js 18+が必要です。PlaywrightとChromiumは初回実行時にスキルへインストールされます。ffmpegは動画を参照する場合と動画をレンダリングする場合にのみ必要です。

## 実行条件

- README記載の対応OSはmacOSまたはLinuxです。Claude CodeまたはCodexで利用します。

対応言語: READMEとスキル導入説明は英語、アラビア語、ロシア語の版を案内。ゲーム制作時の自然言語入力・出力の対応言語は明記なし。（出典: https://github.com/studioigor/ref2game）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- エージェントに `Install the skill ref2game https://github.com/studioigor/ref2game` と依頼して導入します。Claude Codeでは `/ref2game`、Codexでは `$ref2game` を実行し、参照画像を添付して作りたいゲームを説明します。

## 変更履歴

- 2026-12-28: 初回登録
