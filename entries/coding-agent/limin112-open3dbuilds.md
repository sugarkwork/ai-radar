---
name: "Open3DBuilds"
genre: "coding-agent"
url: "https://github.com/limin112/Open3DBuilds"
flags: ["unverified"]
risk_notes: "READMEによると、macOSでは利用実績があり、LinuxとWindowsはChromiumで自動テストが通過したものの、利用報告はまだない。強度や適切な嵌合を保証する機能ではなく、造形後の確認が必要。"
repo: "limin112/Open3DBuilds"
stars: 45
forks: 7
open_issues: 0
size_kb: 16757
language: "Python"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/CY160909/status/2136661780005109763"]
fetched_at: "2026-12-26T15:58:03.618775+00:00"
---

# Open3DBuilds

## 出来ること

- Claude CodeやCodexなどのコーディングエージェントに、寸法を指定した3Dプリント用部品の設計を依頼できる。READMEでは、CAD操作を順に表示するブラウザーキャンバス、モデル上の位置を指定した変更指示、パラメーター変更、部品の干渉・隙間・壁厚・プリンター制限の確認、3MF・STL・STEPなどの出力を説明している。READMEは、チェックが強度や嵌合の感触を証明するものではないとも説明している。

## 目的・背景

- エージェントが書くCadQueryコードを使って寸法付き部品を設計し、その操作履歴をブラウザーキャンバスで確認・修正できるようにする。READMEでは、通常のフォルダーにコードやバージョンを保持し、アカウントなしでローカル実行する構成として説明されている。

## 依存関係

- README記載の前提はPython 3.9以降、uvまたはPython 3.12、現行ブラウザー。初回設計時にCADエンジンをバックグラウンドで導入し、数分と1.4 GBを要すると記載されている。

## 実行条件

- READMEでは、macOSで利用されていると説明。LinuxとWindowsではChromiumの自動テストが通過した一方、利用報告はまだない。造形向けの寸法付き部品を対象とし、フィギュアや有機的形状向けではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Codexなどスキルを読み込むエージェントでは、公式リポジトリをcloneし、`skills/open3dbuilds`を`~/.agents/skills/`へコピーする。エージェントに作りたい部品と寸法を伝え、必要に応じてキャンバス上で位置指定のメモやパラメーター変更を行う。設計完了後にPublishでチェックと書き出しを実行し、3MFファイルはスライサーで開く。

## 変更履歴

- 2026-12-26: 初回登録
