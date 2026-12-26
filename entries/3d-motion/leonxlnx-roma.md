---
name: "ROMA — Blenderによるコロッセオ再構成シーンと制作コード"
genre: "3d-motion"
url: "https://github.com/Leonxlnx/roma"
repo: "Leonxlnx/roma"
license: "unknown"
stars: 10
language: "Python"
created: "2026-12-13"
updated: "2026-12-13"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 2250
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載されたシーン内容、コード上の数値、再構築手順の実用性は独立検証していない。リポジトリのライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133094780410208709"]
fetched_at: "2026-12-26T04:26:58.534032+00:00"
---

# ROMA — Blenderによるコロッセオ再構成シーンと制作コード

## 出来ること

- READMEによると、コロッセオの行列を描く40秒の映像、Blenderシーン2種、制作コードを公開。シーンには13枚のテクスチャマップがパックされ、ラップトップ版はビューポートを簡略化しつつレンダー用の全ジオメトリを保持すると説明されている。タイムラインマーカーから9つのショットに移動できる。

## 目的・背景

- READMEは作品を歴史的資料や写真を参考にした芸術的再構成と説明。ジオメトリ、テクスチャ、空は本プロジェクト用に制作し、ダウンロードしたモデルやAI生成画像は使っていないとしている。これらはREADMEの記述であり、独立確認はしていない。

## 依存関係

- READMEにはPython、Blender、OpenAI Codexを使って制作したとある。実行時の依存パッケージ一覧やバージョンは、提供されたREADMEには記載がない。

## 実行条件

- READMEはBlender 5.2.3 LTSでいずれかの.blendファイルを開くよう案内している。Cyclesで1920×1080・40 fpsとしてレンダーしたとの記載があるが、再構築時の実行環境や追加要件はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Blender 5.2.3 LTSで配布シーンを開く。タイムラインマーカーからショットを選ぶか、フレーム449でアリーナの最初の眺め、833で砂地を横切るドラマーを確認する。コードから再構築する場合はscene builderまたはrebuild instructions（src/Build.md）を参照する。手順の再現性は独立確認していない。

## 変更履歴

- 2026-12-26: 初回登録
