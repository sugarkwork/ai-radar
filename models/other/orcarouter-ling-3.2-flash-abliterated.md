---
name: "Ling-3.2-flash-abliterated"
genre: "other"
url: "https://huggingface.co/orcarouter/Ling-3.2-flash-abliterated"
model: "orcarouter/Ling-3.2-flash-abliterated"
license: "mit"
flags: ["unverified"]
risk_notes: "モデルファイルの取得にはHugging Faceへのログインまたは登録と、アクセス条件への同意が必要。作者の評価値は記載された環境・プロンプト・ルールベース判定に基づく報告で、独立検証ではない。画像・動画入力、SGLang、Transformersでの生成は作者が未測定と記載。"
downloads: 79
likes: 9
created: "2026-12-08"
updated: "2026-12-08"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/OrcaCyberHQ/status/2130180128722612561"]
fetched_at: "2027-01-02T03:57:21.197502+00:00"
---

# Ling-3.2-flash-abliterated

## 出来ること

- Ling-3.2-flashを基に、拒否方向を除去したと作者が説明するFP8モデル。作者のページではvLLMでの利用手順を示し、TransformersとSGLangの利用例も掲載している。画像・動画対応の構成要素は含むが、作者は画像・動画入力を評価していない。

## 目的・背景

- 作者は、拒否機構の研究、AI安全性、レッドチーム、堅牢性評価向けの研究用リリースと説明している。安全上のガードレールが大幅に低下しているため、作者は利用者側で安全対策を加えるよう記載している。

## 収録ファイル

- FP8 safetensorsの重み54分割、設定ファイル、モデルコード、トークナイザーとチャットテンプレート、画像・動画処理コード、LICENSE。ページではモデル本体の容量を約574.7 GBと記載。

## 実行条件

- 作者の測定環境はvLLM v0.34.0、H200 141 GB GPU 8基、tensor parallel 8。掲載コマンドではDockerでvLLMを起動する。Transformersはremote codeを有効にして読み込む例がある。モデルファイルの取得にはHugging Faceのアカウントとアクセス条件への同意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- vLLMの例では、Hugging Face CLIでモデルをローカルへ取得し、vLLMコンテナをtensor parallel size 8で起動してOpenAI互換APIへ問い合わせる。作者はSGLangとTransformersのコード例も掲載するが、どちらも生成動作は未測定と明記している。

## 変更履歴

- 2027-01-02: 初回登録
