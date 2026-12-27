---
name: "photo-to-playable-metahuman"
genre: "3d-motion"
url: "https://github.com/c2h5oh0802/photo-to-playable-metahuman"
repo: "c2h5oh0802/photo-to-playable-metahuman"
license: "MIT"
stars: 21
language: "Python"
created: "2026-12-10"
updated: "2026-12-24"
forks: 5
open_issues: 0
commits_30d: 34
commit_cadence: "daily"
commits_90d: 34
size_kb: 9489
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはOptional extrasの衣装説明の途中で終わっているため、衣装変換の詳細や投稿にある33ポーズの結果は確認できていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/nagi_aiwatch/status/2131952629584629817"]
fetched_at: "2026-12-27T05:00:01.110523+00:00"
---

# photo-to-playable-metahuman

## 出来ること

- READMEによると、1枚のポートレートから作った頭部モデルをMetaHumanに合わせ、Epicのクラウド自動リグを実行する。ポートレートから目・肌・眉・髪の色を読み取り、キャラクターを構築し、Third Personテンプレートの移動アニメーションをリターゲットする。任意機能として、生成した衣装モデルをMetaHumanのパラメトリック衣装に変換し、キャラクターの体型に合わせてサイズ変更する機能もREADMEに記載されている。

## 目的・背景

- ポートレート由来の頭部モデルを、Third Personテンプレートで動かせるUnreal Engine 5.8のMetaHumanキャラクターにするためのスクリプト群。衣装については、Epicの元の素体の画像上に描いた衣装をパラメトリック衣装にする方法がREADMEに記載されている。

## 依存関係

- README記載の要件はWindows、Python 3.8以降（標準ライブラリのみ）、Blender 4.3、MetaHuman Characterプラグインと任意のCore Dataコンテンツを含むUnreal Engine 5.8、Third Personテンプレートコンテンツ。MetaHumanのクラウド自動リグとテクスチャにはEpicアカウントが必要。頭部モデル作成にはTripo Studioまたは条件を満たす別の3D生成サービスが必要。

## 実行条件

- Windows上で `python run.py config.json --check` を使ってパス、プラグイン、テンプレートコンテンツを確認し、`python run.py config.json` で全ステージを実行する。頭部モデルの作成は手動で、READMEではTripo Studioのウェブサイトを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ポートレートから頭部モデルを手動作成する。READMEにはサンプル頭部とポートレートも案内されている。
2. `config.example.json` を `config.json` にコピーし、パス、頭部OBJ、ポートレートを設定する。
3. `python run.py config.json --check` で環境を確認する。
4. `python run.py config.json` を実行し、生成結果を確認する。衣装変換の具体的な操作手順は、添付READMEの範囲では確認できない。

## 変更履歴

- 2026-12-27: 初回登録
