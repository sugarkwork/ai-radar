---
name: "GLM-5.3-Flash"
genre: "model-serving"
url: "https://huggingface.co/zai-org/GLM-5.3-Flash"
model: "zai-org/GLM-5.3-Flash"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿記事では GLM-5.3-Flash の当該環境での動作結果を確認できない。公式カードは Transformers・vLLM・SGLang 等の利用例を示すが、RTX 5060 Ti 16GB×2での実行可否・速度は未確認。公式説明の性能比較・効果は提供者の主張。"
downloads: 2426843
likes: 3349
created: "2026-08-25"
updated: "2026-10-15"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2132085758005809258"]
fetched_at: "2026-12-27T01:10:55.351443+00:00"
---

# GLM-5.3-Flash

## 出来ること

- 公式モデルカードは、GLM-5.3-Flashを320B総パラメータ・18Bアクティブパラメータのネイティブマルチモーダルモデルとして紹介し、画像とテキストを含む入力例を掲載。Transformers、vLLM、SGLangなどでローカル推論する手順も案内している。モデル提供者はGLM-5.2とのベンチマーク・実運用比較や長文脈推論コスト低減を説明しているが、これらは提供者の主張であり、独立検証済みの結果としては扱わない。

## 目的・背景

- モデルカードによると、GLM-5.3-Flashは効率と能力を意図して新規学習され、疎注意と線形注意を組み合わせる構成を採用。投稿者が紹介した記事は、複数のローカル生成モデルを同一PCで試した作者自身の検証記録である。ただし、記事に列挙された13モデルのうち本モデルが動いたという結果は確認できない。

## 収録ファイル

- モデルリポジトリにはSafetensors形式の重みがあり、カード上のモデルサイズ表示は321B params。BF16、F8_E4M3、F32のテンソル型が表示されている。投稿記事にある他モデルのファイル構成や実測値は本モデルの配布物情報として転用しない。

## 実行条件

- 公式モデルカードの例では、Transformers利用時に`transformers`と`accelerate`を導入し、`AutoProcessor`と`AutoModelForMultimodalLM`でモデルをロードする。vLLMまたはSGLangのサーバー起動例もある。投稿記事のRTX 5060 Ti 16GB×2・RAM 64GB環境で本モデルを動かせるかは未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Transformers例は`pipeline("image-text-to-text", model="zai-org/GLM-5.3-Flash")`で画像とテキストを含むメッセージを渡す。モデルカードはvLLMの`vllm serve "zai-org/GLM-5.3-Flash"`とOpenAI互換チャット補完APIの呼び出し例も示す。`reasoning_effort`は`low`、`high`、`max`を受け付け、未指定時は`max`。チャット用途では`clear_thinking=true`を明示するよう案内されている。

## 変更履歴

- 2026-12-27: 初回登録
