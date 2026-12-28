---
name: "FormFrame"
genre: "3d-motion"
url: "https://github.com/sungkue/FormFrame"
repo: "sungkue/FormFrame"
license: "AGPL-3.0"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はJSON interfaceの操作数を40としているが、公式READMEは42 commandsと記載している。 投稿は40操作としていますが、確認したREADMEは42 commandsと記載しています。投稿にある「VRAM 0 bytes」「popping と center of mass drift の検出」「executable patches」はREADMEで確認できません。READMEはCPUレンダラーのbit-identicalな出力を説明していますが、独立した実機検証は未実施です。"
stars: 224
forks: 20
open_issues: 106
size_kb: 61881
language: "Rust"
created: "2026-12-03"
updated: "2026-12-24"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130882703566553466"]
fetched_at: "2026-12-28T04:48:10.261023+00:00"
---

# FormFrame

## 出来ること

- READMEによると、FormFrameはスクリプトからGLBを作るモデリング、humanoid・quadruped・custom向けの自動リギング、モーション編集、動画モーションキャプチャ、JSONジョブによるレンダリングや編集を提供します。例では `make-model` でモデルを作成し、`shot` でレンダリングします。CLIの設定検索・説明・テンプレート取得や、複数工程をつなぐ `batch` も記載されています。

## 目的・背景

- AIエージェントがショットを記述し、FormFrameがシーン作成、シミュレーション、レンダリング、チェックを行う用途をREADMEが掲げています。全オプションをJSON schemaで説明・検索でき、結果に計測値やreceiptsを付ける設計と説明されています。

## 依存関係

- READMEは外部crateなしと説明しています。動画・音声機能にはFFmpegとffprobe 5.1以上をPATHに追加するよう記載があります。GPUフォトリアルレンダリングには別途ランタイムの準備が必要とされ、Path setup guideを参照する案内があります。

## 実行条件

- README記載の対象OSはWindows、macOS、Linuxです。Rust 2024対応環境でリポジトリのルートから `cargo install --path . --offline --locked` を実行し、CargoのbinディレクトリをPATHに追加する手順が示されています。CPUレンダラーは決定的でbit-identicalなフレームを出力するとREADMEは説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に沿って、まず `cargo install --path . --offline --locked` を実行し、`formframe tool index --json` でコマンド一覧を表示します。次に短いスクリプトを `formframe make-model eval cube.mm -o cube.glb --preview cube.png` でGLB化し、JSONジョブを `formframe shot --json shot.json` でレンダリングできます。設定確認には `formframe shot --dry-run --json shot.json` を使います。

## 変更履歴

- 2026-12-28: 初回登録
