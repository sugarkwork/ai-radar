---
name: "Velorn"
genre: "mcp-server"
url: "https://github.com/VelornLabs/velorn"
repo: "VelornLabs/velorn"
license: "GPL-3.0"
stars: 573
language: "JavaScript"
created: "2026-03-08"
updated: "2026-12-08"
forks: 77
open_issues: 13
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 31
size_kb: 173980
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130157833874444739"]
fetched_at: "2027-01-02T04:00:37.488368+00:00"
---

# Velorn

## 出来ること

- 公式READMEによると、Velornはプロジェクト単位で素材管理、複数トラックの動画・音声編集、字幕、エフェクト、書き出しを行うデスクトップ動画エディター。MCP経由でエージェントが編集ワークフローに参加でき、READMEではワークフローの起動やタイムライン構築・音声ミックスの例を掲げている。

## 目的・背景

- 動画生成の前後工程を含む制作を一つのアプリで扱い、Comfy Router、共有GPU、自前のComfyUIから生成した素材を集めて編集する制作環境として説明されている。機能や利用例は公式READMEの記述であり、独立した実機検証ではない。

## 依存関係

- 編集、字幕、書き出し、プロジェクト管理、MCP編集ツールはComfyUIなしで動作するとREADMEに記載。VisualsとSoundのクラウド機能にはComfy keyとcreditsが必要。ローカルモデルやカスタムワークフローにはローカルComfyUIを使う。

## 実行条件

- READMEはWindows、macOS、Linux向けのパッケージ配布を案内し、Windows Installer／Portable、Apple Silicon／Intel向けMac、Linux AppImage／debを挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式GitHub Releasesから使用OS向けのパッケージを取得して起動する。MCPを使う場合の具体的な接続設定手順は、提供されたREADME本文では確認できない。

## 変更履歴

- 2027-01-02: 初回登録
