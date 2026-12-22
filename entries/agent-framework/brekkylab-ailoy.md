---
name: "Ailoy"
genre: "agent-framework"
url: "https://github.com/brekkylab/ailoy"
repo: "brekkylab/ailoy"
flags: ["unverified"]
risk_notes: "公式READMEによると0.3と0.2は別のライブラリで、APIは変更される可能性がある。GPU利用の詳細条件は添付READMEでは不明。著者はAILOY名義の無関係なトークンへの注意を呼びかけている。"
stars: 340
forks: 33
open_issues: 27
size_kb: 33469
language: "Rust"
created: "2025-05-12"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 93
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/hsianghui/status/2135263524993827077"]
fetched_at: "2026-12-22T13:30:04.487350+00:00"
---

# Ailoy

## 出来ること

- Python、Node.js、Rustから共通のAPIでエージェントを構築するSDK。公式READMEによると、モデルプロバイダーを選択でき、各エージェントにLinux microVMを割り当て、シェル・ファイル操作やコード実行を行える。GPU利用はVulkan経由。ゲスト内CUDAには非対応。

## 目的・背景

- エージェントの実行環境をSDKに組み込み、Dockerや別途のサンドボックスサービスの設定を不要にすることを目指す。これらは作者の説明であり、実用性と再現性は未検証。

## 依存関係

- モデル利用には対応CLIまたはプロバイダーのAPIキーが必要。RustビルドにはCMakeとlibclangが必要。READMEではPython・Node.jsパッケージにシステム依存関係は不要としている。

## 実行条件

- READMEはLinux、Windows、macOSを対象としている。Windowsではファームウェアの仮想化とWindows Hypervisor Platformの有効化、再起動が必要。CLI経由の利用には対象CLIのインストールとログインが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは対応モデルのCLIを準備するか、APIキーを設定して該当プロバイダーをapiバックエンドに切り替える。`pip install ailoy-py` を実行し、READMEのPython例に従ってClient.spawn()、pull_image()、create_sandbox()で環境を用意する。AgentBuilderにモデル、指示、sandboxを渡してbuild()し、agent.run()で実行する。

## 変更履歴

- 2026-12-22: 初回登録
