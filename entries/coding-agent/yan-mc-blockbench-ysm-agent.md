---
name: "DSH × Blockbench Agent"
genre: "coding-agent"
url: "https://github.com/yan-mc/blockbench-ysm-agent"
repo: "yan-mc/blockbench-ysm-agent"
license: "unknown"
stars: 25
language: "Python"
created: "2026-10-18"
updated: "2026-12-14"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 93
size_kb: 36018
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンスバッジはMITですが、GitHub APIのライセンス情報はunknownです。LICENSE本文を確認できていないため、ライセンス条件は未確定です。README記載の機能・テスト結果・ケーススタディは作者の説明であり、独立した実機検証ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131917027929641129"]
fetched_at: "2026-12-27T06:44:32.330554+00:00"
---

# DSH × Blockbench Agent

## 出来ること

- READMEによると、DSH内のエージェントからBlockbenchを操作し、YSM向けの骨格・キューブ・ピボット・UV、ピクセルテクスチャとレイヤー、アニメーションのキーフレームやコントローラーを編集できます。PNGのオフスクリーン描画、複数視点・回転表示・アニメーションの時間軸サンプルを返し、保存、YSM検証、エクスポートも行うと説明されています。

## 目的・背景

- READMEでは、GUI中心のBlockbench、YSM形式、2D参考画像から3Dボクセルモデルを作る作業を接続し、エージェントが編集結果を描画で確認できる作業環境として説明しています。

## 依存関係

- READMEのセットアップ手順では、Blockbench v5.2.2とYSM-Utils-Plugins v2.6.0をvendorとして取得し、Node.js、pnpm、Pythonを使います。参考画像のT3処理には有料APIキーが必要とREADMEに記載されています。

## 実行条件

- README記載の前提はWindows 10/11 x64、Node.js 20以上、pnpm、Python 3.10以上です。Java 17とMinecraft 1.20.1はゲーム内検証用の任意条件として挙げられています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、公式リポジトリをcloneし、Blockbench v5.2.2とYSM-Utils-Plugins v2.6.0をvendorへ取得します。`node packages/bb-agent-runtime/scripts/assemble.mjs`で隠し実行環境を組み立て、DSHで`plugin_manager install_bundle target=<リポジトリのパス>/packages/dsh-blockbench-agent`を実行します。導入後は`/bb-status`で接続状態を確認し、`/bb-start`で起動できます。

## 変更履歴

- 2026-12-27: 初回登録
