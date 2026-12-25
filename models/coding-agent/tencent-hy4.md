---
name: "Tencent Hy4"
genre: "coding-agent"
url: "https://huggingface.co/tencent/Hy4"
model: "tencent/Hy4"
license: "other"
downloads: 15520
likes: 203
created: "2026-10-29"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "Tencent Hy LicenseはApache 2.0そのものではなく、MaaS事業者に対する追加条件を含む。全世界の総売上が任意の連続12か月で5,000万米ドル超、または提供製品・サービスが月間アクティブユーザー1億超の場合、別途書面ライセンスが必要と記載。導入先のGPU要件・実用性能はここでは独立確認していない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TencentAI_News/status/2123639913174417711"]
fetched_at: "2026-12-25T11:00:09.143293+00:00"
---

# Tencent Hy4

## 出来ること

- Tencentのモデルカードによると、テキストと画像を扱う770B総パラメータ・49B/token稼働のMoEモデル。画像の細部や図表の理解、CLI/GUI上のコンピューター操作、長期タスク、コーディング、調査などを用途として挙げている。性能・ベンチマークの記述は配布者の自己報告で、独立評価ではない。

## 目的・背景

- Tencent Hy Teamが公開したHy4の指示追従モデル。Hy4-FP8と事前学習済みHy4 baseも案内されている。公式カードはHy4 baseを指示調整済みチャットモデルではないと区別している。

## 収録ファイル

- Hugging Faceのtencent/Hy4リポジトリでSafetensors形式の重みを配布。カードにはHy4-FP8、Hy4 base、GGUF版へのリンクもある。

## 実行条件

- モデルカードはvLLMまたはSGLangによるサーバー起動とOpenAI互換APIの利用例を掲載。FP8用の公式例はGPU利用、tensor parallel size 8などを指定している。必要GPUメモリや特定構成での動作可否は未確認。Tencent Hy Licenseの規約は配布元LICENSE本文で確認すること。

対応言語: モデルカードに自然言語の完全な対応言語一覧は見当たらず、不明。（出典: https://huggingface.co/tencent/Hy4）
日本語対応: 日本語の入力・出力対応を明記した根拠は確認できず、不明。（出典: https://huggingface.co/tencent/Hy4）

## 使い方

- カードの例では `vllm serve "tencent/Hy4"` または `python3 -m sglang.launch_server --model-path "tencent/Hy4" --host 0.0.0.0 --port 30000` でサーバーを起動し、OpenAI互換のchat completions APIへ要求する。Python Transformersの画像＋テキスト入力例も掲載。記載手順の再現実行はしていない。

## 変更履歴

- 2026-12-25: 初回登録
