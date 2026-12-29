---
name: "SparkACEHarness"
genre: "agent-framework"
url: "https://github.com/XHToken/spark-ace-harness"
flags: ["unverified"]
risk_notes: "取得済みREADMEは途中で切れており、インストール手順と具体的な依存ソフト・バージョンは確認できない。入力・出力の対応言語と日本語対応も不明。クラウド連携時の料金や利用条件は確認できない。"
repo: "XHToken/spark-ace-harness"
stars: 226
forks: 13
open_issues: 6
size_kb: 4811
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-28"
archived: false
license: "Apache-2.0"
commits_30d: 18
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/KOF97AI/status/2137856688409784593"]
fetched_at: "2026-12-29T14:25:48.264574+00:00"
---

# SparkACEHarness

## 出来ること

- 1.7B級のローカルモデル向けエージェント実行基盤。READMEは文書・表計算・スライドなどの業務処理、GGUFまたはOpenAI互換エンドポイント、MCPとAgent Skillsへの対応を説明している。対象外のタスクをクラウドに渡す際には、同一ベースのローカルモデルによる情報秘匿ゲートを使う構成も紹介している。

## 目的・背景

- クラウドモデルで業務フローを決定的なスクリプトを伴うSkillsにまとめて検証し、繰り返しの処理をローカルで実行する設計。作者らは独自の20タスクOfficeBench V1.1について、M4 Pro・48GB・MetalでSpark-X2.6-1.7B Q4_K_Mを完全オフライン実行した結果、成果物の納品20/20、業務利用可能18/20、初回の厳格合格14/20、処理時間中央値77.3秒と報告している。この結果は当該ベンチマークと環境での作者報告であり、一般的な業務での成功率を示すものではない。

## 依存関係

- READMEはSpark-X2.6-1.7B、ローカルGGUF、またはOpenAI互換エンドポイントを挙げている。具体的なインストール依存関係とバージョンは取得済み部分では確認できない。

## 実行条件

- READMEはmacOS MetalとWindowsのiGPU Vulkan／DSparkを対象環境として挙げ、16GBのノートPCで利用できると説明している。ベンチマークの実行環境はM4 Pro・48GBであり、16GB環境で同じ性能が得られることは確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリのREADMEにある「Quick Start」と、必要に応じてローカル推論およびSkill Packageの資料を確認する。取得済みREADMEには具体的なセットアップ手順が含まれていないため、実行コマンドはここでは示さない。

## 変更履歴

- 2026-12-29: 初回登録
