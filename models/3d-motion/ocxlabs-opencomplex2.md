---
name: "OpenComplex2 (OC2) v2.5"
genre: "3d-motion"
url: "https://huggingface.co/ocxlabs/OpenComplex2"
model: "ocxlabs/OpenComplex2"
license: "apache-2.0"
downloads: 449
likes: 8
created: "2025-02-13"
updated: "2026-12-24"
flags: []
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/wquguru/status/2133002733066326390"]
fetched_at: "2026-12-26T07:27:10.031228+00:00"
---

# OpenComplex2 (OC2) v2.5

## 出来ること

- 公式説明では、ポリマー配列とリガンドSMILESを入力として、タンパク質・RNA・DNA・小分子および複合体の全原子3D構造をmmCIF形式で生成します。単一予測に加えて、独立した構造サンプルの集合を生成できます。公式READMEは、サンプル集合の比較が条件間の構造変化の解析に利用できると説明しています。

## 目的・背景

- 静的な構造予測と生体分子のコンフォメーション集合のモデリングをつなぐ生成モデルとして公開されています。集合中のサンプルは時間軌跡ではなく、順序から遷移速度は推定できません。公式資料によると、出力mmCIFのB-factorは1.00固定で信頼度情報を表しません。

## 収録ファイル

- Hugging Faceにv2.5の重み`oc2_params.pt`（約1.18 GB）が掲載されています。モデルカードでは重みと推論コードのライセンスをApache-2.0としています。重み取得にはHugging Faceへのログインとアクセス条件への同意が必要です。

## 実行条件

- 公式READMEではPython 3.10以上、PyTorch 2.6以上（2.10推奨）を案内しています。CUDAが既定で、単一プロセスCPU実行は`--device cpu --no-compile`（Python APIでは`device="cpu", compile=False`）を指定します。リガンドSMILESを使う場合はRDKitが必要です。公式資料は推論がオフラインで実行されると説明しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEの手順概要：Python仮想環境を作成し、対応するPyTorchを導入してOpenComplex2 v2.5.0をインストール。Hugging Faceでモデルアクセス条件に同意し、同じアカウントのread tokenで`oc2_params.pt`を取得して`OC2_CHECKPOINT`に設定します。CLI例は`oc2 --ckpt oc2_params.pt --protein ACDEFGHIK:examples/protein.a3m`で、出力はmmCIFです。Python APIでは`oc2.load_model(...)`、`oc2.Protein(...)`、`model.predict(...)`を使います。具体的なコマンドとPython例は公式READMEを参照してください。

## 変更履歴

- 2026-12-26: 初回登録
