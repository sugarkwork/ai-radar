---
name: "Ling-Harness"
genre: "coding-agent"
url: "https://github.com/inclusionAI/Ling-Harness"
repo: "inclusionAI/Ling-Harness"
license: "MIT"
stars: 83
language: "TypeScript"
created: "2026-12-23"
updated: "2026-12-24"
forks: 12
open_issues: 2
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 4581
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136858659955380391"]
fetched_at: "2026-12-27T05:04:51.775075+00:00"
---

# Ling-Harness

## 出来ること

- ターミナル上で対話しながら、モデルにファイルの読み書き・編集・コマンド実行を行わせるコーディングエージェント。長時間の作業向けに、出力の異常検知と復旧、作業手順のガイド、コンテキスト圧縮、コマンド実行時のタイムアウトや作業ディレクトリの扱いなどを組み込むとREADMEは説明しています。これらの機能の実用性や効果は独立には確認していません。

## 目的・背景

- 複数のツール呼び出しやコンテキスト圧縮をまたぐ数時間規模の作業で必要な規律を、モデルへの指示だけに頼らずハーネス側の決定的なロジックに置くことを設計方針としています。

## 依存関係

- 配布アーカイブにはランタイムが同梱され、Node.jsは不要です。モデル利用には対応するサブスクリプションでのログイン、またはAPIキーを使うプロバイダーの認証が必要です。ソースからビルドする場合はNode.js 22.19以降が必要とREADMEにあります。

## 実行条件

- macOS・Linux・Windowsのx64およびarm64向けアーカイブが案内されています。展開したバイナリのディレクトリをPATHに追加し、作業対象プロジェクト内で lingcode を起動します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順に従い、利用環境向けのアーカイブを最新リリースから取得して展開し、lingcode のディレクトリをPATHに追加します。その後、作業対象のプロジェクトへ移動して lingcode を実行し、依頼内容を入力します。モデル利用前に /login で認証するか、プロバイダーの標準環境変数を設定します。

## 変更履歴

- 2026-12-27: 初回登録
