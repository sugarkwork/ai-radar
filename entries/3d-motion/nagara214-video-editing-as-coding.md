---
name: "Video Editing as Coding"
genre: "3d-motion"
url: "https://github.com/nagara214/video-editing-as-coding"
flags: ["unverified"]
risk_notes: "READMEはApache-2.0を表示しているが、取得済みGitHub APIのライセンス値はunknown。LICENSE本文は未取得。対応OS・Pythonのバージョン条件は添付範囲では不明。性能比較は作者の報告であり独立実測は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "nagara214/video-editing-as-coding"
stars: 9
forks: 1
open_issues: 0
size_kb: 77647
language: "Python"
created: "2026-12-23"
updated: "2026-12-25"
archived: false
license: "unknown"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Machinedelusion/status/2136185894205858061"]
fetched_at: "2026-12-25T04:50:06.399338+00:00"
---

# Video Editing as Coding

## 出来ること

- READMEによると、動画から実行可能なBlenderシーン（scene.blend）と先頭フレーム画像を取り出し、マルチモーダルなコーディングエージェントがBlender Pythonでカメラ、物理、配置、外観を編集する。先頭フレーム編集と最終動画レンダリングには交換可能なバックエンドを利用できる。Skill/MCP経由の対話操作とCLIによる非対話操作を提供する。

## 目的・背景

- シーンの計画・編集・デバッグをBlenderコードで扱い、最終的な画素の生成を動画モデルに任せる構成。作者はカメラ軌道や物理シミュレーション、複数の編集指示の確認を用途として挙げている。

## 依存関係

- READMEの必須要件はBlender 4.5以上、ffmpeg、マルチモーダルなコーディングエージェントまたはOpenAI互換Vision APIキー。任意のローカルGPU推論ではPyTorch/diffusers用のlocal extraを追加する。画像・動画APIやローカルモデルの要否は選択したバックエンドによる。

## 実行条件

- READMEでは動画APIキーとGPUがない場合、autoでexport_pack/を出力し、外部の動画生成Webアプリに手動で渡す構成を説明している。先頭フレームの変更が必要で画像バックエンドがない場合は編集用プロンプトを保存する。MAVEは任意で、明示指定時に未導入ならセットアップ案内とともにエラーになる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてディレクトリへ移動し、pip install -e ".[vision,api]" を実行する。vecode doctorで環境を確認する。CLIでは vecode edit input.mp4 "Orbit the camera 180 degrees around the subject" を使用する。対話操作では npx skills add nagara214/video-editing-as-coding でSkillを登録する方法もREADMEに記載されている。

## 変更履歴

- 2026-12-25: 初回登録
