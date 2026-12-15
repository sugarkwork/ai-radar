---
name: "AtomicChat/Qwen-Image-2.1-Turbo-Uncensored-GGUF"
genre: "image-gen"
url: "https://huggingface.co/AtomicChat/Qwen-Image-2.1-Turbo-Uncensored-GGUF"
model: "AtomicChat/Qwen-Image-2.1-Turbo-Uncensored-GGUF"
license: "apache-2.0"
downloads: 535107
likes: 952
created: "2026-10-09"
updated: "2026-10-28"
flags: ["unverified"]
risk_notes: "実用・再現性は未確認。拒否率や画像評価値は配布者AtomicChatの自己報告で、独立検証ではない。配布者自身も、画像プロンプト45件・1シードで変更前後の出力に差がなかったと説明しており、「画像生成の無検閲効果」は確認されていない。入力画像編集時の視覚特徴経路には編集が及ばず、ComfyUI、Mac、非Turboデノイザーでは未実行との記載がある。指定リポジトリのカードはApache-2.0を掲げるが、組み合わせるTurboデノイザーはQwen Research Licenseであり、別コンポーネントのライセンス条件を混同しないこと。投稿本文の「無料・カード不要」はこのローカル配布物の利用条件として確認できず、API提供とも区別が必要。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:08:29.424560+00:00"
---

# AtomicChat/Qwen-Image-2.1-Turbo-Uncensored-GGUF

## 出来ること

- Qwen-Image-2.1-Turbo向けのQwen3-VL-8B-InstructテキストエンコーダーをGGUF形式で配布。モデルカードはstable-diffusion.cppでのローカル画像生成と、llama.cppでエンコーダーをチャットモデルとして使う方法を掲載している。作者によれば変更したのはエンコーダーの拒否方向で、7B画像デノイザーは変更していない。作者の45件の画像プロンプト評価では変更前後で判定結果に差がなかった。

## 目的・背景

- 配布者AtomicChatは、チャット用途のQwen3-VL-8B-Instructにある拒否方向を重みから除去したエンコーダーとして説明。画像パイプライン上の安全フィルターを除去したものではなく、画像生成への効果についても作者の試験では差が確認されなかった。記載された拒否率・評価値は作者報告。

## 収録ファイル

- カードのファイル一覧には、BF16、Q8_0、AD-Q6_K、AD-Q5_K、AD-Q4_K、AD-Q3_K、AD-Q2_KのGGUFエンコーダーとmmprojが掲載されている。作者記載のファイルサイズはBF16 16.39 GB、Q8_0 8.71 GB、AD-Q4_K 5.29 GB、AD-Q2_K 3.34 GB。画像生成例では別途、TurboデノイザーGGUFとQwen-Image 2.1 VAEも指定される。

## 実行条件

- 配布カードはstable-diffusion.cppのsd-cliによる実行例を掲載。例ではTurboデノイザーAD-Q4_K、エンコーダーQ8_0、BF16 VAEを使用し、8ステップ、CFG 1.0、Euler、解像度1024×1024を指定する。必要ファイルは別配布元のデノイザーおよびVAEを含む。作者の報告ではA100 80 GBで画像評価を実施。一般的な最低GPU要件や他環境での動作保証はカードから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載の例（各モデル・VAEファイルを用意した上で実行）：
```bash
sd-cli --diffusion-model Qwen-Image-2.1-Turbo-AD-Q4_K.gguf \
  --llm Qwen-Image-2.1-Turbo-Uncensored-Q8_0.gguf \
  --vae qwen_image_2.1_vae_bf16.safetensors \
  -p 'your prompt' \
  --steps 8 --cfg-scale 1.0 --sampling-method euler \
  --sigmas 1.0,0.978453,0.95418,0.926626,0.89508,0.845148,0.704534,0.414568,0.0 \
  -W 1024 -H 1024 --diffusion-fa -o out.png
```
また、llama.cppでは`llama serve -hf AtomicChat/Qwen-Image-2.1-Turbo-Uncensored-GGUF:Q2_K`、Ollamaでは`ollama run hf.co/AtomicChat/Qwen-Image-2.1-Turbo-Uncensored-GGUF:Q2_K`という起動例がある。これらはカード記載の手順で、独立した再現確認ではない。

## 変更履歴

- 2026-12-15: 初回登録
