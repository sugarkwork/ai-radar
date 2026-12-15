---
name: "MoGe-2 ViT-L"
genre: "3d-motion"
url: "https://huggingface.co/microsoft/moge-2-vitl"
model: "microsoft/moge-2-vitl"
license: "cc-by-nc-sa-4.0"
downloads: 0
likes: 13
created: "2026-12-11"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "重みはCC BY-NC-SA 4.0で、非商用・表示・継承条件がある。学習に使われた一部データセットには非商用または研究目的に限る条件があり、利用者は各データセットの規約を確認する必要がある。実機での動作・精度は未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/HuggingPapers/status/2132151958857285875"]
fetched_at: "2026-12-15T06:57:30Z"
---

# MoGe-2 ViT-L

## 出来ること

- 単眼のオープンドメイン画像から、メートルスケールの3D point mapとdepth map、カメラ内部パラメータを推定する。公式READMEではMoGe-2 ViT-Lを326Mパラメータとして掲載。投稿者は単一画像からpoint map・depth・カメラFOVを1回のforward passで推定すると紹介している。カメラFOVの推定は公式READMEのCLI説明にも記載がある。精度に関する投稿者および著者の説明は独立実測ではない。

## 目的・背景

- Microsoft Researchの論文紹介は、MoGe-2を単一画像からシーンのメートルスケール3D point mapを復元するオープンドメイン幾何推定モデルと説明している。著者らは細部の改善や評価結果も報告しているが、この候補の採録ではそれらを独立検証済みの性能として扱わない。

## 収録ファイル

- Hugging Faceの対象リポジトリはMoGeの事前学習済み重みを置く場所。ソースコード、ドキュメント、利用手順はMicrosoft公式のmicrosoft/MoGeリポジトリに案内されている。

## 実行条件

- 公式READMEはPython 3.10以上を要求し、依存関係はpyproject.tomlに定義。READMEのuv設定はPyTorchとtorchvisionをCUDA 13.0用wheel indexに固定している。別のCUDA版を使う場合の変更方法もREADMEに記載がある。重みはCC BY-NC-SA 4.0で、コードはMIT（DINOv2モジュールを除く）。学習データの一部には別途非商用または研究目的のみの条件があり得る。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEにはMoGe-2のコマンド例として、`moge infer -i IMAGES_FOLDER_OR_IMAGE_PATH --version v2 --o OUTPUT_FOLDER --maps --glb --ply` が掲載されている。Python APIでは対応するMoGeModelを読み込み、`MoGeModel.from_pretrained("microsoft/moge-2-vitl")` で重みを取得し、RGBの入力テンソルを用意して `model.infer(input_image)` を呼び出す。READMEのコード例はMoGe-3を選んでいるため、MoGe-2で使う場合は対応するv2クラスとモデルIDを指定する。推論や実用性はこの登録では実測していない。

## 変更履歴

- 2026-12-15: 初回登録
