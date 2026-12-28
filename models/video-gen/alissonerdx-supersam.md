---
name: "SuperSAM"
genre: "video-gen"
url: "https://huggingface.co/Alissonerdx/SuperSAM"
model: "Alissonerdx/SuperSAM"
license: "apache-2.0"
downloads: 0
likes: 9
created: "2026-12-08"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "性能値や改善効果は作者による評価・説明で、独立した実測ではありません。モデルカードの表示とREADMEの版・機能説明には差があるため、利用する重みとコードの版を確認してください。モデルカードはbridge等をApache-2.0とし、SAM 3.1重みにはMeta SAM Licenseが適用されると記載しています。個別ファイルの利用条件を確認してください。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/SlipperyGem/status/2130663550159143203"]
fetched_at: "2026-12-28T11:52:53Z"
---

# SuperSAM

## 出来ること

- 作者の説明では、Molmo-3 4Bの内部表現をSAM 3.1へ接続し、テキスト指定や参照画像で画像・動画内の対象をセグメンテーションします。参照画像のみの指定、複数参照画像、除外用参照画像、動画処理向けのキーフレーム間隔やシーンカット検出も案内されています。性能・改善の記載は作者による評価です。

## 目的・背景

- 作者は、座標やテキスト生成を介した連携ではなく、Molmo-3の内部状態をSAM 3.1へ接続し、長いテキスト指定や参照画像を使うセグメンテーションを扱う構成として説明しています。

## 収録ファイル

- モデルカードには、ComfyUI向け統合チェックポイントとしてINT8 ConvRot版（約7 GB）とBF16版（約11.5 GB）、分割コンポーネント、学習ワークフローが記載されています。内容やライセンスはファイルごとに確認してください。

## 実行条件

- モデルカードはComfyUIとSuperSAMノードの利用を案内しています。統合INT8チェックポイントは約7 GBと記載されています。動画や設定によって必要なVRAM等は変わります。公式READMEにはPython単体利用の導入例もあります。

対応言語: 作者のモデルカードと公式READMEは、テキスト指定の対応言語として英語、ポルトガル語、スペイン語、フランス語、ドイツ語、日本語、中国語を挙げています。作者の記載であり、独立した言語別評価は確認していません。（出典: https://github.com/alisson-anjos/SuperSAM）
日本語対応: 公式READMEは日本語（JA）をテキスト指定の対応言語に含めています。日本語性能の独立検証を示すものではありません。（出典: https://github.com/alisson-anjos/SuperSAM）

## 使い方

- モデルカードのQuick Startでは、SuperSAMノードをComfyUIに導入し、統合チェックポイントをComfyUI/models/checkpoints/へ配置して付属の動画ワークフローを開く手順を案内しています。

## 変更履歴

- 2026-12-28: 初回登録
