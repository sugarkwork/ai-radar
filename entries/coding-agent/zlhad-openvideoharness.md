---
name: "OpenVideoHarness"
genre: "coding-agent"
url: "https://github.com/ZLHad/OpenVideoHarness"
repo: "ZLHad/OpenVideoHarness"
license: "MIT"
stars: 75
language: "Python"
created: "2026-09-28"
updated: "2026-12-25"
forks: 13
open_issues: 0
commits_30d: 50
commit_cadence: "daily"
commits_90d: 100
size_kb: 114388
archived: false
flags: ["unverified"]
risk_notes: "投稿にある78個のbin/vhコマンド、80種のショットレシピ、versions audit・bin/vh checkの具体的な機能、M3 Maxでのレンダリング時間は、提供されたREADME本文では確認できません。READMEは13種類の動画タイプ・43種類のスタイル・5エンジン、およびフレームの再描画やチェックについて説明していますが、投稿中の数値や個別コマンドの記述を独立に確認したものではありません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137328866121433493"]
fetched_at: "2026-12-28T02:30:56.992813+00:00"
---

# OpenVideoHarness

## 出来ること

- 公式READMEは、コーディングエージェントに動画制作コードを書かせてレンダリングするワークフローとして説明しています。HyperFrames、canvas + Three.js、p5.brush、Manim、Blenderの5エンジンを挙げ、Studioではタイムライン上の秒数やショットを指定して変更メモを送り、版を比較できるとしています。また、各フレームが時間だけに依存するため同じ時点を再描画でき、完成動画の一部を描き直して差し替えられると説明しています。これらはREADMEの説明であり、独立した実機検証結果ではありません。

## 目的・背景

- READMEでは、短い指示から動画を作ることより、制作を制御可能かつ再現可能にし、利用者自身のワークフロー内で繰り返し制作することを目的に挙げています。

## 依存関係

- READMEのQuick startにはGit、Node.js 22以上、Chrome、FFmpeg、Python 3.9以上とuvが必要とあります。Claude CodeまたはCodexのインストールとサインインも案内されています。

## 実行条件

- READMEはmacOSまたはLinux向けにシェルインストーラー、Windows向けにPowerShellインストーラーを案内しています。インストール後はClaude CodeまたはCodexから動画制作を依頼する手順です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startに従い、OSに合ったインストーラーを実行し、インストール先をClaude CodeまたはCodexで開いて制作内容を依頼します。READMEは初回用として、正方形の一辺を2倍にすると面積が4倍になる理由をグリッドと画面テキストで示す、音声なしの15秒縦型動画の例を掲載しています。

## 変更履歴

- 2026-12-28: 初回登録
