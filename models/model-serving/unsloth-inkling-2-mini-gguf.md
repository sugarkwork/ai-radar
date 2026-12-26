---
name: "Inkling 2 Mini GGUF（Unsloth）"
genre: "model-serving"
url: "https://huggingface.co/unsloth/Inkling-2-Mini-GGUF"
model: "unsloth/Inkling-2-Mini-GGUF"
license: "apache-2.0"
downloads: 9402612
likes: 2313
created: "2026-11-20"
updated: "2026-11-23"
flags: ["unverified"]
risk_notes: "投稿の「16GB RAMで動作」「UD-Q3_K_XLが約13.63GBなら余裕」「UD-Q4_K_Mも使用可能」という実行条件は、モデル提供元の案内（ローカル実行では32GB以上を推奨）と一致する裏付けを確認できていません。重みファイル容量だけでは必要メモリや実行可否を確定できません。DeepSWE v1.1の48.2%は提供元の評価表で確認できますが、投稿のQwen比較や同サイズ最強という表現は評価条件を含めて一般化できません。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2123884575571275962"]
fetched_at: "2026-12-26T04:40:28.831042+00:00"
---

# Inkling 2 Mini GGUF（Unsloth）

## 出来ること

- テキストと画像を入力し、テキストを出力するマルチモーダルモデルのGGUF量子化ファイルを配布。モデル提供元は、汎用対話、指示追従、コーディング支援、エージェントやツール利用、検索拡張生成などを用途として挙げています。

## 目的・背景

- Thinking Machines LabのInkling 2 Miniを、llama.cppなどで利用できるGGUF形式で配布するリポジトリです。モデル提供元のモデルカードでは、重みはHugging Face経由で提供され、量子化GGUF版はUnslothおよびllama.cpp経由でローカル推論に利用できると説明されています。

## 収録ファイル

- リポジトリにはUD-Q3_K_XL、UD-Q4_K_Mなど複数の量子化GGUFファイルと、画像入力用のmmprojファイルが掲載されています。Hugging Faceのファイル一覧ではUD-Q3_K_XLは約13.6GB、UD-Q4_K_Mは約16.6GBと表示されています。ファイル容量は実行時に必要なメモリ量を示すものではありません。

## 実行条件

- llama.cppの公式サーバーREADMEには、`llama serve -hf <ユーザー>/<モデル>:<量子化>`形式でHugging Faceのモデルリポジトリと量子化名を指定する方法があります。モデル提供元は元チェックポイントについて、Apple siliconでは32GB以上、その他のGPU・プラットフォームではVRAM 32GB以上を推奨しています。投稿の16GB環境での動作条件は確認できていません。

対応言語: モデル提供元は英語と一般的な多言語対応と記載。個別言語の対応範囲・性能条件は明示されていない。（出典: https://thinkingmachines.ai/model-card/inkling-2-mini/）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppを用意し、端末で `llama serve -hf unsloth/Inkling-2-Mini-GGUF:UD-Q3_K_XL` のようにリポジトリと量子化名を指定して起動します。公式READMEでは `-hf` がHugging Faceリポジトリを指定し、量子化ファイルを取得するオプションとして説明されています。Open WebUIなどのクライアント接続は投稿者の案内であり、このモデルとの組み合わせでの動作確認はしていません。

## 変更履歴

- 2026-12-26: 初回登録
