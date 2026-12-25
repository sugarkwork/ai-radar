---
name: "Sage-NCP-Preview-9B-Base"
genre: "other"
url: "https://huggingface.co/internlm/Sage-NCP-Preview-9B-Base"
model: "internlm/Sage-NCP-Preview-9B-Base"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "投稿で触れている192K・256K入力の測定値は、公式資料が示すBaseの学習済みコンテキスト長8,192トークンを大きく超える。公式資料はこの長さでの測定を報告しているが、Baseをその長さで使う際の性能・品質は保証されていない。"
downloads: 22
likes: 2
created: "2026-12-22"
updated: "2026-12-24"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2136261895984189595"]
fetched_at: "2026-12-25T11:30:38Z"
---

# Sage-NCP-Preview-9B-Base

## 出来ること

- テキスト生成と追加学習向けのBaseモデル。InternLMのモデル資料によると、次トークン予測に加え、続く4トークンの概念表現を予測するNext Concept Prediction（NCP）を採用している。

## 目的・背景

- NCPでは、トークン単位の処理に加えて4トークン単位の概念予測を行う。公式資料の説明では、4,096トークンの入力に対して中間の概念予測16層は各1,024位置を処理し、通常のトークン単位の層に比べ位置数を75%減らす。投稿にある高速化・省メモリ化の数値は、配布者InternLMがH200上で測定した報告値。独立した再現測定ではない。

## 収録ファイル

- モデル重みと関連ファイルは対象のHugging Faceリポジトリを参照。ファイル一覧の内容はこの確認では取得できていない。

## 実行条件

- 公式資料はBaseのコンテキスト長を8,192トークンと記載。投稿の長文ベンチマークはH200・BF16での報告値であり、Baseの通常の学習済みコンテキスト長を超える入力を含む。詳細な実行手順・依存関係は対象BaseリポジトリのREADMEを直接取得できず確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対象モデルのHugging Faceリポジトリから利用する。Baseはチャットテンプレートなしのテキスト生成向けと公式資料に記載。具体的なロード手順は対象BaseのREADMEを直接確認できていない。

## 変更履歴

- 2026-12-25: 初回登録
