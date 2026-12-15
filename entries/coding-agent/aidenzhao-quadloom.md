---
name: "QuadLoom"
genre: "coding-agent"
url: "https://github.com/AidenZhao/QuadLoom"
repo: "AidenZhao/QuadLoom"
license: "MIT"
stars: 92
language: "Python"
created: "2026-12-06"
updated: "2026-12-08"
forks: 6
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 10848
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「Blenderがあればよい」という説明だけでは実行条件が不足。公式READMEではBlender 3.6以上、Python 3.10以上、Claude CodeまたはCodexが必要とされている。実用・再現性は独立確認していない。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Rakel076/status/2132382173411881430"]
fetched_at: "2026-12-15T15:24:51.415047+00:00"
---

# QuadLoom

## 出来ること

- Claude CodeまたはCodexからBlender内の高ポリゴンメッシュを四角形メッシュへリトポロジーするエージェントスキル。READMEは、目・口・関節の周囲にエッジループを配置し、領域ごとにメッシュを構築すると説明している。入力形式は.obj、.fbx、.glb、.gltf、.ply、.stl、出力はretopo.obj。これらの機能説明は公式READMEに基づくもので、独立した実機評価ではない。

## 目的・背景

- 自動リメッシャーではなく、エージェントがエッジフローを計画し、モデリングツールを使って領域ごとに四角形メッシュを組み立てる方式。各ラウンドを別のcriticがレビューし、カバレッジや四角形比率などを確認するとREADMEは説明している。

## 依存関係

- 公式README記載の要件はBlender 3.6以上、Python 3.10以上、Claude CodeまたはCodex。画像モデルによるエッジフロースケッチや別モデルcriticには、任意のOpenAI互換ゲートウェイを設定する。

## 実行条件

- READMEには、Blenderをバックグラウンドプロセスとして起動し、エージェントが127.0.0.1経由で接続するとある。サンドボックスがローカル通信やアプリ起動を制限する場合は許可が必要となることがある。Blender内でユーザー権限のPythonを実行できるため、信頼できる環境で使うようREADMEが注意している。所要時間はREADMEによると単純形状で数ラウンド、頭部やキャラクターで通常10〜25ラウンド、数分から数時間。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeのプラグインとして導入する場合、README記載の手順は`/plugin marketplace add AidenZhao/QuadLoom`、続けて`/plugin install quadloom@quadloom`。導入後、新しいセッションで対象メッシュ、目標面数、Blenderウィンドウを表示するかを指定して依頼する。Codexまたはインストールスクリプトを使う方法として、リポジトリをcloneし、`python3 install.py --codex`（Claude Codeでは`--claude`）を実行する手順もREADMEにある。

## 変更履歴

- 2026-12-15: 初回登録
