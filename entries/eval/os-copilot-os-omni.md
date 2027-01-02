---
name: "OS-Omni"
genre: "eval"
url: "https://github.com/OS-Copilot/OS-Omni"
repo: "OS-Copilot/OS-Omni"
license: "Apache-2.0"
stars: 136
language: "Python"
created: "2026-05-07"
updated: "2026-11-28"
forks: 1
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 141564
archived: false
flags: ["unverified"]
risk_notes: "READMEは依存パッケージをpyproject.tomlと各プラットフォームのセットアップ資料に委ねており、添付内容だけでは具体的な依存関係や各OSの実行条件を確認できない。タスク実行にはVMスナップショット、インストール済みアプリ、モデル認証情報などが別途必要とREADMEに記載されている。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2126390604376772929"]
fetched_at: "2027-01-01T23:24:24.453073+00:00"
---

# OS-Omni

## 出来ること

- READMEによると、OS-Omniは長いGUIワークフローを実行するコンピュータ操作エージェント向けのクロスプラットフォーム評価ベンチマークおよびランタイム基盤。v1にはAndroid、iOS、Linux、macOS、Windows、Webの各48タスクと、デスクトップとAndroidをまたぐ12タスクが含まれる。

## 目的・背景

- READMEは、単一OSや個別クリックの評価を超え、複数の操作を通じて情報を保ち、デスクトップ・モバイル・Webをまたぐワークフローを評価する目的を示している。リリースごとにタスクが更新されるため、評価結果にはOS-Omniのリリース版を併記し、同じタスク構成の版同士で比較するよう案内している。

## 依存関係

- READMEは依存パッケージをpyproject.tomlで指定するとしている。タスク実行には、VMスナップショット、インストール済みアプリ、モデル認証情報などのランタイム前提が別途必要。個別の依存パッケージ一覧は添付READMEの範囲では確認できない。

## 実行条件

- READMEには、対象プラットフォームごとのランタイム設定とセットアップ資料に従うこと、LinuxおよびWebではLinux QEMUランタイムを設定してから指定の実行コマンドを使うことが記載されている。Android、iOS、macOS、Windows、クロスデバイス用にも個別のCLIまたは実行設定例がある。必要なVMイメージはHugging Faceで案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリガイドを参照し、pyproject.toml記載の依存関係を導入して対象OSのセットアップを行う。Linuxの例は `python scripts/run_linux_qemu_batch.py --execution executions/v1/linux.yaml`、Webの例は `python scripts/run_linux_qemu_batch.py --execution executions/v1/web.yaml`。Android、iOS、macOS、WindowsはREADME記載の各CLIと `executions/v1/` の設定を使う。

## 変更履歴

- 2027-01-02: 初回登録
