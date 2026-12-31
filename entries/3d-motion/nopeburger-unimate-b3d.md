---
name: "UniMate-B3D"
genre: "3d-motion"
url: "https://github.com/nopeburger/UniMate-B3D"
repo: "nopeburger/UniMate-B3D"
license: "MIT"
stars: 20
language: "Python"
created: "2026-09-29"
updated: "2026-10-06"
forks: 4
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 31
size_kb: 49347
archived: false
flags: ["unverified"]
risk_notes: "READMEは「モデルがアクションによって得意不得意がある」と説明しているが、提供された本文が途中で切れており、その後の条件や制約は確認できない。生成品質や再現性は独立に確認していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2138258811635044524"]
fetched_at: "2026-12-30T23:55:35.437387+00:00"
---

# UniMate-B3D

## 出来ること

- Blenderで、簡易な単一ルートのデフォームボーン人間・クリーチャーリグ向けに、テキストプロンプトからモーションを生成する。単一プロンプトまたは連続するフレーム範囲ごとのプロンプトタイムラインを使い、生成結果を新しい編集可能なActionとして適用する。ポーズ参照、リグの向き指定、指ボーンのアニメーション切替、モーションのクリーンアップ設定も提供する。READMEのデモはMixamoキャラクターを使った210フレーム・3プロンプトの例だが、Mixamoキャラクター自体は配布されていない。

## 目的・背景

- READMEは、汎用UniMateを基にBlenderパネル、独立した推論バックエンド、プロンプトタイムライン、ポーズ参照、編集可能なBlender Actionを追加したフォークと説明している。実験的なアダプターで、対応リグや生成モーションには制約がある。

## 依存関係

- README記載のセットアップではPython依存関係（主にPyTorch）、UniMateチェックポイント2種と人間ポーズモデル（約2.2 GB）、初回生成時に取得するテキストエンコーダー（約1 GB）が必要。推論はBlenderとは別のPython環境で実行し、Blender付属PythonにPyTorchは不要。

## 実行条件

- Blender 4.2以降。付属セットアップスクリプトの条件はWindows、Python 3.10、CUDA 12.4対応のNVIDIA GPU。ほかのプラットフォームは独自のPyTorch導入とセットアップ調整が必要とREADMEに記載。対象リグは単一ルートの簡易デフォームアーマチュアで、アーマチュアのスケールは均一かつ正であること。ダウンロードするv2チェックポイントは仮想末端ジョイント込みで最大71ジョイント。アクティブなポーズ制約、ドライバー、NLAトラック、コントロールリグは直接サポートされない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、WindowsのPython 3.10から `powershell -ExecutionPolicy Bypass -File .\scripts\setup.ps1` を実行する。READMEではモデル類を `models/` に取得するとしている。
2. BlenderのPreferencesから `dist/unimate_motion-0.6.0.zip` をインストールしてUniMate Motionを有効化する。
3. 3D ViewのNパネルでUniMateを開き、Project folderをclone先、Model folderを `models/unimate_uniml3d_f60_v2` に設定する。
4. 対象リグを割り当て、向きなどを設定してCheck Rigを実行する。Single promptまたはPrompt timelineを選び、プロンプトとフレーム範囲を設定する。必要ならポーズ参照やGround meshを指定する。
5. Generate Motionを押し、完了後にApply Motionを押す。新しいActionが作成されるので `.blend` を保存する。

## 変更履歴

- 2026-12-31: 初回登録
