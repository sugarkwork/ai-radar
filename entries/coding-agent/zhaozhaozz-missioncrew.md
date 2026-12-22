---
name: "MissionCrew"
genre: "coding-agent"
url: "https://github.com/zhaozhaozz/MissionCrew"
flags: ["unverified"]
risk_notes: "READMEによればプラットフォームに認証機能はない。LAN公開は信頼できるネットワークに限定する。自動化の成功率や追加費用が発生しないという主張は独立確認していない。"
repo: "zhaozhaozz/MissionCrew"
stars: 24
forks: 4
open_issues: 1
size_kb: 11248
language: "Python"
created: "2026-07-27"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 56
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134814229769437257"]
fetched_at: "2026-12-21T07:28:34.172762+00:00"
---

# MissionCrew

## 出来ること

- READMEによれば、ローカルの Agent CLI を検出し、同じチャネル履歴を共有して協調できる。複数の役割への並列メンション、主控役による作業分配、Git Worktree の登録と Diff の閲覧、GitHub イベントや Cron による起動を備える。准則・Skill・文書は ~/.missioncrew/ で独立して管理する設計。

## 目的・背景

- 複数の CLI 間で文脈をコピーする作業を減らし、実装・レビュー・テストの引き継ぎをまとめる。READMEでは、手動の役割指定と主控役を置いた自動編成の両方を説明している。

## 依存関係

- uv と、ログイン済みで利用可能な Agent CLI が最低1つ必要。Python 3.10 以上は uv が準備する。カスタム API モデルを pi 経由で使う場合は Node.js 18 以上が必要。GitHub イベントの輪詢には GitHub Token を設定する。

## 実行条件

- 既定の待受先は 127.0.0.1:8321。Windows、macOS、Linux 向けの uv 導入手順が記載されている。LAN公開時は --host 0.0.0.0 を指定できるが、認証機能はない。Antigravity の headless 実行では対話承認・強制読み取り専用・ネットワーク禁止をサポートしないと README は説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. uv と利用する Agent CLI を準備し、CLI にログインする。
2. `uv tool install git+https://github.com/zhaozhaozz/MissionCrew` を実行する。
3. `mc start --open` で起動する。
4. Web画面で Agent を再検出し、default プロジェクトの general チャネルから役割を @ 指定する。
5. 必要に応じてプロジェクト設定で主控役や役割間のメンションを有効化する。

## 変更履歴

- 2026-12-22: 初回登録
