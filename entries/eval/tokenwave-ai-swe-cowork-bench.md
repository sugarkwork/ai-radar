---
name: "SWE-CoWork"
genre: "eval"
url: "https://github.com/TokenWave-AI/swe-cowork-bench"
repo: "TokenWave-AI/swe-cowork-bench"
license: "unknown"
stars: 17
language: "Python"
created: "2026-10-19"
updated: "2026-12-19"
forks: 1
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 35
size_kb: 231685
archived: false
flags: ["unverified"]
risk_notes: "ベンチマークの性能数値と、同僚の情報だけに要件がある割合はREADMEの記載。独立した再測定はしていない。ライセンスはAPIメタデータでunknown。タスク001の実行にはLinux/amd64、Docker Engine、Python 3.10以降、同僚モデル用Responses APIエンドポイントが必要。課題039・093はroot権限のコントローラー、systemd、cgroup v2、runcも必要。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/cutetoxicguy/status/2123030968374067363"]
fetched_at: "2026-12-24T02:48:16.798567+00:00"
---

# SWE-CoWork

## 出来ること

- 職場の短い引き継ぎ、ボード、文書、レビュー、成果物、チャットを手がかりに、コーディングエージェントが要件の所在や決定権者を調べて変更を実装し、評価を受けるベンチマーク。READMEは101件の課題を101リポジトリから構成し、11のプログラミング言語と12のアプリケーション分野を含むと説明する。

## 目的・背景

- 明示的なバグ票から作業する状況ではなく、要件が同僚の知識や職場記録に分散し、情報源の権威や仕様の解釈を判断する必要がある開発業務を評価する。READMEによると、課題ごとに26人のシミュレーション上の同僚と17種類の職場ツールがあり、実行時間は8時間。

## 依存関係

- README記載の実行環境はLinux/amd64、Docker Engine、Python 3.10以降、および同僚モデル用のResponses APIエンドポイント。課題039と093にはroot権限のコントローラー、systemd、cgroup v2、runcも必要。

## 実行条件

- releaseディレクトリで仮想環境を作り、requirements.txtをインストールして.env.exampleを.envへコピーする。COLLEAGUE_MODEL_BASE_URLとCOLLEAGUE_MODEL_API_KEYを設定し、sha256sum -c FILES.sha256、./cowork doctor、./cowork pull 001を実行する。COWORK_RUNSを設定して./cowork start 001で開始し、エージェントのstdio MCPクライアントから./cowork mcp RUN_IDを起動する。終了後は./cowork finish RUN_IDと./cowork status RUN_IDで採点結果を確認する。

対応言語: ベンチマーク課題のプログラミング言語はJavaScript、Python、TypeScript、PHP、Ruby、C#、Java、Go、C++、Rust、Kotlin。職場の課題ブリーフ、記録、同僚の知識、ツールインターフェースは英語。（出典: https://github.com/TokenWave-AI/swe-cowork-bench）
日本語対応: READMEに記載された課題ブリーフ、職場記録、同僚の知識、ツールインターフェースは英語。日本語での利用対応は記載がなく不明。（出典: https://github.com/TokenWave-AI/swe-cowork-bench）

## 最短手順

- READMEのQuick startに従い、GitHubリポジトリをcloneしてreleaseへ移動し、Python仮想環境を作成してrequirements.txtをインストールする。環境変数に同僚モデルのAPIエンドポイントとキーを設定し、ベンチマークの整合性確認とタスク001用イメージの取得後、cowork start、cowork mcp、cowork finish、cowork statusの順に実行する。詳細なコマンドと全キャンペーン実行手順はREADMEを参照。

## 変更履歴

- 2026-12-24: 初回登録
