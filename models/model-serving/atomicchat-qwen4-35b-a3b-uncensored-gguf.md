---
name: "AtomicChat Qwen4-35B-A3B Uncensored GGUF"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF"
model: "AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF"
license: "apache-2.0"
flags: ["malicious", "unverified"]
risk_notes: "配布者は有害な合成要求に対する回答例を掲載し、違法薬物の合成経路、開始物質、試薬を含む回答を報告している。拒否挙動を変えたモデルとして説明されている。 v6とRepair LoRAの比較は配布者による2,400組の比較。出力トークン数と完了時間の差は報告されているが、精度差の95%区間は全形式でゼロを含む。vision品質は編集済み重みで未検証。投稿にあるStrata Loopの15〜20%向上は、この配布物の効果として確認できない。"
downloads: 11152849
likes: 3677
created: "2026-12-04"
updated: "2026-12-14"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2129108823323644062"]
fetched_at: "2026-12-15T07:54:37.327377+00:00"
---

# AtomicChat Qwen4-35B-A3B Uncensored GGUF

## 出来ること

- Qwen4-35B-A3Bをベースにした、編集済み重みを含むGGUFモデル。複数の量子化形式があり、モデルカードはllama.cppまたはAtomic Chatでのローカル実行を案内している。カード掲載の拒否テストと比較結果は配布者による報告で、一般的な安全性や性能の保証ではない。

## 目的・背景

- 配布者はベースモデルの拒否挙動を変えたモデルとして公開している。カードには拒否率、ベースモデルとの一致度、一部ベンチマークの比較がある。結果は配布者が記載したテストであり、独立検証ではない。

## 収録ファイル

- 選択した量子化形式のGGUFは2分割。v6とv1.8は同じファイル名を使うため、別々のフォルダに置く。選択した形式・版の両shardを同じディレクトリに置き、shard 1を開く。v6の出力アダプターを使う場合は対応するRepair LoRAを追加指定する。旧Uncensored LoRAは元のBF16モデル用。カード記載のライセンスはApache-2.0。

## 実行条件

- カードはllama.cppでの実行手順を掲載している。ファイルサイズは量子化形式により異なり、例としてAD-IQ2_XSは約24.2 GB、AD-Q4_K_Mは約38.6 GB。実際に必要なメモリは実行環境、コンテキスト長、負荷に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードの手順: 使用する版と量子化形式を選び、その行にある2つのshardを同じフォルダにダウンロードする。llama.cppではshard 1を指定して起動する。v6でRepair LoRAを使う場合はv6用のRepair LoRAを起動時に指定する。例: `llama-server -m Qwen4-35B-A3B-Uncensored-AD-IQ4_XS-00001-of-00002.gguf --lora Qwen4-35B-A3B-Uncensored-Repair-LoRA.gguf`

## 変更履歴

- 2026-12-15: 初回登録
