---
name: "VRM4U"
genre: "3d-motion"
url: "https://github.com/ruyo/VRM4U"
license: "unknown"
flags: ["unverified"]
risk_notes: "投稿にあるChiffonのUE5.9対応は、このリポジトリのREADMEでは確認していない。 GitHub APIでライセンスを確認できていません。"
repo: "ruyo/VRM4U"
stars: 2028
forks: 245
open_issues: 376
size_kb: 113176
language: "C++"
created: "2018-10-06"
updated: "2026-12-11"
archived: false
commits_30d: 9
commits_90d: 20
commit_cadence: "weekly"
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/ruyo_h/status/2131114833907229080"]
fetched_at: "2026-12-11T10:24:45.658057+00:00"
---

# VRM4U

## 出来ること

- READMEによると、Unreal EngineにVRMファイルをインポートできる。骨、MorphTarget・BlendShapeGroup、揺れ骨・コリジョンを生成し、Humanoid用Rigも生成する。MToonを再現するマテリアルを備える。

## 目的・背景

- Unreal Engine上でVRMファイルを利用するためのインポータープラグイン。READMEでは開発・サポートを作者が個人で対応しており、返答が遅くなる場合があるとしている。

## 依存関係

- READMEには、Mac向けではカスタム版assimpのソース取得とビルドが必要とある。Windows向けにはビルド済みassimpライブラリが含まれる。モバイル向けは一般的な利用では特別な作業は不要で、ランタイムロードを使う場合はカスタム版assimpのソース取得とビルドが必要。

## 実行条件

- README記載の対応環境はUE5.8〜5.2、UE4.27、Windows、Mac（プロジェクトのビルドが必要）、Android・iOS。リリース履歴には2026年12月11日のUE5.9対応が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順：Releasesから利用するバージョンのプラグインを取得し、プロジェクトの .uproject と同じ場所に Plugins/VRM4U/VRM4U.uplugin となるよう展開する。その後、VRMファイルをドラッグ＆ドロップしてインポートする。

## 変更履歴

- 2026-12-11: 初回登録
