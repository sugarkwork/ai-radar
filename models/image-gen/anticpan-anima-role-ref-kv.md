---
name: "Anima Role Ref KV"
genre: "image-gen"
url: "https://huggingface.co/AnticPan/Anima-Role-Ref-KV"
model: "AnticPan/Anima-Role-Ref-KV"
license: "other"
downloads: 0
likes: 65
created: "2026-10-26"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "モデルカード記載の機能・評価・手順は配布者の説明であり、独立した実機検証はしていない。モデルライセンスはCircleStone Non-Commercial Licenseに従うとされているため、利用条件の詳細は同梱ライセンスを確認すること。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/sep_is_heim/status/2135311087835000907"]
fetched_at: "2026-12-22T20:30:22Z"
---

# Anima Role Ref KV

## 出来ること

- モデルカードでは、キャラクター参照画像とテキストプロンプトを使ってポーズ、衣装、表情、場面を生成でき、v3.1ではポーズ画像も任意で指定可能と説明されている。v3.1はポーズ画像のみでも利用可能とされる。これは配布者の説明で、独立した性能検証ではない。

## 目的・背景

- Anima Base v1.0向けのキャラクター参照アダプター。モデルカードは、キャラクターごとの追加学習やトリガーワードを必要としないと説明している。v3.1では背景や白い縁取り等を改善した一方、衣装変更の反映や珍しい画材へのスタイル追従などに回帰があるとも記載。評価値は開発時の自動判定結果で、単一の学習シード等の条件がある。

## 収録ファイル

- モデルカードの一覧では、BF16のv1.0、v2.0、v3.0、v3.1についてComfyUI用とDiffusers用の重みを案内。全版で参照ランタイムが必要で、通常の単体LoRAとしては動作しないと記載。

## 実行条件

- Diffusers手順はPython 3.12およびAnima Base v1.0 Diffusersを指定。例では依存関係をrequirements-diffusers.txtから導入し、infer.pyにベースモデル、アダプター、参照画像、任意のポーズ画像、解像度、プロンプト、seed、出力先を渡す。ComfyUIではv3.1用に同梱ノード3.1.0が必要で、ベースコンポーネントも別途必要。モデルカード推奨設定は28 steps、CFG 4、BF16、約1MP。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ComfyUI: 対象版のsafetensorsをComfyUI/models/loras/へ置き、同梱comfyuiフォルダーでcustom_nodes/anima-role-ref-kv/を置き換えて再起動。Animaのベースコンポーネントを導入し、v3.1ワークフローを読み込んでキャラクター画像・ポーズ画像・プロンプトを設定して実行する。ポーズ画像なしのキャラクター生成ではv2.0を選ぶ案内。Diffusers: requirements-diffusers.txtで依存関係を導入後、READMEのコマンド例に従いPython 3.12環境でinfer.pyを実行する。

## 変更履歴

- 2026-12-22: 初回登録
