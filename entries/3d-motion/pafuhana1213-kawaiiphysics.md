---
name: "Kawaii Physics"
genre: "3d-motion"
url: "https://github.com/pafuhana1213/KawaiiPhysics"
repo: "pafuhana1213/KawaiiPhysics"
flags: ["unverified"]
risk_notes: "Blueprintのみを使うプロジェクトではパッケージ化時にエラーが起きる場合があるとREADMEに記載。C++プロジェクトへの変換またはREADME掲載記事を参照するよう案内されている。"
stars: 3517
forks: 419
open_issues: 11
size_kb: 205074
language: "C++"
created: "2019-07-01"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 97
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/nagi_aiwatch/status/2134278912331125157"]
fetched_at: "2026-12-21T19:59:40.907478+00:00"
---

# Kawaii Physics

## 出来ること

- Unreal EngineのAnimGraphにKawaiiPhysicsノードを追加し、髪やスカートなど揺れるものを簡易物理でアニメーションさせるプラグイン。球・カプセル・平面の衝突、風や重力、カスタム力、ボーン制約、BlueprintまたはC++からのパラメータ操作などに対応するとREADMEが説明している。

## 目的・背景

- キャラクターのアニメーションや移動に合わせて揺れもののボーンを動かすことを目的とする。READMEは、PhysXを使わない軽量なアルゴリズムと説明している。

## 依存関係

- READMEには外部依存関係の一覧は記載されていない。

## 実行条件

- README記載の対応版はUnreal Engine 5.3〜5.9。UE4.27向けはv1.11.1として案内されている。C++ビルド環境がない場合はGitHub Releases、FABまたはBoothから入手する手順がある。Blueprintのみのプロジェクトではパッケージ化時にエラーが起きる場合があるとの注意がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesなどからプラグインを入手する。2. プロジェクトルートにPluginsフォルダを作り、ダウンロードしたKawaiiPhysicsフォルダを配置する。3. Animation BlueprintのAnimGraphにKawaiiPhysicsノードを追加して使う。パラメータ設定はREADMEが案内する公式ドキュメントを参照する。

## 変更履歴

- 2026-12-22: 初回登録
