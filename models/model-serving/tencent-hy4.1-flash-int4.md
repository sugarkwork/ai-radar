---
name: "Tencent Hy4.1 flash-INT4"
genre: "model-serving"
url: "https://huggingface.co/tencent/Hy4.1-flash-INT4"
model: "tencent/Hy4.1-flash-INT4"
license: "other"
downloads: 145
likes: 25
created: "2026-12-22"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "Hugging Faceの対象ページは92B paramsと表示していますが、必要な実行メモリ量の具体値は確認できません。OSWorld 2.1の74.9%はTencentが報告した評価値です。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2136009863792869625"]
fetched_at: "2026-12-24T21:14:19Z"
---

# Tencent Hy4.1 flash-INT4

## 出来ること

- テキストと画像を入力し、テキストを生成するINT4量子化モデルです。TencentのREADMEは最大1Mトークンのコンテキスト長と、Transformersでのローカル推論、vLLMまたはSGLangを使ったサーバー運用を案内しています。Computer useのOSWorld 2.1成功率74.9%はTencentの報告値です。

## 目的・背景

- Hy4.1 flashのINT4量子化版です。Tencentの説明では通常モデルは総220Bパラメータで、Engram 63.5B、ViT 0.43B、DFly2.1 0.85Bを含み、トークン当たり有効化パラメータはテキスト11.3Bと画像側0.43Bです。対象のHugging Faceページはモデルサイズを92B paramsと表示しています。有効化パラメータ数は必要メモリ量を示すものではありません。

## 収録ファイル

- Hugging Face配布ページにモデル設定ファイルと分割されたsafetensors重みが掲載されています。ページ上のモデルサイズ表示は92B paramsです。

## 実行条件

- TencentのREADMEはINT4版をvLLMまたはSGLangで起動する例を掲載し、どちらもテンソル並列数8を指定しています。Transformersの導入例はREADME記載時点で開発ブランチを参照しています。必要GPU数やVRAMの一般的な最小値は資料から確定できません。Tencent Hy Licenseが適用されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式READMEのvLLM例では `vllm/vllm-openai:hy41-flash` コンテナから `tencent/Hy4.1-flash-INT4` を読み込み、`--tensor-parallel-size 8` と `--enable-expert-parallel` などを指定します。SGLangの起動例も掲載されています。

## 変更履歴

- 2026-12-24: 初回登録
