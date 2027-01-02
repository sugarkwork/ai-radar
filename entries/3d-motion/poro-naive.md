---
name: "nAIVE"
genre: "3d-motion"
url: "https://github.com/poro/nAIVE"
repo: "poro/nAIVE"
license: "unknown"
stars: 21
language: "Rust"
created: "2026-02-13"
updated: "2026-12-23"
forks: 2
open_issues: 11
commits_30d: 22
commit_cadence: "daily"
commits_90d: 100
size_kb: 17448
archived: false
flags: ["unverified"]
risk_notes: "READMEでは「50,000 goblins」「over 1,000 fps on an M4 Max」と記載されているが、一般的な性能保証ではないと同READMEが注記している。ゲーム構築ベンチマークもエージェント自身が書いたテストによる単一実行。コア等はMIT、別のstub状態のserver crateはBSL 1.1で商用管理ホスティングに制限がある。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139059085156741239"]
fetched_at: "2027-01-02T08:22:59.421834+00:00"
---

# nAIVE

## 出来ること

- YAMLでシーンとレンダーパイプラインを定義し、Lua 5.4でゲームロジックを記述する実験的ゲームエンジン。READMEにはdeferred PBR、Gaussian splattingの深度合成、カスケードシャドウ、物理、MCPによるシーン操作、シーン・シェーダー・素材・スクリプトのホットリロードが記載されている。CPU上でシミュレーションとLuaテストを実行するnaive-simについては、README本文の提示範囲では確認できない。

## 目的・背景

- AIエージェントが人間可読なYAML、Lua、シェーダーファイルを生成・確認・変更してゲーム世界を作ることを目的とする。READMEは、従来のビジュアルエディター中心の制作と比較し、エージェントを編集主体にする設計を説明している。

## 依存関係

- ソースビルドではRust 1.88以上、Git LFS、GPUドライバーとwgpuバックエンドが必要。Slangシェーダーの実行時コンパイルにはSlang SDKが必要。WindowsではVisual Studio Build ToolsのMSVC C++ toolchainも必要とREADMEに記載されている。

## 実行条件

- README記載の対象OSはmacOS 12以上、Linux、Windows 10/11。macOSはMetal、LinuxはVulkan、WindowsはDirectX 12またはVulkanを使用する。LinuxはCIとソフトウェアVulkanのrelease smoke testで確認、WindowsはCIでビルドとユニットテストを実施とされる。WindowsにはUnix socketを使うrelease smoke testなど既知の制限がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、`naive init my-game`でプロジェクト作成、`cd my-game`後に`naive run`で既定シーンを実行し、`naive test`でテストを実行する。Windowsでは`naive.exe`を使用する。

## 変更履歴

- 2027-01-02: 初回登録
