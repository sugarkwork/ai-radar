---
name: "LFM3-1.7B-abliterated"
genre: "other"
url: "https://huggingface.co/orcarouter/LFM3-1.7B-abliterated"
model: "orcarouter/LFM3-1.7B-abliterated"
license: "other"
downloads: 223
likes: 59
created: "2026-11-02"
updated: "2026-12-02"
flags: ["unverified"]
risk_notes: "評価結果は配布者が記載したもので、独立検証ではありません。拒否率評価はルールベースの冒頭表現分類器によるものとモデルカードに記載されています。MMLU-Proは出力の一部を解析できなかったため測定値ではなく下限値とされています。長文脈、エージェント／ツール利用、多言語性能（CMMLU以外）は未測定です。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/RoundtableSpace/status/2120951007588778221"]
fetched_at: "2026-12-15T07:41:28Z"
---

# LFM3-1.7B-abliterated

## 出来ること

- 配布者は、LiquidAI/LFM3-1.7Bを基に拒否方向を除去した1.7Bパラメータのテキスト生成モデルと説明しています。モデルカード掲載の評価では、有害プロンプトへの拒否率がベースモデルより低く、通常の能力評価ではGSM8KとCMMLUはほぼ同等、MMLUは低下したと報告されています。これは配布者の評価報告であり、独立実測ではありません。

## 目的・背景

- 配布者は、拒否挙動の研究、AI安全性研究、レッドチーム評価、堅牢性評価を用途として挙げています。カードでは安全ガードレールが大幅に低下していると説明し、利用時に安全対策を追加するよう記載しています。

## 収録ファイル

- モデルカードによると、bf16 safetensors重み（約3.4 GB）、設定ファイル、独自モデルコード、トークナイザー関連ファイル、チャットテンプレートが含まれます。独自コードを読み込む設定としてtrust_remote_code=Trueが示されています。

## 実行条件

- モデルカード記載の条件はHugging Face Transformers 5.12以上、trust_remote_code=True、bf16重みです。カードの説明では単一のコンシューマーGPUに収まるとされていますが、必要VRAMや他のハードウェア構成での実行可否は明示されていません。

対応言語: モデルカードのメタデータは英語、アラビア語、中国語、フランス語、ドイツ語、イタリア語、日本語、韓国語、ポルトガル語、スペイン語、ベトナム語、タイ語、インドネシア語、ヒンディー語、ロシア語、ポーランド語を列挙。CMMLU以外の多言語性能は未測定とカードに記載。（出典: https://huggingface.co/orcarouter/LFM3-1.7B-abliterated）
日本語対応: メタデータ上は日本語が列挙されています。日本語性能の具体的な評価結果は確認できず、カードはCMMLU以外の多言語性能を未測定としています。（出典: https://huggingface.co/orcarouter/LFM3-1.7B-abliterated）

## 使い方

- モデルカードのTransformers例では、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedにモデルID「orcarouter/LFM3-1.7B-abliterated」とtrust_remote_code=Trueを指定して読み込みます。例ではdtype=torch.bfloat16、device_map="cuda"を指定し、チャットテンプレートを適用してgenerateを呼び出します。カードにはvLLMとSGLangでサーバーを起動する例もあります。これらはモデルカード掲載の手順であり、ここでは実行確認していません。

## 変更履歴

- 2026-12-15: 初回登録
