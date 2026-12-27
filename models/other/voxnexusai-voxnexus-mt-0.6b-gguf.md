---
name: "VoxNexus-MT-0.6B-GGUF"
genre: "other"
url: "https://huggingface.co/voxnexusai/VoxNexus-MT-0.6B-GGUF"
model: "voxnexusai/VoxNexus-MT-0.6B-GGUF"
license: "other"
downloads: 1043
likes: 45
created: "2026-11-25"
updated: "2026-12-17"
flags: ["unverified"]
risk_notes: "Hugging Face上の重み取得にはアカウント情報の共有とライセンスへの同意が必要。作者は評価・研究・非商用利用は登録不要、年商100万米ドル以下の商用利用は登録後無料、それを超える組織はEnterprise Licenseが必要と記載。Gemma Terms of Useも適用される。記載された性能・品質値は作者の測定報告で、独立検証ではない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2137058589378301969"]
fetched_at: "2026-12-27T23:39:14Z"
---

# VoxNexus-MT-0.6B-GGUF

## 出来ること

- 33言語・文字体系間の機械翻訳を行う631Mパラメータのモデル。Q4_0 GGUF版は量子化対応学習（QAT）を用いた配布形態で、モデルカードでは本体とトークナイザーを含むサイズを346.04 MiBと説明している。作者の報告では、TECNO POP 7（RAM 2 GB、32-bit Android）上で単一CPUスレッド時に10.97 tokens/s。

## 目的・背景

- T5Gemma 2 1B-1Bを基に、語彙と層を削減してオンデバイス推論向けに構成したと作者が説明。対応する33言語・文字体系の任意の組み合わせを直接翻訳する設計。速度・品質・サイズのベンチマーク記載は作者による報告で、独立測定ではない。

## 収録ファイル

- Hugging Faceの配布ページにVoxNexus-MT-0.6B-Q4_0.ggufを掲載。完全なGGUFパッケージ（トークナイザーを含む）は346.04 MiBと記載。モデルの重みと推論ソフトウェアvoxnexus-mt.cppは別ライセンス。

## 実行条件

- 作者の手順はCMakeとC++ツールチェーンでvoxnexus-mt.cppをビルドし、Hugging Face CLIでGGUFを取得してCLIにモデル、入力言語コード、出力言語コード、テキストを渡す。CUDA利用時はビルド時に-DGGML_CUDA=ON、実行時に--n-gpu-layers -1を指定する説明がある。Android demo appを使う手順も案内。上流llama.cpp、Ollama、LM Studioはt5gemma2 encoder-decoderに未対応とモデルカードに明記されている。

対応言語: 英語、中国語（簡体字・繁体字）、ヒンディー語、スペイン語、現代標準アラビア語、フランス語、ベンガル語、ポルトガル語、インドネシア語、ウルドゥー語、ロシア語、ドイツ語、日本語、マラーティー語、ベトナム語、テルグ語、トルコ語、タガログ語、タミル語、西ペルシア語、韓国語、タイ語、イタリア語、グジャラート語、ポーランド語、ビルマ語、ウクライナ語、標準マレー語、オランダ語、クメール語、チェコ語、ヘブライ語。33言語・文字体系として列挙。（出典: https://huggingface.co/voxnexusai/VoxNexus-MT-0.6B-GGUF）
日本語対応: 日本語は翻訳の入力・出力言語として対応一覧に含まれる（jpn_Jpan）。（出典: https://huggingface.co/voxnexusai/VoxNexus-MT-0.6B-GGUF）

## 使い方

- 作者の例では、公式リポジトリをcloneし、cmake -S . -B build -DCMAKE_BUILD_TYPE=Release と cmake --build build --target voxnexus-mt-cli -j でビルド。次に hf download voxnexusai/VoxNexus-MT-0.6B-GGUF VoxNexus-MT-0.6B-Q4_0.gguf --local-dir ./model で取得し、voxnexus-mt-cliへ --model、--source、--target、--text を渡す。入力・出力言語にはFLORESコードを使う。

## 変更履歴

- 2026-12-27: 初回登録
