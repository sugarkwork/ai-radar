---
name: "MemT-1.0-Pro"
genre: "model-serving"
url: "https://huggingface.co/MemTensor/MemT-1.0-Pro"
model: "MemTensor/MemT-1.0-Pro"
license: "other"
flags: ["unverified"]
risk_notes: "ベンチマーク値および長い履歴を扱う効果は、モデルカードと技術レポートに記載された提供者側の報告であり、独立実測ではない。実用時の性能や再現性は未確認。Proの検証済み環境として記載された依存バージョンはあるが、必要GPU容量などの具体的な実行資源条件はモデルカードに明記されていない。"
downloads: 4109
likes: 131
created: "2026-11-20"
updated: "2026-11-21"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/MemOS_dev/status/2124623963087126562"]
fetched_at: "2026-12-15T08:44:11.718816+00:00"
---

# MemT-1.0-Pro

## 出来ること

- モデルカードによると、MemT-1.0-Proはバックボーンの注意機構と並行して動くネイティブメモリ機構を備え、対話履歴をメモリ状態に保持して後続の応答に使う。カードには、履歴をメモリに保存して平文の会話コンテキストを消去する例、メモリ状態を保存・復元する例、通常の平文コンテキストで生成する例がある。これらの機能説明とベンチマーク結果はモデル提供者の記載であり、独立実測ではない。

## 目的・背景

- 長い履歴を元のテキストとして毎回クエリに含めず、対話で得た情報をモデル内の動的メモリ状態として後続の応答に利用することを目指すモデル。カードは、評価したパラメトリックメモリ方式の中での順位や、MemT-1.0-Flashとのベンチマーク差を報告する一方、強いテキストメモリ方式が全体として上回る場合があるとも記載している。

## 収録ファイル

- Hugging FaceのモデルリポジトリにはREADME、設定・トークナイザー関連ファイル、カスタムコード、およびSafetensors形式の重みが掲載されている。モデルカードのファイル一覧には226分割の重みファイルが示されている。

## 実行条件

- モデルカードのQuick StartではPython 3.11以降、GPU向けCUDA版PyTorch、リポジトリのrequirements.txtを指定。Nemotronバックボーンでは、検証済みPro環境に合わせてmamba-ssm==2.3.2.post1およびcausal-conv1d==1.6.2.post1が必要と記載されている。Transformersからのロード例ではtrust_remote_code=True、bfloat16、device_map="auto"、attn_implementation="eager"を使用する。具体的なGPUメモリ容量はカードに記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例に従い、TransformersのAutoTokenizerとAutoModelForCausalLMでモデルをロードし、model.create_session(tokenizer)でセッションを作成する。履歴をメモリに保存する対話ではsession.chat(..., enable_memory=True)を指定し、次の対話で質問する。session.save_state(path)でメモリ状態を保存し、model.create_session(tokenizer, state=path)で復元する例も掲載されている。モデルカードのコード例に基づく手順であり、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-15: 初回登録
