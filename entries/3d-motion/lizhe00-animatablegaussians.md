---
name: "Animatable Gaussians"
genre: "3d-motion"
url: "https://github.com/lizhe00/AnimatableGaussians"
repo: "lizhe00/AnimatableGaussians"
license: "unknown"
stars: 1102
language: "Python"
created: "2023-11-25"
updated: "2024-11-16"
forks: 79
open_issues: 36
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2541
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、全チェックポイントと前処理済みデータセットの公開は中止されており、他のケースでは利用者自身で実行する必要があります。ライセンスは取得済み情報で不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/cutetoxicguy/status/2134234791738298825"]
fetched_at: "2026-12-21T23:08:09.088566+00:00"
---

# Animatable Gaussians

## 出来ること

- 公式READMEでは、RGB動画からポーズ依存のGaussian mapを学習し、動きに応じた人間アバターを作成する手法として説明されています。前後2枚のcanonical Gaussian mapの各画素に3D Gaussianを対応させ、衣服に適応するテンプレートとStyleGANベースのCNNを使う構成です。高精細で動的な外観や新しいポーズへの汎化はREADMEに記載された著者側の説明で、独立した性能検証ではありません。

## 目的・背景

- READMEの説明では、従来のMLPベースNeRFではポーズに応じた衣服の細部を回帰することが難しい課題に対し、2D CNNと3D Gaussian splattingを使う表現を提案しています。ゆったりした服の形状を扱えるよう、入力動画から人物ごとのテンプレートを学習し、前後のcanonical Gaussian mapにパラメータ化します。

## 依存関係

- READMEの手順では、`requirements.txt` の依存関係をインストールし、`gaussians/diff_gaussian_rasterization_depth_alpha` と `network/styleunet` をそれぞれ `python setup.py install` で導入します。SMPL-Xモデルをダウンロードし、pklファイルを `./smpl_files/smplx` に配置するよう案内されています。

## 実行条件

- READMEには、AvatarReX、ActorsHQ、THuman4.0、または独自データセットを使う手順があります。学習例は `python main_avatar.py -c configs/avatarrex_zzr/avatar.yaml --mode=train`。アニメーションには学習済みチェックポイントまたは自前学習したモデルと、THuman4.0_POSEまたはAMASSの駆動ポーズ列が必要で、設定ファイルにテストポーズのパスを指定して `python main_avatar.py -c configs/avatarrex_zzr/avatar.yaml --mode=test` を実行します。READMEでは全チェックポイントと前処理済みデータセットの公開中止が記されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをcloneし、README記載のコマンドで `requirements.txt` と2つの拡張をインストールする。
2. SMPL-Xモデルのpklファイルを `./smpl_files/smplx` に配置する。
3. 対象データセットを準備し、READMEが案内する前処理済みファイルを使うか、`gen_data/GEN_DATA.md` の手順で前処理する。
4. `python main_avatar.py -c configs/avatarrex_zzr/avatar.yaml --mode=train` で学習する。
5. ポーズ列のパスを設定し、チェックポイントを配置して `python main_avatar.py -c configs/avatarrex_zzr/avatar.yaml --mode=test` でアニメーションを実行する。

## 変更履歴

- 2026-12-22: 初回登録
