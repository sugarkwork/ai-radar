---
name: "Patinel Shader"
genre: "3d-motion"
url: "https://github.com/egenbearo1986/patinel-shader"
repo: "egenbearo1986/patinel-shader"
license: "GPL-3.0"
stars: 134
language: "unknown"
created: "2026-12-08"
updated: "2026-12-12"
forks: 4
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 6207
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく機能・手順であり、実機での動作や素材品質は独立確認していない。配布素材自体の利用条件（商用利用、帰属表示、再配布）と素材形式の詳細はREADME抜粋から確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132460607932866623"]
fetched_at: "2026-12-26T16:38:09.367367+00:00"
---

# Patinel Shader

## 出来ること

- READMEによると、Blender内で124種のプロシージャルPBR素材を閲覧・適用でき、選択中の複数オブジェクトへの一括適用、UVなしモデル向けのBox（トライプラナー）マッピング、エッジ摩耗・高さベースの汚れ・埃などのノードプリセットを備える。素材は画像ファイルに依存しない通常のBlenderノードツリーとして編集できると説明されている。Base Color、Roughness、Metallic、OpenGL Normal等へのベイク機能も記載。これらはREADME上の説明で、独立した動作確認はしていない。

## 目的・背景

- Blenderのノードでプロシージャル素材、摩耗や汚れの表現を組み立て、ゲームエンジン等で使うテクスチャへベイクする作業を、ライブラリと操作パネルで行うためのアドオンとしてREADMEで紹介されている。

## 依存関係

- READMEはBlender 4.2以降を対象とし、配布リリースはWindows x64向けと記載。ベイクにはCyclesが必要。

## 実行条件

- README記載の導入手順: Releasesからpatinel.zipを取得し、Blenderの Edit → Preferences → Get Extensions → メニュー → Install from Disk でZIPを選択して有効化する。3D ViewportのNパネルからPatinelを開き、オブジェクトを選択して素材を適用する。ベイク時はレンダーエンジンをCyclesに切り替える。対象はBlender 4.2以降、配布バンドルはWindows x64向け。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、アドオンをインストールして有効化し、3D Viewport → N → Patinelを開く。1つ以上のオブジェクトを選択し、Open Libraryから素材を選んでApply Materialを押す。必要に応じてWear and GrimeのAmountを調整する。テクスチャベイクはCyclesへ切り替えてBake to Texturesを実行する。

## 変更履歴

- 2026-12-26: 初回登録
