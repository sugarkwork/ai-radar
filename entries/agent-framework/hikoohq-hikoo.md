---
name: "Hikoo"
genre: "agent-framework"
url: "https://github.com/hikoohq/hikoo"
repo: "hikoohq/hikoo"
license: "unknown"
stars: 1
language: "HTML"
created: "2026-12-15"
updated: "2026-12-24"
forks: 0
open_issues: 38
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 3660
archived: false
flags: ["unverified"]
risk_notes: "投稿にある6人チームの役割分担、三路盲审・Double Cutの手順、実装状況は添付READMEでは確認できていません。READMEではアダプターとメッセージチャネルはMarket of AIが管理するエコシステムとして説明されており、Hikoo本体に内蔵されているとは確認できません。ライセンスはコンポーネントごとに異なります。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136009710948221312"]
fetched_at: "2026-12-24T19:29:25.216714+00:00"
---

# Hikoo

## 出来ること

- 公式READMEによると、プロジェクト協業やAI identityの管理を行うローカル優先のデスクトップワークスペースで、本機ゲートウェイ経由でモデルに接続します。首席秘書と複数Agentのプロジェクトグループ、複数identity、エンジン間のタスク引き継ぎ、本機モデルゲートウェイ、利用量集計、交換可能なアプリプラグインを説明しています。

## 目的・背景

- READMEは、identity・workspace・Skill・MCPなどを `~/.hikoo` に保存し、オープンな形式で読み取り・バックアップ・移行できるローカル優先設計を掲げています。

## 依存関係

- ソースからビルドする場合、Git、Node.js 22.12以降、pnpm 10.31.0が必要とREADMEに記載されています。

## 実行条件

- README記載の配布対象はmacOS（Apple Silicon arm64、Intel x64）、Windows（x64）、Linux（x64、Debian系向けdebまたはtar.gz）です。ソースビルドでは8つの関連リポジトリを同じディレクトリにcloneする手順が示されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのソースビルド手順では、関連する8リポジトリを同じディレクトリにcloneし、`vortex-of-ai` で `pnpm install --frozen-lockfile && pnpm run build && pnpm desktop:dev` を実行します。`pnpm desktop:dev` は主ウィンドウを起動し、既定でディレクトリページを表示します。

## 変更履歴

- 2026-12-24: 初回登録
