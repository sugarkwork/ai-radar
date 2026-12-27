---
name: "Radiograph Kit"
genre: "3d-motion"
url: "https://github.com/amirmushichge/radiograph-kit"
repo: "amirmushichge/radiograph-kit"
license: "GPL-3.0"
stars: 26
language: "Python"
created: "2026-12-07"
updated: "2026-12-07"
forks: 2
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 25469
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・性能・レンダー時間は作者の説明で、独立検証は未実施。生成した実在製品の形状や商標の利用条件は個別に確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2132083130697761011"]
fetched_at: "2026-12-27T00:47:13.830417+00:00"
---

# Radiograph Kit

## 出来ること

- Blender上で対象物の内部部品をコードで組み立て、動きやカメラ移動を付けた縦型のX線風動画を制作するテンプレート。映像と同期する音も生成し、MP4、WAV、音のキューシートなどを出力するとREADMEに記載。作者は生成動画を商用利用できると説明している。

## 目的・背景

- 対象物の内部構造を部品ごとに表現し、起動から動作・停止までを短い映像にすることを目的とする。カット、カメラ移動、色調、フィルム効果は固定のテンプレートとして調整済みとREADMEに記載。

## 依存関係

- README記載の必要環境はBlender 5.x（5.2でテストとの作者記載）、Python 3.10以降、ffmpeg。GPU利用を推奨し、NVIDIA、AMD、Apple Silicon、Intelの各バックエンドを列挙。CPUでも動くが遅いとの説明。

## 実行条件

- 空のフォルダで対応コーディングエージェントにリポジトリをcloneして対象物の動画制作を依頼する方法、またはPython仮想環境を作成してrequirements.txtを導入し、`doctor`、`new`、`build`、`views`、`stills`、`estimate`、`render`を順に実行する方法がREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対応エージェントに「リポジトリをcloneして対象物のX線風動画を作る」と依頼する。手動の場合はREADME記載のコマンドで仮想環境と依存関係を用意し、`python kit.py doctor`で環境確認、`new`で対象を作成、`build`でモデル生成、`views`と`stills`で確認、`estimate`後に`render --quality final --social`を実行する。

## 変更履歴

- 2026-12-27: 初回登録
