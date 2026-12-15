---
name: "GameDecider v0.1 (Ettin-400M)"
genre: "model-serving"
url: "https://huggingface.co/holdoutlabs/gamedecider"
model: "holdoutlabs/gamedecider"
license: "apache-2.0"
downloads: 0
likes: 5
created: "2026-11-09"
updated: "2026-11-10"
flags: ["unverified"]
risk_notes: "性能、精度、レイテンシ、評価値は作者による報告で、独立実測ではありません。評価セットは非公開と記載されています。実用時の精度やしきい値の適合性は利用者側の質問で確認されていません。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ai_hakase_/status/2120623621353693394"]
fetched_at: "2026-12-15T07:57:41.330790+00:00"
---

# GameDecider v0.1 (Ettin-400M)

## 出来ること

- ゲームの場面と質問、選択肢を入力し、各選択肢の確率を返すエンコーダ型モデルです。文章生成はせず、確信度がしきい値に達しない場合は回答を棄権できます。用途例として、NPCの意図・気分・クエスト進行の判定や、選択肢の絞り込みをモデルカードが挙げています。

## 目的・背景

- ゲーム内の判断をローカルで処理し、必要に応じてルールベース処理やLLMへ引き継ぐ用途を想定したモデルです。作者はゲーム内の架空の状況向けと説明し、実在人物に関する判断、安全性が重要な用途、一般的な事実知識や文章生成を対象外としています。

## 収録ファイル

- モデルカードにはONNXモデル、校正用設定、推論ランタイムとアダプタの案内があります。アダプタの数や収録内容は配布ファイルの版によって確認が必要です。投稿文の「42個のLoRAアダプタ」という記述は、モデルカードの現行記載と照合できた内訳としては確認できません。

## 実行条件

- モデルカード記載では状態入力の上限は3,072トークンです。作者のレイテンシ測定は、Ryzen 5 3600XとRTX 3060 Ti、ONNX Runtime DirectML 1.24.4を用いた環境での報告です。モデルカードは英語のみを対象としており、非英語入力は評価されていないとしています。

対応言語: モデルカードは英語のみを対象言語とし、非英語入力は動作する場合があるが評価していないと記載。（出典: https://huggingface.co/holdoutlabs/gamedecider）
日本語対応: 日本語対応は確認できません。モデルカードは英語のみを対象とし、非英語入力は評価していないと記載しています。（出典: https://huggingface.co/holdoutlabs/gamedecider）

## 使い方

- モデルカードはPython APIを `Decider(model_dir, device, adapters_dir=None, thresholds="default").decide(rows)` と案内し、`runtime/` 内のパッケージREADMEに詳しい手順と入出力仕様を示しています。ONNX Runtimeを直接使う場合は、入力のパッキング、温度による校正、softmax、しきい値判定が必要で、ランタイムの安全ガードや選択肢順序の平均化は自分で実装する必要があると記載されています。実行・再現性は確認していません。

## 変更履歴

- 2026-12-15: 初回登録
