---
name: "Ajian Motion"
genre: "3d-motion"
url: "https://github.com/Ajian-Motion/ajian-motion"
repo: "Ajian-Motion/ajian-motion"
license: "MIT"
stars: 364
language: "HTML"
created: "2026-12-24"
updated: "2026-12-26"
forks: 53
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 9
size_kb: 9674
archived: false
flags: ["unverified"]
risk_notes: "READMEの記載に基づく紹介で、生成結果の実機検証は未実施。キャラクターAjian AC02はエンジン等のMITライセンスとは別の非商用条件で、商用利用・再配布は禁止。BVHのVRM転送は実験的で、オブジェクト接触には編集が必要な場合がある。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2137458544446464180"]
fetched_at: "2026-12-28T10:47:16.564974+00:00"
---

# Ajian Motion

## 出来ること

- 歩行・走行・スプリントを生成し、視線移動、重心移動、手振りなどの時刻指定イベントからジェスチャーを構成できる。7、13、21個のキーポーズから足を接地したモーションを再構成する機能も説明されている。51関節を出力し、JSONは小道具の軌跡を保持できる一方、BVHは身体の動きのみを含む。対応するヒューマノイドリグへのリターゲットに対応するとREADMEは説明。VRMへの転送は実験的。動画キャプチャ、リップシンク、顔の演技には別ツールが必要で、物体との接触は編集を要する場合がある。

## 目的・背景

- 手順的な人型アニメーション生成エンジン。歩幅の指定、時刻指定の動作イベント、少数ポーズからの再構成によりモーションを作り、AjianのビューアでプレビューしてJSONまたはBVHへ出力する。

## 依存関係

- コマンドライン利用はPython 3.10または3.11、NumPy、SciPy。ポーズ再構成ではNode.jsも必要で、READMEはNode 24でテストしたと記載。

## 実行条件

- プレビューはデスクトップ版ChromeまたはEdgeとWebGL 2が必要。Full Kitを展開しStart.htmlを開けば、視聴にインストールは不要。コマンドラインではmotion.pyのあるディレクトリから実行する。

対応言語: ビューアUIは英語で初回起動し、簡体字中国語または日本語に切り替え可能。（出典: https://github.com/Ajian-Motion/ajian-motion）
日本語対応: ビューアUIは日本語に切り替え可能。モーション入力や生成機能が日本語の自然言語指示に対応するかはREADMEから確認できない。（出典: https://github.com/Ajian-Motion/ajian-motion）

## 最短手順

- READMEのセットアップ手順に従い、motion.pyのあるディレクトリで `python motion.py --example run --seconds 4 --speed 3.42 --out local/run.json` を実行する。ビューアで「Open motion」を選び、生成したJSONを開く。例示コマンドでは `python motion.py --example 06-wave --out local/wave.bvh` によりBVHも出力できる。

## 変更履歴

- 2026-12-28: 初回登録
