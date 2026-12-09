---
name: "UnslothによるQwen4-35B-A3BのMTP更新報告"
genre: "article"
url: "https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/66"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "ベンチマーク値はUnslothの投稿者による報告で、独立実測ではない。Discussionではgraftスクリプトの修正報告があり、huggingface_hubの新しい版との互換性に関する指摘もある。投稿中の速度向上が他の環境でも再現するかは未確認。"
type: "article"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/danielhanchen/status/2129947240072724692"]
fetched_at: "2026-12-09T03:49:33.739386+00:00"
---

# UnslothによるQwen4-35B-A3BのMTP更新報告

## テーマ

- Qwen4-35B-A3BのMTP（multi-token prediction）更新について、Unslothが既存GGUFへの適用方法とベンチマークを共有したDiscussion。

## 著者の主張

- Unslothは、Qwen側で更新されたMTP重みをGGUFに反映したと説明し、既存ファイル向けのgraft手順を案内している。投稿された表では、RTX B200上の計測として、組み込みMTPの更新前後で平均採択長が2.51から3.07、速度が192.1から220.8 tokens/sになったと報告。別ファイルのQ8_0 MTPでは196.0から237.9 tokens/sと報告している。これらは投稿者のベンチマーク値。

## 裏取り・注意点

- 同じリポジトリのMTP READMEには、llama.cppで`--spec-type draft-mtp`と`--spec-draft-n-max 2`を使う設定例、および既存GGUF向けの手順がある。READMEは、`huggingface_hub`をインストールし、`hf download`で`MTP/graft_mtp.py`を取得した後、対象GGUFを引数にPythonスクリプトを実行するよう案内している。また、スクリプトはSHA-256検査により旧版と新版の一致を確認できる場合にのみ書き込むと説明している。Discussionにはスクリプト修正の報告と、`huggingface_hub`の新しい版で通信処理の互換性に問題があるという利用者の指摘がある。個別環境での再現性は確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/66
手順・設定例・SHA-256検査の説明: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/MTP/README.md
更新元として記事が挙げるQwenの変更: https://huggingface.co/Qwen/Qwen4-35B-A3B/commit/e45bb9529f2e6c3f4c2c91984926a3e1619f296d

## 変更履歴

- 2026-12-09: 初回登録
