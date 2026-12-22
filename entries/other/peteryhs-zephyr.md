---
name: "Zephyr for Hermes Desktop"
genre: "other"
url: "https://github.com/Peteryhs/zephyr"
flags: ["unverified"]
risk_notes: "READMEではHermes Desktopの厳密な対応バージョンとOS要件は確認できない。WebGL非対応時は描画効果が制限される。"
repo: "Peteryhs/zephyr"
stars: 66
forks: 4
open_issues: 2
size_kb: 16096
language: "JavaScript"
created: "2026-10-13"
updated: "2026-12-15"
archived: false
license: "MIT"
commits_30d: 11
commits_90d: 100
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2122540257069432836"]
fetched_at: "2026-12-22T13:56:56.242091+00:00"
---

# Zephyr for Hermes Desktop

## 出来ること

- Hermes Desktopに時刻・天候に応じた背景、Aurora・Gruvbox・Customテーマ、シーンの自動切替、再利用可能なプロンプトテンプレートを追加する。カードの固定や入力欄への挿入にも対応する。

## 目的・背景

- 作者は背景に合わせたパネルの色と透明度の調整、返信の読みやすさの維持を目的としている。返信のコントラスト目標は4.5:1。

## 依存関係

- Hermes Desktopのプラグイン環境を使用する。天候表示はOpen-Meteoを利用する。WebGLが使えない場合は代替のグラデーション描画に切り替わる。

## 実行条件

- READMEではv1.5がPortalのSimple・Advancedに対応し、Classicには別のスタイルを提供すると説明している。厳密なホストバージョンとOS要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Releasesからzephyr-v1.5.0.zipを取得する。更新時は旧フォルダーをプラグインディレクトリ外に保存する。2. zephyrフォルダーを<HERMES_HOME>/desktop-plugins/に展開する。3. Hermesを再読み込みし、Settings → Plugins → Zephyrでテーマを選択する。

## 変更履歴

- 2026-12-22: 初回登録
