---
name: "Nex-N3-266B-Base"
genre: "other"
url: "https://huggingface.co/nex-agi/Nex-N3-266B-Base"
model: "nex-agi/Nex-N3-266B-Base"
license: "apache-2.0"
downloads: 765
likes: 29
created: "2026-12-06"
updated: "2026-12-15"
flags: ["unverified"]
risk_notes: "公式GitHub READMEのRelease欄はモデルを「Coming soon」と記載する一方、指定されたHugging Faceページではモデルファイルと利用手順を確認できる。公開状況に資料間の食い違いがある。モデルは未調整のベースモデルで、直接の会話利用やエンドユーザー向け配備には不適とモデルカードが説明している。実行に必要なハードウェア要件は確認できなかった。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/jun1228909/status/2131039863537553760"]
fetched_at: "2026-12-15T07:18:08.082136+00:00"
---

# Nex-N3-266B-Base

## 出来ること

- 公式モデルカードによると、265.4B総パラメータ、トークンあたり13.8B活性化パラメータのMoEベースモデルで、最大1,048,576トークンのコンテキスト長に対応する。指示調整済みの会話モデルではなく、カードは後段のSFT/RLや評価用途を挙げている。

## 目的・背景

- 公式モデルカードは、15.8Tトークンで学習したNex N3系列の事前学習済みベースチェックポイントと説明している。投稿者は、15.8兆トークンでゼロから事前学習したMoEモデルと紹介している。

## 収録ファイル

- 指定されたHugging FaceページでSafetensors形式のモデルファイル、設定ファイル、トークナイザー関連ファイル、READMEを確認。モデルカードはBF16を重みの型として記載している。

## 実行条件

- モデルカードはTransformersで`trust_remote_code=True`を使う例を掲載し、NexN3ForCausalLMを登録したTransformers実行環境、または対応するSGLang/vLLMなどの推論エンジンを条件として挙げている。フルモデル推論に必要な具体的なGPU・メモリ要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載のTransformers例では、`AutoConfig.from_pretrained`と`AutoTokenizer.from_pretrained`にモデルID `nex-agi/Nex-N3-266B-Base`および`trust_remote_code=True`を指定し、`AutoModelForCausalLM.from_pretrained`に`torch_dtype=torch.bfloat16`、`device_map="auto"`を指定して読み込む。その後、トークナイザーで入力を符号化し、`model.generate`で生成する。これは出典にある手順の転記であり、実機での動作は確認していない。

## 変更履歴

- 2026-12-15: 初回登録
