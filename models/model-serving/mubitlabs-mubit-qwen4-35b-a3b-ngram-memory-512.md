---
name: "Mubit-Qwen4-35B-A3B-NGram-Memory-512"
genre: "model-serving"
url: "https://huggingface.co/MubitLabs/Mubit-Qwen4-35B-A3B-NGram-Memory-512"
model: "MubitLabs/Mubit-Qwen4-35B-A3B-NGram-Memory-512"
license: "apache-2.0"
downloads: 1537
likes: 39
created: "2026-12-05"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "評価値は配布者のモデルカードに記載された報告で、独立した再現・検証は未確認。公開された評価データと全条件の詳細も確認できていない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/rS_alonewolf/status/2129228550595387707"]
fetched_at: "2026-12-15T07:51:31.286953+00:00"
---

# Mubit-Qwen4-35B-A3B-NGram-Memory-512

## 出来ること

- Qwen/Qwen4-35B-A3Bをベースに、512件の事実想起を目的としたチェックポイントと9.74 MBの疎なn-gramパッチを配布。配布者は512件の正規質問で想起率100%、未見の言い換え質問で90.5%、一般能力保持テスト6/6、50件の選択的消去に0.25 msと報告している。100%想起の評価はn-gramパッチ単独ではなく、後段4層の共有エキスパートも部分的に編集した手法によるとの説明がある。数値はいずれもモデルカード記載の配布者報告で、独立検証済みの結果ではない。

## 目的・背景

- モデル重み全体への加算編集と比べ、n-gramテーブルおよびモデル後段の一部を用いて事実を追加・選択的に消去する方法を示す実験用チェックポイント。100%想起の手法とn-gramパッチ単独の評価を区別して参照すること。

## 収録ファイル

- モデルカードによると、BF16の33 shardチェックポイント（合計113.65 GB）と、9.74 MBのmubit_ngram_512_sparse_patch.safetensorsを収録。カスタムmodelingファイルやruntime hookは不要と説明されている。

## 実行条件

- モデルカード記載ではTransformers 5.27以上が必要。BF16、device_map="auto"で読み込む例がある。配布者の評価環境はNVIDIA H200 1基。必要メモリの実測値や他のハードウェアでの条件は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging FaceのモデルIDを指定し、AutoTokenizer.from_pretrained(repo_id, trust_remote_code=False)とAutoModelForCausalLM.from_pretrained(repo_id, dtype=torch.bfloat16, device_map="auto", trust_remote_code=False)で読み込む。これはモデルカード掲載のQuick Start。

## 変更履歴

- 2026-12-15: 初回登録
