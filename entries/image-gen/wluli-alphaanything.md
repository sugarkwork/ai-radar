---
name: "AlphaAnything"
genre: "image-gen"
url: "https://github.com/WLuLi/AlphaAnything"
repo: "WLuLi/AlphaAnything"
license: "Apache-2.0"
stars: 149
language: "Python"
created: "2026-10-21"
updated: "2026-11-30"
forks: 12
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 5
size_kb: 19211
archived: false
flags: ["unverified"]
risk_notes: "アダプターはTransformer LoRAとalpha decoder branchを含み、ベースモデルは同梱されずDiffusers経由で読み込まれます。ベースモデルには各モデルのライセンスが適用されます。4-step FLUX.2 Kleinでの推論は、READMEによると通常は動作するものの、Baseモデルより信頼性が下がる場合があります。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125341186168860944"]
fetched_at: "2026-12-28T08:04:58.063074+00:00"
---

# AlphaAnything

## 出来ること

- 既存のRGB画像生成モデルにTransformer LoRAとalpha decoder branchを追加し、テキストからRGBA画像を生成したり、入力画像から指定要素をRGBAとして抽出したりするためのコードとアダプターを提供します。READMEではFLUX.2 Klein 9B、Qwen-Image-2512、Qwen-Image-Edit-2511を対応モデルとして挙げています。

## 目的・背景

- READMEの説明では、事前学習済みRGB生成モデルをRGBA生成に拡張する研究プロジェクトです。コード、学習データ、チェックポイントの公開日として2026-11-22を記載しています。

## 依存関係

- READMEの手順はリポジトリをcloneして `pip install -r requirements.txt` を実行します。依存パッケージの個別一覧やバージョンは、提示されたREADME本文では確認できません。

## 実行条件

- READMEにある例はPythonスクリプトによる推論で、FLUX.2 Klein Base 9BおよびQwen系モデルの例では50推論ステップ、FLUX.2 Klein 4-stepの例では4ステップを指定しています。具体的なOS、必要GPU・VRAM、PythonバージョンはREADME本文に記載がありません。ベースモデルはDiffusers経由で読み込まれ、各モデルのライセンスが適用されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/WLuLi/AlphaAnything.git`、`cd AlphaAnything`、`pip install -r requirements.txt`。続けて `hf download WLuLi/AlphaAnything --local-dir alphaanything/checkpoints` でアダプターを取得し、READMEの `scripts/flux2_klein/infer_t2rgba.py` または `scripts/flux2_klein/infer_i2rgba.py` の実行例にcheckpoint、promptまたはimage、output-dirなどを指定します。

## 変更履歴

- 2026-12-28: 初回登録
