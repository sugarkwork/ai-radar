---
name: "Pet Stones"
genre: "coding-agent"
url: "https://github.com/priyupadhyay/pet-stones"
repo: "priyupadhyay/pet-stones"
flags: ["unverified"]
risk_notes: "READMEによるとWindowsは非対応。iPhoneでの利用は未テスト。エージェントのログ形式は各ツールで文書化されておらず、更新で動作しなくなる可能性がある。"
stars: 0
forks: 0
open_issues: 0
size_kb: 388
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136087704928432369"]
fetched_at: "2026-12-24T19:05:18.832010+00:00"
---

# Pet Stones

## 出来ること

- Claude Code、Antigravity CLI、Codex、Piのセッション状態を、ブラウザー上の小さな3Dワールドに表示する。キャラクターはエージェントセッション、赤い岩はプロジェクトと当日のトークン量、箱はPRやTo-doなど、赤旗は対応が必要な状態を表す。

## 目的・背景

- 複数のコーディングエージェントを使うとき、作業中・完了・対応待ちの状態を確認するためのデスクトップ表示を提供する。READMEでは、旧スマートフォンを横向きに置いて表示する使い方も案内している。作者はAIモデルを実行せず、既存のローカルファイルを読むと説明している。

## 依存関係

- デモのビルドにはNode.js 20以降とPython 3.9以降が必要。README記載のビルド手順は `npm install && npm run build`。実エージェントの状態を表示する場合はPythonスクリプトを実行する。

## 実行条件

- macOSとLinuxに対応し、Windowsは非対応。最大7プロジェクトを表示する。LAN表示では同じネットワーク上でリンクを開く。リンクは暗号化されず、セッション名、プロジェクト名、通話予定、crate項目が見えるため、信頼できるネットワークでの利用が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `python3 petstones.py` を実行する。2. ブラウザーで表示を開く。旧スマートフォンから見る場合は `python3 petstones.py --lan` を実行し、表示されたリンクを同じWi-Fi上の端末で開く。設定を追加する場合は `config.example.json` を `config.json` にコピーする。

## 変更履歴

- 2026-12-24: 初回登録
