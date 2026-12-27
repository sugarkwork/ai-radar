---
name: "Qwen3-Coder-Next"
genre: "coding-agent"
url: "https://huggingface.co/Qwen/Qwen3-Coder-Next"
model: "Qwen/Qwen3-Coder-Next"
license: "apache-2.0"
downloads: 353578
likes: 1786
created: "2026-01-30"
updated: "2026-02-03"
flags: ["unverified"]
risk_notes: "RTX 5060 Ti 16GB×2・RAM 64GBでの速度・メモリ使用量は記事投稿者による簡易測定で、独立した再現確認はありません。別環境での実用性・再現性は未確認です。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:04:06.641650+00:00"
---

# Qwen3-Coder-Next

## 出来ること

- Qwen公式は、コーディングエージェントとローカル開発向けのオープンウェイト言語モデルと説明しています。全80Bパラメータのうち活性化パラメータは3Bで、公式カード記載のネイティブコンテキスト長は262,144トークンです。ツール呼び出しや複数のCLI・IDEとの連携例も掲載されています。

## 目的・背景

- 元投稿が紹介する記事は、1TB向けローカルモデル候補13件を投稿者のPCで試した記録です。記事によると、Qwen3-Coder-NextはOllamaで読み込み、コンテキスト長8192などの条件で日本語プロンプトを試しています。

## 収録ファイル

- 公式Hugging Faceモデルリポジトリには、Qwen3-Coder-Nextのモデルカードとモデルファイルがあります。公式カード上のライセンス表示はApache-2.0です。

## 実行条件

- 公式カードの例ではTransformersを使った読み込み方法が示されています。SGLangはv0.5.8以上、vLLMはv0.15.0以上が必要と記載されています。公式カードはOOM時にコンテキスト長を32,768などへ下げる案を示しています。記事の投稿者はWindows、RAM 64GB、RTX 5060 Ti 16GB×2、Ollama 0.40.22で実行したと報告し、Qwen3-Coder-Nextについてモデル48.2GB、ロード46.1秒、生成36.2〜36.4 tok/s、CPU 44%・GPU 56%と記録しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式カードにはTransformersでの基本的な読み込み・生成例と、SGLangまたはvLLMでOpenAI互換APIサーバーを起動する例があります。記事の投稿者はOllamaの`/api/generate`を使用し、`think=false`、`num_ctx=8192`、`num_predict=400`、temperature 0.7で試したと記載しています。

## 変更履歴

- 2026-12-27: 初回登録
