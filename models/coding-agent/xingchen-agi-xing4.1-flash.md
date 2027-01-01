---
name: "Xing4.1-Flash"
genre: "coding-agent"
url: "https://huggingface.co/XingChen-AGI/Xing4.1-Flash"
model: "XingChen-AGI/Xing4.1-Flash"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "Hugging Face上の表示ではlikesが取得済み値88と異なる表示（81）になっている。変動する指標のため、登録時の値は取得済みメタデータに基づく。必要な最小GPU構成は確認できない。"
downloads: 399
likes: 88
created: "2026-12-30"
updated: "2026-12-31"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2138847965750169687"]
fetched_at: "2027-01-01T13:14:25Z"
---

# Xing4.1-Flash

## 出来ること

- 配布者は、エージェント実行、コーディング、複雑なタスク処理を重視するテキスト生成モデルと説明している。総パラメータ数285B、トークンごとの活性化パラメータ17B、ネイティブ1Mトークンのコンテキストを掲げる。これらは配布者の説明で、独立評価や実利用の結果とは区別する。

## 目的・背景

- China Telecom Artificial Intelligence Technology Co., Ltd.のXingChen-AGI名義で配布されているXing4.1-Flash。配布者はAscend 910CとMindSporeを用いた学習について説明している。

## 収録ファイル

- Hugging Faceの対象モデルページにはSafetensors形式の重み46ファイル、設定ファイル、チャットテンプレート、カスタムコードが掲載されている。ページ表示の重み合計は572 GB。ライセンス表示はApache-2.0。

## 実行条件

- 公式ページはTransformers、vLLM、SGLang、Docker Model Runnerを使う例を掲載している。Transformersの例ではtrust_remote_code=Trueを指定する。重みのページ表示は572 GBだが、必要な最小GPU構成は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ページの例では、Transformersのpipeline("text-generation", model="XingChen-AGI/Xing4.1-Flash", trust_remote_code=True)、vLLMのvllm serve、SGLangのlaunch_server、Docker Model Runnerによる起動方法を示している。実際の動作は確認していない。

## 変更履歴

- 2027-01-01: 初回登録
