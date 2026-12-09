---
name: "Diorama"
genre: "coding-agent"
url: "https://github.com/leduardo99/diorama"
repo: "leduardo99/diorama"
license: "MIT"
stars: 32
language: "TypeScript"
created: "2026-10-22"
updated: "2026-11-13"
forks: 5
open_issues: 15
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 56
size_kb: 18082
archived: false
flags: []
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
risk_notes: ""
sources: ["https://x.com/dextune/status/2121070042142183629"]
fetched_at: "2026-12-09T15:41:34.454881+00:00"
---

# Diorama

## 出来ること

- 公式READMEによると、TypeScriptで小道具、景色、エフェクト、リグ付きキャラクター、アイコン、HUD部品を作り、共通のカメラとライトでレンダリングして、PNGまたはJPEGのスプライトシートとatlas JSONに出力する。キャラクターのアニメーションにはイベント、ソケット、root motionを含められ、景色は状態と状態間のクリップを持てる。ローカルWebビューアーで出力の閲覧、アニメーション再生、キャラクターの着せ替え、シーンのペイントができる。これらはREADMEに記載された機能であり、独立した実機検証結果ではない。

## 目的・背景

- READMEでは、コーディングエージェントがスキルとガイドに沿ってアセットを作成し、品質基準を確認できるよう設計したと説明している。エンジンは現在、長方形グリッド上の傾斜したトップダウン3/4ビューに対応し、サイドビュー、アイソメトリック、六角形グリッドはロードマップ上と記載されている。

## 依存関係

- READMEの導入要件はNode.js 22以降。インストール後に`npx playwright install chromium`を実行する手順があり、スプライトシートのラスタライズにはheadless Chromiumを使うと説明されている。

## 実行条件

- README記載の基本手順は、`npm install`、`npx playwright install chromium`、`npm run doctor`、`npm test`。ビューアーはWindowsでは`dev.bat`、macOS/Linuxでは`sh dev.sh`、または全OS共通で`npm run view`を実行して開く。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- コーディングエージェントでリポジトリを開き、READMEの案内に従って`.agents/skills/diorama-setup/SKILL.md`を読み、環境を準備する。セットアップ後は作成したいものを依頼し、READMEの推奨順で`diorama`、必要に応じて`diorama-style`、アセット種別に対応するスキル、最後に`diorama-review`を使う。手作業で始める場合は、導入手順を実行してから`npm run view`でビューアーを起動できる。

## 変更履歴

- 2026-12-09: 初回登録
