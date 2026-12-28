---
name: "Intertidal"
genre: "3d-motion"
url: "https://github.com/jeantimex/Intertidal"
repo: "jeantimex/Intertidal"
license: "MIT"
stars: 41
language: "WGSL"
created: "2026-12-26"
updated: "2026-12-28"
forks: 7
open_issues: 1
commits_30d: 50
commit_cadence: "daily"
commits_90d: 50
size_kb: 28613
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された説明と実装主張は独立に検証していない。実用性・再現性は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/fixedseed/status/2137367934133510339"]
fetched_at: "2026-12-28T18:15:40.823544+00:00"
---

# Intertidal

## 出来ること

- 波が岩の入り江に砕ける場面を、ブラウザー上でWebGPUによりリアルタイムにシミュレーション・描画する構成を解説。液体ソルバーとしてPIC/APICとSPHを扱い、白波のスプレー・泡・気泡の生成、移動、描画や、粒子からの水面再構成も説明している。

## 目的・背景

- 液体シミュレーションと白波シミュレーションを分け、白波・描画側が共有状態だけを参照する構成を説明。これにより、液体ソルバーをPIC/APICからSPHへ置き換えられるとしている。

## 依存関係

- READMEでは、ブラウザー版はTypeScriptとWebGPUと記載。ライブデモにはWebGPU対応ブラウザーが必要で、例として現行のChrome、Edge、Safariを挙げている。

## 実行条件

- ブラウザー版のライブデモはWebGPU対応ブラウザーが必要。実行手順と操作方法はweb/README.mdに案内されているが、この候補に添付されたREADME本文にはその手順の詳細は含まれていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載されたライブデモをWebGPU対応ブラウザーで開く。ローカル実行の具体的な手順はweb/README.mdを参照するよう案内されている。

## 変更履歴

- 2026-12-28: 初回登録
