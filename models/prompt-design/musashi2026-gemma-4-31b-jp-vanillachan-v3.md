---
name: "Gemma-4-31B-JP-VanillaChan-v3"
genre: "prompt-design"
url: "https://huggingface.co/musashi2026/Gemma-4-31B-JP-VanillaChan-v3"
model: "musashi2026/Gemma-4-31B-JP-VanillaChan-v3"
license: "apache-2.0"
downloads: 273
likes: 5
created: "2026-12-09"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "掲載したベンチマーク値は配布者のBF16評価で、独立検証ではない。JMMLUは82.99%から82.88%だが、JNLIは82.83%から80.16%へ低下しており、知識や能力が一律に維持されるとは言えない。日本語・英語以外の言語は、配布者による語彙削減の説明上、トークン効率や品質が低下する可能性がある。画像入力は調整後の動作確認対象外。12GB/16GB向けGGUFは別リポジトリで、このBF16配布物の収録物ではない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131615781016203756"]
fetched_at: "2026-12-27T11:59:09Z"
---

# Gemma-4-31B-JP-VanillaChan-v3

## 出来ること

- 配布者は、Gemma 4 31Bをベースに日本語・英語中心へ語彙を整理し、日本語の創作・ロールプレイで起こる過剰拒否や指定外の役割語を抑える方向に調整したBF16モデルと説明している。システムプロンプトやキャラクターLoRAで口調・性格を加える素体として想定。配布者掲載のBF16比較では、日本語ハードプロンプトの拒否が101/104から2/104、指定外の役割語が21/144から0/144、JMMLUが82.99%から82.88%。JNLIは82.83%から80.16%に低下している。これらは配布者の報告値で、独立検証ではない。

## 目的・背景

- 配布者の説明では、元モデルの日本語会話に見られる過剰拒否や、指示していない役割語・硬い解説口調を抑え、プロンプトやLoRAでカスタマイズしやすい日本語向け素体を目指した。語彙数を262,144から140,768へ整理し、一部層に範囲を限った調整を加え、少量の対話・創作データによるLoRA調整をBF16重みに統合したと記載している。

## 収録ファイル

- 配布ページはBF16 safetensors、約61.24 GB・13分割と記載。GGUF量子化版は別の配布リポジトリとして案内されている。

## 実行条件

- 配布ページにはTransformersとvLLM/SGLangの利用例があり、Transformersではtransformersとaccelerateのインストール例、BF16でのロード例を示している。ページ記載の重みサイズは約61.24 GB。必要VRAMや実行速度は掲載情報から確定できない。配布者は、日本語・英語以外について、語彙削減されたトークンがUTF-8バイトフォールバックとなり効率や品質が低下すると説明している。

対応言語: 日本語・英語中心の語彙を保持対象にしたと配布者が説明。日本語・英語以外は語彙整理対象となった言語で効率や品質が低下しうるとされ、多言語全般の対応は保証されていない。（出典: https://huggingface.co/musashi2026/Gemma-4-31B-JP-VanillaChan-v3）
日本語対応: 日本語向けモデルとして配布され、日本語の推論・創作・ロールプレイを主な調整対象としている。（出典: https://huggingface.co/musashi2026/Gemma-4-31B-JP-VanillaChan-v3）

## 使い方

- 配布ページのTransformers例では、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedにモデルIDを指定し、torch_dtype=torch.bfloat16、device_map="auto"でロードする。創作・ロールプレイ向けの配布者推奨値はenable_thinking=False、temperature=1.0、top_p=0.95、top_k=64。事実確認・厳密判定にはtemperature=0.0〜0.3を目安としている。キャラクターLoRAについて、配布者はランクr=8〜16、学習率1e-5〜5e-5、Warmup＋Cosine減衰、複数ターン会話や状況描写を含む学習例などを勧めている。これらの推奨設定の再現性は確認していない。

## 変更履歴

- 2026-12-27: 初回登録
