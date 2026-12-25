---
name: "UniBody"
genre: "3d-motion"
url: "https://huggingface.co/DaraV/UniBody"
model: "DaraV/UniBody"
license: "other"
downloads: 0
likes: 5
created: "2026-12-08"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "UniBodyの重みはSAM 3D Bodyの重みとDINOv3エンコーダに依存し、それぞれのライセンス条件が適用される。SAM 3D BodyのチェックポイントはHugging Face上でアクセス申請が必要とREADMEに記載。実機での動作は未確認。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2133230680721309942"]
fetched_at: "2026-12-25T20:13:48Z"
---

# UniBody

## 出来ること

- 単一の写真から人物ごとの全身3Dメッシュを推定し、手を含むメッシュ、3D・2Dキーポイント、検出情報、画像への重ね合わせを出力する。複数人物をまとめて処理できる。作者らのページではA100上の評価結果として、1人画像でUniBody 57〜58 ms、16人ではteacherのFast SAM 3D Body比3.1倍高速と報告されている。人物検出時間はモデル推論時間に含まれない。

## 目的・背景

- SAM 3D Body系の処理で人物の身体と手を別々に推定・統合する構成を、身体クロップと2つの小さい手クロップを一つのデコーダに入力する構成にまとめ、推論時のトークン数と計算量を減らす研究モデル。作者らの記載では、984 vision tokens/人でteacherの3,072 tokens/人を下回り、5ベンチマークの20指標でteacherに対する事前設定の許容幅内または改善と報告。ただし元のSAM 3D Bodyは一部の3D手指評価でUniBodyより精度が高いとページに明記されている。これらは論文・プロジェクトページ上の作者らの評価で、独立再現結果ではない。

## 収録ファイル

- 対象のHugging Face配布ページにはUniBodyの重みが置かれている。作者のREADMEによるとチェックポイントはunibody.pt（1.9 GB）で、SAM 3D Bodyが提供する身体モデルと変更されていないモジュールに重ねて読み込むため、UniBody重みだけでは完結しない。READMEではMetaのSAM 3D BodyチェックポイントとYOLO11 pose重みも別途必要としている。Hugging Faceモデルページ自体は今回ブラウザで取得できず、ファイル一覧・個別ファイルの状態は未確認。

## 実行条件

- 作者のREADME記載ではPython 3.12、CUDA GPU（CPU実行も可能だが遅い）、PyTorch 2.7〜2.15でテスト。PyTorch、torchvision、requirements.txt内の依存が必要。SAM 3D Bodyの重みはアクセス申請が必要。コードリポジトリはMIT Licenseと表示される一方、プロジェクトページはモデル重みにSAM LicenseおよびDINOv3 Licenseが適用されると説明している。重みの利用条件は各ライセンスを確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者のREADMEの例では、リポジトリを取得して仮想環境を作り、CUDAに合うPyTorch・torchvisionとrequirements.txtを導入する。続いてHugging Face CLIでDaraV/UniBodyのunibody.pt、アクセス可能なfacebook/sam-3d-body-dinov3のチェックポイントを取得し、YOLO11 pose重みを用意して `python demo.py --image photo.jpg` を実行する。出力例は全員分のメッシュ等を含むNPZと、メッシュを重ねたJPEG。これはREADME記載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-25: 初回登録
